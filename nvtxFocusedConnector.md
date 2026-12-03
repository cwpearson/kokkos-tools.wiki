## Purpose

NVTX Focused Connector (`nvtx-focused-connector`) instruments Kokkos kernel launches (`parallel_for`, `parallel_reduce`, and `parallel_scan`) with both CUDA profiler start/stop calls (`cudaProfilerStart()` / `cudaProfilerStop()`) and per-kernel NVTX domains. This enables focused profiling in NVIDIA Nsight Systems (`nsys`) or NVIDIA Nsight Compute (`ncu`) when capture is gated by the CUDA Profiler API.

Because toggling `cudaProfilerStart()` and `cudaProfilerStop()` around every kernel in a large application adds overhead and creates many capture ranges, this connector is commonly chained after `KernelFilter` (`libkp_kernel_filter.so`) so that CUDA profiler capture is activated only for user-selected kernels.

## Build

Building `kp_nvtx_focused_connector` requires:

- A Kokkos installation configured with the CUDA backend (`Kokkos_ENABLE_CUDA=ON`), passed to CMake via `-DKokkos_ROOT=<path>` or `-DKokkos_DIR=<path>`.
- The NVIDIA CUDA Toolkit (`CUDAToolkit`), providing `cuda_profiler_api.h` and the NVTX3 headers (`nvtx3/nvToolsExt.h`).

Configure and build the target (along with `kp_kernel_filter` if filtering kernels) with CMake:

```bash
cmake -S . -B build -DKokkos_ROOT=${KOKKOS_INSTALL_PREFIX}
cmake --build build --parallel --target kp_nvtx_focused_connector kp_kernel_filter
```

This produces `libkp_nvtx_focused_connector.so` (and `libkp_kernel_filter.so`). When installed, the libraries are placed in `${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_nvtx_focused_connector.so` and `${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_kernel_filter.so`.

When `KokkosTools_ENABLE_SINGLE=ON` is enabled, this connector is also compiled into the monolithic `libkokkostools` library under the profiler name `nvtx-focused-connector`.

## Use

### Standalone Usage

Load the connector with `KOKKOS_TOOLS_LIBS` and configure `nsys` or `ncu` to gate profiling on the CUDA Profiler API (`cudaProfilerStart` / `cudaProfilerStop`):

```bash
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_nvtx_focused_connector.so
nsys profile -t cuda,nvtx --capture-range=cudaProfilerApi --capture-range-end=repeat -o report ./application
```

Or with NVIDIA Nsight Compute:

```bash
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_nvtx_focused_connector.so
ncu --profile-from-start off -o report ./application
```

### Chaining with KernelFilter

To restrict `cudaProfilerStart()` / `cudaProfilerStop()` and NVTX domain creation to specific kernels, create a filter file containing one ECMAScript regular expression per line (for example, `kernels.lst`):

```text
init_a
dot_ab
```

Then set `KOKKOSP_KERNEL_FILTER` to that file path and list `libkp_kernel_filter.so` before `libkp_nvtx_focused_connector.so` in `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOSP_KERNEL_FILTER=kernels.lst
export KOKKOS_TOOLS_LIBS="${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_kernel_filter.so;${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_nvtx_focused_connector.so"
nsys profile -t cuda,nvtx --capture-range=cudaProfilerApi --capture-range-end=repeat -o report ./application
```

Always quote `KOKKOS_TOOLS_LIBS` when chaining tools so the shell does not interpret `;` as a command separator.

### Callback Behavior and NVTX Domains

The current implementation instruments only the following callbacks:

- `kokkosp_init_library`: prints an initialization banner, parses `KOKKOS_TOOLS_GLOBALFENCES`, names the calling thread `"Application Main Thread"` via `nvtxNameOsThread`, and emits an NVTX marker `"Kokkos::Initialization Complete"` via `nvtxMarkA`.Note that `kokkosp_init_library` does not call `cudaProfilerStop()`; disabling initial capture is controlled through profiler flags such as `nsys profile --capture-range=cudaProfilerApi` or `ncu --profile-from-start off`.
- `kokkosp_finalize_library`: prints a finalization banner.
- `parallel_for`, `parallel_reduce`, and `parallel_scan` (`kokkosp_begin_parallel_*` / `kokkosp_end_parallel_*`):
  - Looks up or creates an NVTX domain named `ParallelFor.<name>`, `ParallelReduce.<name>`, or `ParallelScan.<name>` via `nvtxDomainCreateA`.
  - On kernel begin, calls `cudaProfilerStart()` and starts an NVTX domain range (`nvtxDomainRangeStartEx`) with message `"my range"`.
  - On kernel end, ends the NVTX domain range (`nvtxDomainRangeEnd`) and calls `cudaProfilerStop()`.

Unlike `nvtx-connector`, `nvtx-focused-connector` does **not** implement callbacks for `Kokkos::single`, `fence`, `Kokkos::Profiling::pushRegion` / `popRegion`, profile sections (`create`/`start`/`stop`/`destroy`), or profile events (`kokkosp_profile_event`). Furthermore, when chained behind `KernelFilter`, `KernelFilter` forwards only `parallel_for`, `parallel_reduce`, `parallel_scan`, and `single` callbacks to its child tool.

### Environment Variables

- `KOKKOS_TOOLS_GLOBALFENCES`: parsed in `kokkosp_init_library` (`0` sets `tool_globfences = false`; unset or non-zero sets `tool_globfences = true`).
- `KOKKOSP_KERNEL_FILTER`: read by `libkp_kernel_filter.so` when chained in front of `libkp_nvtx_focused_connector.so`.

## Example Output

Using the same example shown in the NVTX Connector reference and a `kernels.lst` file containing:

```text
init_a
dot_ab
```

running under `nsys profile`:

```bash
KOKKOSP_KERNEL_FILTER=kernels.lst \
KOKKOS_TOOLS_LIBS="/path/to/kokkos-tools-install/lib/libkp_kernel_filter.so;/path/to/kokkos-tools-install/lib/libkp_nvtx_focused_connector.so" \
  nsys profile --stats=true -t cuda,nvtx --capture-range=cudaProfilerApi --capture-range-end=repeat -o nvtx_focused_report ./trace_example
```

produces two focused capture ranges (one for `init_a` and one for `dot_ab`), skipping the unfiltered `Kokkos::View::initialization` kernels and `deep_copy` calls outside those kernels:

```text
============================================================
KokkosP: Filter File: kernels.lst
============================================================
KokkosP: Filter [init_a]
KokkosP: Filter [dot_ab]
KokkosP: Kernel Filtering is enabled
KokkosP: Next library to call: /path/to/kokkos-tools-install/lib/libkp_nvtx_focused_connector.so
KokkosP: Loading child library ..
-----------------------------------------------------------
KokkosP: NVTX Analyzer Focused Connector (sequence is 1, version: 20261022)
-----------------------------------------------------------
============================================================
Sum: 333328333350000.0 (h_a[1]=1.0)
-----------------------------------------------------------
KokkosP: Finalization of NVTX Analyzer Focused Connector. Complete.
-----------------------------------------------------------
============================================================
KokkosP: Kernel filtering library, finalized.
============================================================
Capture range started in the application.
Capture range ended in the application.
...
[ 3/14] Executing 'nvtx_sum' stats report

 Time (%)  Total Time (ns)  Instances  Avg (ns)  Med (ns)  Min (ns)  Max (ns)  StdDev (ns)   Style               Range           
 --------  ---------------  ---------  --------  --------  --------  --------  -----------  --------  ---------------------------
    100.0           752928          1  752928.0  752928.0    752928    752928          0.0  StartEnd  ParallelFor.init_a:my range
...
[10/14] Executing 'nvtx_sum' stats report

 Time (%)  Total Time (ns)  Instances  Avg (ns)  Med (ns)  Min (ns)  Max (ns)  StdDev (ns)   Style                Range             
 --------  ---------------  ---------  --------  --------  --------  --------  -----------  --------  ------------------------------
    100.0           197983          1  197983.0  197983.0    197983    197983          0.0  StartEnd  ParallelReduce.dot_ab:my range
```

## Notes and Limitations

- The CMake build only enables `profiling/nvtx-focused-connector` when the configured Kokkos installation has `Kokkos_ENABLE_CUDA=ON`.
- In `kp_nvtx_focused_connector.cpp`, `kokkosp_request_tool_settings` reads `tool_globfences` before `kokkosp_init_library` parses `KOKKOS_TOOLS_GLOBALFENCES`, so `settings->requires_global_fencing` evaluates to `false` when Kokkos requests tool settings before initialization. Furthermore, when `libkp_kernel_filter.so` is loaded first, `KernelFilter` does not forward `kokkosp_request_tool_settings` to the child library.
- Domains are keyed by kernel name (`name`) in `domain_map`. If a `parallel_for` and a `parallel_reduce` share the exact same label, the second lookup reuses the first kernel's `KernelNVTXFocusedConnectorInfo` entry.
- Only `parallel_for`, `parallel_reduce`, and `parallel_scan` callbacks are implemented; regions, sections, fences, events, `single`, deep copies, and allocations are not tracked.

## Source Location

The tool is defined under `profiling/nvtx-focused-connector/` in the `kokkos-tools` tree. The implementation files are `profiling/nvtx-focused-connector/kp_nvtx_focused_connector.cpp` and `profiling/nvtx-focused-connector/kp_nvtx_focused_connector_domain.h`.
