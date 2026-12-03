## Purpose

Memory High Water Mark is a lightweight profiling tool that reports the host process high-water-mark resident set size (maximum RSS)—the peak system RAM consumed by the process at any point during execution—when `Kokkos::finalize()` is called.

Two libraries are available: `kp_hwm` for single-process runs (or independent per-process reporting), and `kp_hwm_mpi` for MPI applications, which reduces each rank's high-water mark across `MPI_COMM_WORLD` and prints the maximum, minimum, and average values on rank 0.

## Build

Build the standard non-MPI tool target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_hwm
```

This produces the profiling shared library `libkp_hwm.so` (or `libkp_hwm.dylib` on macOS).

To build the MPI-enabled variant as well, enable `KokkosTools_ENABLE_MPI`:

```bash
cmake -S . -B build -DKokkosTools_ENABLE_MPI=ON
cmake --build build --parallel --target kp_hwm kp_hwm_mpi
```

This additionally produces `libkp_hwm_mpi.so` (or `libkp_hwm_mpi.dylib` on macOS), linked against `MPI::MPI_CXX`. No separate post-processing executables are built or required.

Optional monolithic build mode is controlled by `KokkosTools_ENABLE_SINGLE`. In that mode, the profiler names are `highwater-mark` and (when built with `KokkosTools_ENABLE_MPI=ON`) `highwater-mark-mpi`.

## Use

For a single-process run, load `libkp_hwm.so` with `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_hwm.so
./application
```

Or with the Kokkos command-line option:

```bash
./application --kokkos-tools-libs={PATH_TO_TOOL_DIRECTORY}/libkp_hwm.so
```

For an MPI application where `MPI_Init` is called before `Kokkos::initialize` and `Kokkos::finalize` is called before `MPI_Finalize`, load `libkp_hwm_mpi.so`:

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_hwm_mpi.so
mpirun -np 2 ./application
```

Both libraries register only `kokkosp_init_library` and `kokkosp_finalize_library` callbacks, adding no runtime overhead during kernel execution or memory allocation. Neither library writes output files; all output is printed to `stdout`:

- `libkp_hwm.so` prints an initialization banner at `Kokkos::initialize()` and the process's `ru_maxrss` value (from `getrusage(RUSAGE_SELF, ...)`) in kB at `Kokkos::finalize()` on every process.
- `libkp_hwm_mpi.so` verifies that MPI is initialized at `Kokkos::initialize()`, prints the initialization banner on rank 0 of `MPI_COMM_WORLD`, performs `MPI_Reduce` (`MPI_MAX`, `MPI_MIN`, and `MPI_SUM`) over `MPI_COMM_WORLD` at `Kokkos::finalize()`, and prints the overall maximum along with `Max`, `Min`, and `Ave` in kB on rank 0.

## Example Output

### Single-process (`libkp_hwm.so`)

Consider the following program, which allocates host views inside a loop so that up to three 800 MB views (`a`, `b`, and `c`) are live simultaneously:

```cpp
#include <Kokkos_Core.hpp>
#include <cstdio>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    int N = 100000000;
    using HostExecSpace = Kokkos::DefaultHostExecutionSpace;

    Kokkos::View<double*, Kokkos::HostSpace> c("C", N);
    for (int i = 0; i < 5; i++) {
      Kokkos::View<double*, Kokkos::HostSpace> a("A", N);
      Kokkos::View<double*, Kokkos::HostSpace> b("B", N);

      Kokkos::parallel_for(
          "Init", Kokkos::RangePolicy<HostExecSpace>(0, N),
          KOKKOS_LAMBDA(const int j) {
            a(j) = 1.0 * j;
            b(j) = 1.5 * j;
          });

      Kokkos::parallel_for(
          "Accumulate", Kokkos::RangePolicy<HostExecSpace>(0, N),
          KOKKOS_LAMBDA(const int j) {
            c(j) += a(j) + b(j);
          });
    }

    double dot = 0.0;
    Kokkos::parallel_reduce(
        "Dot", Kokkos::RangePolicy<HostExecSpace>(0, N),
        KOKKOS_LAMBDA(const int j, double& lsum) { lsum += c(j) * c(j); }, dot);

    printf("Result: %lf\n", dot);
  }
  Kokkos::finalize();
}
```

Running this program with `libkp_hwm.so` loaded produces the following output on `stdout` (exact RSS values will vary by system):

```text
KokkosP: High Water Mark Library Initialized (sequence is 0, version: 20261022)
Result: 52083332552083613289545728.000000

KokkosP: Finalization of profiling library.
KokkosP: High water mark memory consumption: 2480316 kB
```

### MPI (`libkp_hwm_mpi.so`)

Consider an MPI + Kokkos program where each rank allocates a host view scaled by `rank + 1`:

```cpp
#include <Kokkos_Core.hpp>
#include <mpi.h>

int main(int argc, char* argv[]) {
  MPI_Init(&argc, &argv);
  Kokkos::initialize(argc, argv);
  {
    int rank = 0;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    int N = 10000000 * (rank + 1);

    Kokkos::View<double*, Kokkos::HostSpace> a("A", N);
    Kokkos::parallel_for(
        "Init", Kokkos::RangePolicy<Kokkos::DefaultHostExecutionSpace>(0, N),
        KOKKOS_LAMBDA(const int i) { a(i) = 1.0 * i; });
  }
  Kokkos::finalize();
  MPI_Finalize();
}
```

Running with two MPI ranks and `libkp_hwm_mpi.so` loaded produces the aggregated summary on rank 0:

```text
KokkosP: High Water Mark Library Initialized (sequence is 0, version: 20261022)

KokkosP: Finalization of profiling library.
KokkosP: High water mark memory consumption: 302704 kB
  Max: 302704, Min: 225040, Ave: 263872 kB
```

## Notes and Limitations

- Both tools query `getrusage(RUSAGE_SELF, ...)`, which reports the operating system's host resident set size (RSS) for the process. It includes non-Kokkos host allocations and runtime library overhead, and it does not measure discrete GPU device memory (such as `CudaSpace` or `HIPSpace` allocations).
- `kp_hwm_mpi` requires MPI to be initialized before `Kokkos::initialize()`. If `MPI_Initialized` returns false during tool initialization, `kp_hwm_mpi` prints `KokkosP: you must initialize MPI first!` and calls `exit(-1)`.
- `kp_hwm_mpi` performs collective `MPI_Reduce` calls during `Kokkos::finalize()`, so `Kokkos::finalize()` must be called collectively across `MPI_COMM_WORLD` before `MPI_Finalize()`.
- On macOS (`__APPLE__` / `__MACH__`), where `getrusage` reports `ru_maxrss` in bytes rather than kilobytes, the current implementation multiplies `ru_maxrss` by 1024 instead of dividing by 1024, causing the printed `kB` value to be inflated on macOS.

## Source Location

The non-MPI tool is defined under `profiling/memory-hwm/` (`profiling/memory-hwm/kp_hwm.cpp`), and the MPI variant is defined under `profiling/memory-hwm-mpi/` (`profiling/memory-hwm-mpi/kp_hwm_mpi.cpp`) in the `kokkos-tools` tree.
