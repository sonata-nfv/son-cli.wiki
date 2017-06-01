So far, SDK environment was only capable of monitoring and analyzing services deployed in the SDK emulator. Now we also implemented the functionality to stream monitored data from a service deployed in the Service Platform to the SDK for further analysis. Next to the types of metrics that should be monitored for a service, the SONATA Service Platform (SP) also allows to specify multiple alerts (thresholds) inside the service descriptor. The Monitoring Manager inside the SP will send the Alert messages, triggered by the specified alert thresholds. This is the default monitoring system inside the SP.
As reaction to an alert, or just to check, the service developer using the SDK can also request monitoring data from the SP. This way, the tools in the SDK can help to further analyze or debug the service performance.
By using credentials, access control is implemented by the Service Platform Gatekeeper. This way, an SDK user gets only access to an allowed set of deployed services and VNFs (eg. only the services uploaded and instantiated by this specific SDK user).
The SONATA SDK has two possibilities to retrieve monitoring data from the SP:
* **Asynchronous request**: Using the REST API of the Gatekeeper, a request can be made to the Monitoring Manager to return a list of monitored metrics stored in the metrics database (eg. metric gathered during the last 5 mins). 
* **Synchronous stream**: This is implemented by streaming (during a limited time-frame) real-time monitored data. 

## Asynchronous request 

## Synchronous request
