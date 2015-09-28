# run\_vtr\_flow.pl #

## Overview ##
This script runs the VTR flow for a single benchmark circuit and architecture file.  The following figure illustrates the stages of the VTR flow and associated input and output files.

![http://vtr-verilog-to-routing.googlecode.com/svn/wiki/images/flow_diagram_text_updated.png](http://vtr-verilog-to-routing.googlecode.com/svn/wiki/images/flow_diagram_text_updated.png)

The script is located here:
```

<vtr>/vtr_flow/scripts/run_vtr_flow.pl
```

## Usage ##
The usage is:
```

run_vtr_flow.pl <circuit_file> <architecture_file> [OPTIONS]
```

The script will create a '`./temp`' directory, unless otherwise specified with the **`-temp_dir`** option.   The circuit file and architecture file will be copied to the temporary directory.  All stages of the flow will be run within this directory.  Several intermediate files will be generated and deleted upon completion.  **Note: Users should ensure that no important files are kept in this directory as they may be deleted.**

## Options ##
Note that any options not recognized by this script is forwarded to VPR.

**`-starting_stage <stage>`**: Start the VTR flow at the specified stage.  Acceptable values: _odin_, _abc_, _scripts_, _vpr_. Default value is _odin_.

**`-ending_stage <stage>`**: End the VTR flow at the specified stage.  Acceptable values: _odin_, _abc_, _scripts_, _vpr_. Default value is _vpr_.

**`-specific_vpr_stage <stage>`**: Perform only this stage of VPR.
Acceptable values: _pack_, _place_, _route_. Default is empty, which means
to perform all. Note that specifying the routing stage requires a channel
width to also be specified. To have any time saving effect, previous result
files must be kept as the most recent necessary ones will be moved to the current run directory. (use inside tasks only)

**`-keep_intermediate_files`**: Do not delete the intermediate files.

**`-keep_result_files`**: Do not delete the result files (.net, .place, .route)

**`-track_memory_usage`**: Print out memory usage and additional statistics for each stage (**NOT** fully portable)

**`-limit_memory_usage`**: Kill benchmark if it is taking up too much memory to avoid slow disk swaps. (**NOT** fully portable)

**`-temp_dir`**: Temporary directory used for execution and intermediate files.  The script will automatically create this directory if necessary.  Default value: `'./temp`'.

## VPR Options ##
These options can be forwarded through this script.

**`-min_incremental_reroute_fanout <fanout_threshold>`**: Perform incremental reroute by keeping legal parts of routed trees that have fanout above a set threshold. The default is 64. For circuits with a large distribution of high fanout nets, raise the value for faster compile time. To turn off, set value to a value higher than the largest fanout of any net.


## Output ##
The standard out of the script will produce a single line with the format:
```

<architecture>/<circuit_name>...<status>
```

If execution completed successfully the status will be 'OK'.  Otherwise, the status will indicate which stage of execution failed.

The script will also produce an output file (`*`.out) for each stage, which contains the standout output of the executable.