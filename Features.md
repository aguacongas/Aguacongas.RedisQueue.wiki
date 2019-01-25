The API support all necessaries features to queue messages and manage queues.

Queues are created automatically when a message arrives.

## Outgoing message

A RedisQueue instance can be used to forward messages to another RedisQueue instance (the receiver).  
In that case messages are 1st queued in the sending instance and sent to the receiver instance.  
If the connection between those instances brokes messages stay in the outgoing queue and sent later when the connection is restored.
To use this feature, specify the API url to the receiver queue as destination.  
Each message with destination matching the regex `^(http|https)://` will be considered as outgoing message.  
The HTTP **Authorization** header used to send the message is used to forward the message to the destination queue.