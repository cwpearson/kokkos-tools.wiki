## Purpose

Variorum Connector (`variorum-connector`) integrates Kokkos kernel profiling callbacks with Lawrence Livermore National Laboratory's [Variorum](https://github.com/LLNL/variorum) library to estimate per-kernel GPU energy consumption.

On the begin and end callbacks of `parallel_for`, `parallel_reduce`, and `parallel_scan` kernels, the connector queries Variorum's JSON power interface (`variorum_get_power_json`), extracts the timestamp and GPU power draw for the kernel's device ID, and appends a per-kernel energy estimate (in Joules) to a text file.

## Build

Building `kp_variorum_connector` requires an installed Variorum package (which also provides the Jansson JSON library headers and targets).

Configure CMake with `-DKokkosTools_ENABLE_VARIORUM=ON` and specify the Variorum installation prefix via `-DVariorum_ROOT=<path>` (or the `VARIORUM_ROOT` environment variable, where `<Variorum_ROOT>/lib/cmake` contains the Variorum CMake package configuration):

```bash
cmake -S . -B build \
  -DKokkosTools_ENABLE_VARIORUM=ON \
  -DVariorum_ROOT=${VARIORUM_INSTALL_PREFIX}
cmake --build build --parallel --target kp_variorum_connector
```

This produces the shared library `libkp_variorum_connector.so` (located under `build/profiling/variorum-connector/libkp_variorum_connector.so` in the build tree, or `${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_variorum_connector.so` when installed).

If `KokkosTools_ENABLE_MPI=ON` is also enabled at configure time, `kp_variorum_connector` is linked against `MPI::MPI_CXX`. When `KokkosTools_ENABLE_SINGLE=ON` is enabled, this connector is also compiled into the monolithic `libkokkostools` library under the profiler name `variorum`.

## Use

Load the library via `KOKKOS_TOOLS_LIBS` (or `--kokkos-tools-libs`) and optionally set `KOKKOS_TOOLS_VARIORUM_OUTPUT_FILE` to control the output file path:

```bash
export LD_LIBRARY_PATH=${VARIORUM_INSTALL_PREFIX}/lib:${LD_LIBRARY_PATH}
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_variorum_connector.so
export KOKKOS_TOOLS_VARIORUM_OUTPUT_FILE=variorum_energy.txt
./application
```

### Environment Variables

- `KOKKOS_TOOLS_VARIORUM_OUTPUT_FILE`: path to the output text file created (or truncated if it already exists) during `kokkosp_init_library`. If `KOKKOS_TOOLS_VARIORUM_OUTPUT_FILE` is not set, the connector prints a message to `stderr`:
  ```text
  Couldn't parse KOKKOS_TOOLS_VARIORUM_OUTPUT_FILE environment variable! Printing to variorumoutput.txt
  ```
  and writes to `variorumoutput.txt` in the current working directory.

### Recorded Callbacks and Output Format

The connector implements callbacks for:

- `kokkosp_init_library`: initializes (or truncates) the output file specified by `KOKKOS_TOOLS_VARIORUM_OUTPUT_FILE` (or `variorumoutput.txt`).
- `parallel_for` (`kokkosp_begin_parallel_for` / `kokkosp_end_parallel_for`)
- `parallel_reduce` (`kokkosp_begin_parallel_reduce` / `kokkosp_end_parallel_reduce`)
- `parallel_scan` (`kokkosp_begin_parallel_scan` / `kokkosp_end_parallel_scan`)

At kernel begin, the connector decodes the Kokkos `devID` via `Kokkos::Tools::Experimental::identifier_from_devid(devID)` into `device_type`, `device_id`, and `instance_id`, and calls `variorum_get_power_json(&s)` to record the initial timestamp (`timestamp`) and GPU power (`power_gpu_watts["GPU_<device_id>"]` under `socket_0`). At kernel end, it calls `variorum_get_power_json(&s)` a second time, computes:

```text
average_power = int(power_end + power_start)
energy = (average_power / 2) * ((time_end - time_start) * 0.001)
```

and appends one line per kernel execution to the output file:

```text
name: "<kernel_name>", Device ID: <device_id>, Instance ID: <instance_id>, DeviceType: <device_type>, Energy Estimate: <energy> J
```

## Example Output

Consider the following Kokkos program:

```cpp
#include <Kokkos_Core.hpp>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    const int N = 10000000;
    Kokkos::View<double*> a("A", N);
    Kokkos::View<double*> b("B", N);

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
  }
  Kokkos::finalize();
  return 0;
}
```

When run on a system with Variorum GPU power monitoring support:

```bash
export KOKKOS_TOOLS_LIBS=${KOKKOS_TOOLS_INSTALL_PREFIX}/lib/libkp_variorum_connector.so
export KOKKOS_TOOLS_VARIORUM_OUTPUT_FILE=variorumoutput.txt
./application
```

`variorumoutput.txt` contains lines of the form:

```text
name: "Kokkos::View::initialization [A] via memset", Device ID: 0, Instance ID: 1, DeviceType: CUDA, Energy Estimate: 0.142 J
name: "Kokkos::View::initialization [B] via memset", Device ID: 0, Instance ID: 1, DeviceType: CUDA, Energy Estimate: 0.138 J
name: "init_ab", Device ID: 0, Instance ID: 1, DeviceType: CUDA, Energy Estimate: 1.845 J
name: "dot_ab", Device ID: 0, Instance ID: 1, DeviceType: CUDA, Energy Estimate: 1.120 J
```

## Notes and Limitations

- The current implementation in `profiling/variorum-connector/variorum-connector.cpp` queries `variorum_get_power_json` and looks specifically for GPU power keys (`power_gpu_watts` and `GPU_<device_id>`) and `timestamp` under `socket_0`. It assumes all GPUs reside under `socket_0` and does not compute CPU package or DRAM energy estimates.
- The legacy environment variables documented in the older in-repository `profiling/variorum-connector/README.md` (`VARIORUM_USING_MPI`, `RANKED_OUTPUT`, `KOKKOS_VARIORUM_FUNC_TYPE`, `VERBOSE`, and `VARIORUM_OUTPUT_PATH`) are **not** used by the current implementation. Only `KOKKOS_TOOLS_VARIORUM_OUTPUT_FILE` is read.
- `variorum_call()` does not free the JSON string `s` allocated by `variorum_get_power_json(&s)` or call `json_decref(root)`, which leaks the JSON buffer on each callback invocation.
- In `variorum_call()`, `average_power` is stored in an `int` (`int average_power = global_power[1] + global_power[0];`) and divided using integer division (`average_power / 2`) before multiplying by `(global_time[1] - global_time[0]) * .001`.
- If `global_power[0]` or `global_power[1]` is `0` (for example, if `GPU_<device_id>` is missing from `power_gpu_watts`), no output line is written and the state arrays are not reset cleanly.

## Source Location

The tool is defined under `profiling/variorum-connector/` in the `kokkos-tools` tree. The primary implementation file is `profiling/variorum-connector/variorum-connector.cpp`, and its CMake package discovery logic is in `cmake/configure_variorum.cmake`.
