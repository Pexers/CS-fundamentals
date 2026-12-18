<h1 align='center'>Message Brokers</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

A message broker is middleware that lets applications communicate asynchronously. Producers send messages to the broker, which stores them and delivers them to consumers. This decouples services: a producer doesn't need the consumer to be online, and the broker absorbs traffic spikes that consumers process at their own pace.

## Messaging Models

- **Point-to-point**: the model used by message queues. Each message is delivered to only one consumer, even when several consumers read from the same queue (_competing consumers_), which spreads the work between them. Use it when each message must be handled by a single worker, such as processing payments or orders.
- **Publish/subscribe** (pub/sub): producers publish messages to a _topic_, and every consumer subscribed to that topic receives a copy. This one-to-many model suits events that many parties care about. For example, an airline publishing flight delays can notify ground crews, baggage handlers, cabin crews and airport displays at once.

## Delivery Guarantees

- **At-most-once**: the broker never redelivers a message, e.g. when the consumer acknowledges it before processing it. Messages can be lost, but never duplicated. Fits data where losing some messages is acceptable, such as frequent sensor readings.
- **At-least-once**: the broker redelivers a message until the consumer acknowledges it, after processing it. No message is lost, but one may be delivered more than once, e.g. if a consumer crashes before acknowledging it. Most brokers guarantee this, so consumers should be **idempotent**: processing the same message twice has the same effect as processing it once, e.g. by skipping message IDs that were already processed.
- **Exactly-once**: each message is processed exactly once. Delivering a message exactly once over an unreliable network isn't possible, so systems get exactly-once _processing_ by combining at-least-once delivery with deduplication or transactions. E.g., Kafka transactions and Amazon SQS FIFO queues.

## Message Ordering

- A queue delivers messages in order, but competing consumers process them in parallel, and retries put failed messages back. So messages can finish processing out of order.
- Kafka only guarantees order within a partition. Messages with the same key, such as an order ID, go to the same partition, so they're processed in order while different keys are processed in parallel. Amazon SQS FIFO queues do the same with _message group IDs_.

## Dead-Letter Queues

A dead-letter queue (DLQ) holds messages that can't be processed, e.g. because they're malformed or keep failing after a set number of retries. Moving them aside stops a single bad message (a _poison message_) from blocking the queue or being retried forever. Teams monitor the DLQ, fix the cause, then reprocess or discard the messages. RabbitMQ and Amazon SQS support DLQs natively. With Kafka, a DLQ is a separate topic that the consumer writes failed messages to.

## Backpressure

Backpressure is the set of mechanisms that slow down producers, or protect consumers, when messages arrive faster than consumers can process them. Without it, the backlog (_consumer lag_) keeps growing, latency rises, and the broker can run out of memory or disk. Common techniques:
- **Pull-based consumption**: consumers fetch only what they can handle, as in Kafka, so the backlog stays in the broker instead of overwhelming them.
- **Prefetch limits**: cap how many unacknowledged messages a consumer holds at once (e.g., the prefetch count in RabbitMQ).
- **Producer flow control**: the broker slows down or blocks producers, e.g. RabbitMQ blocks publishers when its memory or disk runs low.
- **Queue limits**: cap the queue length or retention period, and drop or dead-letter the oldest messages.
- **Scaling consumers**: add consumers when the backlog grows, e.g. with KEDA on Kubernetes (see [Autoscaling](../Containerization/Container%20Orchestration.md#autoscaling)).

## Tools

- **Apache Kafka**: a distributed event streaming platform built around a partitioned, replicated, append-only log. Producers append messages to topics, and consumers **pull** them at their own pace, tracking their position (_offset_) in the log. Messages are kept for a configured retention period, even after being read, so they can be replayed. Consumers in the same _consumer group_ split a topic's partitions between them (point-to-point), while different groups each get every message (pub/sub). Designed for very high throughput. Brokers manage cluster metadata with their own Raft-based protocol (_KRaft_), which replaced ZooKeeper (see [Consensus](./Consistency%20%26%20Availability.md#consensus)).
- **RabbitMQ**: a traditional message broker that implements the AMQP protocol. Producers send messages to _exchanges_, which route them to queues based on routing rules, giving fine-grained control over where messages go. It's a _smart broker_: it tracks the delivery and acknowledgment of each message and deletes it once consumed. It **pushes** messages to consumers. Depending on the queue type and partition-handling settings, it can favor consistency (CP) or availability (AP) from [CAP](./Consistency%20%26%20Availability.md#cap-theorem).
- **Amazon SQS**: a fully managed point-to-point queue, where consumers poll for messages. Often combined with Amazon SNS for pub/sub.
- **Google Cloud Pub/Sub**: a fully managed pub/sub service that supports both push and pull delivery.
- **IBM MQ**: an enterprise message broker that supports both models.
- **Red Hat AMQ**: Red Hat's enterprise messaging suite, based on Apache ActiveMQ Artemis.
