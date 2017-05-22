# Monitor Service Descriptor
To help a service developer monitor a wide set of metrics, a dedicated descriptor is devised.
This Monitor Service Descriptor (MSD) file instructs the SDK monitoring framework to gather and display a custom set of metrics.
The standard SONATA descriptor files in the service package (NSD and VNFD) define the metrics that should be gathered when the service is in production.
The MSD on the other hand, defines a broader or different set of metrics that are only needed during development.
It is a dedicated, customizable file since the monitor requirements of a service in development might be different compared to a service running in production.
The MSD file can be used to dynamically change the monitored parameters of a deployed service in <code>son-emu</code> without having to interrupt or re-deploy the service.
It is given as input to <code>son-monitor</code> who will parse it, initialize the export of the required metrics, translate it to a Grafana dashboard and configure the correct Prometheus queries to get the values out of the Database.