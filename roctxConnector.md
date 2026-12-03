## Purpose

The ROCTX Connector (`roctx-connector`) forwards Kokkos profiling callbacks to AMD's ROCm marker and range API (`roctx`), allowing AMD profiling tools such as `rocprofv3` (and legacy `rocprof`) to display human-readable Kokkos kernel, region, section, event, and fence labels instead of mangled HIP kernel symbols.

The current implementation instruments `parallel_for`, `parallel_reduce`, `parallel_scan`, `Kokkos::Profiling::pushRegion` / `popRegion`, `Kokkos::Profiling::ProfilingSection` (`create`, `start`, `stop`, `destroy`), `Kokkos::Profiling::markEvent`, and `Kokkos::fence` (or execution-space `.fence()`), as well as initialization and finalization markers.

## Build

The `roctx-connector` target is enabled in CMake only when `kokkos-tools` is configured against a Kokkos installation built with the HIP backend enabled (`Kokkos_ENABLE_HIP=ON`). CMake searches `ROCM_PATH` first for the modern `rocprofiler-sdk-roctx` package (recommended on ROCm 6.2 and newer) and falls back to the legacy `roctx64` library and `roctracer/roctx.h` header if `rocprofiler-sdk-roctx` is not found.

Build the `kp_roctx_connector` target with CMake:

```bash
cmake -S . -B build -DKokkos_ROOT=/path/to/kokkos-hip-install
cmake --build build --parallel --target kp_roctx_connector
```

This produces the shared library `libkp_roctx_connector.so` (in `build/profiling/roctx-connector/`).

When monolithic single-library mode (`-DKokkosTools_ENABLE_SINGLE=ON`) is enabled with a HIP-enabled Kokkos configuration, this connector is also compiled into `libkokkostools.so` under the profiler name `roctx-connector`.

## Use

Load `libkp_roctx_connector.so` via `KOKKOS_TOOLS_LIBS` (or `--kokkos-tools-libs`) and run the application under an AMD ROCm profiler such as `rocprofv3`:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/build/profiling/roctx-connector/libkp_roctx_connector.so
rocprofv3 --marker-trace -- ./application
```

Or with legacy `rocprof`:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/build/profiling/roctx-connector/libkp_roctx_connector.so
rocprof --roctx-trace ./application
```

The connector maps Kokkos profiling hooks to ROCTX calls as follows:

- `kokkosp_init_library`: prints an initialization banner to stdout and emits `roctxMark("Kokkos::Initialization Complete")`
- `kokkosp_finalize_library`: prints a finalization banner to stdout and emits `roctxMark("Kokkos::Finalization Complete")`
- `parallel_for`, `parallel_reduce`, `parallel_scan`, and `pushRegion` / `popRegion`: bracketed with nested `roctxRangePush(name)` and `roctxRangePop()` calls
- `ProfilingSection` start/stop: bracketed with `roctxRangeStart(label)` and `roctxRangeStop(id)` calls so overlapping sections are supported
- `markEvent`: emits `roctxMark(name)`
- `begin_fence` / `end_fence`: bracketed with `roctxRangeStart(name)` and `roctxRangeStop(id)`

Tool behavior can be adjusted with:

- `KOKKOS_TOOLS_GLOBALFENCES`: by default (when unset or set to `0`), the connector sets `requires_global_fencing = false` in `kokkosp_request_tool_settings` so Kokkos does not insert extra global fences around profiling callbacks. Set `KOKKOS_TOOLS_GLOBALFENCES=1` (or any non-zero integer) to request global fencing around callbacks.

```bash
export KOKKOS_TOOLS_LIBS=/path/to/build/profiling/roctx-connector/libkp_roctx_connector.so
export KOKKOS_TOOLS_GLOBALFENCES=1
rocprofv3 --marker-trace -- ./application
```

## Example Output

Consider the following Kokkos program using regions, sections, events, and parallel kernels:

```cpp
#include <Kokkos_Core.hpp>
#include <Kokkos_Profiling_ProfileSection.hpp>
#include <Kokkos_Profiling_ScopedRegion.hpp>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    constexpr int N = 1000000;
    Kokkos::View<double*> a("a", N);
    Kokkos::Profiling::markEvent("views_allocated");

    Kokkos::Profiling::ProfilingSection sec("compute_section");
    sec.start();
    {
      Kokkos::Profiling::ScopedRegion region("init_region");
      Kokkos::parallel_for(
          "init_a", N, KOKKOS_LAMBDA(const int i) { a(i) = 1.0 * i; });
    }
    double sum = 0.0;
    Kokkos::parallel_reduce(
        "sum_a", N,
        KOKKOS_LAMBDA(const int i, double& lsum) { lsum += a(i); }, sum);
    Kokkos::fence("post_reduce_fence");
    sec.stop();
  }
  Kokkos::finalize();
}
```

When run with `libkp_roctx_connector.so` loaded, the connector prints the following stdout messages at initialization and finalization while emitting ROCTX markers and ranges (`Kokkos::Initialization Complete`, `views_allocated`, `compute_section`, `init_region`, `init_a`, `sum_a`, `post_reduce_fence`, and `Kokkos::Finalization Complete`) into the ROCm trace output:

```text
-----------------------------------------------------------
KokkosP: ROC Tracer Connector (sequence is 0, version: 20261022)
-----------------------------------------------------------

-----------------------------------------------------------
KokkosP: Finalization of ROC Tracer Connector. Complete.
-----------------------------------------------------------
```

## Notes and Limitations

- The CMake build requires a HIP-enabled Kokkos installation (`Kokkos_ENABLE_HIP=ON`); otherwise CMake skips `profiling/roctx-connector`.
- `ROCM_PATH` should point to the ROCm installation root if `rocprofiler-sdk-roctx` or `roctx64` is not in default system search paths.
- `single` callbacks (`kokkosp_begin_single` / `kokkosp_end_single`), memory allocation/deallocation callbacks, and deep-copy callbacks are not instrumented by this connector.
- Unlike several summary tools, `roctx-connector` disables Kokkos's automatic global callback fencing by default unless `KOKKOS_TOOLS_GLOBALFENCES` is set to a non-zero integer.

## Source Location

The tool is defined under `profiling/roctx-connector/` in the `kokkos-tools` tree. The primary implementation file is `profiling/roctx-connector/kp_roctx_connector.cpp`.
