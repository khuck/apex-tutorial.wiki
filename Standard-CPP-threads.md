The following example will introduce APEX using standard C++ threads.

## Source Code

This example will use the following programs:
 * [std_thread.cpp](https://github.com/khuck/apex-tutorial/blob/main/src/C%2B%2B/std_thread/std_thread.cpp)
 * [apex_std_thread.cpp](https://github.com/khuck/apex-tutorial/blob/main/src/C%2B%2B/std_thread/apex_std_thread.cpp)
 * [apex_deps_std_thread.cpp](https://github.com/khuck/apex-tutorial/blob/main/src/C%2B%2B/std_thread/apex_deps_std_thread.cpp)

## Running the simple example
To begin, we'll run just the simple `std_thread_cpp` executable, assuming that the CMake build directory is called `build`:
```
kehuck1@uan01:~/src/apex-tutorial> ./build/bin/std_thread_cpp
foo : Thread 1 working!
foo : Thread 2 working!
foo : Thread 3 working!
foo_detach : Thread 1 working!
foo_detach : Thread 2 working!
foo_detach : Thread 3 working!
foo : Thread 4 working!
foo : Thread 8 working!
foo : Thread 5 working!
foo_detach : Thread 4 working!
foo : Thread 6 working!
foo : Thread 7 working!
foo_detach : Thread 6 working!
foo_detach : Thread 8 working!
foo_detach : Thread 5 working!
foo_detach : Thread 7 working!
```
As you can see, there isn't a lot going on, just a main function that spawns 4 threads, and each of those 4 treads will spawn 4 more threads, and detach from them. That means the parent thread considers these tasks "fire and forget" tasks, and will not wait for them to finish or expect a return value.

## Running the simple example with APEX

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
kehuck1@uan01:~/src/apex-tutorial> apex_exec ./build/bin/std_thread_cpp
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
foo : Thread 1 working!
foo_detach : Thread 1 working!
foo : Thread 2 working!
foo_detach : Thread 2 working!
foo : Thread 3 working!
foo_detach : Thread 3 working!
foo : Thread 4 working!
foo_detach : Thread 4 working!
foo : Thread 7 working!
foo_detach : Thread 7 working!
foo_detach : Thread 6 working!
foo_detach : Thread 8 working!
foo : Thread 6 working!
foo : Thread 5 working!
foo : Thread 8 working!
foo_detach : Thread 5 working!

Start Date/Time: 25/02/2023 23:37:15
Elapsed time: 0.122659 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 1
Available CPU time on rank 0: 0.122659 seconds
Available CPU time on all ranks: 0.122659 seconds

Counter                                              :  #samp |   mean  |  max
--------------------------------------------------------------------------------
                               1 Minute Load average :      1     2.00     2.00
                                      status:Threads :      1     2.00     2.00
                                    status:VmData kB :      1 4.16e+05 4.16e+05
                                     status:VmExe kB :      1    28.00    28.00
                                     status:VmHWM kB :      1 4.27e+04 4.27e+04
                                     status:VmLck kB :      1     0.00     0.00
                                     status:VmLib kB :      1 1.81e+05 1.81e+05
                                     status:VmPTE kB :      1   488.00   488.00
                                    status:VmPeak kB :      1 8.56e+05 8.56e+05
                                     status:VmPin kB :      1     0.00     0.00
                                     status:VmRSS kB :      1 4.27e+04 4.27e+04
                                    status:VmSize kB :      1 7.90e+05 7.90e+05
                                     status:VmStk kB :      1   160.00   160.00
                                    status:VmSwap kB :      1     0.00     0.00
                   status:nonvoluntary_ctxt_switches :      1     1.00     1.00
                      status:voluntary_ctxt_switches :      1    41.00    41.00
--------------------------------------------------------------------------------

CPU Timers                                           : #calls|   mean |   total
--------------------------------------------------------------------------------
                                           APEX MAIN :      1     0.12     0.12
        int apex_preload_main(int, char **, char **) :      1     0.12     0.12
--------------------------------------------------------------------------------


--------------------------------------------------------------------------------
                                        Total timers : 1
```
We can see from the example output that we know that APEX has been engaged, due to the APEX header that prints APEX configuration information as a sanity check. Then the regular program output is generated, followed by a performance summary text output. The `Counter` section of the output shows third-person hardware/operating system measurements, and the `CPU Timers` section shows two timers that don't offer a lot of detail. APEX includes a wrapper for the `__libc_start_main()` function that captures the time spent in the whole program, and there is an `APEX MAIN` timer that captures time spent between APEX initialization and finalization (not included in the "Total timers" count).

## Running the simple example with APEX and POSIX thread support

Let's see what happens when we add the `--apex:pthread` flag (as mentioned above, for convenience we can add the flags anywhere after `apex_exec` - we can call `apex_exec --apex:pthread ./build/bin/std_thread_cpp` or `apex_exec ./build/bin/std_thread_cpp --apex:pthread`):

```
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:pthread ./build/bin/std_thread_cpp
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
foo : Thread 1 working!
foo_detach : Thread 2 working!
foo_detach : Thread 1 working!
foo : Thread 2 working!
foo_detach : Thread 8 working!
foo : Thread 3 working!
foo : Thread 5 working!
foo : Thread 4 working!
foo : Thread 8 working!
foo : Thread 6 working!
foo : Thread 7 working!
foo_detach : Thread 3 working!
foo_detach : Thread 7 working!
foo_detach : Thread 5 working!
foo_detach : Thread 6 working!
foo_detach : Thread 4 working!

Start Date/Time: 25/02/2023 23:38:44
Elapsed time: 0.123869 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 25
Available CPU time on rank 0: 3.09672 seconds
Available CPU time on all ranks: 3.09672 seconds

Counter                                              :  #samp |   mean  |  max
--------------------------------------------------------------------------------
                               1 Minute Load average :      1     5.52     5.52
                                      status:Threads :      1     2.00     2.00
                                    status:VmData kB :      1 4.16e+05 4.16e+05
                                     status:VmExe kB :      1    28.00    28.00
                                     status:VmHWM kB :      1 4.24e+04 4.24e+04
                                     status:VmLck kB :      1     0.00     0.00
                                     status:VmLib kB :      1 1.81e+05 1.81e+05
                                     status:VmPTE kB :      1   496.00   496.00
                                    status:VmPeak kB :      1 8.56e+05 8.56e+05
                                     status:VmPin kB :      1     0.00     0.00
                                     status:VmRSS kB :      1 4.24e+04 4.24e+04
                                    status:VmSize kB :      1 7.90e+05 7.90e+05
                                     status:VmStk kB :      1   160.00   160.00
                                    status:VmSwap kB :      1     0.00     0.00
                   status:nonvoluntary_ctxt_switches :      1     1.00     1.00
                      status:voluntary_ctxt_switches :      1     6.00     6.00
--------------------------------------------------------------------------------

CPU Timers                                           : #calls|   mean |   total
--------------------------------------------------------------------------------
                                           APEX MAIN :      1     0.12     0.12
                     OS Thread: APEX pthread wrapper :     25     0.06     1.38
                       execute_native_thread_routine :     25     0.04     1.02
                                        pthread_join :     16     0.03     0.47
                   Main Thread: APEX Pthread Wrapper :      1     0.12     0.12
        int apex_preload_main(int, char **, char **) :      1     0.12     0.12
                                      pthread_create :     25     0.00     0.01
                                      pthread_detach :      9     0.00     0.00
--------------------------------------------------------------------------------


--------------------------------------------------------------------------------
                                        Total timers : 102
```
We can see much more detail now - the APEX library has wrappers for some `pthread_*` functions, allowing it to capture more information. In this case. we now see timers for `pthread_create`, as well as a timer around the top-level function called by the spawned threads, `execute_native_thread_routine` - which happens to be the C++ wrapper around the target function/lambda. APEX also includes some top-level timers for each thread encountered in the system, both the `Main Thread` and the `OS Thread`s. For completeness/convenience, we also see wrappers around `pthread_join` and `pthread_detach`, providing additional insight.

Let's now get more information from APEX, by requesting detailed screen output:

```
kehuck1@uan01:~/src/apex-tutorial> export APEX_SCREEN_OUTPUT_DETAIL=1
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:pthread ./build/bin/std_thread_cpp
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
foo : Thread 1 working!
foo_detach : Thread 1 working!
foo : Thread 3 working!
foo : Thread 2 working!
foo_detach : Thread 2 working!
foo_detach : Thread 3 working!
foo : Thread 4 working!
foo_detach : Thread 5 working!
foo_detach : Thread 4 working!
foo : Thread 5 working!
foo : Thread 6 working!
foo : Thread 8 working!
foo_detach : Thread 6 working!
foo : Thread 7 working!
foo_detach : Thread 8 working!
foo_detach : Thread 7 working!

Start Date/Time: 25/02/2023 23:40:16
Elapsed time: 0.12384 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 25
Available CPU time on rank 0: 3.096 seconds
Available CPU time on all ranks: 3.096 seconds

Counter                                              :  #samp | minimum |    mean  |  maximum |  stddev
---------------------------------------------------------------------------------------------------------
                               1 Minute Load average :      1       2.15       2.15       2.15       0.00
                                      status:Threads :      1       2.00       2.00       2.00       0.00
                                    status:VmData kB :      1   4.16e+05   4.16e+05   4.16e+05       0.00
                                     status:VmExe kB :      1      28.00      28.00      28.00       0.00
                                     status:VmHWM kB :      1   4.29e+04   4.29e+04   4.29e+04       0.00
                                     status:VmLck kB :      1       0.00       0.00       0.00       0.00
                                     status:VmLib kB :      1   1.81e+05   1.81e+05   1.81e+05       0.00
                                     status:VmPTE kB :      1     496.00     496.00     496.00       0.00
                                    status:VmPeak kB :      1   8.56e+05   8.56e+05   8.56e+05       0.00
                                     status:VmPin kB :      1       0.00       0.00       0.00       0.00
                                     status:VmRSS kB :      1   4.29e+04   4.29e+04   4.29e+04       0.00
                                    status:VmSize kB :      1   7.90e+05   7.90e+05   7.90e+05       0.00
                                     status:VmStk kB :      1     160.00     160.00     160.00       0.00
                                    status:VmSwap kB :      1       0.00       0.00       0.00       0.00
                   status:nonvoluntary_ctxt_switches :      1       2.00       2.00       2.00       0.00
                      status:voluntary_ctxt_switches :      1       5.00       5.00       5.00       0.00
---------------------------------------------------------------------------------------------------------

CPU Timers                                           : #calls| #yields| #thread|     mean |    total |  tot/thr | %total | %wall
--------------------------------------------------------------------------------------------------------------------------------
                                           APEX MAIN :      1        0        1       0.12       0.12       0.12   100.0   100.0
                     OS Thread: APEX pthread wrapper :     25        0       24       0.06       1.38       0.06    44.4    46.3
                       execute_native_thread_routine :     25        8       25       0.04       1.01       0.04    32.7    32.7
                                        pthread_join :     16        0        8       0.03       0.46       0.06    15.0    46.9
                   Main Thread: APEX Pthread Wrapper :      1        0        1       0.12       0.12       0.12     4.0   100.0
        int apex_preload_main(int, char **, char **) :      1        0        1       0.12       0.12       0.12     4.0    99.9
                                      pthread_create :     25        0        9       0.00       0.01       0.00     0.2     0.5
                                      pthread_detach :      9        0        8       0.00       0.00       0.00     0.0     0.0
--------------------------------------------------------------------------------------------------------------------------------


--------------------------------------------------------------------------------------------------------------------------------
                                        Total timers : 102
```
## Running the simple example with APEX output files

We see much more detailed information. For real applications we will likely want to save this data for later analysis, so APEX provides a few output formats to choose from:
 * CSV output with `--apex:csv`
 * TAU profile output with `--apex:tau`

```
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:pthread --apex:csv ./build/bin/std_thread_cpp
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
foo : Thread 1 working!
foo : Thread 5 working!
foo : Thread 2 working!
foo : Thread 3 working!
foo : Thread 8 working!
...
Writing: .//apex_profiles.csv
```

## Using apex-summary.py

Using the CSV output option, we can then post-process the output data with the `apex-summary.py` Python script. This python script has a few commonly installed module dependencies, such as `pandas` and `numpy`.

```
kehuck1@uan01:~/src/apex-tutorial> apex-summary.py --help
usage: apex-summary.py [-h] [--filename FILENAME] [--counters] [--timers] [--tau] [--other]
                       [--limit N] [--agg A] [--sort C]

Post-process APEX flat profiles.

optional arguments:
  -h, --help           show this help message and exit
  --filename FILENAME  The filename to parse (default: ./apex_profiles.csv)
  --counters           Print the counter data (default: false)
  --timers             Print the timer data (default: false)
  --tau                Convert to TAU profiles (default: false)
  --other              Aggregate all other timers and show value (default: false)
  --limit N            Limit timers to top N timers (default: 30)
  --agg A              Aggregation operation for timers and counters (default: mean)
  --sort C             Column to sort timers (default: tot/thr)
```
Sample output from `apex-summary.py`:
```
kehuck1@uan01:~/src/apex-tutorial> apex-summary.py --counters --timers

----------------------------------------------------------------------------------------------------
APEX Counters aggregated by mean
----------------------------------------------------------------------------------------------------
                                   samples   minimum      mean   maximum  stddev
Counter
1 Minute Load average                 1.00     13.00     13.00     13.00    0.00
status:Threads                        1.00      2.00      2.00      2.00    0.00
status:VmData kB                      1.00 415544.00 415544.00 415544.00    0.00
status:VmExe kB                       1.00     28.00     28.00     28.00    0.00
status:VmHWM kB                       1.00  42648.00  42648.00  42648.00    0.00
status:VmLck kB                       1.00      0.00      0.00      0.00    0.00
status:VmLib kB                       1.00 181304.00 181304.00 181304.00    0.00
status:VmPTE kB                       1.00    488.00    488.00    488.00    0.00
status:VmPeak kB                      1.00 855632.00 855632.00 855632.00    0.00
status:VmPin kB                       1.00      0.00      0.00      0.00    0.00
status:VmRSS kB                       1.00  42648.00  42648.00  42648.00    0.00
status:VmSize kB                      1.00 790096.00 790096.00 790096.00    0.00
status:VmStk kB                       1.00    160.00    160.00    160.00    0.00
status:VmSwap kB                      1.00      0.00      0.00      0.00    0.00
status:nonvoluntary_ctxt_switches     1.00      1.00      1.00      1.00    0.00
status:voluntary_ctxt_switches        1.00      5.00      5.00      5.00    0.00

----------------------------------------------------------------------------------------------------
Top 30 APEX Timers sorted by tot/thr aggregated by mean
----------------------------------------------------------------------------------------------------
                                              total  calls  tot/call  yields  threads  tot/thr  %total  %wall
Timer
APEX MAIN                                      0.12   1.00      0.12    0.00     1.00     0.12  100.00 100.00
Main Thread: APEX Pthread Wrapper              0.12   1.00      0.12    0.00     1.00     0.12   99.99  99.99
int apex_preload_main(int, char **, char **)   0.12   1.00      0.12    0.00     1.00     0.12   99.92  99.92
pthread_join                                   0.47  16.00      0.03    0.00     8.00     0.06  376.36  47.05
OS Thread: APEX pthread wrapper                1.39  25.00      0.06    0.00    24.00     0.06 1116.56  46.52
execute_native_thread_routine                  1.02  25.00      0.04    8.00    25.00     0.04  821.93  32.88
pthread_create                                 0.01  25.00      0.00    0.00     9.00     0.00   10.77   1.20
pthread_detach                                 0.00   9.00      0.00    0.00     8.00     0.00    0.01   0.00
```

## APEX and task dependency trees

APEX will also capture the dependency between tasks in the sample application. To capture and visualize the task dependency tree, we'll add the `--apex:tasktree` option and use the `apex-treesummary.py` analysis script to visualize the resulting CSV file.

```
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:pthread --apex:tasktree ./build/bin/std_thread_cpp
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
foo : Thread 1 working!
foo : Thread 5 working!
foo : Thread 3 working!
foo_detach : Thread 4 working!
...
Writing: .//apex_tasktree.csv
```

## Using apex-treesummary.py

To see the available options with `apex-treesummary.py`, use the `--help` flag:
```
kehuck1@uan01:~/src/apex-tutorial> apex-treesummary.py --help
usage: apex-treesummary.py [-h] [--filename FILENAME] [--tau] [--dot] [--ascii] [--tlimit N]
                           [--dlimit d] [--qlimit Q] [--rlimit R] [--keep K] [--drop D] [--agg A]
                           [--sort C]

Post-process APEX flat profiles.

optional arguments:
  -h, --help           show this help message and exit
  --filename FILENAME  The filename to parse (default: ./apex_tasktree.csv)
  --tau                Convert to TAU profiles (default: false)
  --dot                Generate DOT file for graphviz (default: false)
  --ascii              Output ASCII tree output (default: true)
  --tlimit N           Limit timers to those with value over N (default: 0)
  --dlimit d           Limit tree to depth of d (default: none)
  --qlimit Q           Limit timers to those in the Q quantile (default: None)
  --rlimit R           Limit data to those in the first R ranks (default: all ranks)
  --keep K             Keep only subtree starting at K (default: "APEX MAIN")
  --drop D             Drop subtree starting at D (default: drop nothing)
  --agg A              Aggregation operation for timers and counters (default: mean)Accepted methods:
                         count   Returns count for each group
                         size    Returns size for each group
                         sum     Returns total sum for each group
                         mean    Returns mean for each group. Same as average()
                         average Returns average for each group. Same as mean()
                         std     Returns standard deviation for each group
                         var     Return var for each group
                         sem     Standard error of the mean of groups
                         min     Returns minimum value for each group
                         max     Returns maximum value for each group
                         first   Returns first value for each group
                         last    Returns last value for each group
                         nth     Returns nth value for each group
  --sort C             Column to sort timers (default: tot/thr)
```
To render an ASCII tree, we will do the following:
```
kehuck1@uan01:~/src/apex-tutorial> apex-treesummary.py --ascii
Reading tasktree...
Read 16 rows
Found 0 ranks, with max graph node index of 15 and depth of 8
building common tree...
Rank 0 ...
1-> 0.124 - 100.000% [1] {min=0.124, max=0.124, mean=0.124, threads=1} APEX MAIN
1 |-> 0.124 - 99.983% [1] {min=0.124, max=0.124, mean=0.124, threads=1} Main Thread: APEX Pthread Wrapper
1 | |-> 0.124 - 99.915% [1] {min=0.124, max=0.124, mean=0.124, threads=1} int apex_preload_main(int, char **, char **)
1 | | |-> 0.102 - 82.583% [8] {min=0.102, max=0.102, mean=0.013, threads=1} pthread_join
1 | | |-> 0.001 - 1.053% [8] {min=0.001, max=0.001, mean=0.000, threads=1} pthread_create
1 | | | |-> 0.537 - 432.823% [8] {min=0.537, max=0.537, mean=0.067, threads=8} OS Thread: APEX pthread wrapper
1 | | | | |-> 0.364 - 293.025% [8] {min=0.364, max=0.364, mean=0.045, threads=8} pthread_join
1 | | | | |-> 0.173 - 139.639% [8] {min=0.173, max=0.173, mean=0.022, threads=8} execute_native_thread_routine
1 | | | | | |-> 0.012 - 9.290% [16] {min=0.012, max=0.012, mean=0.001, threads=8} pthread_create
1 | | | | | | |-> 0.722 - 582.260% [16] {min=0.722, max=0.722, mean=0.045, threads=16} OS Thread: APEX pthread wrapper
1 | | | | | | | |-> 0.722 - 581.959% [16] {min=0.722, max=0.722, mean=0.045, threads=16} execute_native_thread_routine
1 | | | | | |-> 0.000 - 0.007% [8] {min=0.000, max=0.000, mean=0.000, threads=8} pthread_detach
1 |-> 0.000 - 0.130% [1] {min=0.000, max=0.000, mean=0.000, threads=1} pthread_create
1 | |-> 0.124 - 99.993% [1] {min=0.124, max=0.124, mean=0.124, threads=1} OS Thread: APEX pthread wrapper
1 | | |-> 0.124 - 99.949% [1] {min=0.124, max=0.124, mean=0.124, threads=1} execute_native_thread_routine
1 |-> 0.000 - 0.001% [1] {min=0.000, max=0.000, mean=0.000, threads=1} pthread_detach
17 total graph nodes

Task tree also written to tasktree.txt.
```
To generate a DOT file that can be rendered with Graphviz `dot`:
```
kehuck1@uan01:~/src/apex-tutorial> apex-treesummary.py --dot
Reading tasktree...
Read 16 rows
Found 0 ranks, with max graph node index of 15 and depth of 8
building common tree...
Rank 0 ...
Computing new stats...
Building dot file
done.
```
We then render the dot file (requires a graphviz installation):
```
dot -Tpdf -O tasktree.dot
```
![DOT task graph of std_thread_cpp example](figures/std_thread_cpp.dot.svg)

## APEX and tracing

APEX provides a couple output formats for tracing data:
 * OTF2
 * Google Trace Events JSON (Perfetto)
 * Perfetto native output (experimental in APEX)

Let's see what we get when we trace the example:

```
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:pthread --apex:gtrace ./build/bin/std_thread_cpp
```
We should see a `trace_events.0.json.gz` file written to the current working directory. To visualize this trace, open it in [Perfetto](https://perfetto.dev/), which is a web-based trace visualization tool that can be accessed at `https://ui.perfetto.dev/` in your web browser (Google Chrome recommended).

Open the URL, and load the trace from your local computer:
![Perfetto main window](figures/perfetto_intro.png)
After opening the trace you should see all threads from the execution, and when selecting on a thread you should see the flow event tracing it back to the function call that created it:
![Perfetto main window](figures/perfetto_std_thread_cpp.png)

## `std_thread` example with APEX instrumentation

While APEX can extract a lot of information about the program, there are several blind spots. For example, the `doWork()` function is not measured. APEX provides an API for instrumentation [see Reference Manual, C++ API](http://www.nic.uoregon.edu/~khuck/apex_docs/doc/html/namespaceapex.html). In the meantime, let's look at the source code for the `apex_std_thread_cpp` program to see what has been added:

[apex_std_thread.cpp](https://github.com/khuck/apex-tutorial/blob/main/src/C++/std_thread/apex_std_thread.cpp)

Running this example without `apex_exec` will provide some useful information, since APEX is linked into the executable:

```
kehuck1@uan01:~/src/apex-tutorial> ./build/bin/apex_std_thread_cpp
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
foo : Thread 1 working!
foo_detach : Thread 2 working!
foo : Thread 2 working!
foo_detach : Thread 1 working!
foo_detach : Thread 3 working!
foo : Thread 3 working!
foo_detach : Thread 4 working!
foo : Thread 4 working!
foo_detach : Thread 6 working!
foo : Thread 6 working!
foo : Thread 5 working!
foo_detach : Thread 5 working!
foo_detach : Thread 8 working!
foo : Thread 8 working!
foo : Thread 7 working!
foo_detach : Thread 7 working!

Start Date/Time: 25/02/2023 23:51:35
Elapsed time: 0.123706 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 25
Available CPU time on rank 0: 3.09265 seconds
Available CPU time on all ranks: 3.09265 seconds

Counter                                              :  #samp | minimum |    mean  |  maximum |  stddev
---------------------------------------------------------------------------------------------------------
                                      status:Threads :      1       2.00       2.00       2.00       0.00
                                    status:VmData kB :      1   4.16e+05   4.16e+05   4.16e+05       0.00
                                     status:VmExe kB :      1      36.00      36.00      36.00       0.00
                                     status:VmHWM kB :      1   4.31e+04   4.31e+04   4.31e+04       0.00
                                     status:VmLck kB :      1       0.00       0.00       0.00       0.00
                                     status:VmLib kB :      1   1.81e+05   1.81e+05   1.81e+05       0.00
                                     status:VmPTE kB :      1     488.00     488.00     488.00       0.00
                                    status:VmPeak kB :      1   8.56e+05   8.56e+05   8.56e+05       0.00
                                     status:VmPin kB :      1       0.00       0.00       0.00       0.00
                                     status:VmRSS kB :      1   4.31e+04   4.31e+04   4.31e+04       0.00
                                    status:VmSize kB :      1   7.90e+05   7.90e+05   7.90e+05       0.00
                                     status:VmStk kB :      1     160.00     160.00     160.00       0.00
                                    status:VmSwap kB :      1       0.00       0.00       0.00       0.00
                   status:nonvoluntary_ctxt_switches :      1       2.00       2.00       2.00       0.00
                      status:voluntary_ctxt_switches :      1      54.00      54.00      54.00       0.00
---------------------------------------------------------------------------------------------------------

CPU Timers                                           : #calls| #yields| #thread|     mean |    total |  tot/thr | %total | %wall
--------------------------------------------------------------------------------------------------------------------------------
                                           APEX MAIN :      1        0        1       0.12       0.12       0.12   100.0   100.0
                                              doWork :     34        0       10       0.03       0.90       0.09    29.2    73.1
                                                 foo :      8        0        1       0.05       0.36       0.36    11.7   -n/a-
                                          foo_detach :      8        0        1       0.05       0.36       0.36    11.7   -n/a-
        int apex_preload_main(int, char **, char **) :      1        0        1       0.12       0.12       0.12     4.0    99.9
                                          someThread :      1        7        7       0.09       0.09       0.01     2.8    10.0
                                                main :      1        1        1       0.02       0.02       0.02     0.7    17.4
--------------------------------------------------------------------------------------------------------------------------------

                                           APEX Idle :                           1.23    39.8

--------------------------------------------------------------------------------------------------------------------------------
                                        Total timers : 53
```

However, including `--apex:pthread` will provide more useful data, and will allow us to capture the task dependency graph:

```
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:pthread --apex:tasktree ./build/bin/apex_std_thread_cpp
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
foo : Thread 1 working!
foo_detach : Thread 1 working!
foo : Thread 2 working!
foo : Thread 4 working!
foo : Thread 3 working!
foo_detach : Thread 2 working!
foo : Thread 6 working!
foo_detach : Thread 3 working!
foo : Thread 7 working!
foo : Thread 5 working!
foo_detach : Thread 4 working!
foo_detach : Thread 6 working!
foo_detach : Thread 8 working!
foo : Thread 8 working!
foo_detach : Thread 5 working!
foo_detach : Thread 7 working!

Start Date/Time: 25/02/2023 23:53:13
Elapsed time: 0.123607 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 25
Available CPU time on rank 0: 3.09018 seconds
Available CPU time on all ranks: 3.09018 seconds

Counter                                              :  #samp | minimum |    mean  |  maximum |  stddev
---------------------------------------------------------------------------------------------------------
                               1 Minute Load average :      1       1.56       1.56       1.56       0.00
                                      status:Threads :      1       2.00       2.00       2.00       0.00
                                    status:VmData kB :      1   4.16e+05   4.16e+05   4.16e+05       0.00
                                     status:VmExe kB :      1      36.00      36.00      36.00       0.00
                                     status:VmHWM kB :      1   4.30e+04   4.30e+04   4.30e+04       0.00
                                     status:VmLck kB :      1       0.00       0.00       0.00       0.00
                                     status:VmLib kB :      1   1.81e+05   1.81e+05   1.81e+05       0.00
                                     status:VmPTE kB :      1     484.00     484.00     484.00       0.00
                                    status:VmPeak kB :      1   8.56e+05   8.56e+05   8.56e+05       0.00
                                     status:VmPin kB :      1       0.00       0.00       0.00       0.00
                                     status:VmRSS kB :      1   4.30e+04   4.30e+04   4.30e+04       0.00
                                    status:VmSize kB :      1   7.90e+05   7.90e+05   7.90e+05       0.00
                                     status:VmStk kB :      1     160.00     160.00     160.00       0.00
                                    status:VmSwap kB :      1       0.00       0.00       0.00       0.00
                   status:nonvoluntary_ctxt_switches :      1       2.00       2.00       2.00       0.00
                      status:voluntary_ctxt_switches :      1      12.00      12.00      12.00       0.00
---------------------------------------------------------------------------------------------------------

CPU Timers                                           : #calls| #yields| #thread|     mean |    total |  tot/thr | %total | %wall
--------------------------------------------------------------------------------------------------------------------------------
                                           APEX MAIN :      1        0        1       0.12       0.12       0.12   100.0   100.0
                     OS Thread: APEX pthread wrapper :     25        0       24       0.06       1.38       0.06    44.6    46.5
                       execute_native_thread_routine :     25        8       25       0.04       1.02       0.04    32.8    32.8
                                              doWork :     34        0       25       0.03       0.90       0.04    29.2    29.2
                                        pthread_join :     16        0        8       0.03       0.47       0.06    15.1    47.0
                                          foo_detach :      8        0        7       0.05       0.36       0.05    11.7    41.8
                                                 foo :      8        0        7       0.05       0.36       0.05    11.7    41.7
                                          someThread :      8        8        8       0.02       0.17       0.02     5.5    17.1
                   Main Thread: APEX Pthread Wrapper :      1        0        1       0.12       0.12       0.12     4.0   100.0
        int apex_preload_main(int, char **, char **) :      1        0        1       0.12       0.12       0.12     4.0    99.9
                                                main :      1        1        1       0.02       0.02       0.02     0.7    17.4
                                      pthread_create :     25        0        9       0.00       0.01       0.00     0.2     0.7
                                      pthread_detach :      9        0        8       0.00       0.00       0.00     0.0     0.0
--------------------------------------------------------------------------------------------------------------------------------


--------------------------------------------------------------------------------------------------------------------------------
                                        Total timers : 161
Writing: .//apex_tasktree.csv
kehuck1@uan01:~/src/apex-tutorial> apex-treesummary.py --ascii --dot
Reading tasktree...
Read 24 rows
Found 0 ranks, with max graph node index of 23 and depth of 12
building common tree...
Rank 0 ...
1-> 0.124 - 100.000% [1] {min=0.124, max=0.124, mean=0.124, threads=1} APEX MAIN
1 |-> 0.124 - 99.984% [1] {min=0.124, max=0.124, mean=0.124, threads=1} Main Thread: APEX Pthread Wrapper
1 | |-> 0.124 - 99.915% [1] {min=0.124, max=0.124, mean=0.124, threads=1} int apex_preload_main(int, char **, char **)
1 | | |-> 0.102 - 82.455% [8] {min=0.102, max=0.102, mean=0.013, threads=1} pthread_join
1 | | |-> 0.022 - 17.406% [1] {min=0.022, max=0.022, mean=0.022, threads=1} main
1 | | | |-> 0.020 - 16.284% [2] {min=0.020, max=0.020, mean=0.010, threads=1} doWork
1 | | | |-> 0.001 - 1.085% [8] {min=0.001, max=0.001, mean=0.000, threads=1} pthread_create
1 | | | | |-> 0.532 - 430.647% [8] {min=0.532, max=0.532, mean=0.067, threads=8} OS Thread: APEX pthread wrapper
1 | | | | | |-> 0.363 - 293.833% [8] {min=0.363, max=0.363, mean=0.045, threads=8} pthread_join
1 | | | | | |-> 0.169 - 136.702% [8] {min=0.169, max=0.169, mean=0.021, threads=8} execute_native_thread_routine
1 | | | | | | |-> 0.169 - 136.577% [8] {min=0.169, max=0.169, mean=0.021, threads=8} someThread
1 | | | | | | | |-> 0.162 - 130.663% [16] {min=0.162, max=0.162, mean=0.010, threads=8} doWork
1 | | | | | | | |-> 0.006 - 4.722% [16] {min=0.006, max=0.006, mean=0.000, threads=8} pthread_create
1 | | | | | | | | |-> 0.723 - 584.839% [16] {min=0.723, max=0.723, mean=0.045, threads=16} OS Thread: APEX pthread wrapper
1 | | | | | | | | | |-> 0.723 - 584.617% [16] {min=0.723, max=0.723, mean=0.045, threads=16} execute_native_thread_routine
1 | | | | | | | | | | |-> 0.361 - 292.270% [8] {min=0.361, max=0.361, mean=0.045, threads=8} foo_detach
1 | | | | | | | | | | | |-> 0.361 - 291.811% [8] {min=0.361, max=0.361, mean=0.045, threads=8} doWork
1 | | | | | | | | | | |-> 0.361 - 292.172% [8] {min=0.361, max=0.361, mean=0.045, threads=8} foo
1 | | | | | | | | | | | |-> 0.361 - 291.777% [8] {min=0.361, max=0.361, mean=0.045, threads=8} doWork
1 | | | | | | | |-> 0.000 - 0.008% [8] {min=0.000, max=0.000, mean=0.000, threads=8} pthread_detach
1 |-> 0.000 - 0.115% [1] {min=0.000, max=0.000, mean=0.000, threads=1} pthread_create
1 | |-> 0.124 - 99.956% [1] {min=0.124, max=0.124, mean=0.124, threads=1} OS Thread: APEX pthread wrapper
1 | | |-> 0.123 - 99.908% [1] {min=0.123, max=0.123, mean=0.123, threads=1} execute_native_thread_routine
1 |-> 0.000 - 0.002% [1] {min=0.000, max=0.000, mean=0.000, threads=1} pthread_detach
25 total graph nodes

Task tree also written to tasktree.txt.
Computing new stats...
Building dot file
done.
```
![DOT task graph of apex_std_thread_cpp example](figures/apex_std_thread_cpp.dot.svg)

An observant user will notice that unlike the C example, the `someFunction` and `foo` functions were not captured twice - they were only captured once by the instrumentation and the `pthread_create` wrapper captured `execute_native_thread_routine`.

## `std_thread_cpp` example with compiler instrumentation

A similar example using compiler-based instrumentation (i.e. `-finstrument-functions`) is provided with the `std_thread_inst_cpp` executable. It is the same source code as [std_thread_cpp](https://github.com/khuck/apex-tutorial/blob/main/src/C++/std_thread/std_thread.cpp), however it was compiled with compiler instrumentation flags (where supported, see [CMakeLists.txt](https://github.com/khuck/apex-tutorial/blob/7fc95aebfd1b115c543a193d5ec84c34e15f9ec3/src/C/pthread/CMakeLists.txt#L14-L22)). Running this example without `apex_exec` should give the same output as the `std_thread_cpp` example. However, running with `apex_exec` will provide implementations of the `__cyg_profile_func_enter` and `__cyg_profile_func_exit` symbols, and APEX will time all instrumented functions:
```
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:pthread --apex:tasktree ./build/bin/std_thread_inst_cpp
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
foo : Thread 1 working!
foo_detach : Thread 1 working!
foo : Thread 2 working!
foo_detach : Thread 3 working!
foo : Thread 3 working!
foo : Thread 6 working!
foo_detach : Thread 2 working!
foo : Thread 4 working!
foo_detach : Thread 6 working!
foo_detach : Thread 5 working!
foo_detach : Thread 4 working!
foo : Thread 8 working!
foo : Thread 5 working!
foo_detach : Thread 8 working!
foo : Thread 7 working!
foo_detach : Thread 7 working!

Start Date/Time: 26/02/2023 00:07:49
Elapsed time: 0.123135 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 25
Available CPU time on rank 0: 3.07838 seconds
Available CPU time on all ranks: 3.07838 seconds

Counter                                              :  #samp | minimum |    mean  |  maximum |  stddev
---------------------------------------------------------------------------------------------------------
                               1 Minute Load average :      1       1.20       1.20       1.20       0.00
                                      status:Threads :      1       2.00       2.00       2.00       0.00
                                    status:VmData kB :      1   4.16e+05   4.16e+05   4.16e+05       0.00
                                     status:VmExe kB :      1      32.00      32.00      32.00       0.00
                                     status:VmHWM kB :      1   4.20e+04   4.20e+04   4.20e+04       0.00
                                     status:VmLck kB :      1       0.00       0.00       0.00       0.00
                                     status:VmLib kB :      1   1.81e+05   1.81e+05   1.81e+05       0.00
                                     status:VmPTE kB :      1     496.00     496.00     496.00       0.00
                                    status:VmPeak kB :      1   8.56e+05   8.56e+05   8.56e+05       0.00
                                     status:VmPin kB :      1       0.00       0.00       0.00       0.00
                                     status:VmRSS kB :      1   4.20e+04   4.20e+04   4.20e+04       0.00
                                    status:VmSize kB :      1   7.90e+05   7.90e+05   7.90e+05       0.00
                                     status:VmStk kB :      1     160.00     160.00     160.00       0.00
                                    status:VmSwap kB :      1       0.00       0.00       0.00       0.00
                   status:nonvoluntary_ctxt_switches :      1       1.00       1.00       1.00       0.00
                      status:voluntary_ctxt_switches :      1       8.00       8.00       8.00       0.00
---------------------------------------------------------------------------------------------------------

CPU Timers                                           : #calls| #yields| #thread|     mean |    total |  tot/thr | %total | %wall
--------------------------------------------------------------------------------------------------------------------------------
                                           APEX MAIN :      1        0        1       0.12       0.12       0.12   100.0   100.0
                     OS Thread: APEX pthread wrapper :     25        0       24       0.06       1.38       0.06    44.8    46.7
                       execute_native_thread_routine :     25        8       25       0.04       1.02       0.04    33.0    33.0
                                        pthread_join :     16        0        8       0.03       0.46       0.06    15.1    47.2
std::thread::_State_impl<std::thread::_Invoker<std:… :      8        0        7       0.05       0.36       0.05    11.8    42.0
std::__future_base::_Async_state_impl<std::thread::… :      8        0        7       0.05       0.36       0.05    11.8    42.0
std::call_once<void (std::__future_base::_State_bas… :      8        0        7       0.05       0.36       0.05    11.8    42.0
std::__future_base::_State_baseV2::_M_do_set(std::f… :      8        0        7       0.05       0.36       0.05    11.7    41.9
std::_Function_handler<std::unique_ptr<std::__futur… :      8        0        7       0.05       0.36       0.05    11.7    41.9
std::__future_base::_Task_setter<std::unique_ptr<st… :      8        0        7       0.05       0.36       0.05    11.7    41.9
                                            foo(int) :      8        0        7       0.05       0.36       0.05    11.7    41.9
std::thread::_State_impl<std::thread::_Invoker<std:… :      8        0        7       0.05       0.36       0.05    11.7    41.9
                                     foo_detach(int) :      8        0        7       0.05       0.36       0.05    11.7    41.9
std::thread::_State_impl<std::thread::_Invoker<std:… :      8        8        8       0.02       0.17       0.02     5.5    17.2
                                     someThread(int) :      8        8        8       0.02       0.17       0.02     5.5    17.2
                   Main Thread: APEX Pthread Wrapper :      1        0        1       0.12       0.12       0.12     4.0   100.0
        int apex_preload_main(int, char **, char **) :      1        0        1       0.12       0.12       0.12     4.0    99.9
                                                main :      1        0        1       0.12       0.12       0.12     4.0    99.9
                                      pthread_create :     25        0        9       0.00       0.01       0.00     0.2     0.6
std::future<std::result_of<std::decay<int (&)(int)>… :      8        0        7       0.00       0.00       0.00     0.1     0.4
std::__future_base::_Async_state_impl<std::thread::… :      8        0        7       0.00       0.00       0.00     0.1     0.3
std::__cxx11::basic_string<char, std::char_traits<c… :     57        0       27       0.00       0.00       0.00     0.0     0.0
     std::__basic_future<int>::_M_get_result() const :      8        8        8       0.00       0.00       0.00     0.0     0.0
std::__future_base::_Async_state_commonV2::_M_compl… :      8        8        8       0.00       0.00       0.00     0.0     0.0
std::_Sp_counted_ptr_inplace<std::__future_base::_A… :      8        0        7       0.00       0.00       0.00     0.0     0.0
std::__future_base::_Async_state_impl<std::thread::… :      8        0        7       0.00       0.00       0.00     0.0     0.0
std::__cxx11::basic_string<char, std::char_traits<c… :    102        0       27       0.00       0.00       0.00     0.0     0.0
      std::__future_base::_Result<int>::_M_destroy() :      8        0        7       0.00       0.00       0.00     0.0     0.0
std::call_once<void (std::thread::*)(), std::thread… :      8        8        8       0.00       0.00       0.00     0.0     0.0
std::thread::_State_impl<std::thread::_Invoker<std:… :      8        0        7       0.00       0.00       0.00     0.0     0.0
std::thread::_State_impl<std::thread::_Invoker<std:… :      8        0        7       0.00       0.00       0.00     0.0     0.0
                                      pthread_detach :      9        0        8       0.00       0.00       0.00     0.0     0.0
std::thread::_State_impl<std::thread::_Invoker<std:… :      8        0        7       0.00       0.00       0.00     0.0     0.0
std::_Function_base::_Base_manager<std::__future_ba… :      8        0        7       0.00       0.00       0.00     0.0     0.0
        std::__future_base::_Result<int>::~_Result() :      8        0        7       0.00       0.00       0.00     0.0     0.0
std::_Sp_counted_ptr_inplace<std::__future_base::_A… :      8        0        7       0.00       0.00       0.00     0.0     0.0
std::_Sp_counted_ptr_inplace<std::__future_base::_A… :      8        0        7       0.00       0.00       0.00     0.0     0.0
--------------------------------------------------------------------------------------------------------------------------------


--------------------------------------------------------------------------------------------------------------------------------
                                        Total timers : 470
Writing: .//apex_tasktree.csv
kehuck1@uan01:~/src/apex-tutorial> apex-treesummary.py --ascii --dot
Reading tasktree...
Read 50 rows
Found 0 ranks, with max graph node index of 49 and depth of 20
building common tree...
Rank 0 ...
1-> 0.123 - 100.000% [1] {min=0.123, max=0.123, mean=0.123, threads=1} APEX MAIN
1 |-> 0.123 - 99.962% [1] {min=0.123, max=0.123, mean=0.123, threads=1} Main Thread: APEX Pthread Wrapper
1 | |-> 0.123 - 99.871% [1] {min=0.123, max=0.123, mean=0.123, threads=1} int apex_preload_main(int, char **, char **)
1 | | |-> 0.123 - 99.864% [1] {min=0.123, max=0.123, mean=0.123, threads=1} main
1 | | | |-> 0.102 - 82.609% [8] {min=0.102, max=0.102, mean=0.013, threads=1} pthread_join
1 | | | |-> 0.001 - 0.857% [8] {min=0.001, max=0.001, mean=0.000, threads=1} pthread_create
1 | | | | |-> 0.533 - 432.802% [8] {min=0.533, max=0.533, mean=0.067, threads=8} OS Thread: APEX pthread wrapper
1 | | | | | |-> 0.363 - 294.949% [8] {min=0.363, max=0.363, mean=0.045, threads=8} pthread_join
1 | | | | | |-> 0.170 - 137.732% [8] {min=0.170, max=0.170, mean=0.021, threads=8} execute_native_thread_routine
1 | | | | | | |-> 0.169 - 137.636% [8] {min=0.169, max=0.169, mean=0.021, threads=8} std::thread::_State_impl<std::thread::_Invoker<std::tuple<int (*)(int), unsigned long> > >::_M_run()
1 | | | | | | | |-> 0.169 - 137.577% [8] {min=0.169, max=0.169, mean=0.021, threads=8} someThread(int)
1 | | | | | | | | |-> 0.004 - 3.042% [8] {min=0.004, max=0.004, mean=0.000, threads=8} std::future<std::result_of<std::decay<int (&)(int)>::type (std::decay<int>::type)>::type> std::async<int (&)(int), int>(std::launch, int (&)(int), int&&)
1 | | | | | | | | | |-> 0.003 - 2.316% [8] {min=0.003, max=0.003, mean=0.000, threads=8} std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int>::_Async_state_impl(std::thread::_Invoker<std::tuple<int (*)(int), int> >&&)
1 | | | | | | | | | | |-> 0.003 - 2.226% [8] {min=0.003, max=0.003, mean=0.000, threads=8} pthread_create
1 | | | | | | | | | | | |-> 0.362 - 294.169% [8] {min=0.362, max=0.362, mean=0.045, threads=8} OS Thread: APEX pthread wrapper
1 | | | | | | | | | | | | |-> 0.362 - 294.067% [8] {min=0.362, max=0.362, mean=0.045, threads=8} execute_native_thread_routine
1 | | | | | | | | | | | | | |-> 0.362 - 293.977% [8] {min=0.362, max=0.362, mean=0.045, threads=8} std::thread::_State_impl<std::thread::_Invoker<std::tuple<std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int>::_Async_state_impl(std::thread::_Invoker<std::tuple<int (*)(int), int> >&&)::{lambda()#1}> > >::_M_run()
1 | | | | | | | | | | | | | | |-> 0.362 - 293.930% [8] {min=0.362, max=0.362, mean=0.045, threads=8} std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int>::_Async_state_impl(std::thread::_Invoker<std::tuple<int (*)(int), int> >&&)::{lambda()#1}::operator()() const
1 | | | | | | | | | | | | | | | |-> 0.362 - 293.819% [8] {min=0.362, max=0.362, mean=0.045, threads=8} std::call_once<void (std::__future_base::_State_baseV2::*)(std::function<std::unique_ptr<std::__future_base::_Result_base, std::__future_base::_Result_base::_Deleter> ()>*, bool*), std::__future_base::_State_baseV2*, std::function<std::unique_ptr<std::__future_base::_Result_base, std::__future_base::_Result_base::_Deleter> ()>*, bool*>(std::once_flag&, void (std::__future_base::_State_baseV2::*&&)(std::function<std::unique_ptr<std::__future_base::_Result_base, std::__future_base::_Result_base::_Deleter> ()>*, bool*), std::__future_base::_State_baseV2*&&, std::function<std::unique_ptr<std::__future_base::_Result_base, std::__future_base::_Result_base::_Deleter> ()>*&&, bool*&&)::{lambda()#2}::__invoke()
1 | | | | | | | | | | | | | | | | |-> 0.361 - 293.417% [8] {min=0.361, max=0.361, mean=0.045, threads=8} std::__future_base::_State_baseV2::_M_do_set(std::function<std::unique_ptr<std::__future_base::_Result_base, std::__future_base::_Result_base::_Deleter> ()>*, bool*)
1 | | | | | | | | | | | | | | | | | |-> 0.361 - 293.371% [8] {min=0.361, max=0.361, mean=0.045, threads=8} std::_Function_handler<std::unique_ptr<std::__future_base::_Result_base, std::__future_base::_Result_base::_Deleter> (), std::__future_base::_Task_setter<std::unique_ptr<std::__future_base::_Result<int>, std::__future_base::_Result_base::_Deleter>, std::thread::_Invoker<std::tuple<int (*)(int), int> >, int> >::_M_invoke(std::_Any_data const&)
1 | | | | | | | | | | | | | | | | | | |-> 0.361 - 293.328% [8] {min=0.361, max=0.361, mean=0.045, threads=8} std::__future_base::_Task_setter<std::unique_ptr<std::__future_base::_Result<int>, std::__future_base::_Result_base::_Deleter>, std::thread::_Invoker<std::tuple<int (*)(int), int> >, int>::operator()() const
1 | | | | | | | | | | | | | | | | | | | |-> 0.361 - 293.266% [8] {min=0.361, max=0.361, mean=0.045, threads=8} foo(int)
1 | | | | | | | | | | | | | | | |-> 0.000 - 0.006% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::_Function_base::_Base_manager<std::__future_base::_Task_setter<std::unique_ptr<std::__future_base::_Result<int>, std::__future_base::_Result_base::_Deleter>, std::thread::_Invoker<std::tuple<int (*)(int), int> >, int> >::_M_manager(std::_Any_data&, std::_Any_data const&, std::_Manager_operation)
1 | | | | | | | | | | | | | |-> 0.000 - 0.010% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::thread::_State_impl<std::thread::_Invoker<std::tuple<std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int>::_Async_state_impl(std::thread::_Invoker<std::tuple<int (*)(int), int> >&&)::{lambda()#1}> > >::~_State_impl()
1 | | | | | | | | | |-> 0.000 - 0.006% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::_Sp_counted_ptr_inplace<std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int>, std::allocator<std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int> >, (__gnu_cxx::_Lock_policy)2>::_M_get_deleter(std::type_info const&)
1 | | | | | | | | |-> 0.003 - 2.100% [8] {min=0.003, max=0.003, mean=0.000, threads=8} pthread_create
1 | | | | | | | | | |-> 0.361 - 293.385% [8] {min=0.361, max=0.361, mean=0.045, threads=8} OS Thread: APEX pthread wrapper
1 | | | | | | | | | | |-> 0.361 - 293.291% [8] {min=0.361, max=0.361, mean=0.045, threads=8} execute_native_thread_routine
1 | | | | | | | | | | | |-> 0.361 - 293.079% [8] {min=0.361, max=0.361, mean=0.045, threads=8} std::thread::_State_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> > >::_M_run()
1 | | | | | | | | | | | | |-> 0.361 - 293.020% [8] {min=0.361, max=0.361, mean=0.045, threads=8} foo_detach(int)
1 | | | | | | | | | | | |-> 0.000 - 0.009% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::thread::_State_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> > >::~_State_impl()
1 | | | | | | | | |-> 0.000 - 0.207% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::__basic_future<int>::_M_get_result() const
1 | | | | | | | | | |-> 0.000 - 0.140% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::__future_base::_Async_state_commonV2::_M_complete_async()
1 | | | | | | | | | | |-> 0.000 - 0.035% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::call_once<void (std::thread::*)(), std::thread*>(std::once_flag&, void (std::thread::*&&)(), std::thread*&&)::{lambda()#2}::__invoke()
1 | | | | | | | | |-> 0.000 - 0.112% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::_Sp_counted_ptr_inplace<std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int>, std::allocator<std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int> >, (__gnu_cxx::_Lock_policy)2>::_M_dispose()
1 | | | | | | | | | |-> 0.000 - 0.080% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int>::~_Async_state_impl()
1 | | | | | | | | | | |-> 0.000 - 0.043% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::__future_base::_Result<int>::_M_destroy()
1 | | | | | | | | | | | |-> 0.000 - 0.006% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::__future_base::_Result<int>::~_Result()
1 | | | | | | | | |-> 0.000 - 0.006% [8] {min=0.000, max=0.000, mean=0.000, threads=8} pthread_detach
1 | | | | | | | | |-> 0.000 - 0.003% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::_Sp_counted_ptr_inplace<std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int>, std::allocator<std::__future_base::_Async_state_impl<std::thread::_Invoker<std::tuple<int (*)(int), int> >, int> >, (__gnu_cxx::_Lock_policy)2>::_M_destroy()
1 | | | | | | |-> 0.000 - 0.007% [8] {min=0.000, max=0.000, mean=0.000, threads=8} std::thread::_State_impl<std::thread::_Invoker<std::tuple<int (*)(int), unsigned long> > >::~_State_impl()
1 |-> 0.000 - 0.286% [57] {min=0.000, max=0.000, mean=0.000, threads=27} std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_replace(unsigned long, unsigned long, char const*, unsigned long)
1 | |-> 0.000 - 0.018% [26] {min=0.000, max=0.000, mean=0.000, threads=26} std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_mutate(unsigned long, unsigned long, char const*, unsigned long)
1 |-> 0.000 - 0.123% [1] {min=0.000, max=0.000, mean=0.000, threads=1} pthread_create
1 | |-> 0.123 - 99.904% [1] {min=0.123, max=0.123, mean=0.123, threads=1} OS Thread: APEX pthread wrapper
1 | | |-> 0.123 - 99.861% [1] {min=0.123, max=0.123, mean=0.123, threads=1} execute_native_thread_routine
1 | | | |-> 0.000 - 0.005% [4] {min=0.000, max=0.000, mean=0.000, threads=1} std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_mutate(unsigned long, unsigned long, char const*, unsigned long)
1 |-> 0.000 - 0.027% [72] {min=0.000, max=0.000, mean=0.000, threads=1} std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_mutate(unsigned long, unsigned long, char const*, unsigned long)
1 |-> 0.000 - 0.001% [1] {min=0.000, max=0.000, mean=0.000, threads=1} pthread_detach
51 total graph nodes

Task tree also written to tasktree.txt.
Computing new stats...
Building dot file
done.
```

![DOT task graph of std_thread_inst_cpp example](figures/std_thread_inst_cpp.dot.svg)

## `std_thread` example with APEX instrumentation...and dependencies

The final example with std::threads uses the APEX C++ api to include task dependencies without requiring the POSIX thread wrappers.

[apex_deps_std_thread.cpp](https://github.com/khuck/apex-tutorial/blob/main/src/C++/std_thread/apex_deps_std_thread.cpp)

In this example, we see that the thread functions now include an extra parameter, the parent APEX `std::shared_ptr<apex::task_wrapper>` object. APEX takes advantage of `shared_ptr` objects to make sure variables aren't referenced after they go out of scope. In this case, we are passing the parent task in to the `apex::scoped_timer` call in order to track the dependency. Fortunately, for many other runtime models this dependency tracking is done automatically. When we run the example, we'll see that the task dependencies are captured without the POSIX wrappers.

```
kehuck1@uan01:~/src/apex-tutorial> apex_exec --apex:tasktree ./build/bin/apex_deps_std_thread_cpp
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
foo : Thread 1 working!
foo : Thread 4 working!
foo_detach : Thread 4 working!
foo_detach : Thread 1 working!
foo : Thread 3 working!
foo_detach : Thread 3 working!
foo_detach : Thread 2 working!
foo : Thread 2 working!
foo_detach : Thread 7 working!
foo : Thread 7 working!
foo : Thread 6 working!
foo : Thread 5 working!
foo : Thread 8 working!
foo_detach : Thread 5 working!
foo_detach : Thread 8 working!
foo_detach : Thread 6 working!

Start Date/Time: 26/02/2023 00:19:54
Elapsed time: 0.123356 seconds
Total processes detected: 1
HW Threads detected on rank 0: 256
Worker Threads observed on rank 0: 25
Available CPU time on rank 0: 3.08389 seconds
Available CPU time on all ranks: 3.08389 seconds

Counter                                              :  #samp | minimum |    mean  |  maximum |  stddev
---------------------------------------------------------------------------------------------------------
                               1 Minute Load average :      1       1.48       1.48       1.48       0.00
                                      status:Threads :      1       2.00       2.00       2.00       0.00
                                    status:VmData kB :      1   4.16e+05   4.16e+05   4.16e+05       0.00
                                     status:VmExe kB :      1      40.00      40.00      40.00       0.00
                                     status:VmHWM kB :      1   4.30e+04   4.30e+04   4.30e+04       0.00
                                     status:VmLck kB :      1       0.00       0.00       0.00       0.00
                                     status:VmLib kB :      1   1.81e+05   1.81e+05   1.81e+05       0.00
                                     status:VmPTE kB :      1     480.00     480.00     480.00       0.00
                                    status:VmPeak kB :      1   8.56e+05   8.56e+05   8.56e+05       0.00
                                     status:VmPin kB :      1       0.00       0.00       0.00       0.00
                                     status:VmRSS kB :      1   4.30e+04   4.30e+04   4.30e+04       0.00
                                    status:VmSize kB :      1   7.90e+05   7.90e+05   7.90e+05       0.00
                                     status:VmStk kB :      1     160.00     160.00     160.00       0.00
                                    status:VmSwap kB :      1       0.00       0.00       0.00       0.00
                   status:nonvoluntary_ctxt_switches :      1       2.00       2.00       2.00       0.00
                      status:voluntary_ctxt_switches :      1       8.00       8.00       8.00       0.00
---------------------------------------------------------------------------------------------------------

CPU Timers                                           : #calls| #yields| #thread|     mean |    total |  tot/thr | %total | %wall
--------------------------------------------------------------------------------------------------------------------------------
                                           APEX MAIN :      1        0        1       0.12       0.12       0.12   100.0   100.0
                                              doWork :     34        0       10       0.03       0.90       0.09    29.3    73.2
                                                 foo :      8        0        1       0.05       0.36       0.36    11.7   -n/a-
                                          foo_detach :      8        0        1       0.05       0.36       0.36    11.7   -n/a-
        int apex_preload_main(int, char **, char **) :      1        0        1       0.12       0.12       0.12     4.0    99.9
                                          someThread :      1        7        7       0.09       0.09       0.01     2.9    10.3
                                                main :      1        1        1       0.02       0.02       0.02     0.7    17.7
--------------------------------------------------------------------------------------------------------------------------------

                                           APEX Idle :                           1.22    39.7

--------------------------------------------------------------------------------------------------------------------------------
                                        Total timers : 53
Writing: .//apex_tasktree.csv
kehuck1@uan01:~/src/apex-tutorial> apex-treesummary.py --ascii --dot
Reading tasktree...
Read 10 rows
Found 0 ranks, with max graph node index of 9 and depth of 5
building common tree...
Rank 0 ...
1-> 0.123 - 100.000% [1] {min=0.123, max=0.123, mean=0.123, threads=1} APEX MAIN
1 |-> 0.123 - 99.932% [1] {min=0.123, max=0.123, mean=0.123, threads=1} int apex_preload_main(int, char **, char **)
1 | |-> 0.022 - 17.692% [1] {min=0.022, max=0.022, mean=0.022, threads=1} main
1 | | |-> 0.089 - 71.864% [1] {min=0.089, max=0.089, mean=0.089, threads=8} someThread
1 | | | |-> 0.362 - 293.609% [8] {min=0.362, max=0.362, mean=0.045, threads=1} foo
1 | | | | |-> 0.361 - 292.383% [8] {min=0.361, max=0.361, mean=0.045, threads=1} doWork
1 | | | |-> 0.362 - 293.105% [8] {min=0.362, max=0.362, mean=0.045, threads=1} foo_detach
1 | | | | |-> 0.361 - 292.345% [8] {min=0.361, max=0.361, mean=0.045, threads=1} doWork
1 | | | |-> 0.161 - 130.697% [16] {min=0.161, max=0.161, mean=0.010, threads=8} doWork
1 | | |-> 0.020 - 16.323% [2] {min=0.020, max=0.020, mean=0.010, threads=1} doWork
11 total graph nodes

Task tree also written to tasktree.txt.
Computing new stats...
Building dot file
done.
```
![DOT task graph of apex_deps_std_thread_cpp example](figures/apex_deps_std_thread_cpp.dot.svg)
