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

### DTK Arbiter

**Where are the logs?**

Main log with majority of information can be found `/var/log/dtk/dtk-arbiter.output`. Also serialized input/outputs can be found `/var/log/dtk/arbiter-messages`

**Where is information about puppet runs?**

Puppet runs can be found `/usr/share/dtk/tasks` for convenience you can find `/usr/share/dtk/tasks/last-task` for latest run.

**Is DTK Arbiter up?**

By running `ps -ef | grep arbiter` you can see if dtk-arbiter service is up and running. Standard commands `sudo service dtk-arbiter start|stop|restart` are available as well.

**Are messages received and sent?**

Each cycle of message coming to arbiter can be clearly followed via logs, each `request-id` is clearly marked as incoming and outgoing traffic.

**Where is DTK-Arbiter's ActiveMQ configuration?**

This can be found `/etc/dtk-arbiter.cfg`

### ActiveMQ

**Where can I find configuration?**

Configuration can be found `/opt/activemq/conf/activemq.xml`

**Where can I find logs?**

Logs can be found at `/opt/activemq/data/activemq.log` but the only relevant information here is about errors that might happen. We are yet to find a good way to follow traffic through the activemq. Even if we do, the traffic is encrypted and such will be very hard to follow in real time.