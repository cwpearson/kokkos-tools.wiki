> [!WARNING]
> The following documentation is for an external integration and is provided on a best-effort basis.

Kokkos profiling support is built directly into the upstream [timemory](https://github.com/NERSC/timemory) library.

[timemory](https://github.com/NERSC/timemory) is a modular performance measurement and analysis library supporting:

- **Timing**: wall-clock, CPU-clock, thread CPU-clock, CPU utilization, and more
- **Memory**: peak resident set size, page resident set size
- **Resource Usage**: page faults, bytes read/written, context switches
- **Hardware Counters**: PAPI for CPUs, CUPTI for NVIDIA GPUs
- **Roofline Performance Model**: CPU (via PAPI) and NVIDIA GPU (via CUPTI)
- **Third-Party Instrumentation Forwarding**: TAU, NVTX, LIKWID, VTune, Caliper, and gperftools

## Documentation

For instructions on building and using timemory's built-in Kokkos connector, see the upstream timemory documentation:
<https://timemory.readthedocs.io/en/develop/tools/kokkos-connector/README.html>
