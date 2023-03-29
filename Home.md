# Kokkos Tools

Kokkos Tools provide a light weight set of profiling and debug utilities, which interface with instrumentation hooks built directly into the Kokkos runtime. Compared to 3rd party tools, these tools can provide much cleaner, context specific information: in particular, the tools allow kernel-centric analysis and they use labels provided to Kokkos objects (kernel launches and views).

Under most circumstances, the profiling hooks are compiled into Kokkos executables by default. That means the tools work for your existing Kokkos application programs, assuming that the version for the profiling hooks is compatible with the tools version. No recompilation or changes to your build procedures are required.

Note: `Kokkos_ENABLE_LIBDL` must be on to load profiling hooks dynamically. It should be on by default, however.

## General Usage

To use one of the tools, you have to compile it, which will generate a dynamic library. Before executing the Kokkos application, you then have to set the environment variable `KOKKOS_TOOLS_LIBS` to point to the dynamic libary e.g. in Bash:
```
export KOKKOS_TOOLS_LIBS=${HOME}/kokkos-tools/src/tools/memory-events/kp_memory_event.so
```

and then run your application normally, e.g., in Bash: 

```
myKokkosApp.exe;
```

Alternative to the environment variable, one can pass a parameterized flag to a Kokkos program executable `--kokkos-tools-library`, e.g., in Bash:
 
```
myApp.exe --kokkos-tools-library=${HOME}/kokkos-tools/src/tools/memory-events/kp_memory_event.so 
```

Many of the tools of Kokkos Tools will produce an output file which uses the hostname as well as the process id as part of the filename. 


## Explicit Instrumentation

One can explicitly add instrumentation to a library or an application. Currently, the only hooks intended for explicit programmer use are the region-related and section-related hooks. These use a push/pop model to mark coarser regions in your code.

```c++
void foo() {
   Kokkos::Profiling::pushRegion("foo");
   bar();
   stool();
   Kokkos::Profiling::popRegion();
}
```


## Tools

### Utilities

+ **[[KernelFilter|KernelFilter]]:**

    A tool which is used in conjunction with analysis tools, to restrict them to a subset of the application.

### Memory Analysis
+ **[[MemoryHighWater|MemoryHighWater]]:**

    Outputs high water mark of memory usage of the application.

+ **[[MemoryUsage|MemoryUsage]]:**

    Generates a per Memory Space timeline of memory utilization. 

+ **[[MemoryEvents|MemoryEvents]]:** 

    Tool to track memory events such as allocation and deallocation. It also provides the information of the MemoryUsage tool.

### Kernel Inspection
+ **[[SimpleKernelTimer|SimpleKernelTimer]]:**

    Captures Basic Timing information for Kernels.

+ **[[KernelLogger|KernelLogger]]:**

    Prints Kernel and Region events during runtime.

### 3rd Party Profiling Tool Hooks
+ **[[VTuneConnector|VTuneConnector]]:**
    
    Provides Kernel Names to VTune, so that analysis can be performed on a per kernel base.

+ **[[VTuneFocusedConnector|VTuneFocusedConnector]]:**
    
    Like VTuneConnector but turns profiling off outside of kernels. Should be used in conjunction with the KernelFilter tool. 

+ **[[Timemory|Timemory]]:**

    Modular connector for accumulating timing, memory usage, hardware counters, and other various metrics.
    Supports controlling VTune, CUDA profilers, and TAU + kernel name forwarding to VTune, NVTX, TAU,
    Caliper, and LIKWID.

    #####  If you need to write your own plug-in, this provides a straight-forward API to writing the plug-in.

    Defining a timemory component will enable your plug-in to output to stdout, text, and JSON, 
    accumulate statistics, and utilize various portable function calls for common needs w.r.t. timers,
    resource usage, etc.

* [nvtxConnector](https://github.com/kokkos/kokkos-tools/wiki/rocmConnector)

* [rocmConnector](https://github.com/kokkos/kokkos-tools/wiki/rocmConnector)

### Automated Tuning

* [Apex](https://github.com/kokkos/kokkos-tools/wiki/Apex): This is a tool for automated tuning of a large variety of programming models and languages. It is available as a submodule in the Kokkos Tools git repository. It has a hook for Kokkos and sophisticated mechanisms to tune parameters of Kokkos functions' parameters, e.g., the team size in a Kokkos parallel_for. See [Apex](https://github.com/UO-OACISS/apex) for more information.

### Automated Analysis
* [Caliper](https://github.com/kokkos/kokkos-tools/wiki/Caliper): This is a tool for automated tuning of a large variety of programming models and languages. It is available as a git submodule in the Kokkos Tools git repository. It has a hook for Kokkos and sophisticated mechanisms to tune parameters of Kokkos functions' parameters. See [Caliper](https://software.llnl.gov/Caliper/) for more information. 


### Profile Data Sampling 

* [Sampler for LDMS](https://github.com/kokkos/kokkos-tools/wiki/LDMSSampler): This is a tool for sampling of data from the Lightweight Data Monitoring System developed at Sandia National Laboratories. It is a Kokkos Tools connector that invokes functions of LDMS to extract profiling data samples from a Kokkos application program. 
    
 
# Contributing 

The Kokkos Tools developers welcome contributions from developers and users of Kokkos alike. We welcome contributions, particularly in the form of:

1. developing and improving on existing tools in the set of Kokkos Tools (each tool is a connector) 
2. create and contribute a new tool (connector) to add to the set of tools 
3. Improving documentation 
4. Providing success stories (and failures) with your experiences with Kokkos Tools 

The Kokkos Tools developers have come up with certain guidelines and tips for contributing, which are especially pertinent to items 1 and 2.  

## Overview 

### Providing Feedback 

A simple way to contribute is to tell the problems with the software. You can do this into ways (trying them in order): 

1. Send a message on the slack channel 'general' in the workspace kokkosteam.slack.com to discuss the problem you are having or have noticed and seeing what can be done to fix this. 
2. Put up a GitHub issue at Kokkos Tools repo in the Issues tab: GitHub.com/https://github.com/kokkos/kokkos-tools/issues/ if the problem can't be fixed through troubleshooting and it is a bug or enhancement needed. 

Please make sure that each Github defines a single self-contained problem. For example, if you find that a Kokkos Tool is missing key profile information like memory high water mark and that the memory usage and high water mark needs to be printed in GB rather than MB: create one GitHub Issue for including the memory high water mark in the tool and another GitHub Issue  to be print in GB rather than MB. 

For 

### Submitting a PR 

Each Github Issue should eventually have a PR associated with it. When submitting a PR, explain the problem you are solving and your approach to it, with the text 'Fixes PR #42' if the Kokkos Tools PR is #42. 

We use standard git and GitHub features, and encourage one to review knowledge of git and GitHub if one hasn't done so. In particular, we suggest reviewing the following: 
* branching 
* committing
* merging 
* cherry-picking
* contributing to an existing PR
* rewriting history through `git rebase` or `git reset`
* reading status through: `git status`, `git log`, and `git diff` 

*Important*: A PR to the Kokkos tools repo is always against the `develop` branch.

Each PR needs at least one reviewer (and in some cases two) from the Kokkos Tools developers team for it to be merged. (This process of reviewing and finally approving can take on the order of weeks, but the developers will  your PR assigned to reviewers within a 2-3 days and start reviewing it by then). 

### Continuous Integration / Development 

The Kokkos Tools repository uses CI/CD processes to ensure software stability, robustness and integration within the Kokkos ecosystem. 

### Code Formatting 

The Kokkos Tools development uses clang-format-8 for code formatting as part of its CI. In your connector, you should have a file .clang-format. You should also run clang-format-8 on your local machine before submitting a PR in order for the CI checks to pass. 

## Build Systems 

The Kokkos Tools set uses cmake or Makefiles to configure and build Kokkos Tools. The Kokkos Tools is looking into spack packaging but it is not supported at this time. Please include a Makefile in your Kokkos Tools connector that you develop. 





SAND2017-3786 W