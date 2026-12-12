# SNS

The `awskotlin-sns-spring-boot-starter` auto-configures an `SnsTemplate` for publishing and subscription management. When the SQS starter is also on the classpath, it wraps the SQS `MessageConverter` so listeners can take a `Notification`.

Scope to a topic (or call template-level create/unsubscribe), then use a direct `suspend` verb — rich options are set by calling the option methods in an optional trailing lambda. SNS has no multi-outcome read chain. There is no `build()`, no generic `execute()`, and no property-assignment lambdas.

```kotlin
@Service
class OrderEvents(private val sns: SnsTemplate) {

    suspend fun announce(message: String) =
        sns.topic("order-events").publish(message, "New order")
}
```

## Creating topics

`sns.createTopic(name)` is a direct suspend terminal that creates the topic and returns its ARN; options are set by calling the option methods in the optional trailing lambda. Creation is idempotent for an existing topic name.

| `CreateTopicSpec` option | Description |
|--------------------------|-------------|
| `attributes(values)` | Topic attributes (`Map<String, String>`), e.g. `FifoTopic` to `true` |

```kotlin
val topicArn = sns.createTopic("order-events")

// A FIFO topic:
sns.createTopic("order-events.fifo") { attributes(mapOf("FifoTopic" to "true")) }
```

## Publishing

Scope to a topic with `topic(nameOrArn)` — the selector accepts a topic **name or ARN**; names are resolved lazily via `ListTopics` (an unresolvable name throws `SnsClientException` with `Code.NOT_FOUND`). `publish(message, subject)` is a direct `suspend` terminal returning `PublishResult(messageId, sequenceNumber)`. The common `subject` is a direct parameter; the remaining options are set by calling the option methods in the optional trailing lambda:

| `PublishSpec` option | Description |
|----------------------|-------------|
| `messageStructure(structure)` | The message structure, e.g. `json` for per-protocol payloads |
| `messageAttributes(values)` | Message attributes (`Map<String, MessageAttributeValue>`) |
| `messageGroupId(id)` | FIFO message group id |
| `messageDeduplicationId(id)` | FIFO message deduplication id |

```kotlin
sns.topic("arn:aws:sns:us-east-1:000000000000:order-events")
    .publish("hello", "New order")

// Topic names work too:
sns.topic("order-events").publish("hello")
```

For a self-contained payload, `publish(notification)` takes a `PublishNotification` (message, subject, FIFO ids, attributes, structure); the trailing lambda still applies, and later values win for overlapping fields set again there:

```kotlin
sns.topic("order-events").publish(
    PublishNotification(message = "hello", subject = "New order")
)
```

## Topic operations

`sns.topic(nameOrArn)` returns `TopicOperations`:

| Operation | Description |
|-----------|-------------|
| `publish(message, subject)` | Suspend; publishes the message. The common `subject` is a direct parameter; other options are set by calling methods in the optional trailing lambda |
| `publish(notification)` | Suspend; publishes a `PublishNotification` payload (subject, FIFO ids, attributes, structure) |
| `subscribe(protocol, endpoint, rawMessageDelivery)` | Suspend; subscribes an endpoint for a protocol such as `email`, `sqs`, or `https`. The common `rawMessageDelivery` is a direct parameter; other options are set by calling methods in the optional trailing lambda |
| `exists()` | Suspend; `true` when the topic exists and is reachable, `false` when it cannot be resolved |
| `delete()` | Deletes the topic (direct `suspend` call) |

`subscribe(protocol, endpoint, rawMessageDelivery)` takes the common `rawMessageDelivery` as a direct parameter (pass `null` to leave the attribute untouched); the remaining options:

| `SubscribeSpec` option | Description |
|------------------------|-------------|
| `attributes(values)` | Subscription attributes (`Map<String, String>`), e.g. a filter policy |
| `returnSubscriptionArn(returnArn)` | Controls whether the response returns the subscription ARN immediately |

The call returns the subscription ARN, which may be the literal `"pending confirmation"` for endpoints that require confirmation.

The template also exposes `sns.unsubscribe(subscriptionArn)` to remove a subscription.

## SNS → SQS fan-out

`subscribe("sqs", queueArn)` wires a queue to the topic. The queue must exist and its policy must allow the topic to send to it (`sqs:SendMessage` with an `aws:SourceArn` condition on the topic).

```kotlin
sns.topic(topicArn).subscribe("sqs", queueArn, false)  // envelope mode
sns.topic(topicArn).subscribe("sqs", queueArn, true)   // raw mode
```

- **Envelope mode** (`rawMessageDelivery(false)`, the SNS default): SQS listeners receive the SNS JSON envelope as a `String` body.
- **Raw mode** (`rawMessageDelivery(true)`): the envelope is bypassed and the queue receives the published message body unchanged.

Setting `rawMessageDelivery` performs a second request (`SetSubscriptionAttributes`) after the subscribe call; it throws `SnsClientException` if the subscribe response carries no subscription ARN.

### Declarative fan-out (topic + queue pair)

Instead of wiring the bridge by hand, declare a `FanOut` bean naming a topic and a queue. When the SQS starter is present, the SNS starter auto-configures an initializer that creates the topic, creates the queue, grants the topic `sqs:SendMessage` permission on the queue (scoped by an `aws:SourceArn` condition), and subscribes the queue to the topic:

```kotlin
@Configuration
class FanOutConfig {

    @Bean
    fun orderEventsFanOut(): FanOut =
        FanOut(topic = "order-events", queue = "order-events")
}
```

| `FanOut` property | Description |
|-------------------------|-------------|
| `topic` | Topic name (created if absent; idempotent) |
| `queue` | Standard queue name (created if absent; idempotent) |
| `rawMessageDelivery` | `false` (default, envelope mode) or `true` (raw mode) |

The initializer runs during singleton initialization, so the bridge exists before any `@SqsListener` container starts resolving queue URLs. Declare one bean per bridge. Initialization is idempotent on restart (CreateTopic/CreateQueue/Subscribe are idempotent; the queue policy is overwritten, so use a dedicated fan-out queue).

The bridge is enabled only when an `SqsClient` bean is present (the SQS starter is on the classpath and enabled); disable it explicitly with `awskotlin.sns.fanout.enabled=false`. For programmatic use, `suspend fun initializeFanOut(sns, sqsClient, fanOut)` takes an `SnsTemplate` and returns a `FanOutResult` carrying the resolved `topicArn`, `queueUrl`, `queueArn` and `subscriptionArn`.

## Parsing notifications

In envelope mode, declare the listener parameter as `Notification`. The SNS starter wraps the SQS `MessageConverter` with `NotificationMessageConverter`, which parses the envelope:

```kotlin
@Component
class OrderEventListener {

    @SqsListener("order-events")
    suspend fun onNotification(notification: Notification) {
        println("${notification.type}: ${notification.message}")
        // notification also exposes messageId, topicArn, subject, timestamp,
        // signature fields, unsubscribeUrl and token
    }
}
```

To parse a raw body yourself, call `fromBody` on a `NotificationMessageConverter`:

```kotlin
val notification = converter.fromBody(body, Notification::class.java)
```

Unknown envelope fields are ignored. A body that is not valid JSON, a missing or unknown `Type`, or a missing required field (`MessageId`, `TopicArn`, `Message`) is thrown from `fromBody` as `SqsClientException` with `Code.CONVERSION`. The cause is `SnsClientException` with `Code.PARSE`.

All operations are `suspend` functions on the AWS SDK for Kotlin's `SnsClient` and propagate SDK exceptions unchanged; an unresolvable topic name throws `SnsClientException` with `Code.NOT_FOUND`. Configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).

## Errors

Template-raised errors are `SnsClientException` carrying a stable `code` for programmatic handling:

| Code | Raised when |
|------|-------------|
| `NOT_FOUND` | The topic name or ARN could not be resolved |
| `PARSE` | The SNS notification envelope could not be parsed |
| `CONVERSION` | A notification message body could not be decoded to the requested type |
| `RESPONSE` | An SDK response omitted a required field |
| `OPERATION` | A wrapped SDK or related operation failure (original cause preserved) |

SDK exceptions that the template does not map propagate unchanged.
