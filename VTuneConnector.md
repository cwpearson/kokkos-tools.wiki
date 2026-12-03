## Purpose

The VTune Connector (`vtune-connector`) instruments Kokkos kernels using Intel VTune Profiler's Instrumentation and Tracing Technology (ITT) domain/frame API (`ittnotify.h`). Each unique kernel name is mapped to an ITT domain (`ParallelFor.<name>`, `ParallelReduce.<name>`, or `ParallelScan.<name>`), and each invocation of that kernel is recorded as a frame (`__itt_frame_begin_v3` / `__itt_frame_end_v3`) within that domain.

The current implementation instruments `parallel_for`, `parallel_reduce`, and `parallel_scan`, and emits ITT events at initialization (`"Kokkos Initialization Complete"`) and finalization (`"Kokkos Finalize Complete"`). If the application supplies a string label to a parallel construct, that label is used as the kernel name; otherwise, the compiler-generated C++ type name of the functor or lambda is used.

## Build

To build `kp_vtune_connector` with CMake, set `VTUNE_HOME` in the environment or pass `-DVTune_ROOT=/path/to/vtune` to CMake so `find_package(ITT REQUIRED)` can locate `include/ittnotify.h` and `lib64/libittnotify.a` (or `lib32/libittnotify.a`):

```bash
cmake -S . -B build -DVTune_ROOT=/path/to/intel/oneapi/vtune/latest
cmake --build build --parallel --target kp_vtune_connector
```

This produces the profiling library `libkp_vtune_connector.so` (in `build/profiling/vtune-connector/`).

When monolithic single-library mode (`-DKokkosTools_ENABLE_SINGLE=ON`) is enabled alongside `VTune_ROOT`, this connector is also compiled into `libkokkostools.so` under the profiler name `vtune-connector`.

## Use

Load the connector with `KOKKOS_TOOLS_LIBS` (or `--kokkos-tools-libs`) when running your application under Intel VTune (`vtune`):

```bash
export KOKKOS_TOOLS_LIBS=/path/to/build/profiling/vtune-connector/libkp_vtune_connector.so
vtune -collect hotspots -- ./application COMMANDS
```

Or pass `--kokkos-tools-libs` on the application command line:

```bash
vtune -collect hotspots -- ./application --kokkos-tools-libs=/path/to/build/profiling/vtune-connector/libkp_vtune_connector.so
```

The connector currently records:

- `parallel_for` (ITT domain `ParallelFor.<name>`)
- `parallel_reduce` (ITT domain `ParallelReduce.<name>`)
- `parallel_scan` (ITT domain `ParallelScan.<name>`)
- initialization and finalization ITT events (`Kokkos Initialization Complete` and `Kokkos Finalize Complete`)

In the Intel VTune GUI, switch to the **Bottom-up** view and group by **Frame Domain / Frame** to inspect performance metrics per Kokkos kernel.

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

At runtime, the connector prints initialization and finalization banners to stdout:

```text
-----------------------------------------------------------
KokkosP: VTune Analyzer Connector (sequence is 0, version: 20261022)
-----------------------------------------------------------
Result: 14737499778937107039387648000.000000
-----------------------------------------------------------
KokkosP: Finalization of VTune Connector. Complete.
-----------------------------------------------------------
```

Below is a screenshot in Intel VTune of the Bottom-up Frame/Domain view. Kernel names are used for the domains, and individual calls with the same name are frames in that domain. Note how the unlabeled lambda received a compiler-generated type name (`Z4mainEUlRKiE_`).

![VTuneDomainFrame](figures/VTuneProfileExample.png)

## Notes and Limitations

- Only `parallel_for`, `parallel_reduce`, and `parallel_scan` callbacks are instrumented. `single`, `pushRegion` / `popRegion`, profile sections, fences, memory allocations/deallocations, and deep copies are not recorded by this connector.
- If `VTUNE_HOME` (environment variable) and `VTune_ROOT` (CMake cache variable) are both unset, CMake skips building `kp_vtune_connector`.
- The connector looks up domains by kernel label only; if a `parallel_for` and a `parallel_reduce` share the exact same label string, the domain created on the first call is reused.
- This connector does not load child tools itself, but because it relies solely on `parallel_for`, `parallel_reduce`, and `parallel_scan` callbacks, it can be used as the child tool behind `KernelFilter` or `KernelSampler`.

## Source Location

The tool is defined under `profiling/vtune-connector/` in the `kokkos-tools` tree. The primary implementation files are `profiling/vtune-connector/kp_vtune_connector.cpp` and `profiling/vtune-connector/kp_vtune_connector_domain.h`.
