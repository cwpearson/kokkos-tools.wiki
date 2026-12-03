## Purpose

Kernel Filter is a tool-chaining utility that restricts downstream Kokkos profiling or debugging tools to analyze only a subset of kernels whose names match user-supplied regular expressions. It intercepts kernel execution callbacks from Kokkos and forwards matching invocations to the next tool library specified in `KOKKOS_TOOLS_LIBS`.

It forwards only `parallel_for`, `parallel_reduce`, `parallel_scan`, and `single` begin/end callbacks (along with library initialization and finalization). It does not forward memory allocation/deallocation, deep-copy, profiling region, section, event, fence, metadata, dual-view, or tuning callbacks.

## Build

Build the specific tool target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_kernel_filter
```

This produces the shared library `libkp_kernel_filter.so` (or platform-equivalent shared library extension).

## Use

Kernel Filter is used exclusively by chaining it in front of another tool in `KOKKOS_TOOLS_LIBS`. When multiple semicolon-separated libraries are listed in `KOKKOS_TOOLS_LIBS`, Kokkos itself directly `dlopen`s only the first library (`libkp_kernel_filter.so`). During `kokkosp_init_library`, `libkp_kernel_filter.so` parses `KOKKOS_TOOLS_LIBS` to locate and `dlopen` the next library in the list, forwarding matched callbacks to that child tool.

Create a filter file (for example, `kernels.lst`) containing one C++ regular expression pattern (ECMAScript syntax) per line:

```text
AX(.*)
Dot
```

Point `KOKKOSP_KERNEL_FILTER` to the filter file and place `libkp_kernel_filter.so` before the child tool in `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOSP_KERNEL_FILTER=kernels.lst
export KOKKOS_TOOLS_LIBS="{PATH_TO_TOOL_DIRECTORY}/libkp_kernel_filter.so;{PATH_TO_TOOL_DIRECTORY}/libkp_kernel_timer.so"
./application COMMANDS
```

Put double quotes around the `KOKKOS_TOOLS_LIBS` value so the shell does not interpret the semicolon `;` as a command separator.

Tool behavior and outputs:

- `KOKKOSP_KERNEL_FILTER`: path to a text file containing one regular expression per line. Each kernel name is tested against the list using `std::regex_match` (full-string match).
- If `KOKKOSP_KERNEL_FILTER` is not set in the environment (or if the filter file is empty), kernel filtering is disabled and **child tool loading does not proceed** in the current implementation.
- If `KOKKOSP_KERNEL_FILTER` is set to a path that cannot be opened, the tool prints an error message to `stderr` and exits with status `-1`.
- Kernel Filter prints initialization and finalization banners (including the loaded filter patterns and child library path) to `stdout`. All other profiling output is produced by the child tool.
- The tool only looks up and forwards the following symbols in the child library:
  - `kokkosp_init_library` and `kokkosp_finalize_library`
  - `kokkosp_begin_parallel_for` and `kokkosp_end_parallel_for`
  - `kokkosp_begin_parallel_reduce` and `kokkosp_end_parallel_reduce`
  - `kokkosp_begin_parallel_scan` and `kokkosp_end_parallel_scan`
  - `kokkosp_begin_single` and `kokkosp_end_single`

## Example Output

Consider the following Kokkos program:

```cpp
#include <Kokkos_Core.hpp>
#include <cstdio>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    const int N = 1000000;

    Kokkos::View<double*> a("A", N);
    Kokkos::View<double*> b("B", N);
    Kokkos::View<double*> c("C", N);

    Kokkos::parallel_for(
        "Init", N, KOKKOS_LAMBDA(const int i) {
          a(i) = 1.0 * i;
          b(i) = 1.5 * i;
          c(i) = 0.0;
        });

    double result = 0.0;
    for (int k = 0; k < 10; k++) {
      Kokkos::parallel_for(
          "AXPB", N, KOKKOS_LAMBDA(const int i) {
            c(i) = 1.0 * k * a(i) + b(i);
          });

      double dot = 0.0;
      Kokkos::parallel_reduce(
          "Dot", N,
          KOKKOS_LAMBDA(const int i, double& lsum) { lsum += c(i) * c(i); },
          dot);
      result += dot;
    }
    printf("Result: %e\n", result);
  }
  Kokkos::finalize();
  return 0;
}
```

With `kernels.lst` containing:

```text
AX(.*)
Dot
```

Running the executable with `libkp_kernel_filter.so` chained into `libkp_kernel_timer.so`:

```bash
export KOKKOSP_KERNEL_FILTER=kernels.lst
export KOKKOS_TOOLS_LIBS="/path/to/lib/libkp_kernel_filter.so;/path/to/lib/libkp_kernel_timer.so"
./example_kernel_filter
```

produces the following output (note that `Init` and the `Kokkos::View::initialization` kernels are filtered out and only `AXPB` and `Dot` are reported by Simple Kernel Timer):

```text
============================================================
KokkosP: Filter File: kernels.lst
============================================================
KokkosP: Filter [AX(.*)]
KokkosP: Filter [Dot]
KokkosP: Kernel Filtering is enabled
KokkosP: Next library to call: /path/to/lib/libkp_kernel_timer.so
KokkosP: Loading child library ..
KokkosP: Simple Kernel Timer Library Initialized (sequence is 1, version: 20261022)
============================================================
Result: 1.474998e+20

 (Type)   Total Time, Call Count, Avg. Time per Call, %Total Time in Kernels, %Total Program Time
-------------------------------------------------------------------------

Regions: 


-------------------------------------------------------------------------
Kernels: 

- AXPB
 (ParFor)   0.000375 10 0.000038 58.432392 21.046294
- Dot
 (ParRed)   0.000267 10 0.000027 41.567608 14.971903

-------------------------------------------------------------------------
Summary:

Total Execution Time (incl. Kokkos + non-Kokkos):                   0.00178 seconds
Total Time in Kokkos kernels:                                       0.00064 seconds
   -> Time outside Kokkos kernels:                                  0.00114 seconds
   -> Percentage in Kokkos kernels:                                   36.02 %
Total Calls to Kokkos Kernels:                                           20
-------------------------------------------------------------------------

============================================================
KokkosP: Kernel filtering library, finalized.
============================================================
```

## Notes and Limitations

- Only `parallel_for`, `parallel_reduce`, `parallel_scan`, and `single` callbacks are forwarded to the child tool. Memory events (`allocate_data`/`deallocate_data`), deep copies, profiling regions (`pushRegion`/`popRegion`), sections, events, fences, metadata, dual-view callbacks, and tuning callbacks are not forwarded.
- If `KOKKOSP_KERNEL_FILTER` is unset or the filter file contains no patterns, `kp_kernel_filter` disables filtering and does not load or initialize the child library in `KOKKOS_TOOLS_LIBS`.
- Patterns are matched with `std::regex_match`, which requires the regular expression to match the entire kernel name rather than a substring (use `.*` wildcards as needed).
- Empty lines in the filter file are compiled as empty regular expressions (`""`), which only match empty kernel names.
- This utility is not built on Windows targets (`if(NOT WIN32)` in the top-level `CMakeLists.txt`).

## Source Location

The tool is defined under `common/kernel-filter/` in the `kokkos-tools` tree. The primary implementation file is `common/kernel-filter/kp_kernel_filter.cpp`.
