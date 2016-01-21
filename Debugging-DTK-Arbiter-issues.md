We are employing topology for communication between `dtk-server` and `dtk-arbiter` via `activemq` which by it's nature can have multiple points of failure. 

### DTK Server Log

**How do we know if DTK Server message was sent?**

You can find following log entry:
`Stomp message ID 'f55c1d0e514f59db8d591cccb8a0a91a' has been registered! Waiting for callback.`

**How do we know if DTK Server message was received?**
You can find following log entry:
`Heartbeat message recived, and mapped from 'i-dee19c5f' to request ID 'f55c1d0e514f59db8d591cccb8a0a91a'`

or
 
`Stomp message with ID '096dd2da6a0a511191de172b8539bdbe' received from 'i-dee19c5f' executing registered callback`

Both responses are fine, the heartbeat is used to register recently started node. 

