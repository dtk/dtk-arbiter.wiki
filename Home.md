## Overview

DTK Arbiter is a ruby based service that is run on DTK nodes. DTK Arbiter reports the state of the nodes and executes workers on them concurarrently. Communication between DTK Server and DTK Arbiter is entirely STOMP based. The design of arbiter is such that allows horizontal scaling where DTK Server's commands are broadcast to all owned nodes. 

## Message types

We differentiate between four types of messages used by DTK Arbiter

* Heartbeat message, sent by DTK Arbiter to report that node has been started and arbiter is running
* Pong message, sent from DTK Arbiter to keep STOMP connection alive
* Request message, sent from DTK Server to DTK Arbiter with instruction on what to run
* Response message, sent from DTK Arbiter to DTK Server with results of request run

## Message security

For the security, we are using a combination of public key encryption and [symmetric key algorithm ](https://en.wikipedia.org/wiki/Symmetric-key_algorithm). Simply put message due to their size will be encrypted [advanced encryption standard](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard), ciphers will be sent as well encrypted with SSH key. This means that each message travelling over the web will not be encrypted the same, and even if messages are intercepted they can only be decrypted with SSH key.



