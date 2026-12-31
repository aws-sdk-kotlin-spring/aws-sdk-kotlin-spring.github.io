# SNS–SQS fan-out

The `awskotlin-sns-sqs-fanout` module provisions an SNS topic → SQS queue bridge. Add it with the SNS and SQS starters:

```kotlin
implementation("io.github.awskotlin:awskotlin-sns-spring-boot-starter:0.1.0-SNAPSHOT")
implementation("io.github.awskotlin:awskotlin-sqs-spring-boot-starter:0.1.0-SNAPSHOT")
implementation("io.github.awskotlin:awskotlin-sns-sqs-fanout:0.1.0-SNAPSHOT")
```

`subscribe("sqs", queueArn)` wires a queue to the topic. The queue must exist and its policy must allow the topic to send to it (`sqs:SendMessage` with an `aws:SourceArn` condition on the topic).

```kotlin
sns.topic(topicArn).subscribe("sqs", queueArn, false)  // envelope mode
sns.topic(topicArn).subscribe("sqs", queueArn, true)   // raw mode
```

- **Envelope mode** (`rawMessageDelivery(false)`, the SNS default): SQS listeners receive the SNS JSON envelope as a `String` body.
- **Raw mode** (`rawMessageDelivery(true)`): the envelope is bypassed and the queue receives the published message body unchanged.

Setting `rawMessageDelivery` performs a second request (`SetSubscriptionAttributes`) after the subscribe call; it throws `SnsClientException` if the subscribe response carries no subscription ARN.

## Provisioning the bridge at startup

`initializeFanOut` creates the topic and a standard queue, writes the queue policy, and subscribes the queue. Call it from a bean's initialization, which runs before `@SqsListener` containers resolve queue URLs. `ApplicationRunner` is too late: listener containers start during context refresh.

```kotlin
@Component
class OrderEventsSubscription(
    private val sns: SnsTemplate,
    private val sqsClient: SqsClient
) : InitializingBean {
    override fun afterPropertiesSet() {
        runBlocking {
            initializeFanOut(sns, sqsClient, topic = "order-events", queue = "order-events")
        }
    }
}
```

`rawMessageDelivery` defaults to `false`. CreateTopic, CreateQueue, and Subscribe are idempotent; the queue policy is overwritten, so use a dedicated queue. The helper uses `SqsClient`.

## Consuming fan-out messages

In envelope mode, declare the listener parameter as `SnsNotification`. The SNS starter wraps the SQS `MessageConverter` with `NotificationMessageConverter`, which parses the envelope:

```kotlin
@Component
class OrderEventListener {

    @SqsListener("order-events")
    suspend fun onNotification(notification: SnsNotification) {
        println("${notification.type}: ${notification.message}")
    }
}
```

See [SNS](sns.md#parsing-notifications) for envelope fields and parse errors, and [SQS](sqs.md) for `@SqsListener` acknowledgement.
