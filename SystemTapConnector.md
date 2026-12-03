## Purpose

SystemTap Connector (`systemtap-connector`) exposes Kokkos profiling callbacks as statically defined user-space tracepoints (USDT probes) under the `kokkos` provider. This allows Linux tracing utilities—such as SystemTap (`stap`), `perf probe`, `bpftrace`, or GDB—to dynamically attach to and aggregate Kokkos runtime events with near-zero overhead when probes are not active.

The connector directory also includes example SystemTap (`.stp`) scripts for computing logarithmic histograms of kernel and deep-copy execution times and exporting kernel statistics to Prometheus.

## Build

Building `kp_systemtap_connector` is supported on Linux (it is explicitly disabled on Windows and macOS) and requires the `dtrace` user-space probe header/object generator executable (typically provided by the `systemtap-sdt-dev` or `systemtap-sdt-devel` package).

Configure CMake with `-DKokkosTools_ENABLE_SYSTEMTAP=ON` and build the `kp_systemtap_connector` target:

```bash
cmake -S . -B build -DKokkosTools_ENABLE_SYSTEMTAP=ON
cmake --build build --parallel --target kp_systemtap_connector
```

During the build, CMake runs `dtrace -C -h -s probes.d -o probes.h` and `dtrace -C -G -s probes.d -o probes.o` and links the generated probe object into the shared library `libkp_systemtap_connector.so` (located under `build/profiling/systemtap-connector/libkp_systemtap_connector.so` in the build tree, or `${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_systemtap_connector.so` when installed).

When `KokkosTools_ENABLE_SINGLE=ON` is enabled, this connector is also compiled into the monolithic `libkokkostools` library under the profiler name `systemtap-connector`.

## Use

Load `libkp_systemtap_connector.so` via `KOKKOS_TOOLS_LIBS` and run the application under SystemTap (`stap`):

```bash
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_systemtap_connector.so
stap /path/to/script.stp -c "./application"
```

### Defined USDT Probes

`profiling/systemtap-connector/probes.d` defines the following probes under provider `kokkos`:

| Probe Name | Arguments (`$arg1`, `$arg2`, ...) | Triggered By |
| --- | --- | --- |
| `init_library` | `(const int loadseq, const uint64_t version, const uint32_t ndevinfos, KokkosPDeviceInfo* deviceinfos)` | `kokkosp_init_library` |
| `finalize_library` | `()` | `kokkosp_finalize_library` |
| `begin_parallel_for` | `(const char* name, const uint32_t devid, uint64_t* kernid)` | `kokkosp_begin_parallel_for` (assigns sequential `*kernid`) |
| `end_parallel_for` | `(uint64_t kernid)` | `kokkosp_end_parallel_for` |
| `begin_parallel_reduce` | `(const char* name, const uint32_t devid, uint64_t* kernid)` | `kokkosp_begin_parallel_reduce` (assigns sequential `*kernid`) |
| `end_parallel_reduce` | `(uint64_t kernid)` | `kokkosp_end_parallel_reduce` |
| `begin_parallel_scan` | `(const char* name, const uint32_t devid, uint64_t* kernid)` | `kokkosp_begin_parallel_scan` (assigns sequential `*kernid`) |
| `end_parallel_scan` | `(uint64_t kernid)` | `kokkosp_end_parallel_scan` |
| `push_profile_region` | `(const char* name)` | `kokkosp_push_profile_region` |
| `pop_profile_region` | `()` | `kokkosp_pop_profile_region` |
| `allocate_data` | `(const SpaceHandle handle, const char* name, const void* ptr, const uint64_t size)` | `kokkosp_allocate_data` |
| `deallocate_data` | `(const SpaceHandle handle, const char* name, const void* ptr, const uint64_t size)` | `kokkosp_deallocate_data` |
| `begin_deep_copy` | `(SpaceHandle dst_handle, const char* dst_name, const void* dst_ptr, SpaceHandle src_handle, const char* src_name, const void* src_ptr, uint64_t size)` | `kokkosp_begin_deep_copy` (see **Notes and Limitations**) |
| `end_deep_copy` | `()` | `kokkosp_end_deep_copy` (see **Notes and Limitations**) |
| `create_profile_section` | `(const char* name, uint32_t* sec_id)` | `kokkosp_create_profile_section` (assigns sequential `*sec_id`) |
| `start_profile_section` | `(const uint32_t sec_id)` | `kokkosp_start_profile_section` |
| `stop_profile_section` | `(const uint32_t sec_id)` | `kokkosp_stop_profile_section` |
| `destroy_profile_section` | `(const uint32_t sec_id)` | `kokkosp_destroy_profile_section` |
| `profile_event` | `(const char* name)` | `kokkosp_profile_event` |

`Kokkos::single` and fence callbacks are not instrumented by this connector.

### Bundled SystemTap Scripts

Three example `.stp` scripts are provided in `profiling/systemtap-connector/`:

1. `kokkos_stap_example1.stp`: attaches to `mark("begin_parallel_*")` and `mark("end_parallel_*")`, tracks execution duration in nanoseconds per `(execname(), pn(), kernel_name)`, and prints a logarithmic histogram (`@hist_log`) at program exit.
2. `kokkos_stap_deep_copy.stp`: attaches to `mark("begin_deep_copy")` and `mark("end_deep_copy")` and prints a logarithmic histogram of deep-copy durations per PID at exit.
3. `kokkos_stap_mon.stp`: attaches to `mark("begin_parallel_*")` and `mark("end_parallel_*")` and exposes operation counts and total time via SystemTap's `probe prometheus` (`@prometheus_dump_array3`).

Note that the bundled `.stp` scripts reference `process("./kp_systemtap_connector.so")`. When using the CMake-built library `libkp_systemtap_connector.so`, update the path inside `process("...")` to point to your `libkp_systemtap_connector.so`:

```stp
global start_t, names%
global stats%

probe process("/path/to/libkp_systemtap_connector.so").mark("begin_parallel_*")
{
  kernid = user_int($arg3)
  names[kernid] = user_string_quoted($arg1)
  start_t[pid(), kernid] = gettimeofday_ns();
}

probe process("/path/to/libkp_systemtap_connector.so").mark("end_parallel_*")
{
  kernid = $arg1
  if ([pid(), kernid] in start_t) {
    stats[execname(), pn(), names[kernid]] <<< gettimeofday_ns() - start_t[pid(), kernid]
    delete start_t[pid(), kernid]
  }
}

probe end
{
  printf("\n\n")
  foreach ([e, op, name] in stats) {
    printf("execname:%s op:%s name:%s \n", e, op, name)
    print(@hist_log(stats[e, op, name]))
  }
}
```

## Example Output

Consider the following Kokkos program (`example.cpp`):

```cpp
#include <Kokkos_Core.hpp>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    const int N = 1000000;
    Kokkos::View<double*> a("A", N);
    for (int step = 0; step < 8; ++step) {
      Kokkos::parallel_for(
          "scale_a", N, KOKKOS_LAMBDA(const int i) { a(i) = step * i; });
    }
  }
  Kokkos::finalize();
  return 0;
}
```

Running `stap` with `kokkos_stap_example1.stp` (updated with the path to `libkp_systemtap_connector.so`):

```bash
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_systemtap_connector.so
stap kokkos_stap_example1.stp -c "./example"
```

prints logarithmic nanosecond latency histograms for each parallel operation at program completion:

```text
execname:example op:process("/path/to/libkp_systemtap_connector.so").mark("end_parallel_for") name:"Kokkos::View::initialization [A] via memset" 
value |-------------------------------------------------- count
262144 |                                                   0
524288 |@                                                  1
1048576 |                                                   0

execname:example op:process("/path/to/libkp_systemtap_connector.so").mark("end_parallel_for") name:"scale_a" 
value |-------------------------------------------------- count
 65536 |                                                   0
131072 |@@@@@@                                             6
262144 |@@                                                 2
524288 |                                                   0
```

## Notes and Limitations

- In `kp_systemtap_connector.cpp`, `kokkosp_begin_parallel_for` checks `if (KOKKOS_END_PARALLEL_FOR_ENABLED())` before firing `KOKKOS_BEGIN_PARALLEL_FOR(name, devid, kernid)`. As a result, a SystemTap script that attaches only to `begin_parallel_for` without also enabling `end_parallel_for` will not trigger the `begin_parallel_for` probe.
- `kokkosp_begin_deep_copy` and `kokkosp_end_deep_copy` are implemented in `KokkosTools::SystemtapConnector` and registered in `get_event_set()`, but `EXPOSE_BEGIN_DEEP_COPY` and `EXPOSE_END_DEEP_COPY` are missing from the `extern "C"` block at the bottom of `kp_systemtap_connector.cpp`. Consequently, when `libkp_systemtap_connector.so` is loaded directly via `KOKKOS_TOOLS_LIBS`, Kokkos cannot `dlsym` the deep-copy hooks, and `begin_deep_copy` / `end_deep_copy` probes will not fire unless the tool is invoked through `get_event_set()` (monolithic mode).
- Running `stap` typically requires root privileges or membership in the `stapdev` and `stapusr` groups on the host system.

## Source Location

The tool is defined under `profiling/systemtap-connector/` in the `kokkos-tools` tree. The primary files are `profiling/systemtap-connector/kp_systemtap_connector.cpp`, `profiling/systemtap-connector/probes.d`, and the example scripts `kokkos_stap_example1.stp`, `kokkos_stap_deep_copy.stp`, and `kokkos_stap_mon.stp`.
