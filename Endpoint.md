# Service: com.cisco.ise.endpoint

This ISE service provides access to ISE endpoints. An object which can be accessed is
* Endpoints


## Multiple nodes. Use one.

ServiceLookup may return more than one nodes providing this service. Each node is a replica of each other. In other words, connecting to one of these nodes is sufficient.

Go through the list of nodes until one succeed. If none of them work, sleep for retry. Redo ServiceLookup before retry as there maybe service updates.

# Service properties
| Name          | Description   | ISE version   | Example values |
| ------------- | ------------- | ------------- | ------------- | 
| restBaseUrl | The base URL for APIs | 3.3 | https://[ise-host1]:8910/pxgrid/ise/endpoint/ |
| wsPubsubService | The WebSocket Pubsub service name | 3.3 | com.cisco.ise.pubsub |
| endpointTopic | Topic for endpoint events | 3.3 | /topic/com.cisco.ise.endpoint |


