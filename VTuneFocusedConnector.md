## Purpose

The VTune Focused Connector (`vtune-focused-connector`) instruments Kokkos kernels using Intel VTune Profiler's ITT domain/frame API (`ittnotify.h`) while pausing VTune data collection outside of active kernel frames. It calls `__itt_pause()` during initialization, calls `__itt_resume()` and `__itt_frame_begin_v3(...)` at the start of each kernel callback, calls `__itt_frame_end_v3(...)` and `__itt_pause()` at the end of each kernel callback, and calls `__itt_detach()` at finalization.

Because pausing and resuming VTune collection carries overhead when invoked at high frequency, this connector is primarily intended to be used as the child tool behind [KernelFilter](KernelFilter) or [KernelSampler](KernelSampler) so that VTune collection is enabled only for a selected subset of kernels.

## Build

To build `kp_vtune_focused_connector` with CMake, set `VTUNE_HOME` in the environment or pass `-DVTune_ROOT=/path/to/vtune` to CMake so `find_package(ITT REQUIRED)` can locate `include/ittnotify.h` and `lib64/libittnotify.a` (or `lib32/libittnotify.a`):

```bash
cmake -S . -B build -DVTune_ROOT=/path/to/intel/oneapi/vtune/latest
cmake --build build --parallel --target kp_vtune_focused_connector kp_kernel_filter
```

This produces:

- `libkp_vtune_focused_connector.so` (in `build/profiling/vtune-focused-connector/`)
- `libkp_kernel_filter.so` (in `build/common/kernel-filter/`)

When monolithic single-library mode (`-DKokkosTools_ENABLE_SINGLE=ON`) is enabled alongside `VTune_ROOT`, this connector is also compiled into `libkokkostools.so` under the profiler name `vtune-focused-connector`.

## Use

To use `vtune-focused-connector` alone, set `KOKKOS_TOOLS_LIBS` to `libkp_vtune_focused_connector.so`:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/build/profiling/vtune-focused-connector/libkp_vtune_focused_connector.so
vtune -collect hotspots -- ./application COMMANDS
```

To focus VTune collection on specific kernels using [KernelFilter](KernelFilter), create a filter file (such as `kernels.lst`) containing ECMAScript regular expressions matching the target kernel names:

```text
AX(.*)
Dot
```

Then set `KOKKOSP_KERNEL_FILTER` and chain `libkp_kernel_filter.so` in front of `libkp_vtune_focused_connector.so` in `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOSP_KERNEL_FILTER=kernels.lst
export KOKKOS_TOOLS_LIBS="/path/to/build/common/kernel-filter/libkp_kernel_filter.so;/path/to/build/profiling/vtune-focused-connector/libkp_vtune_focused_connector.so"
vtune -collect hotspots -- ./application COMMANDS
```

Be sure to quote the `KOKKOS_TOOLS_LIBS` value so the shell does not treat `;` as a command separator.

The connector currently records:

- `parallel_for` (ITT domain `ParallelFor.<name>`)
- `parallel_reduce` (ITT domain `ParallelReduce.<name>`)
- `parallel_scan` (ITT domain `ParallelScan.<name>`)

In the Intel VTune GUI, switch to the **Bottom-up** view and group by **Frame Domain / Frame** to inspect the focused kernel frames.

## Example Output

Consider the following code:

```cpp
#include <Kokkos_Core.hpp>
#include <cstdio>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    int N = 100000000;

    Kokkos::View<double*> a("A", N);
    Kokkos::View<double*> b("B", N);
    Kokkos::View<double*> c("C", N);

    Kokkos::parallel_for(
        N, KOKKOS_LAMBDA(const int& i) {
          a(i) = 1.0 * i;
          b(i) = 1.5 * i;
          c(i) = 0.0;
        });

    double result = 0.0;
    for (int k = 0; k < 50; k++) {
      Kokkos::parallel_for(
          "AXPB", N, KOKKOS_LAMBDA(const int& i) {
            c(i) = 1.0 * k * a(i) + b(i);
          });

      double dot;
      Kokkos::parallel_reduce(
          "Dot", N,
          KOKKOS_LAMBDA(const int& i, double& lsum) {
            lsum += c(i) * c(i);
          },
          dot);
      result += dot;
    }
    printf("Result: %lf\n", result);
  }
  Kokkos::finalize();
}
```

When run under VTune with `KernelFilter` and `VTuneFocusedConnector` using the `kernels.lst` filter above (`AX(.*)` and `Dot`), VTune collection is paused during `Kokkos::initialize()` and only resumed during executions of the matching `AXPB` and `Dot` kernels:

![VTuneDomainFrame](figures/VTuneFocusedExample.png)

## Notes and Limitations

- `vtune-focused-connector` is not itself a parent chaining tool (it does not load further child libraries), but it is designed to be loaded as the child tool of `KernelFilter` or `KernelSampler`.
- Only `parallel_for`, `parallel_reduce`, and `parallel_scan` callbacks are instrumented. `single`, `pushRegion` / `popRegion`, profile sections, fences, memory allocations/deallocations, and deep copies are not recorded by this connector.
- Pausing and resuming VTune collection (`__itt_pause()` / `__itt_resume()`) on every kernel launch can add noticeable overhead if kernels are very short and frequent; use `KernelFilter` or `KernelSampler` to limit collection frequency.
- If `VTUNE_HOME` (environment variable) and `VTune_ROOT` (CMake cache variable) are both unset, CMake skips building `kp_vtune_focused_connector`.

## Source Location

The tool is defined under `profiling/vtune-focused-connector/` in the `kokkos-tools` tree. The primary implementation files are `profiling/vtune-focused-connector/kp_vtune_focused_connector.cpp` and `profiling/vtune-focused-connector/kp_vtune_focused_connector_domain.h`.
