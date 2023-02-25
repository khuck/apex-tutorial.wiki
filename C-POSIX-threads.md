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
