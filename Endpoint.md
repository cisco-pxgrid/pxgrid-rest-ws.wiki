# Service: com.cisco.ise.endpoint

This ISE service provides access to ISE endpoints. An object which can be accessed is
* Endpoints


## Multiple nodes. Use one.

ServiceLookup may return more than one nodes providing this service. Each node is a replica of each other. In other words, connecting to one of these nodes is sufficient.

Go through the list of nodes until one succeed. If none of them work, sleep for retry. Redo ServiceLookup before retry as there maybe service updates.

# Service properties


