> [!WARNING]
> The following documentation is for an external integration and is provided on a best-effort basis.

## Purpose

[APEX (Autonomic Performance Environment for eXascale)](https://uo-oaciss.github.io/apex/) is an external performance measurement and runtime autotuning framework developed at the University of Oregon. 
They maintain documentation here: https://github.com/UO-OACISS/apex/wiki/Using-APEX-with-Kokkos.

APEX implements the Kokkos profiling and autotuning callbacks, enabling runtime performance introspection and automated search (including Active Harmony integration) for tunable Kokkos and application parameters such as team size, vector length, and MDRange tile sizes.

In `kokkos-tools`, CMake can either discover an existing APEX installation via `find_package(Apex)` or build APEX from the `tpls/apex` Git submodule when `-DKokkosTools_ENABLE_APEX=ON` is specified.

## Build

Enable APEX in the `kokkos-tools` CMake configuration with `-DKokkosTools_ENABLE_APEX=ON`:

```bash
cmake -S . -B build \
  -DKokkos_ROOT=/path/to/kokkos-install \
  -DKokkosTools_ENABLE_APEX=ON
cmake --build build --parallel
```

When `KokkosTools_ENABLE_APEX=ON` is set, top-level CMake performs the following steps:

1. Searches for an existing APEX package via `find_package(Apex QUIET)`. If found, CMake uses the installed package at `${Apex_DIR}` and appends `apex` to `SINGLELIB_PROFILERS`.
2. If an installed APEX package is not found, CMake falls back to building the `tpls/apex` Git submodule (`add_git_submodule(tpls/apex)`) and automatically configures APEX build options based on the detected `KokkosTools` and `Kokkos` configuration:
   - `APEX_WITH_BFD=TRUE` and `APEX_BUILD_BFD=TRUE` (Binutils support)
   - `APEX_WITH_PLUGINS=TRUE`, `APEX_WITH_ACTIVEHARMONY=TRUE`, and `APEX_BUILD_ACTIVEHARMONY=TRUE` (Active Harmony autotuning support)
   - `APEX_WITH_MPI=${KokkosTools_ENABLE_MPI}`
   - `APEX_WITH_CUDA=TRUE` if `Kokkos_DEVICES` includes `CUDA`
   - `APEX_WITH_HIP=TRUE` if `Kokkos_DEVICES` includes `HIP`
   - `APEX_WITH_LEVEL0=TRUE` if `Kokkos_DEVICES` includes `SYCL`
   - `APEX_WITH_OMPT=TRUE` if `Kokkos_DEVICES` includes `OPENMP` and the compiler is not GNU

To use Kokkos's runtime autotuning hooks with APEX, Kokkos itself should be configured with `-DKokkos_ENABLE_TUNING=ON`.

## Use

When using an APEX installation built with Kokkos support, load `libapex.so` (or use `apex_exec`) via `KOKKOS_TOOLS_LIBS` and enable desired APEX output or tuning options:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/apex/lib/libapex.so
export APEX_SCREEN_OUTPUT=1
export APEX_KOKKOS_TUNING=1
./application --kokkos-tune-internals
```

Key runtime flags and environment variables:

- `--kokkos-tune-internals` (or `KOKKOS_TUNE_INTERNALS=1`): instructs Kokkos (when built with `Kokkos_ENABLE_TUNING=ON`) to expose internal execution policy parameters (such as `TeamPolicy` team size/vector length, `MDRangePolicy` tile sizes, and `RangePolicy` occupancy) to the loaded tuning tool
- `APEX_SCREEN_OUTPUT=1`: prints an APEX timing and counter summary at application exit
- `APEX_KOKKOS_TUNING=1`: enables APEX's Kokkos autotuning policy

For full details on APEX environment variables, Active Harmony search strategies, and custom tuning policies, see the upstream documentation at <https://uo-oaciss.github.io/apex/> and <https://github.com/UO-OACISS/apex/wiki/Using-APEX-with-Kokkos>.

## Notes and Limitations

- Building `tpls/apex` from the submodule requires initializing the submodule (`git submodule update --init tpls/apex`) and network or local access for any external dependencies fetched by APEX (such as Binutils or Active Harmony) when they are not pre-installed.
- Runtime autotuning callbacks are only looked up and invoked by Kokkos when Kokkos was built with `-DKokkos_ENABLE_TUNING=ON`.

## Source Location

APEX build integration in `kokkos-tools` is defined in the top-level `CMakeLists.txt` (`KokkosTools_ENABLE_APEX`, lines 241–276) and the submodule entry `tpls/apex`.
