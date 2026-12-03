## Purpose

Kokkos Sampler (`kp_kokkos_sampler`) is a tool-chaining utility that reduces profiling or debugging overhead by forwarding only a sampled subset of Kokkos kernel invocations to a downstream tool. Users can configure either probabilistic (random) sampling or periodic (skip-count) sampling, and optionally enforce global device fences around sampled kernels.

It intercepts and forwards only `parallel_for`, `parallel_reduce`, `parallel_scan`, and `single` begin/end callbacks (along with library initialization and finalization). It does not forward memory allocation/deallocation, deep-copy, profiling region, section, event, fence, metadata, dual-view, or tuning callbacks.

## Build

Build the specific tool target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_kokkos_sampler
```

This produces the shared library `libkp_kokkos_sampler.so` (or platform-equivalent shared library extension).

## Use

Kokkos Sampler is used only with tool chaining. When multiple semicolon-separated libraries are provided in `KOKKOS_TOOLS_LIBS`, Kokkos directly `dlopen`s only the first library (`libkp_kokkos_sampler.so`). During initialization, `libkp_kokkos_sampler.so` parses `KOKKOS_TOOLS_LIBS` to load the next library in the sequence and forwards sampled kernel begin/end events to that child tool.

Load the sampler in front of a kernel-callback-based tool (such as `libkp_kernel_timer.so` or `libkp_kernel_logger.so`):

```bash
export KOKKOS_TOOLS_LIBS="{PATH_TO_TOOL_DIRECTORY}/libkp_kokkos_sampler.so;{PATH_TO_TOOL_DIRECTORY}/libkp_kernel_timer.so"
./application COMMANDS
```

Put double quotes around `KOKKOS_TOOLS_LIBS` so the shell does not treat `;` as a command separator.

### Environment Variables

Tool behavior is controlled through environment variables:

- `KOKKOS_TOOLS_SAMPLER_PROB`: floating-point percentage probability between `0.0` and `100.0` (for example, `10` or `20.5`) that any given kernel invocation is sampled. Values greater than `100.0` are clamped to `100.0` (all invocations sampled); negative values are clamped to `0.0` (no invocations sampled).
- `KOKKOS_TOOLS_SAMPLER_SKIP`: non-negative integer `K` specifying the number of kernel invocations to skip between samples. Setting `KOKKOS_TOOLS_SAMPLER_SKIP=K` samples every `(K + 1)`-th invocation. Each callback type (`parallel_for`, `parallel_reduce`, `parallel_scan`, `single`) maintains its own independent invocation counter.
- `KOKKOS_TOOLS_RANDOM_SEED`: non-negative integer seed passed to `srand()` for reproducible probabilistic sampling. If unset (or set to a negative integer), the random number generator is seeded with `time(NULL)`.
- `KOKKOS_TOOLS_GLOBALFENCES`: integer flag (default `0`). When set to a non-zero value, the sampler invokes a Kokkos Tool Programming Interface fence before calling the child tool's begin and end callbacks for each sampled kernel. By default (`0`), the sampler requests `requires_global_fencing = false` and does not insert extra fences.
- `KOKKOS_TOOLS_SAMPLER_VERBOSE`: integer verbosity level (default `0`). Setting `KOKKOS_TOOLS_SAMPLER_VERBOSE=1` prints child library loading details, callback availability, sampling configuration, and per-sample begin/end trace messages to `stdout`. Setting a value `> 1` additionally logs each tool-induced fence when `KOKKOS_TOOLS_GLOBALFENCES` is enabled.

### Precedence and Default Behavior

- **Precedence**: If both `KOKKOS_TOOLS_SAMPLER_PROB` and `KOKKOS_TOOLS_SAMPLER_SKIP` are set, `KOKKOS_TOOLS_SAMPLER_PROB` takes precedence and `KOKKOS_TOOLS_SAMPLER_SKIP` is ignored (the skip interval is set to `1`).
- **Default**: If neither `KOKKOS_TOOLS_SAMPLER_PROB` nor `KOKKOS_TOOLS_SAMPLER_SKIP` is set, the sampler defaults to randomized sampling with a `10.0`% probability (`KOKKOS_TOOLS_SAMPLER_PROB=10.0`).

### Configuration Examples

Periodic sampling (sample every 5th invocation of each kernel type by skipping 4):

```bash
export KOKKOS_TOOLS_SAMPLER_SKIP=4
export KOKKOS_TOOLS_LIBS="{PATH_TO_TOOL_DIRECTORY}/libkp_kokkos_sampler.so;{PATH_TO_TOOL_DIRECTORY}/libkp_kernel_timer.so"
./application COMMANDS
```

Reproducible 25% probabilistic sampling with global fences on sampled kernels:

```bash
export KOKKOS_TOOLS_SAMPLER_PROB=25.0
export KOKKOS_TOOLS_RANDOM_SEED=12345
export KOKKOS_TOOLS_GLOBALFENCES=1
export KOKKOS_TOOLS_LIBS="{PATH_TO_TOOL_DIRECTORY}/libkp_kokkos_sampler.so;{PATH_TO_TOOL_DIRECTORY}/libkp_kernel_timer.so"
./application COMMANDS
```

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

In this program, four `parallel_for` kernels run before the loop (three `Kokkos::View::initialization` kernels plus `Init`), followed by 10 `AXPB` (`parallel_for`) calls and 10 `Dot` (`parallel_reduce`) calls inside the loop. Running with `KOKKOS_TOOLS_SAMPLER_SKIP=4` (sampling every 5th `parallel_for` and every 5th `parallel_reduce`) and `KOKKOS_TOOLS_SAMPLER_VERBOSE=1`:

```bash
export KOKKOS_TOOLS_SAMPLER_SKIP=4
export KOKKOS_TOOLS_SAMPLER_VERBOSE=1
export KOKKOS_TOOLS_LIBS="/path/to/lib/libkp_kokkos_sampler.so;/path/to/lib/libkp_kernel_timer.so"
./example_kernel_sampler
```

produces:

```text
KokkosP: Next library to call: /path/to/lib/libkp_kernel_timer.so
KokkosP: Loading child library of sampler..
KokkosP: Simple Kernel Timer Library Initialized (sequence is 1, version: 20261022)
KokkosP: Function Status:
KokkosP: begin-parallel-for:      yes
KokkosP: begin-parallel-scan:     yes
KokkosP: begin-parallel-reduce:   yes
KokkosP: begin-single:   yes
KokkosP: end-parallel-for:        yes
KokkosP: end-parallel-scan:       yes
KokkosP: end-parallel-reduce:     yes
KokkosP: end-single:     yes
KokkosP: Seeding random number generator using clock for random sampling.
KokkosP: Sampling rate set to: 4
KokkosP: sample 5 calling child-begin function...
KokkosP: sample 5 finished with child-begin function.
KokkosP: sample 5 calling child-end function...
KokkosP: sample 5 finished with child-end function.
KokkosP: sample 14 calling child-begin function...
KokkosP: sample 14 finished with child-begin function.
KokkosP: sample 14 calling child-end function...
KokkosP: sample 14 finished with child-end function.
KokkosP: sample 15 calling child-begin function...
KokkosP: sample 15 finished with child-begin function.
KokkosP: sample 15 calling child-end function...
KokkosP: sample 15 finished with child-end function.
KokkosP: sample 24 calling child-begin function...
KokkosP: sample 24 finished with child-begin function.
KokkosP: sample 24 calling child-end function...
KokkosP: sample 24 finished with child-end function.
Result: 1.474998e+20

 (Type)   Total Time, Call Count, Avg. Time per Call, %Total Time in Kernels, %Total Program Time
-------------------------------------------------------------------------

Regions: 


-------------------------------------------------------------------------
Kernels: 

- Dot
 (ParRed)   0.000095 2 0.000047 77.886497 5.821267
- AXPB
 (ParFor)   0.000027 2 0.000013 22.113503 1.652772

-------------------------------------------------------------------------
Summary:

Total Execution Time (incl. Kokkos + non-Kokkos):                   0.00163 seconds
Total Time in Kokkos kernels:                                       0.00012 seconds
   -> Time outside Kokkos kernels:                                  0.00151 seconds
   -> Percentage in Kokkos kernels:                                    7.47 %
Total Calls to Kokkos Kernels:                                            4
-------------------------------------------------------------------------
```

## Notes and Limitations

- Only `parallel_for`, `parallel_reduce`, `parallel_scan`, and `single` begin/end callbacks (plus `init`/`finalize`) are forwarded to the child tool. Memory allocation/deallocation, deep-copy, profiling region, section, event, fence, metadata, dual-view, and tuning callbacks are not forwarded. Do not chain `libkp_kokkos_sampler.so` in front of tools that depend on memory or region events (such as `libkp_memory_events.so`), as those callbacks will never reach the child tool.
- If no second library is present in `KOKKOS_TOOLS_LIBS` (or if the child library cannot be opened by `dlopen`), `libkp_kokkos_sampler.so` prints a fatal error and exits with status `-1`.
- Skip-based sampling (`KOKKOS_TOOLS_SAMPLER_SKIP`) counts invocations per callback category (`parallel_for`, `parallel_reduce`, `parallel_scan`, `single`), not per kernel name.
- This utility is not built on Windows targets (`if(NOT WIN32)` in the top-level `CMakeLists.txt`).

## Source Location

The tool is defined under `common/kokkos-sampler/` in the `kokkos-tools` tree. The primary implementation file is `common/kokkos-sampler/kp_sampler_skip.cpp`.
