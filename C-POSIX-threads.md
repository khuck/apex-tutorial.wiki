The following example will introduce APEX using C POSIX threads.

## Source Code

This example will use the following programs:
 * [pthread.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/pthread/pthread.c)
 * [apex_pthread.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/pthread/pthread.c)

## Running the simple example

To begin, we'll run just the simple `pthread_c` executable, assuming that the CMake build directory is called `build`:
```
kehuck1@uan01:~/src/apex-tutorial> ./build/bin/pthread_c
someThread : Thread 0 working!
someThread : Thread 1 working!
someThread : Thread 2 working!
someThread : Thread 3 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 3 working!
foo : Thread 3 working!
foo : Thread 3 working!
foo : Thread 3 working!
```
As you can see, there isn't a lot going on, just a main function that spawns 4 threads, and each of those 4 treads will spawn 4 more threads, and detach from them. That means the parent thread considers these tasks "fire and forget" tasks, and will not wait for them to finish or expect a return value.

APEX includes a program called `apex_exec`, which is a convenience bash script for preloading the APEX libraries and dependencies, as well as setting any necessary environment variables to control APEX. To see all the options possible with `apex_exec`, run it without arguments or with the `--apex:help` flag:

```
kehuck1@uan01:~/src/apex-tutorial> apex_exec

Usage:
apex_exec <APEX options> executable <executable options>

where APEX options are zero or more of:
    --apex:help                   show this usage message
    --apex:debug                  run with APEX in debugger
    --apex:verbose                enable verbose list of APEX environment variables
    --apex:screen                 enable screen text output (on by default)
    --apex:quiet                  disable screen text output
    --apex:csv                    enable csv text output
    --apex:tau                    enable tau profile output
    --apex:taskgraph              enable taskgraph output
                                  (graphviz required for post-processing)
    --apex:tasktree               enable tasktree output
                                  (graphviz required for post-processing)
    --apex:throttle               throttle short-lived timers to reduce overhead (default: off)
    --apex:throttle_calls <value> minimum number of calls before throttling (default: 1000)
    --apex:throttle_per <value>   minimum timer duration in microseconds (default: 10)
    --apex:otf2                   enable OTF2 trace output
    --apex:otf2path <value>       specify location of OTF2 archive
                                  (default: ./OTF2_archive)
    --apex:otf2name <value>       specify name of OTF2 file (default: APEX)
    --apex:gtrace                 enable Google Trace Events output (deprecated)
    --apex:pftrace                enable Perfetto Trace output
    --apex:scatter                enable scatterplot output
                                  (python required for post-processing)
    --apex:openacc                enable OpenACC support
    --apex:kokkos                 enable Kokkos support
    --apex:kokkos_tuning          enable Kokkos runtime autotuning support
    --apex:kokkos_fence           enable Kokkos fences for async kernels
    --apex:raja                   enable RAJA support
    --apex:pthread                enable pthread wrapper support
    --apex:gpu_memory             enable CPU memory wrapper support
    --apex:cpu_memory             enable GPU memory wrapper support
    --apex:untied                 enable tasks to migrate cores/OS threads
                                  during execution (not compatible with trace output)
    --apex:cuda                   enable CUDA/CUPTI measurement (default: off)
    --apex:cuda_counters          enable CUDA/CUPTI counter support (default: off)
    --apex:cuda_driver            enable CUDA driver API callbacks (default: off)
    --apex:cuda_details           enable per-kernel statistics where available (default: off)
    --apex:hip                    enable HIP/ROCTracer measurement (default: off)
    --apex:hip_metrics            enable HIP/ROCProfiler metric support (default: off)
    --apex:hip_counters           enable HIP/ROCTracer counter support (default: off)
    --apex:hip_driver             enable HIP/ROCTracer KSA driver API callbacks (default: off)
    --apex:hip_details            enable per-kernel statistics where available (default: off)
    --apex:monitor_gpu            enable GPU monitoring services (CUDA NVML, ROCm SMI)
    --apex:level0                 enable OneAPI Level0 measurement (default: off)
    --apex:cpuinfo                enable sampling of /proc/cpuinfo (Linux only)
    --apex:meminfo                enable sampling of /proc/meminfo (Linux only)
    --apex:net                    enable sampling of /proc/net/dev (Linux only)
    --apex:status                 enable sampling of /proc/self/status (Linux only)
    --apex:io                     enable sampling of /proc/self/io (Linux only)
    --apex:period <value>         specify frequency of OS/HW sampling
    --apex:ompt                   enable OpenMP profiling (requires runtime support)
    --apex:ompt_simple            only enable OpenMP Tools required events
    --apex:ompt_details           enable all OpenMP Tools events
    --apex:source                 resolve function, file and line info for address lookups with binutils
                                  (default: function only)
    --apex:preload <lib>          extra libraries to load with LD_PRELOAD _before_ APEX libraries
                                  (LD_PRELOAD value is added _after_ APEX libraries)
    --apex:postprocess            run post-process scripts (graphviz, python) on output data after exit
```

As you can see, there are quite a lot of flags/options, and not all of them are relevant to our example or our platform. But we will explore a few of them in this example. The APEX flags are all prefixed with `apex:` to distinguish them from application flags, and can be added anywhere on the command line after `apex_exec` - they will be consumed by the script and not passed to the executable.

Let's see what happens when we run with `apex_exec`:
```
kehuck1@uan01:~/src/apex-tutorial> which apex_exec
/users/kehuck1/install/apex/bin/apex_exec
kehuck1@uan01:~/src/apex-tutorial> apex_exec ./build/bin/pthread_c
  ___  ______ _______   __
 / _ \ | ___ \  ___\ \ / /
/ /_\ \| |_/ / |__  \ V /
|  _  ||  __/|  __| /   \
| | | || |   | |___/ /^\ \
\_| |_/\_|   \____/\/   \/
APEX Version: v2.6.1-7e20f7fa-develop
Built on: 18:48:48 Feb 23 2023 (RelWithDebInfo)
C++ Language Standard version : 201402
Clang Compiler version : AMD Clang 14.0.0 (https://github.com/RadeonOpenCompute/llvm-project roc-5.0.2 22065 030a405a181176f1a7749819092f4ef8ea5f0758)
someThread : Thread 0 working!
someThread : Thread 1 working!
someThread : Thread 2 working!
someThread : Thread 3 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 3 working!
foo : Thread 3 working!
foo : Thread 3 working!
foo : Thread 3 working!

Start Date/Time: 25/02/2023 21:29:39
Elapsed time: 0.10214 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 1
Available CPU time on rank 0: 0.10214 seconds
Available CPU time on all ranks: 0.10214 seconds

Counter                                              :  #samp |   mean  |  max
--------------------------------------------------------------------------------
                               1 Minute Load average :      1     4.73     4.73
                                      status:Threads :      1     2.00     2.00
                                    status:VmData kB :      1 4.16e+05 4.16e+05
                                     status:VmExe kB :      1     8.00     8.00
                                     status:VmHWM kB :      1 4.24e+04 4.24e+04
                                     status:VmLck kB :      1     0.00     0.00
                                     status:VmLib kB :      1 1.81e+05 1.81e+05
                                     status:VmPTE kB :      1   484.00   484.00
                                    status:VmPeak kB :      1 8.56e+05 8.56e+05
                                     status:VmPin kB :      1     0.00     0.00
                                     status:VmRSS kB :      1 4.24e+04 4.24e+04
                                    status:VmSize kB :      1 7.90e+05 7.90e+05
                                     status:VmStk kB :      1   160.00   160.00
                                    status:VmSwap kB :      1     0.00     0.00
                   status:nonvoluntary_ctxt_switches :      1     2.00     2.00
                      status:voluntary_ctxt_switches :      1    51.00    51.00
--------------------------------------------------------------------------------

CPU Timers                                           : #calls|   mean |   total
--------------------------------------------------------------------------------
                                           APEX MAIN :      1     0.10     0.10
        int apex_preload_main(int, char **, char **) :      1     0.10     0.10
--------------------------------------------------------------------------------


--------------------------------------------------------------------------------
                                        Total timers : 1
```
We can see from the example output that we know that APEX has been engaged, due to the APEX header that prints APEX configuration information as a sanity check. Then the regular program output is generated, followed by a performance summary text output. The `Counter` section of the output shows third-person hardware/operating system measurements, and the `CPU Timers` section shows two timers that don't offer a lot of detail. APEX includes a wrapper for the `__libc_start_main()` function that captures the time spent in the whole program, and there is an `APEX MAIN` timer that captures time spent between APEX initialization and finalization (not included in the "Total timers" count).

Let's see what happens when we add the `--apex:pthread` flag (as mentioned above, for convenience we can add the flags anywhere after `apex_exec` - we can call `apex_exec --apex:pthread ./build/bin/pthread_c` or `apex_exec ./build/bin/pthread_c --apex:pthread`):

```
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:pthread ./build/bin/pthread_c
  ___  ______ _______   __
 / _ \ | ___ \  ___\ \ / /
/ /_\ \| |_/ / |__  \ V /
|  _  ||  __/|  __| /   \
| | | || |   | |___/ /^\ \
\_| |_/\_|   \____/\/   \/
APEX Version: v2.6.1-7e20f7fa-develop
Built on: 18:48:48 Feb 23 2023 (RelWithDebInfo)
C++ Language Standard version : 201402
Clang Compiler version : AMD Clang 14.0.0 (https://github.com/RadeonOpenCompute/llvm-project roc-5.0.2 22065 030a405a181176f1a7749819092f4ef8ea5f0758)
someThread : Thread 0 working!
someThread : Thread 1 working!
someThread : Thread 2 working!
someThread : Thread 3 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 3 working!
foo : Thread 3 working!
foo : Thread 3 working!
foo : Thread 3 working!

Start Date/Time: 25/02/2023 21:47:58
Elapsed time: 0.10189 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 21
Available CPU time on rank 0: 2.13969 seconds
Available CPU time on all ranks: 2.13969 seconds

Counter                                              :  #samp |   mean  |  max
--------------------------------------------------------------------------------
                               1 Minute Load average :      1     1.43     1.43
                                      status:Threads :      1     2.00     2.00
                                    status:VmData kB :      1 4.16e+05 4.16e+05
                                     status:VmExe kB :      1     8.00     8.00
                                     status:VmHWM kB :      1 4.28e+04 4.28e+04
                                     status:VmLck kB :      1     0.00     0.00
                                     status:VmLib kB :      1 1.81e+05 1.81e+05
                                     status:VmPTE kB :      1   476.00   476.00
                                    status:VmPeak kB :      1 8.56e+05 8.56e+05
                                     status:VmPin kB :      1     0.00     0.00
                                     status:VmRSS kB :      1 4.28e+04 4.28e+04
                                    status:VmSize kB :      1 7.90e+05 7.90e+05
                                     status:VmStk kB :      1   160.00   160.00
                                    status:VmSwap kB :      1     0.00     0.00
                   status:nonvoluntary_ctxt_switches :      1     1.00     1.00
                      status:voluntary_ctxt_switches :      1    10.00    10.00
--------------------------------------------------------------------------------

CPU Timers                                           : #calls|   mean |   total
--------------------------------------------------------------------------------
                                           APEX MAIN :      1     0.10     0.10
                     OS Thread: APEX pthread wrapper :     21     0.03     0.71
                                                 foo :     16     0.03     0.40
                                          someThread :      4     0.05     0.20
                   Main Thread: APEX Pthread Wrapper :      1     0.10     0.10
        int apex_preload_main(int, char **, char **) :      1     0.10     0.10
                                        pthread_join :      4     0.02     0.07
                                      pthread_create :     21     0.00     0.00
                                      pthread_detach :     17     0.00     0.00
--------------------------------------------------------------------------------


--------------------------------------------------------------------------------
                                        Total timers : 85
```
We can see much more detail now - the APEX library has wrappers for some `pthread_*` functions, allowing it to capture more information. In this case. we now see timers for `pthread_create`, as well as a timer around the top-level functions called by the spawned threads, `someThread` and `foo`. APEX also includes some top-level timers for each thread encountered in the system, both the `Main Thread` and the `OS Thread`s. For completeness/convenience, we also see wrappers around `pthread_join` and `pthread_detach`, providing additional insight.

Let's now get more information from APEX, by requesting detailed screen output:

```
kehuck1@uan01:~/src/apex-tutorial> export APEX_SCREEN_OUTPUT_DETAIL=1
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:pthread ./build/bin/pthread_c
  ___  ______ _______   __
 / _ \ | ___ \  ___\ \ / /
/ /_\ \| |_/ / |__  \ V /
|  _  ||  __/|  __| /   \
| | | || |   | |___/ /^\ \
\_| |_/\_|   \____/\/   \/
APEX Version: v2.6.1-7e20f7fa-develop
Built on: 18:48:48 Feb 23 2023 (RelWithDebInfo)
C++ Language Standard version : 201402
Clang Compiler version : AMD Clang 14.0.0 (https://github.com/RadeonOpenCompute/llvm-project roc-5.0.2 22065 030a405a181176f1a7749819092f4ef8ea5f0758)
someThread : Thread 0 working!
someThread : Thread 1 working!
someThread : Thread 2 working!
someThread : Thread 3 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 0 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 1 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 2 working!
foo : Thread 3 working!
foo : Thread 3 working!
foo : Thread 3 working!
foo : Thread 3 working!

Start Date/Time: 25/02/2023 21:53:56
Elapsed time: 0.102441 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 21
Available CPU time on rank 0: 2.15125 seconds
Available CPU time on all ranks: 2.15125 seconds

Counter                                              :  #samp | minimum |    mean  |  maximum |  stddev
---------------------------------------------------------------------------------------------------------
                               1 Minute Load average :      1       1.15       1.15       1.15       0.00
                                      status:Threads :      1       2.00       2.00       2.00       0.00
                                    status:VmData kB :      1   4.16e+05   4.16e+05   4.16e+05       0.00
                                     status:VmExe kB :      1       8.00       8.00       8.00       0.00
                                     status:VmHWM kB :      1   4.34e+04   4.34e+04   4.34e+04       0.00
                                     status:VmLck kB :      1       0.00       0.00       0.00       0.00
                                     status:VmLib kB :      1   1.81e+05   1.81e+05   1.81e+05       0.00
                                     status:VmPTE kB :      1     492.00     492.00     492.00       0.00
                                    status:VmPeak kB :      1   8.56e+05   8.56e+05   8.56e+05       0.00
                                     status:VmPin kB :      1       0.00       0.00       0.00       0.00
                                     status:VmRSS kB :      1   4.34e+04   4.34e+04   4.34e+04       0.00
                                    status:VmSize kB :      1   7.90e+05   7.90e+05   7.90e+05       0.00
                                     status:VmStk kB :      1     160.00     160.00     160.00       0.00
                                    status:VmSwap kB :      1       0.00       0.00       0.00       0.00
                   status:nonvoluntary_ctxt_switches :      1       1.00       1.00       1.00       0.00
                      status:voluntary_ctxt_switches :      1       5.00       5.00       5.00       0.00
---------------------------------------------------------------------------------------------------------

CPU Timers                                           : #calls| #yields| #thread|     mean |    total |  tot/thr | %total | %wall
--------------------------------------------------------------------------------------------------------------------------------
                                           APEX MAIN :      1        0        1       0.10       0.10       0.10   100.0   100.0
                     OS Thread: APEX pthread wrapper :     21        0       20       0.03       0.71       0.04    33.0    34.6
                                                 foo :     16        0       15       0.03       0.40       0.03    18.7    26.2
                                          someThread :      4        0        3       0.05       0.20       0.07     9.5    66.3
                   Main Thread: APEX Pthread Wrapper :      1        0        1       0.10       0.10       0.10     4.8   100.0
        int apex_preload_main(int, char **, char **) :      1        0        1       0.10       0.10       0.10     4.8    99.9
                                        pthread_join :      4        0        1       0.02       0.07       0.07     3.3    69.5
                                      pthread_create :     21        0        5       0.00       0.00       0.00     0.2     0.8
                                      pthread_detach :     17        0        4       0.00       0.00       0.00     0.0     0.0
--------------------------------------------------------------------------------------------------------------------------------

                                           APEX Idle :                           0.56    25.8

--------------------------------------------------------------------------------------------------------------------------------
                                        Total timers : 85
```
