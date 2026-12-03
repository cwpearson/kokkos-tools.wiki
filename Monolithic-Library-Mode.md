When `kokkos-tools` is configured with `-DKokkosTools_ENABLE_SINGLE=ON` (enabled by default on Windows), CMake builds a monolithic `kokkostools` library (`libkokkostools.so`) and installs the header `kp_all.hpp`. Instead of relying on `dlopen` via `KOKKOS_TOOLS_LIBS`, an application can link against `KokkosTools::kokkostools`, look up a tool's `EventSet` by name using `KokkosTools::get_event_set(profiler_name, config_str)`, and register callbacks before `Kokkos::initialize()`:

```cpp
#include <Kokkos_Core.hpp>
#include "kp_all.hpp"

int main(int argc, char* argv[]) {
  auto eventSet = KokkosTools::get_event_set("kernel-timer", "");
  Kokkos::Tools::Experimental::set_callbacks(eventSet);
  Kokkos::initialize(argc, argv);
  // ...
  Kokkos::finalize();
}
```

Depending on platform and enabled CMake options, `KokkosTools::get_event_set` supports the following profiler names:

- Always available on non-Windows builds: `kernel-timer`, `memory-events`, `memory-usage`, `highwater-mark`, `chrome-tracing`, `space-time-stack`
- Enabled with `-DKokkosTools_ENABLE_MPI=ON`: `highwater-mark-mpi`
- Enabled with `-DKokkosTools_ENABLE_SYSTEMTAP=ON`: `systemtap-connector`
- Enabled with `-DKokkosTools_ENABLE_VARIORUM=ON`: `variorum`
- Enabled when `VTUNE_HOME` / `VTune_ROOT` is set: `vtune-connector`, `vtune-focused-connector`
- Enabled with `-DKokkosTools_ENABLE_CALIPER=ON`: `caliper`
- Enabled when Kokkos has CUDA enabled (`Kokkos_ENABLE_CUDA`): `nvtx-connector`, `nvtx-focused-connector`
- Enabled when Kokkos has HIP enabled (`Kokkos_ENABLE_HIP`): `roctx-connector`