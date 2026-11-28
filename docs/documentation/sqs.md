# SQS

The `awskotlin-sqs-spring-boot-starter` auto-configures an `SqsTemplate`, registers the `@SqsListener` annotation infrastructure, and provides a `kotlinx.serialization`-based message converter.

## Creating queues

`queue(name).create()` is a direct `suspend` terminal returning `CreateQueueResponse`; the queue URL is in `queueUrl`. The selector is used as the queue name. Rich options are set as properties in an optional trailing lambda (`CreateQueueSpec` receiver). Creation is idempotent when the queue already exists with identical attributes.

| `CreateQueueSpec` property | Description |
|----------------------------|-------------|
| `attributes` | Queue attributes (`Map<QueueAttributeName, String>`), e.g. `VisibilityTimeout` |
| `tags` | Tags applied on creation (`Map<String, String>`) |

```kotlin
val queueUrl = sqs.queue("orders").create().queueUrl

// With options:
sqs.queue("orders").create() {
    attributes = mapOf(QueueAttributeName.VisibilityTimeout to "60")
}
```

## Sending messages

Scope to a queue with `queue(name)` — the name can be a queue name or URL — and call `send`. It is a `suspend` terminal that performs the request directly and returns `SendMessageResponse`. Rich options are set as properties in an optional trailing lambda on a `SendSpec` receiver:

```kotlin
@Service
class OrderMessaging(private val sqs: SqsTemplate) {

    suspend fun send(event: OrderEvent) =
        sqs.queue("orders").send(event)

    suspend fun sendLater(event: OrderEvent) =
        sqs.queue("orders").send(event) { delay = 30.seconds }
}
```

| `SendSpec` property | Description |
|---------------------|-------------|
| `delay` | Delivery delay (`Duration?`, 0..900 seconds; invalid values throw `SqsOperationException`) |
| `messageAttributes` | Custom message attributes (`Map<String, MessageAttributeValue>?`) |
| `messageGroupId` | FIFO message group id |
| `messageDeduplicationId` | FIFO message deduplication id |

The payload is serialized by the configured message converter. With `kotlinx.serialization` on the classpath, `@Serializable` classes are converted to JSON automatically:

```kotlin
@Serializable
data class OrderEvent(val orderId: String, val total: BigDecimal)
```

## Receiving with `@SqsListener`

Annotate a bean method with `@SqsListener` to poll a queue in the background. The message is deleted automatically when the handler returns successfully; if it throws, the message becomes visible again after the visibility timeout.

```kotlin
@Component
class OrderListener {

    @SqsListener("orders")
    suspend fun onMessage(message: String) {
        // handle the raw payload
    }
}
```

The handler parameter can be the deserialized payload type instead of `String`, and the annotation accepts multiple queues:

```kotlin
@Component
class OrderListener(private val orders: OrderService) {

    @SqsListener("orders", "orders-priority")
    suspend fun onOrder(event: OrderEvent) {
        orders.process(event)
    }
}
```

## Manual receive and acknowledgement

For pull-style consumption, use the queue operations directly. `receive<T> { ... }` returns a `ReceiveSpec<T>` configured by an optional trailing lambda; no request is made until you call a terminal. Pick the output shape with the terminal:

| Terminal | Result |
|----------|--------|
| `single()` | One `SqsMessage<T>`; throws `NoSuchElementException` when the queue is empty |
| `singleOrNull()` | One `SqsMessage<T>`, or `null` when the queue is empty |
| `list()` | Up to `maxMessages` messages (`List<SqsMessage<T>>`, may be empty) |

| `ReceiveSpec` property | Description |
|------------------------|-------------|
| `timeout` | Long-poll wait time (`Duration`, default 10 seconds, clamped to 0..20; negative throws `SqsOperationException`) |
| `acknowledgement` | `SqsAcknowledgementMode.AUTO` (default) or `MANUAL` |
| `maxMessages` | Batch size for `list()` (1..10, default 10) |
| `visibilityTimeout` | Visibility timeout applied to received messages (`Duration?`) |

```kotlin
val queue = sqs.queue("orders")

val message = queue.receive<OrderEvent> {
    timeout = 10.seconds
    acknowledgement = SqsAcknowledgementMode.MANUAL
}.singleOrNull()
if (message != null) {
    try {
        process(message.payload)
        queue.acknowledge(message)   // delete on success
    } catch (e: Exception) {
        queue.reject(message)        // make visible again immediately
    }
}

val batch = queue.receive<OrderEvent> { maxMessages = 5 }.list()
```

An empty receive is a normal SQS outcome (the SDK's `ReceiveMessage` response carries an optional message list), so `singleOrNull()` returning `null` is the idiomatic default; use `single()` when an empty queue should be treated as an error.

With the default `SqsAcknowledgementMode.AUTO`, each message is deleted right after successful conversion; conversion failures never delete any message. The returned `SqsMessage` also carries the raw `body`, `messageId`, `receiptHandle`, and message attributes.

The terminal operations (`send`, `single()`, `singleOrNull()`, `list()`, `acknowledge`, `reject`) are `suspend` functions on the AWS SDK for Kotlin's `SqsClient`; configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).