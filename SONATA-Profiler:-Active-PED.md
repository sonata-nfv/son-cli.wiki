# PED File for active profiling

TODO

## Example PED File

<pre>
#
# This is an example for a profiling experiment descriptor (PED).
# It defines profiling experiments for the sonata-fw-vtc-service-emu example service.
#
descriptor_version: 0.1
# SONATA-like identifier (just in case we need it)
vendor: "eu.sonata-nfv"
name: "sonata-fw-vtc-profile-experiment"
version: "0.1"
author: "Manuel Peuster, Paderborn University, manuel.peuster@uni-paderborn.de"
description: "This is an example profiling experiment descriptor (PED)."

# path to the package of the service we want to profile
service_package: "./sonata-fw-vtc-service.son"

#
# First type of experiments: Service level experiments
#
service_experiments:
  - name: "service_throughput"
    description: "iperf test for entire service"
    repetitions: 1
    time_limit: "120"
    # NSD to be used (SONATA-like vendor.name.version reference)
    service: "eu.sonata-nfv.sonata-fw-vtc-service.0.1"
    # additional containers for traffic generation/measurements (like SAPs)
    measurement_points:
      - name: "mp.output"
        connection_point: "ns:serviceout"
        container: "mpeuster/p2-mp"
        cmd_start: ${"iperf -s"}
        cmd_stop: null
      - name: "mp.input"
        connection_point: "ns:servicein"
        container: "mpeuster/p2-mp"
        cmd_start: ${"iperf -c 1.1.1.1 -t 120", "iperf -c 1.1.1.1 -t 120 -u"}
        cmd_stop: null
    # resource configurations to be tested during profiling run (defined per VNF)
    resource_limitations:
      # again: SONATA-like references
      - function: "eu.sonata-nfv.fw-vnf.0.1"
        cpu_bw: "${0.05 to 0.1 step 0.05}" # Omnet++ style parameter study macros
        cpu_cores: 1
        mem_max: "${64, 128}" # Omnet++ style parameter study macros
        mem_swap_max: null
        io_bw: null
      - function: "eu.sonata-nfv.vtc-vnf.0.1"
        cpu_bw: "${0.05 to 0.1 step 0.05}"
        cpu_cores: 1
        mem_max: "${256, 512}"
        mem_swap_max: null
        io_bw: null
      - function: "mp.input"
        cpu_bw: 0.2
        cpu_cores: 1
        mem_max: 512
        mem_swap_max: null
        io_bw: null
      - function: "mp.output"
        cpu_bw: 0.2
        cpu_cores: 1
        mem_max: 512
        mem_swap_max: null
        io_bw: null

</pre>