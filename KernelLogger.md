## Purpose

Kernel Logger (`kp_kernel_logger`) is a runtime debugging and tracing tool that prints Kokkos profiling events directly to standard output as they occur. By logging the start and end of operations along with entry and exit for profiling regions, it helps pinpoint where an application hangs, crashes, or performs unexpected device activity.

The current implementation logs `parallel_for`, `parallel_reduce`, `parallel_scan`, `single`, execution-space fences, profiling region entry/exit (`Kokkos::Profiling::pushRegion` / `popRegion`), data allocations and deallocations, and deep copies.

## Build

Build the specific tool target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_kernel_logger
```

This produces the shared library `libkp_kernel_logger.so` (or platform-equivalent shared library extension).

## Use

Load the tool with `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_kernel_logger.so
./application COMMANDS
```

Or via the Kokkos command-line flag:

```bash
./application --kokkos-tools-libs={PATH_TO_TOOL_DIRECTORY}/libkp_kernel_logger.so
```

Kernel Logger writes all output directly to `stdout` during execution and requires no post-processing utilities or environment variable configuration.

The tool implements and logs the following callbacks:

- **Initialization and finalization**: `kokkosp_init_library` and `kokkosp_finalize_library`
- **Kernel execution**:
  - `kokkosp_begin_parallel_for` / `kokkosp_end_parallel_for`
  - `kokkosp_begin_parallel_reduce` / `kokkosp_end_parallel_reduce`
  - `kokkosp_begin_parallel_scan` / `kokkosp_end_parallel_scan`
  - `kokkosp_begin_single` / `kokkosp_end_single`
- **Fences**: `kokkosp_begin_fence` / `kokkosp_end_fence` (internal tool fences whose label contains `"Kokkos Profile Tool Fence"` are filtered out to avoid duplicate log noise)
- **Profiling regions**: `kokkosp_push_profile_region` / `kokkosp_pop_profile_region`. Active regions are maintained on an internal stack and printed with nested indentation whenever a kernel or fence begins.
- **Memory allocations and deallocations**: `kokkosp_allocate_data` / `kokkosp_deallocate_data`, reporting memory space name, label, pointer address, and size in bytes.
- **Deep copies**: `kokkosp_begin_deep_copy`, reporting destination and source memory spaces, labels, pointer addresses, and copy size in bytes.

## Example Output

Consider the following complete Kokkos program (`example_kernel_logger.cpp`):

```cpp
#include <Kokkos_Core.hpp>
#include <cstdio>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    const int N = 1000;

    Kokkos::Profiling::pushRegion("Initialization");
    Kokkos::View<double*> a("A", N);
    Kokkos::View<double*> b("B", N);
    auto h_a = Kokkos::create_mirror_view(a);

    Kokkos::parallel_for(
        "InitA", N, KOKKOS_LAMBDA(const int i) { a(i) = 1.0 * i; });
    Kokkos::deep_copy(b, a);
    Kokkos::deep_copy(h_a, a);
    Kokkos::Profiling::popRegion();

    Kokkos::Profiling::pushRegion("Compute");
    double dot = 0.0;
    Kokkos::parallel_reduce(
        "Dot", N,
        KOKKOS_LAMBDA(const int i, double& lsum) { lsum += a(i) * b(i); },
        dot);
    Kokkos::fence("ComputeFence");
    Kokkos::Profiling::popRegion();

    printf("Result: %f\n", dot);
  }
  Kokkos::finalize();
  return 0;
}
```

Running the program with `libkp_kernel_logger.so` on a Kokkos build with `Cuda` and `Serial` enabled:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/lib/libkp_kernel_logger.so
./example_kernel_logger
```

produces the following output to `stdout`:

```text
KokkosP: Kernel Logger Library Initialized (sequence is 0, version: 20261022)
KokkosP: Entering profiling region: Initialization
KokkosP: Allocate<Cuda> name: A pointer: 0x7f001e30d000 size: 8000
KokkosP: Executing fence on device 33554433 with unique execution identifier 0
KokkosP: Initialization
KokkosP:       SharedAllocationRecord<Kokkos::CudaSpace, void>::SharedAllocationRecord(): fence after copying header from HostSpace
KokkosP: Execution of fence 0 is completed.
KokkosP: Executing parallel-for kernel on device 33554433 with unique execution identifier 1
KokkosP: Initialization
KokkosP:       Kokkos::View::initialization [A] via memset
KokkosP: Execution of kernel 1 is completed.
KokkosP: Executing fence on device 33554433 with unique execution identifier 2
KokkosP: Initialization
KokkosP:       Kokkos::View::initialization via memset
KokkosP: Execution of fence 2 is completed.
KokkosP: Allocate<Cuda> name: B pointer: 0x7f001e30f000 size: 8000
KokkosP: Executing fence on device 33554433 with unique execution identifier 3
KokkosP: Initialization
KokkosP:       SharedAllocationRecord<Kokkos::CudaSpace, void>::SharedAllocationRecord(): fence after copying header from HostSpace
KokkosP: Execution of fence 3 is completed.
KokkosP: Executing parallel-for kernel on device 33554433 with unique execution identifier 4
KokkosP: Initialization
KokkosP:       Kokkos::View::initialization [B] via memset
KokkosP: Execution of kernel 4 is completed.
KokkosP: Executing fence on device 33554433 with unique execution identifier 5
KokkosP: Initialization
KokkosP:       Kokkos::View::initialization via memset
KokkosP: Execution of fence 5 is completed.
KokkosP: Allocate<Host> name: A_mirror pointer: 0x558adcc8fcc0 size: 8000
KokkosP: Executing parallel-for kernel on device 1 with unique execution identifier 6
KokkosP: Initialization
KokkosP:       Kokkos::View::initialization [A_mirror] via memset
KokkosP: Execution of kernel 6 is completed.
KokkosP: Executing fence on device 1 with unique execution identifier 7
KokkosP: Initialization
KokkosP:       Kokkos::View::initialization via memset
KokkosP: Execution of fence 7 is completed.
KokkosP: Executing parallel-for kernel on device 33554433 with unique execution identifier 8
KokkosP: Initialization
KokkosP:       InitA
KokkosP: Execution of kernel 8 is completed.
KokkosP: DeepCopy<Cuda,Cuda> DST(name: B pointer: 0x7f001e30f080) SRC(name: A pointer 0x7f001e30d080) Size: 8000
KokkosP: Executing fence on device 0 with unique execution identifier 9
KokkosP: Initialization
KokkosP:       Kokkos::deep_copy: copy between contiguous views, pre view equality check
KokkosP: Execution of fence 9 is completed.
KokkosP: Executing fence on device 33554432 with unique execution identifier 10
KokkosP: Initialization
KokkosP:       Kokkos::deep_copy: copy between contiguous views, pre view equality check
KokkosP: Execution of fence 10 is completed.
KokkosP: Executing fence on device 0 with unique execution identifier 11
KokkosP: Initialization
KokkosP:       Kokkos::deep_copy: copy between contiguous views, post deep copy fence
KokkosP: Execution of fence 11 is completed.
KokkosP: Executing fence on device 33554432 with unique execution identifier 12
KokkosP: Initialization
KokkosP:       Kokkos::deep_copy: copy between contiguous views, post deep copy fence
KokkosP: Execution of fence 12 is completed.
KokkosP: DeepCopy<Host,Cuda> DST(name: A_mirror pointer: 0x558adcc8fd40) SRC(name: A pointer 0x7f001e30d080) Size: 8000
KokkosP: Executing fence on device 0 with unique execution identifier 13
KokkosP: Initialization
KokkosP:       Kokkos::deep_copy: copy between contiguous views, pre view equality check
KokkosP: Execution of fence 13 is completed.
KokkosP: Executing fence on device 33554432 with unique execution identifier 14
KokkosP: Initialization
KokkosP:       Kokkos::deep_copy: copy between contiguous views, pre view equality check
KokkosP: Execution of fence 14 is completed.
KokkosP: Executing fence on device 0 with unique execution identifier 15
KokkosP: Initialization
KokkosP:       Kokkos::deep_copy: copy between contiguous views, post deep copy fence
KokkosP: Execution of fence 15 is completed.
KokkosP: Executing fence on device 33554432 with unique execution identifier 16
KokkosP: Initialization
KokkosP:       Kokkos::deep_copy: copy between contiguous views, post deep copy fence
KokkosP: Execution of fence 16 is completed.
KokkosP: Exiting profiling region: Initialization
KokkosP: Entering profiling region: Compute
KokkosP: Executing parallel-reduce kernel on device 33554433 with unique execution identifier 17
KokkosP: Compute
KokkosP:       Dot
KokkosP: Executing fence on device 33554433 with unique execution identifier 18
KokkosP: Compute
KokkosP:       Kokkos::Impl::ParallelReduce<Cuda, RangePolicy>::execute: Result Not Device Accessible
KokkosP: Execution of fence 18 is completed.
KokkosP: Execution of kernel 17 is completed.
KokkosP: Executing fence on device 33554433 with unique execution identifier 19
KokkosP: Compute
KokkosP:       Kokkos::parallel_reduce: fence due to result being value, not view
KokkosP: Execution of fence 19 is completed.
KokkosP: Executing fence on device 0 with unique execution identifier 20
KokkosP: Compute
KokkosP:       ComputeFence
KokkosP: Execution of fence 20 is completed.
KokkosP: Executing fence on device 33554432 with unique execution identifier 21
KokkosP: Compute
KokkosP:       ComputeFence
KokkosP: Execution of fence 21 is completed.
KokkosP: Exiting profiling region: Compute
Result: 332833500.000000
KokkosP: Executing fence on device 0 with unique execution identifier 22
KokkosP:     Kokkos::HostSpace::impl_deallocate before free
KokkosP: Execution of fence 22 is completed.
KokkosP: Executing fence on device 33554432 with unique execution identifier 23
KokkosP:     Kokkos::HostSpace::impl_deallocate before free
KokkosP: Execution of fence 23 is completed.
KokkosP: Deallocate<Host> name: A_mirror pointer: 0x558adcc8fcc0 size: 8000
KokkosP: Deallocate<Cuda> name: B pointer: 0x7f001e30f000 size: 8000
KokkosP: Deallocate<Cuda> name: A pointer: 0x7f001e30d000 size: 8000
KokkosP: Kokkos library finalization called.
```

## Notes and Limitations

- Kernel Logger prints a line to `stdout` on every logged event, which can produce large volumes of output and significant I/O overhead in applications with many kernel launches or fences. It can be used as a child tool behind `libkp_kernel_filter.so` or `libkp_kokkos_sampler.so` to restrict logging to selected or sampled kernels (though non-kernel events such as regions, fences, allocations, and deep copies will not be forwarded when chained behind those utilities).
- `kokkosp_begin_deep_copy` is logged, whereas `kokkosp_end_deep_copy` is not implemented.
- The active region stack (`regions`) and unique execution identifier counter (`uniqID`) are stored in unsynchronized global state.
- In MPI runs, all ranks write to `stdout` without rank prefixes, so per-rank output may interleave unless redirected by the MPI launcher.

## Source Location

The tool is defined under `debugging/kernel-logger/` in the `kokkos-tools` tree. The primary implementation file is `debugging/kernel-logger/kp_kernel_logger.cpp`.
