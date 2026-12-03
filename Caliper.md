> [!WARNING]
> The following documentation is for an external integration and is provided on a best-effort basis.

## Purpose

[Caliper](https://software.llnl.gov/Caliper/) is an external performance-analysis and instrumentation library developed at Lawrence Livermore National Laboratory. Caliper provides built-in support for the Kokkos profiling interface, allowing Kokkos kernel, region, and memory events to be routed directly into Caliper's measurement and reporting services.

## Build

Build and install Caliper from the [LLNL/Caliper repository](https://github.com/LLNL/Caliper) with Kokkos support enabled (`-DWITH_KOKKOS=ON`):

```bash
cmake -S /path/to/Caliper -B caliper-build -DWITH_KOKKOS=ON
cmake --build caliper-build --parallel
```

This produces the Caliper shared library (`libcaliper.so` on Linux or `libcaliper.dylib` on macOS), which directly exports the Kokkos profiling hooks.

If you are building the monolithic `kokkostools` single-library interface in `kokkos-tools`, you can link an existing Caliper installation into `kokkostools` by passing `-DKokkosTools_ENABLE_CALIPER=ON`:

```bash
cmake -S . -B build \
  -DKokkosTools_ENABLE_SINGLE=ON \
  -DKokkosTools_ENABLE_CALIPER=ON \
  -Dcaliper_DIR=/path/to/caliper-install/share/cmake/caliper
cmake --build build --parallel --target kokkostools
```

Note that `KokkosTools_ENABLE_CALIPER=ON` requires an already-installed Caliper package discoverable by `find_package(caliper)` and fails at configure time if Caliper is not found; building Caliper as a Git submodule is not supported.

## Use

Load the Caliper shared library with `KOKKOS_TOOLS_LIBS` (or `--kokkos-tools-libs`) and configure Caliper services through `CALI_CONFIG`:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/caliper-install/lib64/libcaliper.so
export CALI_CONFIG="runtime-report(profile.kokkos)"
./application
```

For MPI applications, combine `profile.kokkos` with Caliper's MPI profiling configuration:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/caliper-install/lib64/libcaliper.so
export CALI_CONFIG="runtime-report(profile.mpi,profile.kokkos)"
mpirun -np 4 ./application
```

When using the monolithic `kokkostools` library programmatically (`KokkosTools_ENABLE_SINGLE=ON` and `KokkosTools_ENABLE_CALIPER=ON`), request the `"caliper"` event set and pass the Caliper configuration string as the second argument:

```cpp
auto eventSet = KokkosTools::get_event_set("caliper", "runtime-report(profile.kokkos)");
Kokkos::Tools::Experimental::set_callbacks(eventSet);
```

## Notes and Limitations

- Do not clone `kokkos-tools` expecting a Caliper submodule under `tpls/`; Caliper must be installed separately.
- Use `KOKKOS_TOOLS_LIBS` (or `--kokkos-tools-libs`) rather than the deprecated `KOKKOS_PROFILE_LIBRARY` environment variable.
- Refer to the [Caliper documentation](https://software.llnl.gov/Caliper/) for available Caliper services, output formats, and `CALI_CONFIG` recipes.
