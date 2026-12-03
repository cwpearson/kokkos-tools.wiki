## Purpose

MemoryUsage tracks a chronological timeline of memory utilization for each active Kokkos memory space. On every Kokkos allocation and deallocation event, it records the timestamp, current allocated bytes in that memory space, and the host process maximum resident set size (RSS).

At finalization, the tool writes one plain-text timeline file per memory space showing current Kokkos allocation size, the running high-water mark for that memory space, and the host process RSS high-water mark in megabytes. Unlike MemoryEvents, it does not store individual allocation pointers, labels, or profiling regions, using 24 bytes of memory per allocation or deallocation event.

## Build

Build the specific tool target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_memory_usage
```

This produces the profiling shared library `libkp_memory_usage.so` (or `libkp_memory_usage.dylib` on macOS). No separate post-processing executables are built or required.

Optional monolithic build mode is controlled by `KokkosTools_ENABLE_SINGLE`. In that mode, the profiler name associated with this tool is `memory-usage`.

## Use

Load the tool with `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_memory_usage.so
./application
```

Or with the Kokkos command-line option:

```bash
./application --kokkos-tools-libs={PATH_TO_TOOL_DIRECTORY}/libkp_memory_usage.so
```

The current implementation records only:

- `Kokkos::Profiling::allocateData`
- `Kokkos::Profiling::deallocateData`

The tool does not print to `stdout` during initialization or finalization. At `Kokkos::finalize()`, it writes one file per active Kokkos memory space per process in the current working directory named `HOSTNAME-PID-MEMSPACE.memspace_usage`.

Each row in `HOSTNAME-PID-MEMSPACE.memspace_usage` corresponds to an allocation or deallocation in `MEMSPACE` and contains four whitespace-separated columns:

- `Time(s)`: elapsed time in seconds since tool initialization
- `Size(MB)`: current total size of live Kokkos allocations in `MEMSPACE` (in MiB, i.e., $\text{bytes} / 1024^2$)
- `HighWater(MB)`: maximum `Size(MB)` observed so far in `MEMSPACE`
- `HighWater-Process(MB)`: host process maximum resident set size (RSS) reported by `getrusage(RUSAGE_SELF, ...)`

The tool does not accept any environment variables or `--kokkos-tools-args` arguments to adjust its behavior, and no post-processing utilities are needed because the output files are plain text.

## Example Output

Consider the following program, which repeatedly allocates and deallocates views in `CudaSpace`, `CudaUVMSpace`, and `CudaHostPinnedSpace`:

```cpp
#include <Kokkos_Core.hpp>

using a_type = Kokkos::View<int*, Kokkos::CudaSpace>;
using b_type = Kokkos::View<int*, Kokkos::CudaUVMSpace>;
using c_type = Kokkos::View<int*, Kokkos::CudaHostPinnedSpace>;

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    int N = 10000000;
    for (int i = 0; i < 2; i++) {
      a_type a("A", N);
      {
        b_type b("B", N);
        c_type c("C", N);
        Kokkos::parallel_for(
            "init_bc", N, KOKKOS_LAMBDA(const int j) {
              b(j) = 2 * j;
              c(j) = 3 * j;
            });
        Kokkos::fence();
      }
    }
  }
  Kokkos::finalize();
}
```

Running this program with `libkp_memory_usage.so` loaded produces three per-space usage files in the current working directory at `Kokkos::finalize()` (captured from an actual run on a CUDA-enabled Kokkos build; timestamps, hostnames, and PIDs will vary by run):

**`HOSTNAME-PID-Cuda.memspace_usage`**

```text
# Space Cuda
# Time(s)  Size(MB)   HighWater(MB)   HighWater-Process(MB)
0.000095 38.1 38.1 133.3
0.042525 0.0 38.1 171.6
0.043547 38.1 38.1 171.6
0.090636 0.0 38.1 171.6
```

**`HOSTNAME-PID-CudaUVM.memspace_usage`**

```text
# Space CudaUVM
# Time(s)  Size(MB)   HighWater(MB)   HighWater-Process(MB)
0.000203 38.1 38.1 133.3
0.041288 0.0 38.1 171.6
0.043649 38.1 38.1 171.6
0.089380 0.0 38.1 171.6
```

**`HOSTNAME-PID-CudaHostPinned.memspace_usage`**

```text
# Space CudaHostPinned
# Time(s)  Size(MB)   HighWater(MB)   HighWater-Process(MB)
0.029842 38.1 38.1 171.4
0.034028 0.0 38.1 171.6
0.077285 38.1 38.1 171.6
0.081529 0.0 38.1 171.6
```

## Notes and Limitations

- The tool tracks only Kokkos allocation and deallocation utilization per memory space; it does not register `kokkosp_begin_deep_copy` / `kokkosp_end_deep_copy` callbacks and does not report memory transferred between memory spaces.
- Each allocation and deallocation appends a 24-byte tuple (`std::tuple<double, uint64_t, double>`) to an in-memory vector for that memory space, which is flushed to disk only during `Kokkos::finalize()`.
- The implementation uses fixed-size tables for memory spaces (`space_name[16][64]`), supporting at most 16 distinct memory spaces with names up to 64 characters.
- `HighWater-Process(MB)` converts `getrusage(RUSAGE_SELF, ...)` `ru_maxrss` assuming Linux kilobyte units; on macOS, where `ru_maxrss` is reported in bytes, that column is under-reported by a factor of 1024.
- This tool cannot be usefully chained behind `kp_kokkos_sampler` or `kp_kernel_filter` because those tools forward only kernel/single begin and end callbacks, not allocation or deallocation callbacks.

## Source Location

The tool is defined under `profiling/memory-usage/` in the `kokkos-tools` tree. The primary implementation file is `profiling/memory-usage/kp_memory_usage.cpp`, which also uses `profiling/memory-events/kp_timer.hpp`.
