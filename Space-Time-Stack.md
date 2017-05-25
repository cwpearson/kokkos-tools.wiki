This profiling tool attempts to be a nice all-in-one implementation, combining some of the features of other tools. As the beginning of the name implies, it prints information about both runtime and memory usage. As the end of the name implies, it tries to present information in a way that allows arbitrary nesting of regions as defined by `Kokkos::Profiling::pushRegion` and `Kokkos::Profiling::popRegion`.

## Compilation

Run `make` in the tool directory. The compiler is hardcoded to `mpicxx`, and the code makes use of MPI, although there is a `USE_MPI` macro such that if its definition is removed from the code, MPI will not be used.

## Output

The following is example output from this tool for a two-rank MPI job that heavily leverages Kokkos:

```
BEGIN KOKKOS PROFILING REPORT:
TOTAL TIME: 2.07634 seconds
TOP-DOWN TIME TREE:
<percent of total time> <percent MPI imbalance> <number of calls> <name> [type]
================== 
|-> 41.2% 47.2% 2000 N9SPARTA_NS12UpdateKokkosE [reduce]
|-> 8.7% 2.3% 2000 N9SPARTA_NS16CollideVSSKokkosE [reduce]
|-> 4.1% 1.8% 6007 N9SPARTA_NS14ParticleKokkosE [for]
|-> 0.8% 5.0% 2000 N9SPARTA_NS10CommKokkosE [for]
|-> 0.3% 38.3% 2000 ZN9SPARTA_NS17FixEmitFaceKokkos12perform_taskEvEUliE_ [for]
|-> 0.3% 5.0% 4002 N9SPARTA_NS8ExclScanIN6Kokkos6OpenMPEEE [scan]
|-> 0.3% 13.2% 4000 N9SPARTA_NS15IrregularKokkosE [for]

BOTTOM-UP TIME TREE:
<percent of total time> <percent MPI imbalance> <number of calls> <name> [type]
=================== 
|-> 41.2% 47.2% 2000 N9SPARTA_NS12UpdateKokkosE [reduce]
|-> 8.7% 2.3% 2000 N9SPARTA_NS16CollideVSSKokkosE [reduce]
|-> 4.1% 1.8% 6007 N9SPARTA_NS14ParticleKokkosE [for]
|-> 0.8% 5.0% 2000 N9SPARTA_NS10CommKokkosE [for]
|-> 0.3% 38.3% 2000 ZN9SPARTA_NS17FixEmitFaceKokkos12perform_taskEvEUliE_ [for]
|-> 0.3% 5.0% 4002 N9SPARTA_NS8ExclScanIN6Kokkos6OpenMPEEE [scan]
|-> 0.3% 13.2% 4000 N9SPARTA_NS15IrregularKokkosE [for]

MPI RANK WITH MAX MEMORY: 0
MAX BYTES ALLOCATED: 2669008
HOST ALLOCATIONS:
================ 
  63.8% particle:particles
  19.4% grid:csurfs
  3.0% particle:plist
  2.7% grid:cells
  2.5% surf:tris
  2.5% particle:mlist
  2.2% particle:plist
  1.2% grid:cinfo
  0.5% surf:pts
  0.3% normal
  0.3% vstream
  0.2% comm:sbuf
  0.1% collide:vremax
  0.1% collide:remain
  0.1% thermal/grid:vector_grid
  0.1% thermal/grid:tally
  0.1% Irregular:buf
  0.1% npqdim

END KOKKOS PROFILING REPORT.
```

The first two major blocks are runtime reports. Because this application does not yet use `Kokkos::Profiling::pushRegion`, the "bottom-up" and "top-down" stacks are identical. The first column is the percentage of the total runtime consumed by the kernel (this runtime is computed as the sum over MPI ranks). The second column is the imbalance across MPI ranks, defined as the maximum time consumed by the kernel in any MPI rank divided by the average time consumed by the kernel over all MPI ranks. The third column is the number of calls that were made to the kernel. The fourth column is the name of the kernel. Since this application did not specify explicit names for its kernels, the names are `typeid(functor).name()`. The fifth column is the type of the stack frame, which can be a `parallel_for`, a `parallel_reduce`, a `parallel_scan`, or a region.

The third major block is a snapshot of which Kokkos allocations existed at the time of high water mark memory consumption, in the MPI rank which had the highest high water mark memory consumption. The first column is the percentage of the high water mark memory which is consumed by this allocation, and the second column is the name given to it (via the `Kokkos::View` constructor). This tool only measures the memory consumed by Kokkos allocations.

The data processing all happens in memory, and the report is printed when `Kokkos::finalize` is called. The runtime overhead of profiling during application execution should be low, and likewise we try to keep memory consumption low by using a prefix tree data structure to accumulate the information. MPI communication is only done in the final post-processing called by `Kokkos::finalize`, never during application execution.