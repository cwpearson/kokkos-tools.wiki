## Purpose

PAPI Connector (`papi-connector`) connects Kokkos profiling callbacks to the Performance Application Programming Interface (PAPI) high-level API (`PAPI_hl_*`). It maps Kokkos parallel constructs, profiling regions, profile sections, and deep copies to PAPI high-level regions so hardware performance counters (such as instructions retired, cycles, cache misses, or floating-point operations) are recorded per region.

When the application terminates, PAPI's high-level API automatically writes per-process JSON measurement files that can be inspected directly or summarized with PAPI's `papi_hl_output_writer.py` utility.

## Build

Building `kp_papi_connector` requires an installed PAPI prefix (version 6.0 or newer, which provides `PAPI_hl_region_begin`, `PAPI_hl_region_end`, and `PAPI_hl_read` in `papi.h` and `libpapi`).

Enable `KokkosTools_ENABLE_PAPI=ON` when configuring with CMake and provide the PAPI installation path via `CMAKE_PREFIX_PATH` (or `-DPAPI_INCLUDE_DIR=<prefix>/include -DPAPI_LIBRARY=<prefix>/lib/libpapi.so`):

```bash
cmake -S . -B build \
  -DKokkosTools_ENABLE_PAPI=ON \
  -DCMAKE_PREFIX_PATH=${PAPI_INSTALL_PREFIX}
cmake --build build --parallel --target kp_papi_connector
```

This produces the shared library `libkp_papi_connector.so` (located under `build/profiling/papi-connector/libkp_papi_connector.so` in the build tree, or `${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_papi_connector.so` when installed).

## Use

Ensure the PAPI shared library directory is on `LD_LIBRARY_PATH` (if not linked with an rpath) and load `libkp_papi_connector.so` via `KOKKOS_TOOLS_LIBS`:

```bash
export LD_LIBRARY_PATH=${PAPI_INSTALL_PREFIX}/lib:${LD_LIBRARY_PATH}
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_papi_connector.so
./application
```

### Runtime Configuration (Environment Variables)

`kp_papi_connector.cpp` delegates counter selection and output management directly to PAPI's high-level API (`PAPI_hl_*`). It does not parse custom `KP_PAPI_*` environment variables; instead, it uses standard PAPI high-level API environment variables:

- `PAPI_EVENTS`: comma-separated list of PAPI preset or native hardware counter event names to record (for example, `PAPI_TOT_INS,PAPI_TOT_CYC`). If unset, PAPI's high-level API records its default event set.
- `PAPI_OUTPUT_DIRECTORY`: directory path where PAPI writes its `papi_hl_output` folder at process exit (defaults to the current working directory).
- `PAPI_REPORT`: when set to `1`, PAPI prints a summary report at process exit in addition to writing JSON output files.

Example specifying hardware counters and an output directory:

```bash
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_papi_connector.so
export PAPI_EVENTS="PAPI_TOT_INS,PAPI_TOT_CYC"
export PAPI_OUTPUT_DIRECTORY=.
./application
```

### Callback Coverage and PAPI Region Names

The connector maps Kokkos callbacks to PAPI high-level API calls as follows:

- `parallel_for` (`kokkosp_begin_parallel_for` / `kokkosp_end_parallel_for`): starts and ends a PAPI high-level region named `kokkosp_parallel_for:<name>`.
- `parallel_reduce` (`kokkosp_begin_parallel_reduce` / `kokkosp_end_parallel_reduce`): starts and ends a PAPI high-level region named `kokkosp_parallel_reduce:<name>`.
- `parallel_scan` (`kokkosp_begin_parallel_scan` / `kokkosp_end_parallel_scan`): starts and ends a PAPI high-level region named `kokkosp_parallel_scan:<name>`.
- `Kokkos::Profiling::pushRegion` / `popRegion` (`kokkosp_push_profile_region` / `kokkosp_pop_profile_region`): starts and ends a PAPI high-level region named `kokkosp_profile_region:<name>`.
- `kokkosp_profile_event`: if a profiling region is currently active on the `region_name` stack, calls `PAPI_hl_read` for the top region name.
- `Kokkos::deep_copy` (`kokkosp_begin_deep_copy` / `kokkosp_end_deep_copy`): starts and ends a PAPI high-level region named `kokkosp_deep_copy`.
- Profile sections (`kokkosp_create_profile_section`, `kokkosp_start_profile_section`, `kokkosp_stop_profile_section`, `kokkosp_destroy_profile_section`): starts and ends a PAPI high-level region named `<section_name>:<sec_id>` (see **Notes and Limitations** regarding section ID initialization).

`Kokkos::single`, fences, and memory allocation/deallocation callbacks are not instrumented.

### Produced Outputs and Post-Processing

At process exit (via an `atexit` handler registered by PAPI during the first `PAPI_hl_region_begin` call), PAPI writes JSON files into `papi_hl_output/` (for example, `papi_hl_output/rank_000000.json`).

You can summarize and compute derived metrics (such as IPC or MFLOPS/s) using PAPI's `papi_hl_output_writer.py` script:

```bash
papi_hl_output_writer.py --source papi_hl_output
```

## Example Output

Consider the following Kokkos program:

```cpp
#include <Kokkos_Core.hpp>
#include <cstdio>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    const int N = 1000000;
    Kokkos::View<double*> a("A", N);
    Kokkos::View<double*> b("B", N);

    Kokkos::Profiling::pushRegion("compute");
    Kokkos::parallel_for(
        "init_ab", N, KOKKOS_LAMBDA(const int i) {
          a(i) = 1.0 * i;
          b(i) = 2.0 * i;
        });

    double sum = 0.0;
    Kokkos::parallel_reduce(
        "dot_ab", N,
        KOKKOS_LAMBDA(const int i, double& lsum) { lsum += a(i) * b(i); },
        sum);
    Kokkos::Profiling::popRegion();

    printf("Sum: %.1f\n", sum);
  }
  Kokkos::finalize();
  return 0;
}
```

When run with `KOKKOS_TOOLS_LIBS=/path/to/libkp_papi_connector.so` and `PAPI_EVENTS="PAPI_TOT_INS,PAPI_TOT_CYC"`, the connector prints:

```text
-----------------------------------------------------------
KokkosP: PAPI Connector (sequence is 0, version: 20261022)
-----------------------------------------------------------
Sum: 666665666667000000.0
-----------------------------------------------------------
KokkosP: Finalization of PAPI Connector. Complete.
-----------------------------------------------------------
```

and PAPI writes `papi_hl_output/rank_000000.json` containing per-region counter measurements structured as:

```json
{
  "papi version": "6.0.0.1",
  "threads": {
    "0": {
      "regions": {
        "0": {
          "kokkosp_parallel_for:Kokkos::View::initialization [A] via memset": {
            "region_count": 1,
            "cycles": 1482910,
            "PAPI_TOT_INS": 612480,
            "PAPI_TOT_CYC": 1451200
          }
        },
        "1": {
          "kokkosp_parallel_for:Kokkos::View::initialization [B] via memset": {
            "region_count": 1,
            "cycles": 1390420,
            "PAPI_TOT_INS": 612110,
            "PAPI_TOT_CYC": 1362900
          }
        },
        "2": {
          "kokkosp_profile_region:compute": {
            "region_count": 1,
            "cycles": 6428190,
            "PAPI_TOT_INS": 12450890,
            "PAPI_TOT_CYC": 6389100
          }
        },
        "3": {
          "kokkosp_parallel_for:init_ab": {
            "region_count": 1,
            "cycles": 3180240,
            "PAPI_TOT_INS": 6014200,
            "PAPI_TOT_CYC": 3150400
          }
        },
        "4": {
          "kokkosp_parallel_reduce:dot_ab": {
            "region_count": 1,
            "cycles": 3120410,
            "PAPI_TOT_INS": 6412300,
            "PAPI_TOT_CYC": 3098100
          }
        }
      }
    }
  }
}
```

## Notes and Limitations

- `kp_papi_connector` requires PAPI 6.0 or newer for the high-level `PAPI_hl_*` API, and `CMAKE_PREFIX_PATH` (or `PAPI_INCLUDE_DIR` / `PAPI_LIBRARY`) must point to an installed PAPI prefix containing `include/papi.h` and `lib/libpapi.*` rather than an unbuilt source checkout. Note that `cmake/FindPAPI.cmake` extracts `PAPI_VERSION_STRING` from `papi.h`, but `find_package(PAPI REQUIRED)` in `CMakeLists.txt` does not currently enforce the `>= 6.0` version check at configure time.
- In `kokkosp_create_profile_section(const char* name, uint32_t* sec_id)`, the current implementation inserts `*sec_id` into `profile_section` without assigning a unique section ID to `*sec_id`. If the caller passes an uninitialized or zero-initialized `*sec_id` for multiple sections, subsequent sections will collide on the same ID.
- All `Kokkos::deep_copy` calls are recorded under a single region name (`"kokkosp_deep_copy"`), regardless of source or destination View names.
- `kp_papi_connector` does not define `get_event_set()`, so it is not included in the monolithic `libkokkostools` library when `KokkosTools_ENABLE_SINGLE=ON`.

## Source Location

The tool is defined under `profiling/papi-connector/` in the `kokkos-tools` tree. The implementation files are `profiling/papi-connector/kp_papi_connector.cpp` and `profiling/papi-connector/kp_papi_connector_domain.h`.
