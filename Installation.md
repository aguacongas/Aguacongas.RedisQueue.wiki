There's many ways to install the queuing service

* a redis instance and a RedisQueue instance on one machine
* a redis instance one one machine and a RedisQueue on another machine
* multiple RedisQueue instances sharing the same redis instance.
* mutliple redis instances and multiple RedisQueue instances, one per RedisQueue instance or not.

A RedisQueue instance can be used to forward messages to another RedisQueue instance (the receiver).  
In that case messages are 1st queued in the sending instance and sent to the receiver instance.  
If the connection between those instances brokes messages stay in the outgoing queue and sent later when the connection is restored.
To use this feature, specify the API url to the receiver queue as destination.  
Each message with destination matching the regex `^(http|https)://` will be considered as outgoing message.