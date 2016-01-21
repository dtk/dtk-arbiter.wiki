We are employing topology for communication between `dtk-server` and `dtk-arbiter` via `activemq` which by it's nature can have multiple points of failure. 

### DTK Server Log

**How do we know if DTK Server message was sent?**

You can find following log entry:
`I [2016-01-21 11:56:49 $5772]  INFO | : Stomp message ID 'f55c1d0e514f59db8d591cccb8a0a91a' has been registered! Waiting for callback.`

**How do we know if DTK Server message was received?**
You can find following log entry:
`D [2016-01-21 12:00:36 $5772] DEBUG | : Heartbeat message recived, and mapped from 'i-dee19c5f' to request ID 'f55c1d0e514f59db8d591cccb8a0a91a'`

or
 
`D [2016-01-21 12:06:40 $5997] DEBUG | : Stomp message with ID '096dd2da6a0a511191de172b8539bdbe' received from 'i-dee19c5f' executing registered callback`

Both responses are fine, the heartbeat is used to register recently started node. 

