### Messaging Patterns exist?
* **Point-to-point**: Like command, fire and forget action. One way. We are not waiting the results
* **RPC**: We are interested in result. 
* **Event Broadcasting**: Message is sent to many services. Publish/Subscribe

### Message brokers vs MSMQ
![](https://github.com/azhukov87/programming-notes/blob/master/messagebroker.msmq.png)

### What Message Broker is? What is RabbitMQ and MassTransit?
RabbitMQ is message broker.<br\>
It uses AMQP 2.0. Other are supported only with plugins.

### What are main terms of RabbitMQ?
![](https://github.com/azhukov87/programming-notes/blob/master/RebbitMQ%20Terms.png)

### What kind types of Exchange we have?
* Direct:
  *  With usage of "routing key" to determine specific queue.
* Topic
  * Routing key = several works + wildcards(like */#)
* Fanout<br\>
  The message is just sent to all bound queue. No routing key
* Headers

### MassTransit. Commands vs Events

[https://masstransit.readthedocs.io/en/latest/usage/messages.html](https://masstransit.readthedocs.io/en/latest/usage/messages.html)

### MassTransit. What CorrelationId is?
