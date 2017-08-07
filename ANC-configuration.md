Working in progress...

# Service: com.cisco.ise.config.anc
This is Adaptive Network Control configuration service

# Service properties
| Name          | Description   | Example       |
| ------------- | ------------- | ------------- | 
| restBaseUrl | | https://ise-host1:8910/pxgrid/ise/config/anc |
| wsPubsubService | | com.cisco.ise.pubsub |
| configTopic??? | | /topic/com.cisco.ise.config.anc |
| policyTopic??? | | /topic/com.cisco.ise.config.anc.policy |
| endpointTopic??? | | /topic/com.cisco.ise.config.anc.endpoint |
| statusTopic??? | | /topic/com.cisco.ise.config.anc.status |

---

# REST APIs
The set of apply/clear endpoint policy calls are asynchronous.
When triggered, they return a status object with operation ID and status.
One can either subscribe to statusTopic for updates of operation status.
Or periodically query the operation with getOperationStatus.

Operation will always finish and set status to success or failure. If it takes too long, it will timeout and set status to failure.
getOperationStatus can query operations for up to an hour. Older operation status are purged from the system.

### POST [restBaseUrl]/applyEndpointPolicyByIpAddress
##### Request
    {
      "policyName": string (required),
      "ipAddress": string (required)
    }

##### Reponse
    {
      status object
    }

### POST [restBaseUrl]/applyEndpointPolicyByMacAddress
##### Request
    {
      "policyName": string (required),
      "macAddress": string (required)
    }

##### Reponse
    {
      status object
    }

### POST [restBaseUrl]/clearEndpointPolicyByIpAddress
##### Request
    {
      "policyName": string (required),
      "ipAddress": string (required)
    }

##### Reponse
    {
      status object
    }

### POST [restBaseUrl]/clearEndpointPolicyByMacAddress
##### Request
    {
      "policyName": string (required),
      "macAddress": string (required)
    }

##### Reponse
    {
      status object
    }


### POST [restBaseUrl]/getOperationStatus
##### Request
    {
      "operationId": string (required)
    }

##### Reponse
    {
      status object
    }


---

# WS STOMP messaging

### policyTopic
    {
      policy object
    }

### endpointTopic
    {
      endpoint object
    }

### statusTopic
    {
      status object
    }

---

# Objects

### "operation" type
"operation" type one of the following strings:
- CREATE
- UPDATE
- DELETE

### "policy" object
    {
      "name": string,
      "actions": [
        array of action type
      ]
    }

### "endpoint" object
    {
      "policyName": string,
      "macAddress": string,
      "ipAddress": string
    }

### "action" type
"action" type can be on of the following strings:
- QUARANTINE
- SHUT_DOWN
- PORT_BOUNCE
   
### "status" object
| Name          | Type          | Description   |
| ------------- | ------------- | ------------- |
| operationId   | string        | |
| status        | string        | PENDING, SUCCESS or FAILURE |
| failureReason | string        | The reason if it fails |



