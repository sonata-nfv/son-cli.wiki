= Monitor Service Descriptor =
To help a service developer monitor a wide set of metrics, a dedicated descriptor is devised.
This Monitor Service Descriptor (MSD) file instructs the SDK monitoring framework to gather and display a custom set of metrics.
The standard SONATA descriptor files in the service package (NSD and VNFD) define the metrics that should be gathered when the service is in production.
The MSD on the other hand, defines a broader or different set of metrics that are only needed during development.
It is a dedicated, customizable file since the monitor requirements of a service in development might be different compared to a service running in production.
The MSD file can be used to dynamically change the monitored parameters of a deployed service in <code>son-emu</code> without having to interrupt or re-deploy the service.
It is given as input to <code>son-monitor</code> who will parse it, initialize the export of the required metrics, translate it to a Grafana dashboard and configure the correct Prometheus queries to get the values out of the Database.

The structure of the file is given in [[fig:msdfileer]]. Two major classes of metrics can be specified:

* '''VNF metrics''': This type of metrics is related to a VNF, interface or service as a whole, grouped per metric type. This can be used to compare the same metric type for different VNFs or interfaces. 



{| class="wikitable"
|+ Valid VNF Metrics for the MSD file 
|-
! Parameter
! Possible values/Type
! Description
|-
| metric_type
| <code>["cpu", "mem"]</code>
| Compute related metrics
|-
| metric_type
| <code>["packet_loss", "jitter"]</code>
| Metrics that are exported from a dedicated Test-VNF
|-
| metric_type
| <code>["packet_rate", "byte_rate", "packet_count", "byte_count"]</code>
| Network metrics for a specific interface 
|-
| vnf
| <code>"vnf_name:interface"</code>
| vnf_name+interface as used in the NSD
|-
| direction
| <code>["tx", "rx"]</code>
| Monitor the egress or ingress traffic
|-
|}

* '''NSD link metrics''': This type of metrics is related to the network/flow statistics in the emulated service, grouped per metric type. This can be used to compare in detail different types of network traffic/flows on the same or different links/chains. If the link is not a pre-defined chain in the NSD, it cannot be monitored.
[[tab:nsdmetrics]] explains the NSD link Metrics which differ from the VNF metrics above.


{| class="wikitable"
|+ Valid NSD Link Metrics for the MSD file 
|-
! Parameter
! Possible values/Type/Format
! Description
|-
| link_id
| string
| link id that is also used in the NSD
|-
| metric_type
| <code>["packet_rate", "byte_rate", "packet_count", "byte_count"]</code>
| Network metrics for a specific interface or flow
|-
| source
| <code>"vnf_name:interface"</code>
| the source of the monitored traffic
|-
| destination
| <code>"vnf_name:interface"</code>
| the destination of the monitored traffic
|-
| match
| string (OpenFlow based match entry)
| Specify flow using the same syntax as OpenVSwitch [[WikiBibliography#ovsflowsyntax]].
If match is empty, total interface counter is used.
|-
|}

![msd file structure](https://github.com/sonata-nfv/son-cli/blob/master/figures/msd_file.png)
[https://github.com/sonata-nfv/son-cli/blob/master/figures/msd_file.png]