## Purpose

Chrome Tracing (`chrome-tracing`) records a timeline of Kokkos execution events and writes a JSON trace file in the Chrome Trace Event format at program finalization. The generated `.json` file can be loaded directly into `chrome://tracing` in Chromium-based browsers or [ui.perfetto.dev](https://ui.perfetto.dev/) to visualize nested regions, kernel launches, and deep copies over time.

The connector maintains an in-memory stack of active frames and emits complete duration events (`"ph": "X"`) with nanosecond timestamps and durations as each kernel, region, or deep copy finishes.

## Build

Build the target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_chrome_tracing
```

This produces the shared library `libkp_chrome_tracing.so` (located under `build/profiling/chrome-tracing/libkp_chrome_tracing.so` in the build tree, or `${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_chrome_tracing.so` when installed).

To build with MPI rank query support (`MPI_Comm_rank`), enable `KokkosTools_ENABLE_MPI`:

```bash
cmake -S . -B build -DKokkosTools_ENABLE_MPI=ON
cmake --build build --parallel --target kp_chrome_tracing
```

When `KokkosTools_ENABLE_SINGLE=ON` is enabled, this tool is also compiled into the monolithic `libkokkostools` library under the profiler name `chrome-tracing`.

## Use

Load the library with `KOKKOS_TOOLS_LIBS` (or `--kokkos-tools-libs`):

```bash
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_chrome_tracing.so
./application
```

### Recorded Callbacks and Categories

The connector records the following Kokkos profiling events as duration (`"ph": "X"`) entries:

- `parallel_for` (`"cat": "[for]"`)
- `parallel_reduce` (`"cat": "[reduce]"`)
- `parallel_scan` (`"cat": "[scan]"`)
- `Kokkos::Profiling::pushRegion` / `popRegion` (`"cat": "[region]"`)
- `Kokkos::deep_copy` (`"cat": "[copy]"`, with event name formatted as `<dst_name> SPACE <H|D> COPYFROM <src_name> SPACE <H|D> LENGTH <bytes> `)

`kokkosp_allocate_data` and `kokkosp_deallocate_data` callbacks are exposed as empty no-ops. `Kokkos::single`, fences, profile sections, and profile events are not instrumented.

### Produced Outputs and Post-Processing

Each process writes one JSON file in the current working directory named:

```text
<hostname>-<pid>-<rank>.json
```

where:

- `<hostname>` is the value returned by `gethostname`.
- `<pid>` is the OS process ID (`getpid()`).
- `<rank>` in the filename is read from the `OMPI_COMM_WORLD_RANK` environment variable if set, or `"0"` otherwise.
- Inside the JSON file, the `"pid"` field of each trace event is set to the MPI rank from `MPI_Comm_rank(MPI_COMM_WORLD, ...)` when built with `KokkosTools_ENABLE_MPI=ON`, or `"0"` when built with `KokkosTools_ENABLE_MPI=OFF`.

To inspect the generated trace:

1. Open [https://ui.perfetto.dev/](https://ui.perfetto.dev/) or navigate to `chrome://tracing` in Chrome/Edge.
2. Click **Open trace file** (or **Load**) and select the generated `<hostname>-<pid>-<rank>.json` file.

## Example Output

Consider the following Kokkos program:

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

Running the program with `libkp_chrome_tracing.so`:

```bash
KOKKOS_TOOLS_LIBS=/path/to/kokkos-tools-install/lib/libkp_chrome_tracing.so ./trace_example
```

produces `<hostname>-<pid>-0.json` in the current working directory with the following contents:

```json
[
{"name": "Kokkos::View::initialization [A] via memset", "cat": "[for]", "ph": "X", "ts": "76023", "dur": "12664", "pid": "0", "tid": "0", "args": {"dummy": 1}}
,
{"name": "Kokkos::View::initialization [B] via memset", "cat": "[for]", "ph": "X", "ts": "182253", "dur": "9718", "pid": "0", "tid": "0", "args": {"dummy": 1}}
,
{"name": "Kokkos::View::initialization [A_mirror] via memset", "cat": "[for]", "ph": "X", "ts": "206128", "dur": "320293", "pid": "0", "tid": "0", "args": {"dummy": 1}}
,
{"name": "init_a", "cat": "[for]", "ph": "X", "ts": "530649", "dur": "329821", "pid": "0", "tid": "0", "args": {"dummy": 1}}
,
{"name": "B SPACE D COPYFROM A SPACE D LENGTH 800000 ", "cat": "[copy]", "ph": "X", "ts": "862664", "dur": "13525", "pid": "0", "tid": "0", "args": {"dummy": 1}}
,
{"name": "A_mirror SPACE H COPYFROM A SPACE D LENGTH 800000 ", "cat": "[copy]", "ph": "X", "ts": "877612", "dur": "117391", "pid": "0", "tid": "0", "args": {"dummy": 1}}
,
{"name": "setup", "cat": "[region]", "ph": "X", "ts": "528615", "dur": "467761", "pid": "0", "tid": "0", "args": {"dummy": 1}}
,
{"name": "dot_ab", "cat": "[reduce]", "ph": "X", "ts": "999942", "dur": "44294", "pid": "0", "tid": "0", "args": {"dummy": 1}}
,
{"name": "compute", "cat": "[region]", "ph": "X", "ts": "997538", "dur": "49032", "pid": "0", "tid": "0", "args": {"dummy": 1}}
]
```

## Notes and Limitations

- When `kp_chrome_tracing` is compiled with `KokkosTools_ENABLE_MPI=ON`, `kokkosp_init_library` calls `MPI_Comm_rank(MPI_COMM_WORLD, &my_mpi_rank)` unconditionally without checking `MPI_Initialized`. Consequently, using an MPI-enabled build of `libkp_chrome_tracing.so` requires `MPI_Init` to be called before `Kokkos::initialize()`, or the MPI runtime will abort.
- The `<rank>` suffix in the output filename `<hostname>-<pid>-<rank>.json` is always determined from `getenv("OMPI_COMM_WORLD_RANK")` (defaulting to `"0"` under non-OpenMPI launchers), even when built with `KokkosTools_ENABLE_MPI=ON`.
- In `kokkosp_begin_deep_copy`, `get_space()` inspects only the first character of the memory space name (`'H'` for Host, `'C'` for Cuda) and calls `abort()` for any other memory space (such as `'S'` for SYCL or `'H'` for HIP, which is misclassified as Host).
- Event timestamps (`"ts"`) and durations (`"dur"`) are computed in nanoseconds using `std::chrono::high_resolution_clock` and written as JSON strings.
- Events are written as frames are popped (`end_frame()`), so inner events appear before their enclosing `"cat": "[region]"` event in the output file.

## Source Location

The tool is defined under `profiling/chrome-tracing/` in the `kokkos-tools` tree. The primary implementation file is `profiling/chrome-tracing/kp_chrome_tracing.cpp`.
