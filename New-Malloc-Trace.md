# Quickstart Guide

The new malloc trace allows to track all native memory allocations (apart from mmap calls) in the JVM process. To be able to use the trace, the VM has to be started with the `-XX:+UseMallocHooks` flag. Then the malloc trace can be enabled via the folliwing `jcmd` (`<pid>` is the process id of the VM process):

`jcmd <pid> MallocTrace.enable`

Now every call to `malloc`, `calloc` and so on is intercepted and a stack trace is taken. To view current statistic about the tracked allocations, the following `jcmd` can be used:

`jcmd <pid> MallocTrace.dump`

This returns the 10 stacks with the biggest total allocation size. To get more than the top 10 stacks, the '-max-entries' option can be used:

`jcmd <pid> MallocTrace.dump -max-entries=50`

The malloc trace can be disabled via:

`jcmd <pid> MallocTrace.disable`

If you only want to the the memory currently still in use, you must enable the malloc trace with the `-track-free` flag. Note that this uses more additional memory and costs some additional performance.

To get a list of all the options the jcmds supports, use

`jcmd help MallocTrace.enable`.

`jcmd help MallocTrace.dump`.



# Why a new malloc trace is needed

The old malloc trace implementation depended on a glibc feature called malloc hooks. This feature was deprecated and is now removed from glibc versions >= 2.34. See this [Red Hat](https://developers.redhat.com/articles/2021/08/25/securing-malloc-glibc-why-malloc-hooks-had-go) blog for the reasoning behind the decision.

In order to keep providing a malloc trace, a new implementation was build. This uses a preloaded library, which intercepts all malloc related system calls from the C library.

The new implementation has the following benefits:

* support for Alpine linux and MacOSX in addition to glibc based linux systems
* the option to track the deallocation of memory, to get the 'live' memory
* the option to track only a fraction of the allocation calls to reduce overhead (both memory and CPU time)

# How to enable the trace
The trace needs a library called `libmallochooks` to be preloaded at the start of the VM. This is usually done by the VM itself via the `-XX:+UseMallocHooks` flag. There are scenarios when this doesn't work. For example when the VM is not launched via `java`, but loading `libjvm.so` in a launcher. In this case the launcher has to be started with the following environment variable set:
* For Linux: `LD_PRELOAD=<path-to-vm>/lib/libmallochooks.so`
* For MacOSX: `DYLD_INSERT_LIBRARIES=<path-to-vm>/lib/libmallochooks.dylib`

A VM started with `-XX:+UseMallocHooks` can then be instructed to start a malloc trace with the `jcmd <pid> MallocTrace.enable`. This command support several options:
* `-stack-depth`: This is the maximum stack length to store when tracking an allocation. 
* `-use-backtrace`: If this flag is supplied, the stack walking is done via the `backtrace` method of the glibc, if available. On MacOSX and Alpine linux the VM tries to load `libunwind` instead, for the same functionality. If neither could be found, the fallback build-in method to walk the stack is used. Using the fallback is usually faster, but might lead to stack traces with less accurate information.
* `-only-nth`: If given, not every allocation is tracked. For example `-only-nth=3` would lead to only every third allocation to be tracked. This leads to a smaller memory footprint and performance overhead. Note that the sampling is done somewhat randomly.
* `-force`: Normally the enable command fails if the trace is already enabled. Using `-force` disables and the enables the trace in this case.
* `-track-free`: If given, not only the allocation calls like `malloc` or `calloc` are tracked, but freeing the memory is tracked too. This means the result contains on the memory allocation still used. Note that this features consumes significantly more memory.
* `-detailed-stats`: If given some internal statistics about the memory use and performance overhead of the trace is sampled and can later be retrieved via the `MallocTrace.dump` command. Note that this decreases the performance of the trace slightly.
