Handling of `ExitOnOutOfMemoryError`, `CrashOnOutOfMemoryError` and `HeapDumpOnOutOfMemoryError` differs slightly from upstream OpenJDK:

1) These switches also work for OOMs thrown due to thread resource exhaustion (when a thread could not be started due to hitting system limits). This differs from upstream OpenJDK, where these switches only work for Heap and Metaspace exhaustion.

2) `ExitOnOutOfMemoryError` will:
  - write a stack dump of the throwing java thread to stdout
  - terminate the VM

3) `CrashOnOutOfMemoryError` will:
  - write a stack dump of the throwing java thread to stdout
  - generate an error report (hs_err file)
  - abort the VM **without core file** unless `-XX:+CreateCoredumpOnCrash` had been *explicitly* enabled (in most OOM scenarios core files are unwanted).

In addition, the SapMachine supports the SAP specific flag `ExitVMOnOutOfMemoryError` for historic reasons; it is a simple alias for `CrashOnOutOfMemoryError`.