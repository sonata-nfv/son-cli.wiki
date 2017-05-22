# Son-profile: passive mode
This section describes the passive mode of the son-profile tool.

## PED file structure


## Passive mode options
* `--mode passive`: required to indicated passive mode.
* `-p ped_file.yml`: required, path to the ped file with the profile configuration.
* `--no_display`: optional, if specified no metrics are dynamically displayed during the test runs. (no use of the ncurses library to adapt the terminal window).
* `--graph_only`: optional, if specified no test runs are generated, only a graph is generated from an existing result file.
* `--results_file -r`: optional, path where the results are stored (default: test_results.yml in working directory).

## Examples
Start default passive mode with specified ped file:

`son-profile -p ped_ctrl.yml --mode passive `

Start default passive mode with specified ped file and path to store the results:

`son-profile -p ped_ctrl.yml --mode passive -r profile_ctrl.yml`

Start default passive mode with specified ped file but only draw the result graph from a specified results file:
 
`son-profile -p ped_ctrl.yml --mode passive --graph-only -r profile_ctrl_demo.yml`

### Example ped file
```
---
#
# This is an example for a profiling experiment descriptor (PED).
# It defines profiling experiments for the sonata-fw-vtc-service-emu example service.
#
descriptor_version: 0.1
vendor: "eu.sonata-nfv"
name: "ovs-profile-experiment"
version: "0.1"
author: "name,email"
description: "This is an example profiling experiment descriptor (PED)."

# path to the package of the service we want to profile
service_package: "./sonata-ovs-user-service.son"

#
# For son-profile passive mode only Service level experiments are taken into account
#
service_experiments:
  - name: "service_throughput"
    description: "iperf test for entire service"
    repetitions: 1
    time_limit: "11"
    # NSD to be used (SONATA-like vendor.name.version reference)
    service: "eu.sonata-nfv.sonata-fw-vtc-service.0.1"
    # additional containers for traffic generation/measurements (like SAPs)
    measurement_points:
      - name: "ns_port0"
        connection_point: "ns:serviceout"
        container: "sonata-son-emu-sap:latest"
        configuration:
          - "ethtool -K port0 tx off"
          - "arp -s 10.20.30.40 11:22:33:44:55:66"
        cmd: 'iperf -c 10.20.30.40 -t999 -u -b${1,2,3,5}M'
        cmd_order: 2
      - name: "ns_port1"
        connection_point: "ns:servicein"
        container: "sonata-son-emu-sap:latest"
        configuration:
          - "ethtool -K port1 tx off"
        cmd: 'python iperf_server.py "-s -u -i1 -fm"'
        cmd_order: 1
    input_metrics: "msd_input.yml"
    output_metrics: "msd_output.yml"
    profile_calculations:
      - name: "ovs1_profile"
        input_metric: "rx_packet_rate@ovs1:port0"
        output_metric: "cpu@ovs1"
      - name: "ctrl_profile"
        input_metric: "rx_packet_rate@ctrl:ctrl-port"
        output_metric: "cpu@ctrl"
```