## Purpose

MemoryEvents tracks a chronological timeline of Kokkos memory allocation, deallocation, and profiling region (`Kokkos::Profiling::pushRegion` / `popRegion`) events across Kokkos memory spaces. For each memory operation, it records the elapsed time, allocation pointer, byte size, memory space name, operation type, and allocation label, which helps diagnose where and when memory is consumed during a run.

In addition to the unified event trace, the tool records a per-memory-space utilization timeline that tracks current allocated size, the running high-water mark for that memory space, and the host process resident set size (RSS) high-water mark over time.

## Build

Build the specific tool target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_memory_events
```

This produces the profiling shared library `libkp_memory_events.so` (or `libkp_memory_events.dylib` on macOS). No separate post-processing executables are built or required.

Optional monolithic build mode is controlled by `KokkosTools_ENABLE_SINGLE`. In that mode, the profiler name associated with this tool is `memory-events`.

## Use

Load the tool with `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_memory_events.so
./application
```

Or with the Kokkos command-line option:

```bash
./application --kokkos-tools-libs={PATH_TO_TOOL_DIRECTORY}/libkp_memory_events.so
```

The current implementation records:

- `Kokkos::Profiling::allocateData` (`Allocate`)
- `Kokkos::Profiling::deallocateData` (`DeAllocate`, reported with a negative byte size)
- `Kokkos::Profiling::pushRegion` (`PushRegion <name> {`)
- `Kokkos::Profiling::popRegion` (`} PopRegion`)

During execution and finalization, the tool produces:

- A one-line initialization banner on `stdout`:
  `KokkosP: MemoryEvents loaded (sequence: <seq>, version: <version>)`
- One chronological event log per process in the current working directory named `HOSTNAME-PID.mem_events`, listing every recorded allocation, deallocation, and region push/pop event with its timestamp (in seconds since tool initialization).
- One memory-space utilization timeline file per active Kokkos memory space per process in the current working directory named `HOSTNAME-PID-MEMSPACE.memspace_usage`. Each row corresponds to an allocation or deallocation in `MEMSPACE` and contains four whitespace-separated columns:
  - `Time(s)`: elapsed time in seconds since tool initialization
  - `Size(MB)`: current live Kokkos allocation total in `MEMSPACE` (in MiB, i.e., $\text{bytes} / 1024^2$)
  - `HighWater(MB)`: maximum `Size(MB)` observed so far in `MEMSPACE`
  - `HighWater-Process(MB)`: host process maximum resident set size (RSS) from `getrusage(RUSAGE_SELF, ...)`

The tool does not accept any environment variables or `--kokkos-tools-args` arguments to adjust its behavior, and no post-processing utilities are needed because all output files are plain text.

## Example Output

Consider the following program, which allocates views in `CudaSpace`, `CudaUVMSpace`, and `CudaHostPinnedSpace` inside nested profiling regions:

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
      Kokkos::Profiling::pushRegion("iteration");
      {
        a_type a("A", N);
        Kokkos::Profiling::pushRegion("inner_scope");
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
        Kokkos::Profiling::popRegion();
      }
      Kokkos::Profiling::popRegion();
    }
  }
  Kokkos::finalize();
}
```

Running this program with `libkp_memory_events.so` loaded prints the initialization message to `stdout`:

```text
KokkosP: MemoryEvents loaded (sequence: 0, version: 20261022)
```

At `Kokkos::finalize()`, the tool writes the event log and per-space usage files in the current working directory (shown below from an actual run on a CUDA-enabled Kokkos build; timestamps, pointers, hostnames, and PIDs will vary by run):

**`HOSTNAME-PID.mem_events`**

```text
# Memory Events
# Time     Ptr                  Size        MemSpace      Op         Name
0.000006 PushRegion iteration {
0.000100   0x7fc1c0000000       40000000             Cuda Allocate   A
0.000175 PushRegion inner_scope {
0.000207   0x7fc1bc000000       40000000          CudaUVM Allocate   B
0.028491   0x7fc1b8000000       40000000   CudaHostPinned Allocate   C
0.033221   0x7fc1b8000000      -40000000   CudaHostPinned DeAllocate C
0.040563   0x7fc1bc000000      -40000000          CudaUVM DeAllocate B
0.041946 } PopRegion 
0.041947   0x7fc1c0000000      -40000000             Cuda DeAllocate A
0.042070 } PopRegion 
0.042071 PushRegion iteration {
0.043109   0x7fc1c0000000       40000000             Cuda Allocate   A
0.043197 PushRegion inner_scope {
0.043226   0x7fc1bc000000       40000000          CudaUVM Allocate   B
0.076935   0x7fc1b8000000       40000000   CudaHostPinned Allocate   C
0.081257   0x7fc1b8000000      -40000000   CudaHostPinned DeAllocate C
0.088863   0x7fc1bc000000      -40000000          CudaUVM DeAllocate B
0.090291 } PopRegion 
0.090293   0x7fc1c0000000      -40000000             Cuda DeAllocate A
0.090422 } PopRegion 
```

**`HOSTNAME-PID-Cuda.memspace_usage`**

```text
# Space Cuda
# Time(s)  Size(MB)   HighWater(MB)   HighWater-Process(MB)
0.000100 38.1 38.1 133.2
0.041947 0.0 38.1 171.6
0.043109 38.1 38.1 171.6
0.090293 0.0 38.1 171.6
```

**`HOSTNAME-PID-CudaUVM.memspace_usage`**

```text
# Space CudaUVM
# Time(s)  Size(MB)   HighWater(MB)   HighWater-Process(MB)
0.000207 38.1 38.1 133.2
0.040563 0.0 38.1 171.6
0.043226 38.1 38.1 171.6
0.088863 0.0 38.1 171.6
```

**`HOSTNAME-PID-CudaHostPinned.memspace_usage`**

```text
# Space CudaHostPinned
# Time(s)  Size(MB)   HighWater(MB)   HighWater-Process(MB)
0.028491 38.1 38.1 171.4
0.033221 0.0 38.1 171.6
0.076935 38.1 38.1 171.6
0.081257 0.0 38.1 171.6
```

## Notes and Limitations

- The full event trace and per-space timelines are kept in memory until `Kokkos::finalize()`, which can add significant memory overhead for long runs with frequent allocations, deallocations, or region callbacks.
- Output files are written only during `Kokkos::finalize()` to the current working directory.
- `PopRegion` entries never include a region name (`} PopRegion `) because the `kokkosp_pop_profile_region` callback does not receive a label.
- The implementation uses fixed-size tables for memory spaces (`space_name[16][64]`), supporting at most 16 distinct memory spaces with names up to 64 characters.
- `HighWater-Process(MB)` converts `getrusage(RUSAGE_SELF, ...)` `ru_maxrss` assuming Linux kilobyte units; on macOS, where `ru_maxrss` is reported in bytes, that column is under-reported by a factor of 1024.
- This tool cannot be usefully chained behind `kp_kokkos_sampler` or `kp_kernel_filter` because those tools forward only kernel/single begin and end callbacks, not allocation, deallocation, or region callbacks.

## Source Location

The tool is defined under `profiling/memory-events/` in the `kokkos-tools` tree. The implementation files are `profiling/memory-events/kp_memory_events.cpp`, `profiling/memory-events/kp_memory_events.hpp`, and `profiling/memory-events/kp_timer.hpp`.
