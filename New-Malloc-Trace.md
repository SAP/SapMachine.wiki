# Why a new malloc trace is needed

The old malloc trace implementation depended on a glibc feature called malloc hooks. This feature was deprecated and is now removed from glibc versions >= 2.34. See this [Red Hat](https://developers.redhat.com/articles/2021/08/25/securing-malloc-glibc-why-malloc-hooks-had-go) blog for the reasoning behind the decision.

In order to keep providing a malloc trace, a new implementation was build. This uses a preloaded library, which intercepts all malloc related system calls from the C library.

The new implementation has the following benefits:

* support for Alpine linux and MacOSX in addition to glibc based linux systems
* the option to track the deallocation of memory, to get the 'live' memory
* the option to track only a fraction of the allocation calls to reduce overhead (both memory and CPU time)

