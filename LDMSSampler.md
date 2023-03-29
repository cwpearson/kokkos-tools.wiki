
# Summary 
  The LDMS Sampler is a tool for sampling of data from the Lightweight Data Monitoring System developed at Sandia National Laboratories. It is a connector that invokes functions of LDMS to extract profiling data samples from a Kokkos application program.

# Key Features of the Sampler 
    * The LDMS sampler allows for plugins from other data collection mechanisms. 
    * Collected LDMS data is already on node, and queryable, with little to no overhead.

# Getting Started 
  * LDMS can be cloned and installed here: https://github.com/ovis-hpc/ovis
  * Information and Quickstart guide can be found here: https://ovis-hpcreadthedocs.readthedocs.io/en/latest/

# Configuring the Sampler 
  * The following environment variables can be adjusted by users in their run scripts:
    ```
      export KOKKOS_SAMPLER_RATE=101
      export KOKKOS_LDMS_VERBOSE=0 
    ```
  * The tool's environment variable `KOKKOS_SAMPLER_RATE` sets the sampling rate of kernel function calls. The default is set to 1%. 
  * The tool's environment variable `KOKKOS_LDMS_VERBOSE` prints all Kokkos messages that are sent to LDMS to an output file when set to a non-zero integer. 

# Storage of Sampled Data
All collected data by LDMS are stored in the built storage system (DSOS) provided in the LDMS setup tutorials above. 

# Visualization of Sampled Data

Data can be visualized using Grafana. Information about setting up and using Grafana can be found here: https://ovis-hpcreadthedocs.readthedocs.io/en/latest/grafanapanel.html 