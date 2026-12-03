# Submitting an Issue for Kokkos Tools (Identifying a Problem)

A simple way to contribute is to tell the problems with this software. You can do this into ways (trying them in order): 

1. Send a message on the slack channel 'general' in the workspace https://kokkosteam.slack.com to discuss the problem you are having or have noticed and seeing what can be done to fix this. 
2. Put up a GitHub issue at Kokkos Tools repo in the Issues tab via /https://github.com/kokkos/kokkos-tools/issues/ if the problem can't be fixed through troubleshooting and it is a bug or enhancement needed. 

Please make sure that each Github defines a single self-contained problem. For example, if you find that a Kokkos Tool is missing key profile information like memory high water mark and that the memory usage and high water mark needs to be printed in GB rather than MB: create one GitHub Issue for including the memory high water mark in the tool and another GitHub Issue to print the memory measurements in Gigabytes (GB) instead of Megabytes (MB).

# Submitting or Contributing to a PR to Kokkos Tools (Fixing the Problem)

Guidance for opening and contributing to pull requests is documented on the dedicated wiki page [Submitting a Pull Request](https://github.com/kokkos/kokkos-tools/wiki/Submitting-a-Pull-Request).

## Building your own Tool

Please include a Makefile in your Kokkos Tools connector that you develop, and modify the CMakeLists.txt file to build your connector. In your connector, you should have a file .clang-format, in addition to checking that your connector works. If you have a question on which subdirectory the tool should go, (debugging, profiling, or common) please reach out to crtrott@sandia.gov, or include a comment/question in your PR on it. 
