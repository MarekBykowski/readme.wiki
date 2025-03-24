## Perf

```
root@fvp-base:~# perf stat wget http://downloads.yoctoproject.org/mirror/sources/linux-2.6.19.2.tar.bz2
Connecting to downloads.yoctoproject.org (37.27.135.249:80)
saving to 'linux-2.6.19.2.tar.bz2'
linux-2.6.19.2.tar.b 100% |***************************************************************************************| 40.7M  0:00:00 ETA
'linux-2.6.19.2.tar.bz2' saved

 Performance counter stats for 'wget http://downloads.yoctoproject.org/mirror/sources/linux-2.6.19.2.tar.bz2':

           1400.08 msec task-clock                       #    0.202 CPUs utilized             
               221      context-switches                 #  157.848 /sec                      
                 0      cpu-migrations                   #    0.000 /sec                      
                80      page-faults                      #   57.140 /sec                      
         138323644      cycles                           #    0.099 GHz                       
         138323644      instructions                     #    1.00  insn per cycle            
          13721653      branches                         #    9.801 M/sec                     
                 0      branch-misses                                                         

       6.934882790 seconds time elapsed

       0.035931000 seconds user
       1.373390000 seconds sys
```


## Ftrace

`ftrace` essentially refers to everything included in the `/sys/kernel/debug/tracing` directory of the mounted debugfs filesystem

```
# mount -t debugfs nodev /sys/kernel/debug
# cd /sys/kernel/debug/tracing
# echo <pid-of-berserk-task> > set_ftrace_pid
# echo function > current_tracer
# cat trace
```

### trace-cmd

`trace-cmd` is an extensive command-line “wrapper” interface that hides the details of all the individual files in `/sys/kernel/debug/tracing`.

List available tracers
```
$ trace-cmd list -t
blk function_graph function nop
``` 

Enable one from the list, eg. `function` tracer 
```
trace-cmd start -p function
```

Show only 50 lines of the trace output, then `stop` and `clear`
```
trace-cmd show | head -n 50
trace-cmd stop
trace-cmd clear
```

Pick another `tracer `function_graph`
```
trace-cmd start -p function_graph
trace-cmd show | head -n 50
trace-cmd stop
trace-cmd clear
```

If you want to see more depth
```
trace-cmd start -p function_graph --max-graph-depth 5
trace-cmd show | head -n 50
trace-cmd stop
trace-cmd clear
```

#### Trace specific function

Show all available functions to trace
```
trace-cmd list -f
```

Show starting `ext4_`
```
trace-cmd list -f | grep ^ext4_
```

Trace all `ext4_` and play back
```
trace-cmd record -l ext4_* -p function_graph
trace-cmd report | head -20
```

## Stack trace

### Use `/sys/kernel/debug/tracing`

The stack tracer is built form the function tracer infrastructure. It does not uses the Ftrace ring buffer, but it does use the function tracer to hook into every function call.

```
echo 1 > /proc/sys/kernel/stack_tracer_enabled
```

See the stack back trace of the largest stack that was encountered when the stack tracer is activated
```
cat /sys/kernel/debug/tracing/stack_trace
```

See the max size used through the run
```
# cat /sys/kernel/debug/tracing/stack_max_size
3848
```

### Use `trace-cmd`

```
root@fvp-base:~# trace-cmd stack --help

trace-cmd version 3.1.5 (18233e4c32857cb7ddd4960beeec8360ed834fc5+)

usage:
 trace-cmd stack [--start][--stop][--reset]
          --start  enable the stack tracer
          --stop   disable the stack tracer
          --reset  reset the maximum stack found
          --verbose 'level' Set the desired log level
```


