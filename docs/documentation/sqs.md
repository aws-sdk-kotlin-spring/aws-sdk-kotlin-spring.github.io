# SQS

The `awskotlin-sqs-spring-boot-starter` auto-configures an `SqsTemplate`, registers the `@SqsListener` annotation infrastructure, and provides a `kotlinx.serialization`-based message converter.

## Sending messages

Scope to a queue with `destination(name)` — the name can be a queue name or URL — and call `send`:

```kotlin
@Service
class OrderMessaging(private val sqs: SqsTemplate) {

    suspend fun send(event: OrderEvent) =
        sqs.destination("orders").send(event)

    suspend fun sendLater(event: OrderEvent) =
        sqs.destination("orders").send(event, delay = 30.seconds)
}
```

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

For pull-style consumption, use the destination operations directly. `receive` fetches a single message (or `null` when the queue is empty) and converts its body to the target type:

```kotlin
val queue = sqs.destination("orders")

val message = queue.receive<OrderEvent>(
    timeout = 10.seconds,
    acknowledgement = SqsAcknowledgementMode.MANUAL,
)
if (message != null) {
    try {
        process(message.payload)
        queue.acknowledge(message)   // delete on success
    } catch (e: Exception) {
        queue.reject(message)        // make visible again immediately
    }
}
```

With the default `SqsAcknowledgementMode.AUTO`, the message is deleted right after successful conversion; conversion failures never delete it. The returned `SqsMessage` also carries the raw `body`, `messageId`, `receiptHandle`, and message attributes.

All operations are `suspend` functions on the AWS SDK for Kotlin's `SqsClient`; configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).