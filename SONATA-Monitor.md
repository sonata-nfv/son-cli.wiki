The SONATA SDK has a set of monitoring tools available that can gather and centralize monitored metrics into a local database. Metrics can be queried from either VNFs deployed in the emulator (son-emu) or in the SONATA platform itself.

Example usage and source code can be found in the GitHub repo of [son-monitor](https://github.com/sonata-nfv/son-cli/tree/master/src/son/monitor).

On the wiki we have a page dedicated to the format of the [MSD file](https://github.com/sonata-nfv/son-cli/wiki/SONATA-Monitor:-Monitor-Service-Descriptor-(MSD)).

# Getting data from the SDK Emulator

# Getting data from the Service Platform
As reaction to an alert, or just to check, the service developer using the SDK can also request monitoring data from the SP. This way, the tools in the SDK can help to further analyze or debug the service performance.
By using credentials, access control is implemented by the Service Platform Gatekeeper. This way, an SDK user gets only access to an allowed set of deployed services and VNFs (eg. only the services uploaded and instantiated by this specific SDK user).
The SONATA SDK has two possibilities to retrieve monitoring data from the SP:
* **Asynchronous request**: Using the REST API of the Gatekeeper, a request can be made to the Monitoring Manager to return a list of monitored metrics stored in the metrics database (eg. metric gathered during the last 5 mins). 
* **Synchronous stream**: This is implemented by streaming (during a limited time-frame) real-time monitored data. 

These commands are a wrapper for the Gatekeeper API documented [here](https://github.com/sonata-nfv/son-gkeeper/wiki/Function-instance-monitoring-feature)

# Data Visualization using Grafana