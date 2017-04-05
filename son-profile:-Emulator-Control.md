# Son-Profile Emulator Control

This page describes how son-profile can control a son-emu installation on a remote machine to deploy packages and run experiments. This will be used for UPB's style of profiling measurements (active mode)

The `emulator.py` found in `son-cli/src/son/profile/emulator.py` provides methods to test packages in experiments. It does so by interfacing with son-emu to  
1. start a topology (`son-emu/src/emuvim/examples/profiling.py`) using ssh to connect to a remote host
2. upload a son package to the topology using the REST interface
3. start a service contained in the package using the REST interface
4. wait for a specified amount of time
5. stop the service via REST interface
6. stop the topology
7. collect results and logs
8. remove results on the remote host (cleanup)

## Requirements
To use the emulator, the [[son profile config file|son-profile:-Configuration-file]] has to be configured to contain a description of all remote hosts in the target_platforms section.  
Furthermore, the remote hosts and the local client have to be configured to meet the [[requirements|son-profile:-Configuration-file#requirements]].  
Every remote host is only used for one package at a time. If all hosts are busy, starting another experiment will cause the program to wait until a host is idle.

## Usage in Code
### Initialization
To initialize the emulator, it requires a dictionary containing the description of the remote hosts.  
The dictionary can be created from the son profile config file using a yaml parser, however it cannot create it on its own if given a file.  
The dictionary has to either contain the keywords `descriptor_version` and `target_platforms` with the descriptions of remote hosts in the `target_platforms` section or just the remote host descriptions.

### Run a single experiment
The object method `do_experiment` is used to run a single experiment using the specified parameters. It is recommended to specify the `runtime`, as the default value is very short and meant for debugging purposes.  
It should be noted that the `runtime` does not limit the execution time of the experiment, as it only limits the runtime of the service, while the experiment also has to setup (waiting for an idle host if needed) and collect results.  
Also used to run multiple experiments, so it is safe to use multiple times at once.  

**Arguments:**
* `path_to_pkg`: A string containing either a total or relative path to a \*.son-File describing the package to be tested
* `run_id`: A unique identifier for this experiment. Currently has to be an integer.
* `runtime`: Optional Argument. Specifies the number of seconds the service on the remote host should run for. Defaults to 10 seconds.
* `node_name`: Optional Argument. The name of the remote host to be used in this experiment. Defaults to the first available host.

### Run an experiment series
The object method `do_experiment_series` starts all specified experiments in separate threads.  
It is recommended to specify the `runtime` as the default value is very short and is mainly used for debugging purposes.
The order in which the experiments are executed is not fixed.

**Arguments:**
* `experiments`: a dictionary mapping from run_id to package_path. For descriptions see above.
* `runtime`: specifies the runtime for the services started in the experiments. Defaults to 10 seconds.

## Result Collection
Results of the experiments will be placed into the folder located at `son-cli/result/<run_id>`