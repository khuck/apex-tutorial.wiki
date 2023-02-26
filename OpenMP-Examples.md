The following example will introduce APEX using the OpenMP programming model.

## Source Code

Any of the following examples can be used with the following instructions:

 * [ompt_reduction.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/openmp/ompt_reduction.c)
 * [ompt_sync_region_wait.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/openmp/ompt_sync_region_wait.c)
 * [ompt_thread.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/openmp/ompt_thread.c)
 * [ompt_master.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/openmp/ompt_master.c)
 * [ompt_sections.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/openmp/ompt_sections.c)
 * [ompt_parallel_region.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/openmp/ompt_parallel_region.c)
 * [ompt_single.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/openmp/ompt_single.c)
 * [ompt_task.c](https://github.com/khuck/apex-tutorial/blob/main/src/C/openmp/ompt_task.c)

## Running the simple example

As described in [C POSIX Pthreads](C-POSIX-threads) and [Standard C++ threads](Standard-CPP-threads), APEX provides the `apex_exec` wrapper script to preload the APEX measurement library and set appropriate environment variables. There are three options that are relevant to OpenMP support:

```
    --apex:ompt                   enable OpenMP profiling (requires runtime support)
    --apex:ompt_simple            only enable OpenMP Tools required events
    --apex:ompt_details           enable all OpenMP Tools events
```

## Running the simple example with APEX

## Running the simple example with APEX and OMPT support

## Running the simple example with APEX and OMPT details

## Running the simple example with APEX and OMPT simple

## APEX and tracing OpenMP

