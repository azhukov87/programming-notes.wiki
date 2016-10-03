## Benefits?
Erlang is known for its designs that are well suited for systems with the following characteristics:

* Distributed
* Fault-tolerant
* Soft real-time,
* Highly available, non-stop applications
* Hot swapping, where code can be changed without stopping a system.

Erlang's main strength is support for **concurrency**

> They are neither operating system processes nor operating system threads, but lightweight processes that are scheduled by Erlang's BEAM VM. Like operating system processes (but unlike operating system threads), they share no state with each other. The estimated minimal overhead for each is 300 words.[17] Thus, many processes can be created without degrading performance.