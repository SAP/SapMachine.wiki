# SapMachine Vitals

**SapMachine Vitals** are a monitoring facility inside SapMachine and SAPJVM. It keeps a long-term log of System- and VM metrics considered vital (hence the name).

## How it works

Vitals periodically poll the VM and the operating system for important ("vital") data. Per default, this happens every ten seconds.

These data samples are kept in a short-term high-resolution buffer for an hour; after that period, they are downsampled to a long-term low-resolution buffer that spans ten days.

The Vitals are very frugal in terms of memory and cpu-costs. Therefore, they are enabled in the SapMachine and the SAP JVM by default.

## How reports look like:

```
------------system------------
           avail: Memory available without swapping [host]
            comm: Committed memory [host]
             crt: Committed-to-Commit-Limit ratio (percent) [host]
            swap: Swap space used [host]
              si: Number of pages swapped in [host] [delta]
              so: Number of pages pages swapped out [host] [delta]
               p: Number of processes
               t: Number of threads
              tr: Number of threads running
              tb: Number of threads blocked on disk IO
          cpu-us: CPU user time [host]
          cpu-sy: CPU system time [host]
          cpu-id: CPU idle time [host]
          cpu-st: CPU time stolen [host]
          cpu-gu: CPU time spent on guest [host]
      cgroup-lim: cgroup memory limit [cgrp]
     cgroup-slim: cgroup memory soft limit [cgrp]
      cgroup-usg: cgroup memory usage [cgrp]
     cgroup-kusg: cgroup kernel memory usage (cgroup v1 only) [cgrp]
-----------process------------
            virt: Virtual size
         rss-all: Resident set size, total
        rss-anon: Resident set size, anonymous memory [krn]
        rss-file: Resident set size, file mappings [krn]
         rss-shm: Resident set size, shared memory [krn]
            swdo: Memory swapped out
       cheap-usd: C-Heap, in-use allocations (may be unavailable if RSS > 4G) [glibc]
      cheap-free: C-Heap, bytes in free blocks (may be unavailable if RSS > 4G) [glibc]
          cpu-us: Process cpu user time
          cpu-sy: Process cpu system time
           io-of: Number of open files
           io-rd: IO bytes read from storage or cache
           io-wr: IO bytes written
             thr: Number of native threads
-------------jvm--------------
       heap-comm: Java Heap Size, committed
       heap-used: Java Heap Size, used
       meta-comm: Meta Space Size (class+nonclass), committed
       meta-used: Meta Space Size (class+nonclass), used
        meta-csc: Class Space Size, committed [cs]
        meta-csu: Class Space Size, used [cs]
       meta-gctr: GC threshold
            code: Code cache, committed
         nmt-mlc: Memory malloced by hotspot [nmt]
         nmt-map: Memory mapped by hotspot [nmt]
          nmt-gc: NMT "gc" (GC-overhead, malloc and mmap) [nmt]
         nmt-oth: NMT "other" (typically DBB or Unsafe.allocateMemory) [nmt]
         nmt-ovh: NMT overhead [nmt]
        jthr-num: Number of java threads
         jthr-nd: Number of non-demon java threads
         jthr-cr: Threads created [delta]
         jthr-st: Total reserved size of java thread stacks [nmt] [linux]
        cldg-num: Classloader Data
       cldg-anon: Anonymous CLD
         cls-num: Classes (instance + array)
          cls-ld: Class loaded [delta]
         cls-uld: Classes unloaded [delta]

   [host]: values are host-global (not containerized).
   [cgrp]: if containerized or running in systemd slice
    [krn]: depends on kernel version
   [glibc]: only shown for glibc-based distros
  [delta]: values refer to the previous measurement.
    [nmt]: only shown if NMT is available and activated
     [cs]: only shown on 64-bit if class space is active
  [linux]: only on Linux
(Vitals version 220600, pid: 18158)

Last 60 minutes:
                      -----------------------------------system----------------------------------- -----------------------------process----------------------------- -----------------------------------jvm------------------------------------
                                                                ------cpu------ ------cgroup------       --------rss---------      --cheap-- -cpu- -----io------     --heap--- ---------meta----------      ---jthr--- --cldg-- ------cls------
                      avail comm  crt swap si so p   t    tr tb us sy id  st gu lim slim usg  kusg virt  all   anon file shm  swdo usd  free us sy of  rd   wr   thr comm used comm used csc  csu gctr code num nd cr  num anon num   ld    uld 
2022-06-17 17:04:43   56,0g 17,6g  52   0k  0  0 570 1683  2  0  6  0  93  0  0          9,3g 247m 14,3g  1,8g 1,8g  58m 100k   0k 138m 392m  6  0 135   6m  38m  94 1,1g 517m 120m 117m  14m 13m 199m  66m  47 27   8 631  376 21456    10   0 
2022-06-17 17:04:33   56,0g 17,9g  53   0k  0  0 570 1751  2  0  8  0  92  0  0          9,3g 247m 14,3g  1,8g 1,8g  58m 100k   0k 148m 393m  7  0 135  11m 112m  94 1,1g 737m 120m 117m  14m 13m 199m  65m  47 27   9 629  374 21446    15   0 
2022-06-17 17:04:23   56,0g 18,1g  54   0k  0  0 571 1784  2  0  7  0  93  0  0          9,2g 247m 14,3g  1,8g 1,8g  58m 100k   0k 139m 394m  6  0 135   9m  36m  94 1,1g 440m 119m 117m  14m 13m 199m  64m  48 27   7 629  374 21431    32   0 
2022-06-17 17:04:13   56,0g 18,1g  54   0k  0  0 570 1786  4  0  9  0  90  0  0          9,2g 246m 14,3g  1,9g 1,8g  58m 100k   0k 144m 390m  9  0 135   8m  62m  96 1,1g 677m 119m 116m  14m 13m 198m  63m  50 27   9 600  345 21399     4   0 
2022-06-17 17:04:03   56,0g 17,8g  53   0k  0  0 570 1771  4  0 15  1  85  0  0          9,1g 243m 14,3g  1,7g 1,7g  58m 100k   0k 189m 353m 13  0 135  10m  40m  96 998m 614m 119m 116m  14m 13m 198m  62m  50 27  12 600  345 21395    44   0 
2022-06-17 17:03:53   56,2g 17,4g  52   0k  0  0 569 1721  2  0  8  0  92  0  0          8,9g 239m 14,3g  1,7g 1,6g  58m 100k   0k 134m 363m  7  0 135   5m  51m  94 998m 684m 118m 115m  14m 13m 197m  59m  48 27  10 600  345 21351     3   0 
2022-06-17 17:03:43   56,3g 17,5g  52   0k  0  0 569 1703  3  0  5  0  94  0  0          8,8g 239m 14,3g  1,5g 1,5g  58m 100k   0k 141m 347m  5  0 136 142k   2m  94 868m 555m 118m 115m  14m 13m 196m  58m  48 27   1 600  345 21348     2   0 
2022-06-17 17:03:33   56,3g 17,2g  51   0k  0  0 569 1681  4  0  5  0  94  0  0          8,8g 238m 14,3g  1,5g 1,5g  58m 100k   0k 122m 371m  5  0 136 148k   2m  93 868m 481m 118m 115m  14m 13m 196m  58m  47 27   0 600  345 21346     0   0 
2022-06-17 17:03:23   56,4g 17,2g  51   0k  0  0 569 1675  2  0  5  0  95  0  0          8,7g 238m 14,3g  1,5g 1,5g  58m 100k   0k 120m 366m  4  0 136 153k   2m  93 868m 664m 118m 115m  14m 13m 196m  58m  47 27   0 600  345 21346     0   0 
2022-06-17 17:03:13   56,4g 17,1g  51   0k  0  0 569 1665  2  0  7  0  93  0  0          8,7g 238m 14,3g  1,5g 1,5g  58m 100k   0k 126m 359m  6  0 135   7m  30m  93 868m 637m 118m 115m  14m 13m 196m  58m  47 27   4 600  345 21346    39   0 
2022-06-17 17:03:03   56,5g 17,2g  51   0k  0  0 569 1675  5  0  8  0  91  0  0          8,6g 237m 14,3g  1,5g 1,4g  58m 100k   0k 164m 315m  7  0 135 270k   7m 101 868m 486m 117m 115m  14m 13m 192m  57m  55 27  14 598  345 21307    41   0 
2022-06-17 17:02:53   56,5g 17,0g  50   0k  0  0 569 1653  4  0 13  1  87  0  0          8,6g 236m 14,3g  1,4g 1,4g  58m 100k   0k 192m 289m 12  0 135  15m   5m  98 868m 431m 116m 114m  14m 13m 192m  54m  52 27  15 598  345 21266   406   2 
2022-06-17 17:02:43   57,0g 16,4g  49   0k  0  0 569 1639  1  0  3  1  97  0  0          8,1g 234m 14,3g  935m 877m  58m 100k   0k 148m 251m  2  0 135   8m   4m  82 354m 149m 113m 110m  14m 13m 168m  46m  47 27  28 577  329 20862   528   0 
2022-06-17 17:02:33   57,1g 16,4g  49   0k  0  0 569 1672  1  0  0  0 100  0  0          8,0g 234m 14,3g  863m 806m  58m   0k   0k 111m 230m  0  0 140 138k  <1k 114 354m 173m 108m 105m  13m 12m 168m  39m  80 60   0 563  315 20334     0   0 
2022-06-17 17:02:23   57,1g 16,4g  49   0k  0  0 569 1675  1  0  0  0 100  0  0          8,0g 234m 14,3g  863m 806m  58m   0k   0k 111m 230m  0  0 139 137k   5k 117 354m 173m 108m 105m  13m 12m 168m  39m  83 61   0 563  315 20334     0   0 
2022-06-17 17:02:13   57,1g 16,4g  49   0k  0  0 569 1673  1  0  0  0  99  0  0          8,0g 234m 14,3g  863m 806m  58m   0k   0k 111m 230m  0  0 138 128k  <1k 117 354m 173m 108m 105m  13m 12m 168m  39m  83 61   0 563  315 20334     0   0 
2022-06-17 17:02:03   57,1g 16,4g  49   0k  0  0 569 1673  1  0  1  0  99  0  0          8,0g 234m 14,3g  872m 814m  58m   0k   0k 115m 234m  0  0 138 158k   3m 118 354m 173m 108m 105m  13m 12m 168m  39m  84 61   4 563  315 20334     0   0 
2022-06-17 17:01:53   57,1g 16,5g  49   0k  0  0 569 1682  1  0  0  0 100  0  0          8,0g 234m 14,3g  857m 799m  58m  68k   0k 113m 222m  0  0 137 214k  <1k 119 354m 158m 108m 105m  13m 12m 168m  39m  85 62   2 563  315 20334    18   0 
2022-06-17 17:01:43   57,1g 16,5g  49   0k  0  0 569 1690  1  0  3  1  95  0  0          8,0g 235m 14,3g  856m 799m  58m  68k   0k 112m 222m  3  1 136   5m 352k 119 354m 157m 108m 105m  13m 12m 168m  39m  84 60 152 563  315 20316  1688   2 
2022-06-17 17:01:33   56,9g 17,0g  51   0k  0  0 569 1695  2  0 15  2  83  0  0          8,1g 235m 13,1g 1005m 948m  57m  68k   0k 161m 102m 15  1 137 115m   4m 104 768m 425m  98m  96m  12m 11m 101m  35m  69 22  89 494  264 18630 17907   3 
2022-06-17 17:01:23   57,9g 16,3g  48   0k       569 1615  5  0                          7,2g 230m  7,0g   37m  11m  25m   0k   0k  42m   2m         2            21 260m   5m 448k 266k 128k  8k  21m   7m  13  1       7    4   726           
```


## How to obtain reports

The user can obtain reports via `jcmd <pid> VM.vitals`.

Vitals are also part of `jcmd <pid> VM.info`

If a VM is started with `-XX:+PrintVitalsAtExit` or `-XX:+DumpVitalsAtExit`, it will before shutting down write Vitals to stdout or to a file.

The VM prints Vitals as part of error reports (`hs_err_<pid>.log`) 


## Command-Line Options

| Option  | Function |
| ------------- | ------------- |
| `-XX:(+-)EnableVitals`  | Enable/disable Vitals. Note that since Vitals are enabled by default this switch can be used to explicitly disable them: `-XX:-EnableVitals`.  |
| `-XX:(+-)PrintVitalsAtExit`  | Prints Vitals to stdout upon (normal or abnormal) VM exit. |
| `-XX:(+-)DumpVitalsAtExit`  | Dumps a Vitals report to a file upon (normal or abnormal) VM exit. The file will be written to the current directory and named sapmachine_vitals_<pid>.log. The location of the file can be overridden via `-XX:VitalsFile`. |
| `-XX:VitalsFile=<filename>`  | Specify the Vitals file path for `-XX:+DumpVitalsAtExit`. |
| `-XX:VitalsSampleInterval=<seconds>` | Override the Vitals sample interval. |



