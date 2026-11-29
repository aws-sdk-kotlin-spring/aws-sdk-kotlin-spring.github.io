# SNS

The `awskotlin-sns-spring-boot-starter` auto-configures an `SnsTemplate` for publishing and subscription management, plus a parser for the SNS notification envelope delivered through SNS → SQS fan-out.

Every operation follows the same shape: scope, then either a direct `suspend` terminal (for one-shot calls without options) or a **fluent spec** — a factory returning an accumulating spec whose options are chained methods, finished with an outcome-shaped terminal. There is no `build()`, no generic `execute()`, and no property-assignment lambdas.

```kotlin
@Service
class OrderEvents(private val sns: SnsTemplate) {

    suspend fun announce(message: String) =
        sns.topic("order-events").publish(message).subject("New order").send()
}
```

## Creating topics

`sns.createTopic(name)` returns a fluent `CreateTopicSpec`; the suspend terminal `send()` creates the topic and returns its ARN directly. Creation is idempotent for an existing topic name.

| `CreateTopicSpec` option | Description |
|--------------------------|-------------|
| `attributes(values)` | Topic attributes (`Map<String, String>`), e.g. `FifoTopic` to `true` |

```kotlin
val topicArn = sns.createTopic("order-events").send()

// A FIFO topic:
sns.createTopic("order-events.fifo").attributes(mapOf("FifoTopic" to "true")).send()
```

## Publishing

Scope to a topic with `topic(nameOrArn)` — the selector accepts a topic **name or ARN**; names are resolved lazily via `ListTopics` (an unresolvable name throws `SnsTopicNotFoundException`). `publish(message)` returns a `PublishSpec`; options are chained methods and `send()` performs the request, returning `PublishResult(messageId, sequenceNumber)`:

| `PublishSpec` option | Description |
|----------------------|-------------|
| `subject(subject)` | The message subject |
| `messageStructure(structure)` | The message structure, e.g. `json` for per-protocol payloads |
| `messageAttributes(values)` | Message attributes (`Map<String, MessageAttributeValue>`) |

```kotlin
sns.topic("arn:aws:sns:us-east-1:000000000000:order-events")
    .publish("hello")
    .subject("New order")
    .send()

// Topic names work too:
sns.topic("order-events").publish("hello").send()
```

## Topic operations

`sns.topic(nameOrArn)` returns `TopicOperations`:

| Operation | Description |
|-----------|-------------|
| `publish(message)` | Returns a fluent `PublishSpec`; call `send()` to publish |
| `subscribe(protocol, endpoint)` | Returns a fluent `SubscribeSpec` for subscribing an endpoint for a protocol such as `email`, `sqs`, or `https`; call `send()` |
| `delete()` | Deletes the topic (direct `suspend` call) |

`subscribe(protocol, endpoint)` options:

| `SubscribeSpec` option | Description |
|------------------------|-------------|
| `rawMessageDelivery(enabled)` | After subscribing, sets the subscription's `RawMessageDelivery` attribute (unset leaves it untouched) |
| `attributes(values)` | Subscription attributes (`Map<String, String>`), e.g. a filter policy |
| `returnSubscriptionArn(returnArn)` | Controls whether the response returns the subscription ARN immediately |

`send()` returns the subscription ARN, which may be the literal `"pending confirmation"` for endpoints that require confirmation.

The template also exposes `sns.unsubscribe(subscriptionArn)` to remove a subscription.

## SNS → SQS fan-out

`subscribe("sqs", queueArn)` wires a queue to the topic. The queue must exist and its policy must allow the topic to send to it (`sqs:SendMessage` with an `aws:SourceArn` condition on the topic).

```kotlin
sns.topic(topicArn).subscribe("sqs", queueArn).rawMessageDelivery(false).send()  // envelope mode
sns.topic(topicArn).subscribe("sqs", queueArn).rawMessageDelivery(true).send()   // raw mode
```

- **Envelope mode** (`rawMessageDelivery(false)`, the SNS default): SQS listeners receive the SNS JSON envelope as a `String` body.
- **Raw mode** (`rawMessageDelivery(true)`): the envelope is bypassed and the queue receives the published message body unchanged.

Setting `rawMessageDelivery` performs a second request (`SetSubscriptionAttributes`) after the subscribe call; it throws `IllegalStateException` if the subscribe response carries no subscription ARN.

### Declarative fan-out (topic + queue pair)

Instead of wiring the bridge by hand, declare an `SnsSqsFanOut` bean naming a topic and a queue. When the SQS starter is present, the SNS starter auto-configures an initializer that creates the topic, creates the queue, grants the topic `sqs:SendMessage` permission on the queue (scoped by an `aws:SourceArn` condition), and subscribes the queue to the topic:

```kotlin
@Configuration
class FanOutConfig {

    @Bean
    fun orderEventsFanOut(): SnsSqsFanOut =
        SnsSqsFanOut(topic = "order-events", queue = "order-events")
}
```

| `SnsSqsFanOut` property | Description |
|-------------------------|-------------|
| `topic` | Topic name (created if absent; idempotent) |
| `queue` | Standard queue name (created if absent; idempotent) |
| `rawMessageDelivery` | `false` (default, envelope mode) or `true` (raw mode) |

The initializer runs during singleton initialization, so the bridge exists before any `@SqsListener` container starts resolving queue URLs. Declare one bean per bridge. Initialization is idempotent on restart (CreateTopic/CreateQueue/Subscribe are idempotent; the queue policy is overwritten, so use a dedicated fan-out queue).

The bridge is enabled only when an `SqsClient` bean is present (the SQS starter is on the classpath and enabled); disable it explicitly with `awskotlin.sns.fanout.enabled=false`. For programmatic use, `suspend fun initializeSnsSqsFanOut(sns, sqsClient, fanOut)` returns an `SnsSqsFanOutResult` carrying the resolved `topicArn`, `queueUrl`, `queueArn` and `subscriptionArn`.

## Parsing notifications

In envelope mode, parse the body with `SnsNotificationParser` inside an SQS listener:

```kotlin
@Component
class OrderEventListener {

    @SqsListener("order-events")
    suspend fun onNotification(body: String) {
        val notification = SnsNotificationParser.parse(body)
        println("${notification.type}: ${notification.message}")
        // notification also exposes messageId, topicArn, subject, timestamp,
        // signature fields, unsubscribeUrl and token
    }
}
```

`SnsNotificationParser.parse` ignores unknown envelope fields and throws `SnsNotificationParseException` when the body is not valid JSON, the `Type` is missing or unknown, or a required field (`MessageId`, `TopicArn`, `Message`) is absent.

All operations are `suspend` functions on the AWS SDK for Kotlin's `SnsClient` and propagate SDK exceptions unchanged; an unresolvable topic name throws `SnsTopicNotFoundException`. Configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).
