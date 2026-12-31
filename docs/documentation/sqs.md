# SQS

The `awskotlin-sqs-spring-boot-starter` auto-configures an `SqsTemplate`, registers the `@SqsListener` annotation infrastructure, and provides a message converter — `KotlinxMessageConverter` by default, or `JacksonMessageConverter` when Boot's preferred JSON mapper is Jackson and a `JsonMapper` bean exists (so `spring.jackson.*` customizations apply).

Scope to a queue with `queue(name)`, then use one of two shapes: a direct `suspend` verb with an optional trailing lambda for one-shot writes (`create`, `send`), or a **fluent spec** for reads with several outcomes (`receive` — options are chained methods, finished with an outcome-shaped terminal). There is no `build()`, no generic `execute()`, and no property-assignment lambdas.

```kotlin
@Service
class OrderMessaging(private val sqs: SqsTemplate) {

    suspend fun send(event: OrderEvent) =
        sqs.queue("orders").send(event)

    suspend fun sendLater(event: OrderEvent) =
        sqs.queue("orders").send(event, 30.seconds)
}
```

## Creating queues

Create queues with `sqs.queue(name).create()` — a direct suspend terminal on the queue operations (the counterpart of SNS's `createTopic`). Options are set by calling the option methods in the optional trailing lambda; the call returns `CreateQueueResult` with the non-null `queueUrl`. Creation is idempotent when the queue already exists with identical attributes. The selector passed to `queue(name)` is used as the queue name.

| `CreateQueueSpec` option | Description |
|--------------------------|-------------|
| `attributes(values)` | Queue attributes (`Map<QueueAttributeName, String>`), e.g. `VisibilityTimeout` |
| `tags(values)` | Tags applied on creation (`Map<String, String>`) |

```kotlin
val queueUrl = sqs.queue("orders").create().queueUrl

// With options:
sqs.queue("orders").create {
    attributes(mapOf(QueueAttributeName.VisibilityTimeout to "60"))
}
```

For the resolved URL of an existing queue, use `queue.url()` (throws `SqsClientException` with `Code.NOT_FOUND` when absent); `queue.exists()` maps that case to `false`.

## Sending messages

Scope to a queue with `queue(name)` — the name can be a queue name or URL — and call `send(payload, delay)`. It is a direct suspend terminal returning `SendResult(messageId, sequenceNumber)`. The common `delay` is a direct parameter; the remaining options are set by calling the option methods in the optional trailing lambda:

| `SendSpec` option | Description |
|-------------------|-------------|
| `messageAttributes(values)` | Custom message attributes (`Map<String, MessageAttributeValue>`) |
| `messageGroupId(id)` | FIFO message group id |
| `messageDeduplicationId(id)` | FIFO message deduplication id |

Delivery delay: `send(event, 30.seconds)` (0..900 seconds; invalid values throw `SqsClientException`).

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

For pull-style consumption, use the queue operations directly. `receive<T>()` returns a `ReceiveSpec<T>`; options are chained methods and no request is made until you call a terminal. Pick the output shape with the terminal:

| Terminal | Result |
|----------|--------|
| `single()` | One `SqsMessage<T>`; throws `NoSuchElementException` when the queue is empty |
| `singleOrNull()` | One `SqsMessage<T>`, or `null` when the queue is empty |
| `list()` | Up to `maxMessages` messages (`List<SqsMessage<T>>`, may be empty) |
| `flow()` | A cold `Flow<SqsMessage<T>>` that polls until an empty poll, then completes |

| `ReceiveSpec` option | Description |
|----------------------|-------------|
| `timeout(duration)` | Long-poll wait time (`Duration`, default 10 seconds, clamped to 0..20; negative throws `SqsClientException`) |
| `acknowledgement(mode)` | `AcknowledgementMode.AUTO` (default) or `MANUAL` |
| `maxMessages(count)` | Batch size per poll (1..10, default 10) |
| `visibilityTimeout(duration)` | Visibility timeout applied to received messages |
| `onConversionError(policy)` | `ConversionErrorPolicy.FAIL` (default) or `SKIP` |

```kotlin
val queue = sqs.queue("orders")

val message = queue.receive<OrderEvent>()
    .timeout(10.seconds)
    .acknowledgement(AcknowledgementMode.MANUAL)
    .singleOrNull()
if (message != null) {
    try {
        process(message.payload)
        queue.acknowledge(message)   // delete on success
    } catch (e: Exception) {
        queue.reject(message)        // make visible again immediately
    }
}

val batch = queue.receive<OrderEvent>().maxMessages(5).list()
```

An empty receive is a normal SQS outcome (the SDK's `ReceiveMessage` response carries an optional message list), so `singleOrNull()` returning `null` is the idiomatic default; use `single()` when an empty queue should be treated as an error.

With the default `AcknowledgementMode.AUTO`, each message is deleted right after successful conversion; conversion failures never delete any message. The returned `SqsMessage` also carries the raw `body`, `messageId`, `receiptHandle`, and message attributes.

### Tolerant conversion with `SKIP`

By default a body that fails to convert throws `SqsClientException` with `Code.CONVERSION` (and deletes nothing). With `onConversionError(SKIP)`, failed messages are dropped from the results and left in the queue — so one bad body cannot poison a poll:

```kotlin
val good = queue.receive<OrderEvent>()
    .onConversionError(ConversionErrorPolicy.SKIP)
    .list()
```

### Batch acknowledgement

`acknowledge(messages)` deletes a list of messages in a single batch request and throws `SqsClientException` naming the failed entries when SQS reports partial failures:

```kotlin
val messages = queue.receive<OrderEvent>()
    .acknowledgement(AcknowledgementMode.MANUAL)
    .list()
// process ...
queue.acknowledge(messages)
```

The terminal operations (`send()`, `single()`, `singleOrNull()`, `list()`, `acknowledge`, `reject`, `url`, `exists`) are `suspend` functions on the AWS SDK for Kotlin's `SqsClient`; configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).

SNS → SQS fan-out is documented in [SNS–SQS fan-out](sns-sqs-fanout.md).

## Errors

Template-raised errors are `SqsClientException` carrying a stable `code` for programmatic handling:

| Code | Raised when |
|------|-------------|
| `VALIDATION` | Invalid arguments before any SDK call (delay out of range, negative timeout, FIFO queue selector) |
| `NOT_FOUND` | The queue name or URL could not be resolved |
| `CONVERSION` | The message payload could not be serialized or deserialized |
| `RESPONSE` | An SDK response omitted a required field |
| `OPERATION` | A wrapped SDK or acknowledgement/operation failure (original cause preserved) |

SDK exceptions that the template does not map propagate unchanged.
