## Purpose

Perfetto Connector (`perfetto-connector`) records Kokkos execution and memory events using the bundled Perfetto TrackEvent SDK and writes a binary Perfetto trace file (`.pftrace`) at finalization. Traces can be visualized in the browser at [ui.perfetto.dev](https://ui.perfetto.dev/).

The connector instruments parallel kernels (`parallel_for`, `parallel_reduce`, `parallel_scan`), profiling regions, deep copies, memory allocations and deallocations, user profile events, and `Kokkos::DualView` sync/modify operations, attaching structured debug annotations (such as device ID, memory space, byte size, and pointers) to trace events.

## Build

The Perfetto SDK amalgamation (`perfetto.cc` and `perfetto.h`) is bundled in the `kokkos-tools` repository under `profiling/perfetto-connector/perfetto/`, so no external Perfetto installation is required to build the library.

Build the target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_perfetto_connector
```

This produces the shared library `libkp_perfetto_connector.so` (located under `build/profiling/perfetto-connector/libkp_perfetto_connector.so` in the build tree, or `${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_perfetto_connector.so` when installed).

## Use

Load the library via `KOKKOS_TOOLS_LIBS` (or `--kokkos-tools-libs`):

```bash
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_perfetto_connector.so
./application
```

By default, the tool collects trace events in-process and writes `kokkosp-perfetto.pftrace` in the current working directory during `Kokkos::finalize()`.

### Recorded Callbacks and Perfetto Categories

The connector defines and populates the following Perfetto TrackEvent categories:

- `kokkos.parallel_for` (`kokkosp_begin_parallel_for` / `kokkosp_end_parallel_for`): slice event with kernel `name` and debug annotation `device` (`dev_id`).
- `kokkos.parallel_reduce` (`kokkosp_begin_parallel_reduce` / `kokkosp_end_parallel_reduce`): slice event with kernel `name` and debug annotation `device` (`dev_id`).
- `kokkos.parallel_scan` (`kokkosp_begin_parallel_scan` / `kokkosp_end_parallel_scan`): slice event with kernel `name` and debug annotation `device` (`dev_id`).
- `kokkos.region` (`kokkosp_push_profile_region` / `kokkosp_pop_profile_region`): slice event with region `name`.
- `kokkos.deep_copy` (`kokkosp_begin_deep_copy` / `kokkosp_end_deep_copy`): slice event named `<dst_name>-><src_name>` with debug annotations `size`, `dest_type`, `src_type`, `dest_address`, and `src_address`.
- `kokkos.allocate` (`kokkosp_allocate_data`): instant event with allocation `name` and debug annotations `type` (memory space name) and `size`.
- `kokkos.deallocate` (`kokkosp_deallocate_data`): instant event with allocation `name` and debug annotations `type` (memory space name) and `size`.
- `kokkos.profile_event` (`kokkosp_profile_event`): instant event with event `name`.
- `kokkos.dual_view_sync` (`kokkosp_dual_view_sync`): instant event with view `name` and debug annotations `address` and `is_device`.
- `kokkos.dual_view_modify` (`kokkosp_dual_view_modify`): instant event with view `name` and debug annotations `address` and `is_device`.

Although `kokkos.fence` is declared in `PERFETTO_DEFINE_CATEGORIES`, `kokkosp_begin_fence` and `kokkosp_end_fence` callbacks are not registered by the current implementation. `Kokkos::single` and profile sections are also not instrumented.

### Environment Variables

`libperfetto-connector.cpp` reads the following environment variables at initialization and finalization:

| Environment Variable | Default Value | Description |
| --- | --- | --- |
| `KOKKOSP_PERFETTO_OUTPUT_FILE` | `kokkosp-perfetto.pftrace` | Path of the output `.pftrace` file written during `kokkosp_finalize_library`. |
| `KOKKOSP_PERFETTO_BUFFER_SIZE_KB` | `1000000` (1 GB) | Trace buffer capacity in kilobytes (`buffer_config->set_size_kb(...)`). |
| `KOKKOSP_PERFETTO_SHMEM_SIZE_HINT_KB` | `10000` (10 MB) | Shared memory buffer size hint in kilobytes (`args.shmem_size_hint_kb`). |
| `KOKKOSP_PERFETTO_FILL_POLICY` | `discard` | Buffer fill policy when the buffer is full: `"discard"` selects `DISCARD`; any other value (such as `"ring_buffer"`) selects `RING_BUFFER`. |
| `KOKKOSP_PERFETTO_INPROCESS_BACKEND` | `1` (enabled when no backend flag is set) | Non-zero integer enables `perfetto::kInProcessBackend`. |
| `KOKKOSP_PERFETTO_SYSTEM_BACKEND` | `0` | Checked for a non-zero integer at initialization (see **Notes and Limitations** below regarding current backend selection behavior). |

Example customizing the output file and buffer size:

```bash
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_perfetto_connector.so
export KOKKOSP_PERFETTO_OUTPUT_FILE=my_run.pftrace
export KOKKOSP_PERFETTO_BUFFER_SIZE_KB=256000
export KOKKOSP_PERFETTO_FILL_POLICY=ring_buffer
./application
```

### Visualizing the Trace

Open [https://ui.perfetto.dev/](https://ui.perfetto.dev/) in a web browser, click **Open trace file**, and select `kokkosp-perfetto.pftrace` (or the file specified by `KOKKOSP_PERFETTO_OUTPUT_FILE`).

## Example Output

Consider the following Kokkos program (`trace_example.cpp`):

```cpp
#include <Kokkos_Core.hpp>
#include <cstdio>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    const int N = 100000;
    Kokkos::View<double*> a("A", N);
    Kokkos::View<double*> b("B", N);
    auto h_a = Kokkos::create_mirror_view(Kokkos::HostSpace(), a);

    Kokkos::Profiling::pushRegion("setup");
    Kokkos::parallel_for(
        "init_a", N, KOKKOS_LAMBDA(const int i) { a(i) = 1.0 * i; });
    Kokkos::deep_copy(b, a);
    Kokkos::deep_copy(h_a, a);
    Kokkos::Profiling::popRegion();

    Kokkos::Profiling::pushRegion("compute");
    double sum = 0.0;
    Kokkos::parallel_reduce(
        "dot_ab", N,
        KOKKOS_LAMBDA(const int i, double& lsum) { lsum += a(i) * b(i); },
        sum);
    Kokkos::Profiling::popRegion();

    printf("Sum: %.1f (h_a[1]=%.1f)\n", sum, h_a(1));
  }
  Kokkos::finalize();
  return 0;
}
```

Running with `libkp_perfetto_connector.so`:

```bash
KOKKOS_TOOLS_LIBS=/path/to/kokkos-tools-install/lib/libkp_perfetto_connector.so ./trace_example
```

prints the following output and writes `kokkosp-perfetto.pftrace` in the current working directory:

```text
[155.597]       perfetto.cc:56992 Configured tracing session 1, #sources:1, duration:0 ms, #buffers:1, total buffer size:1000000 KB, total sessions:1, uid:0 session name: ""
-----------------------------------------------------------
KokkosP: Perfetto Connector (sequence is 0, version: 20261022)
-----------------------------------------------------------
Sum: 333328333350000.0 (h_a[1]=1.0)
-----------------------------------------------------------
KokkosP: Finalizing Perfetto Connector... 
Reading trace data... Writing 'kokkosp-perfetto.pftrace'... Done
-----------------------------------------------------------
[155.600]       perfetto.cc:58471 Tracing session 1 ended, total sessions:0
```

## Notes and Limitations

- In the current implementation (`libperfetto-connector.cpp`), setting `KOKKOSP_PERFETTO_SYSTEM_BACKEND` to a non-zero value executes `args.backends |= perfetto::kInProcessBackend;` rather than `perfetto::kSystemBackend`. As a result, the connector always uses the in-process Perfetto backend unless the source is modified.
- The in-repository `profiling/perfetto-connector/README.md` lists `KOKKOSP_PERFETTO_INPROCESS`, whereas the C++ source actually reads `KOKKOSP_PERFETTO_INPROCESS_BACKEND`. Similarly, the output filename variable is `KOKKOSP_PERFETTO_OUTPUT_FILE` (not `KOKKOSP_PERFETTO_FILE_NAME`), and the buffer size variable is `KOKKOSP_PERFETTO_BUFFER_SIZE_KB` (not `KOKKOSP_PERFETTO_BUFFER_SIZE`).
- `libperfetto-connector.cpp` does not implement `kokkosp_request_tool_settings` or read `KOKKOS_TOOLS_GLOBALFENCES`, so Kokkos uses its default global fencing behavior when this tool is loaded.
- In multi-process (MPI) runs using the in-process backend, all ranks write to `kokkosp-perfetto.pftrace` in the working directory unless `KOKKOSP_PERFETTO_OUTPUT_FILE` is set uniquely per rank.
- `kp_perfetto_connector` does not define `get_event_set()`, so it is not included in the monolithic `libkokkostools` library when `KokkosTools_ENABLE_SINGLE=ON`.

## Source Location

The tool is defined under `profiling/perfetto-connector/` in the `kokkos-tools` tree. The primary implementation file is `profiling/perfetto-connector/libperfetto-connector.cpp`, which compiles alongside the bundled SDK in `profiling/perfetto-connector/perfetto/perfetto.cc`.
