Handling of `ExitOnOutOfMemoryError`, `CrashOnOutOfMemoryError`, `OnOutOfMemoryError` and `HeapDumpOnOutOfMemoryError` in SapMachine differs from upstream OpenJDK.

Behaviorial changes to stock OpenJDK *highlighted with italics*:

- `ExitOnOutOfMemoryError`
   - *also works for thread exhaustion OOMs*
   - *prints stack to stdout*
   - prints "Terminating due to java.lang.OutOfMemoryError" to stdout
   - Exits the VM
- `CrashOnOutOfMemoryError`
   - *also works for thread exhaustion OOMs*
   - *prints stack to stdout*
   - Writes an error report (hs_err_pid..)
   - prints "Aborting due to java.lang.OutOfMemoryError" to stdout
   - exits the VM
   - *will **NOT** write a core file unless `+CreateCoredumpOnCrash` was explicitly specified on the command line*
- `HeapDumpOnOutOfMemoryError`
   - *also works for thread exhaustion OOMs*
   - *prints stack to stdout*
   - generates heap dump
- `OnOutOfMemoryError=command`
   - *also works for thread exhaustion OOMs (but note that whatever resource exhaustion caused thread creation errors may cause the subsequent fork for `command` to fail as well)*
   - *prints stack to stdout*
   - invokes the given command

Notes:
- Foregoing core file creation with `CrashOnOutOfMemoryError` is intentional. Generating core files takes a lot of time, and `CrashOnOutOfMemoryError` is by default tuned to shut the VM down with a minimum of fuzz while still giving us a useful error report. If a core file is wanted (e.g. for post analysis), specify `-XX:+CreateCoreDumpOnCrash`.
- For thread creation errors, `xxxOnOutOfMemoryError` switches are handled before the JVMTI ResourceExhausted event is posted. This means that JVMTI agents monitoring this event (e.g. CloundFoundry's `jvmkill`) may *not* get invoked. This is intentional.
- The SapMachine honors another flag, `ExitVMOnOutOfMemoryError` (note the "VM" in the name, not to be confused with `ExitOnOutOfMemoryError`) which only exists for backward compatibility reasons with SAP internal products. It is functionally identical to `CrashOnOutOfMemoryError`.
