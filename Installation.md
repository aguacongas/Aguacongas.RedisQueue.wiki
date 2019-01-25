There's many ways to install the queuing service

* a redis instance and a RedisQueue instance on one machine
* a redis instance one one machine and a RedisQueue on another machine
* multiple RedisQueue instances sharing the same redis instance.
* mutliple redis instances and multiple RedisQueue instances, one per RedisQueue instance or not.

