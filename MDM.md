# Service: com.cisco.ise.mdm

This is Mobile Device Management(MDM) service.
This is available in ISE 2.4

# Service properties
| Name          | Description   | Example       |
| ------------- | ------------- | ------------- | 
| restBaseUrl | | https://ise-host1:8910/pxgrid/ise/config/anc |
| wsPubsubService | | com.cisco.ise.pubsub |
| endpointTopic | | /topic/com.cisco.ise.mdm |

---

# Authorization rules
### under construction...
| Service      | Operation    | Description  |
| ------------ | ------------ | ------------ |
| com.cisco.ise.mdm | read | All gets |
| com.cisco.ise.pubsub | publish /topic/com.cisco.ise.mdm |
| com.cisco.ise.pubsub | subscribe /topic/com.cisco.ise.mdm |

---

# REST APIs

### POST [restBaseUrl]/getEndpoints

This is used to get endpoints.

An empty json structure must be sent as the request.
If no policy is found, `endpoints` will have an empty array.

##### Request
    {
    }

##### Reponse
    {
      "endpoints": [
        array of endpoint object      
      ]
    }

---

# WS STOMP messaging

### endpointTopic
    {
      endpoint object
    }

---

# Objects

### "operation" type
"operation" type one of the following strings:
- CREATE
- UPDATE
- DELETE

### "endpoint" object

| Name         | Type         | Description   | ISE version  |
| ------------ | ------------ | ------------  | ------------ |
| macAddress | string | | 2.4 |
| osVersion | string | | 2.4 |
| registrationStatus | string | Registered or Not-Registered | 2.4 |
| complianceStatus | string | Compliant or Not-Compliant | 2.4 |
| diskEncryptionStatus | string | | 2.4 |
| jailBroken | string | | 2.4 |
| pinLocked | string | | 2.4 |
| model | string | | 2.4 |
| manufacturer | string | | 2.4 |
| imei | string | | 2.4 |
| meid | string | | 2.4 |
| udid | string | | 2.4 |
| serialNumber | string | | 2.4 |
| location | string | | 2.4 |
| deviceManager | string | | 2.4 |
| lastSyncTime | Datetime | | 2.4 |

##### Samples

    "endpoint" object
    {
      // TODO
    }
