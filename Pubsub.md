# Service: com.cisco.ise.pubsub
This provides a WebSocket STOMP pubsub service that is used by many of ISE services.
STOMP protocol provides abstraction for messaging systems so the backend can easily be replaced by a different system.
The WebSocket connnection is authenticated the same way as REST calls.

Subscribers are required to re-subscribe after re-connection.

# Service properties
| Name          | Description   | Example       |
| ------------- | ------------- | ------------- | 
| wsUrl         |               | wss://ise-host1:8910/pxgrid/ise/pubsub |

---
