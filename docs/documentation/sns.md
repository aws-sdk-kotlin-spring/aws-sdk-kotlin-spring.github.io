# SNS

The `awskotlin-sns-spring-boot-starter` auto-configures an `SnsTemplate` for publishing and subscription management, plus a parser for the SNS notification envelope delivered through SNS → SQS fan-out.

## Publishing

Scope to a topic with `topic(topicArn)`:

```kotlin
@Service
class OrderEvents(private val sns: SnsTemplate) {

    suspend fun announce(message: String) =
        sns.topic("arn:aws:sns:us-east-1:000000000000:order-events")
            .publish(message, subject = "New order")
}
```

## Topic operations

`sns.topic(topicArn)` returns `TopicOperations`:

| Operation | Description |
|-----------|-------------|
| `publish(message, subject)` | Publishes a message, optionally with a subject |
| `subscribe(protocol, endpoint)` | Subscribes an endpoint using a protocol such as `email`, `sqs`, or `https` |
| `subscribeSqs(queueArn, rawMessageDelivery)` | Subscribes an SQS queue for fan-out and sets its `RawMessageDelivery` attribute (default `false`) |
| `delete()` | Deletes the topic |

The template also exposes `sns.unsubscribe(subscriptionArn)` to remove a subscription.

## SNS → SQS fan-out

`subscribeSqs` wires a queue to the topic. The queue must exist and its policy must allow the topic to send to it (`sqs:SendMessage` with an `aws:SourceArn` condition on the topic).

```kotlin
sns.topic(topicArn).subscribeSqs(queueArn)                       // envelope mode
sns.topic(topicArn).subscribeSqs(queueArn, rawMessageDelivery = true)  // raw mode
```

- **Envelope mode** (`rawMessageDelivery = false`, the default): SQS listeners receive the SNS JSON envelope as a `String` body.
- **Raw mode** (`rawMessageDelivery = true`): the envelope is bypassed and the queue receives the published message body unchanged.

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

All template operations are `suspend` functions on the AWS SDK for Kotlin's `SnsClient`; configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).