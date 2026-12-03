> **Note:** Score-P support for Kokkos is an **external integration** provided by the [Score-P](https://www.vi-hps.org/projects/score-p/) measurement infrastructure rather than an in-tree `kokkos-tools` library target.

Score-P is a performance measurement infrastructure for parallel applications that supports profiling and event tracing across MPI, OpenMP, CUDA, HIP, and Kokkos. Score-P implements the Kokkos profiling callbacks (such as `Kokkos::parallel_for`, `Kokkos::parallel_reduce`, `Kokkos::parallel_scan`, regions, and memory events) directly within Score-P's measurement libraries.

## Online Resources

* Score-P documentation (including Kokkos measurement support): <https://perftools.pages.jsc.fz-juelich.de/cicd/scorep/tags/latest/html/measurement.html>
* OLCF Kokkos Tools and Score-P tutorial slides: <https://www.olcf.ornl.gov/wp-content/uploads/2021/06/ToolsTutorialOLCF.pptx.pdf>
