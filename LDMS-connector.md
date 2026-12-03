> [!WARNING]
> The following documentation is for an external integration and is provided on a best-effort basis.

## Summary

The Lightweight Distributed Metric Service (LDMS) is a low-overhead system-monitoring framework developed at Sandia National Laboratories and deployed across HPC systems to collect node- and job-level telemetry.

Because system-wide monitoring can generate tens of terabytes of data per day, an LDMS Kokkos connector is intended to be paired with [KernelSampler](KernelSampler) (`libkp_kokkos_sampler.so`) so that only sampled Kokkos kernel invocations emit telemetry messages to LDMS.

## External Resources

* OVIS / LDMS repository: <https://github.com/ovis-hpc/ovis>
* LDMS documentation and quickstart guide: <https://ovis-hpcreadthedocs.readthedocs.io/en/latest/>
* Grafana visualization documentation: <https://ovis-hpcreadthedocs.readthedocs.io/en/latest/grafanapanel.html>

## Sampler and Connector Environment Variables

When using an external LDMS Kokkos connector behind `libkp_kokkos_sampler.so`:

```bash
export KOKKOS_TOOLS_SAMPLER_SKIP=4
export KOKKOS_TOOLS_SAMPLER_PROB=20.6
export KOKKOS_LDMS_VERBOSE=0
```

* `KOKKOS_TOOLS_SAMPLER_PROB` / `KOKKOS_TOOLS_SAMPLER_SKIP`: configure the `kokkos-sampler` utility (`KOKKOS_TOOLS_SAMPLER_PROB` takes precedence over `KOKKOS_TOOLS_SAMPLER_SKIP` if both are set; see [KernelSampler](KernelSampler) for current sampler defaults).
* `KOKKOS_LDMS_VERBOSE`: when set to a non-zero integer in the external LDMS connector, logs Kokkos messages sent to LDMS to an output file.

## Storage of Sampled Data
All collected data by LDMS are stored in the built storage system (DSOS) provided in the LDMS setup tutorials above. 

## Visualization of Sampled Data

Data can be visualized using Grafana. Information about setting up and using Grafana can be found here: https://ovis-hpcreadthedocs.readthedocs.io/en/latest/grafanapanel.html. 
