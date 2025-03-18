```
# mount -t debugfs nodev /sys/kernel/debug
# cd /sys/kernel/debug/tracing
# echo <pid-of-berserk-task> > set_ftrace_pid
# echo function > current_tracer
# cat trace
```

## Perf

## Ftrace

### trace-cmd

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

Pick another `tracer`, `function_graph`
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

### Stack trace

#### Raw aka use files in `/sys/kernel/debug/tracing`

https://jasoncc.github.io/kernel/ftrace-stack-tracer.html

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

#### With `trace-cmd` wrapper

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


