# Service: com.cisco.ise.session

This service provides access to ISE Session Directory.
There are 2 objects that can be accessed:
  - Session
  - UserGroup

UserGroup is being separated out from Session object because of its size and static nature. 

### Multiple nodes. Use one.
`ServiceLookup` may return more than one nodes providing this service. Each node is a replica of each other. In other words, connecting to one of these nodes is sufficient.

Go through the list of nodes until one succeed. If none of them work, sleep for retry. Redo `ServiceLookup` before retry as there maybe service updates.


# Service properties
| Name          | Description   | Example       |
| ------------- | ------------- | ------------- | 
| restBaseUrl | The base URL for REST APIs | https://[ise-host1]:8910/pxgrid/ise/session |
| wsPubsubService | The WebSocket Pubsub service name | com.cisco.ise.pubsub |
| sessionTopic | Topic for session events | /topic/com.cisco.ise.session |
| userGroupTopic | Topic for user group events | /topic/com.cisco.ise.session.group |
|  |  |  | 
| restBaseURL | The base URL for REST APIs. This is deprecated from ISE 2.3 and will be removed in the future. Please use restBaseUrl, camelcase even for acronyms | https://[ise-host1]:8910/pxgrid/ise/session |


---

# REST APIs

### POST [restBaseUrl]/getSessions

The is used to get all sessions. A `startTimestamp` can be optionally used in the request to get sessions newer than the timestamp.

The `startTimestamp` can be used in conjuction with sessionTopic subscription. In case of connection lost to the Pubsub service, one can use the timestamp from the last event to recovery the missed events.

If no session is found, `sessions` will have an empty array.

##### Request
    {
      "startTimestamp": ISO8601 Datetime (optional)
    }

##### Reponse
    {
      "sessions": [ 
        array of session objects
      ]
    }

---

### POST [restBaseUrl]/getSessionByIpAddress

This query returns a session object if found. If not, HTTP status "204 No content" will be returned.

##### Request
    {
      "ipAddress": string (required)
    }
##### Reponse
    {
      session object
    }

---

### POST [restBaseUrl]/getSessionByMacAddress

This query returns a session object if found. If not, HTTP status "204 No content" will be returned.

##### Request
    {
      "macAddress": string (required)
    }
##### Reponse
    {
      session object
    }

---

### POST [restBaseUrl]/getUserGroups

This gets all user groups. These user groups represent only the groups of the users that have been authenticated by ISE.

If no user group is found, `userGroups` will have an empty array.

##### Request
    {
    }

##### Reponse
    {
      "userGroups": [
        array of userGroup objects
      ]
    }

---

### POST [restBaseUrl]/getUserGroupByUserName

This query returns an array of group object.

If the user has no group association, `groups` will have an empty array.

If user does not exist, HTTP status "204 No content" will be returned.

##### Request
    {
      "userName": string (required)
    }
##### Reponse
    {
      "groups": [ 
        array of group objects
      ]
    }

---

# WS STOMP messaging

### sessionTopic
This topic provides events of Session Directory updates.
Events are only published if all these are true:
- Session has IP address.
- A new session, or change in session attributes apart from timestamps and statictics.
- Session updated by Radius Accounting, AD probe, profiler, posture and MDM syslogs.

For creating a cache of sessions, the getSessions query can be used to build the initial cache.

    {
      "sessions": [ 
        array of session objects
      ]
    }

---

### userGroupTopic
This topic provides events for user groups updates. Only changes will be published. 
For creating a cache of user groups, the getUserGroups query can be used to build the initial cache.

    {
      "userGroups": [
        array of userGroup objects
      ]
    }

---

# Objects

### "session" object

| Name          | Type          | Description   |
| ------------- | ------------- | ------------- |
| timestamp     | ISO8601 Datetime      | The time that the session record was created or updated in ISE. |
| state         | String        | <ul> <li>"AUTHENTICATING"</li><li>"AUTHENTICATED"</li><li>"POSTURED"</li><li>"STARTED"</li><li>"DISCONNECTED": Terminated session</li></ul> |
| macAddress              | String | MAC address in uppercase colon separated format XX:XX:XX:XX:XX:XX |
| ipAddresses | Array of strings | IPv4 or IPv6 addresses |
| callingStationId | String | |
| calledStationId | String | |
| auditSessionId          | String      | This is Audit Session ID generated uniquely by switch/router for a given session. |
| userName                | String      | |
| nasIpAddress            | String      | IPv4 or IPv6 address |
| nasPortId | String | |
| nasPortType | String | |
| nasIdentifier | String | |
| postureStatus | String | Posture status of the endpoint. Such as running, complete...etc |
| endpointProfile | String | |
| endpointOperatingSystem | String | |
| ctsSecurityGroup | String | This is the Trustsec security group name |
| adNormalizedUser | String | |
| adUserDomainName | String | |
| adHostDomainName | String | |
| adUserNetBiosName | String | |
| adHostNetBiosName | String | |
| adUserResolvedIdentities | String | |
| adUserResolvedDns | String | |
| adHostResolvedIdentities | String | |
| adHostResolvedDns | String | |
| providers | Arrays of string | Providers of this session information: <ul><li>WMI</li><li>Agent</li><li> Syslog</li><li>Rest</li><li>Span</li><li>DHCP</li><li>EndPoint</li> |
| endpointCheckResult | String | |
| endpointCheckTime | Datetime | |
| identitySourcePortStart | String | Start of source port range of the virtual desktop environment |
| identitySourcePortEnd | String | End of source port range of the virtual desktop environment |
| identitySourcePortFirst | String | First source port of the virtual desktop environment |
| terminalServerAgentId | String | Terminal Server Agent ID |
| isMachineAuthentication | String | Determine if this is a machine or not: <ul><li>true for a machine</li><li>false for not a machine</li><li>if not present for unknown type</li></ul> |
| serviceType | String | |
| tunnelPrivateGroupId | String | |
| airespaceWlanId | String | |
| networkDeviceProfileName | String | |
| radiusFlowType | String | |
| ssid | String | |


### "userGroup" object

| Name          | Type          | Description   |
| ------------- | ------------- | ------------- |
| userName | String | |
| groups | array of group objects | |


### "group" object

| Name          | Type          | Description   |
| ------------- | ------------- | ------------- |
| name    | String | |
| type    | String      | Type of group: <ul><li>ACTIVE_DIRECTORY</li><li>IDENTITY</li><li>EXTERNAL</li><li>INTERESTING_ACTIVE_DIRECTORY</li></ul> |

##### Samples

    "session" object
    
    {
  		"timestamp": "2017-06-29T13:22:46.788-07:00",
  		"state": "STARTED",
  		"userName": "user1",
  		"callingStationId": "00:11:22:33:44:55",
  		"auditSessionId": "101",
  		"ipAddresses": ["1.2.3.4"],
  		"macAddress": "00:11:22:33:44:55",
  		"nasIpAddress": "172.21.170.242",
  		"adNormalizedUser": "user1",
  		"providers": ["None"],
  		"endpointCheckResult": "none",
  		"identitySourcePortStart": 0,
  		"identitySourcePortEnd": 0,
  		"identitySourcePortFirst": 0,
  		"networkDeviceProfileName": "Cisco"
	  }
    
    "userGroup" object
    {  
       "userName":"user1",
       "groups":[  
          {  
             "name":"User Identity Groups:Employee",
             "type":"IDENTITY"
          },
          {  
             "name":"Workstation",
             "type":"IDENTITY"
          }
       ]
    }

