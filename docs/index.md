---
hide:
  - navigation
  - toc
  - title
---
<style>
  .md-typeset h1{
    display: none;
  }
</style>
<div class="hero" markdown>

<div markdown style="text-align: center;">

<img src="assets/logo-stacked.svg" alt="AWS SDK Kotlin for Spring" width="300" class="hero-logo-light">
<img src="assets/logo-dark.svg" alt="AWS SDK Kotlin for Spring" width="280" class="hero-logo-dark">

</div>

<p class="tagline"><span class="brand">AWS SDK Kotlin</span> for <strong>Spring Boot</strong></p>

Fluent, coroutine-friendly templates and auto-configured starters that make S3, Secrets Manager, SQS, and SNS feel like first-class Spring citizens — no Java SDK adapters, no blocking calls.

[Get Started](documentation/getting-started.md){ .md-button .md-button--primary }
[GitHub](https://github.com/aws-sdk-kotlin-spring){ .md-button }

</div>

## What is awskotlin?

awskotlin brings the [AWS SDK for Kotlin](https://github.com/awslabs/aws-sdk-kotlin) to Spring Boot with a fluent, suspend-function programming model and one starter per service:

<div class="grid cards service-cards" markdown>

-   :material-package-variant-closed:{ .lg .middle } **S3**
    { .card-header }

    `S3Template` with bucket- and key-scoped operations — put, download (`bytes`/`string`), delete, list, and existence checks.
    { .card-body }

    → [S3 guide](documentation/s3.md){ .card-link }
    { .card-footer }

-   :material-key-variant:{ .lg .middle } **Secrets Manager**
    { .card-header }

    `SecretsManagerTemplate` for retrieving, creating, updating, and deleting secrets.
    { .card-body }

    → [Secrets Manager guide](documentation/secrets-manager.md){ .card-link }
    { .card-footer }

-   :material-message-text-outline:{ .lg .middle } **SQS**
    { .card-header }

    `SqsTemplate` for create/send/receive under `queue(...)`, plus `@SqsListener` annotation-driven listeners with a kotlinx.serialization message converter.
    { .card-body }

    → [SQS guide](documentation/sqs.md){ .card-link }
    { .card-footer }

-   :material-bullhorn-outline:{ .lg .middle } **SNS**
    { .card-header }

    `SnsTemplate` for publishing and subscriptions, with SNS notification parsing including SNS→SQS fan-out.
    { .card-body }

    → [SNS guide](documentation/sns.md){ .card-link }
    { .card-footer }

</div>

## Why awskotlin?

<div class="grid cards why-cards" markdown>

-   :material-lightning-bolt:{ .lg .middle } **Coroutine-first**

    Every operation is a `suspend` function built directly on the AWS SDK for Kotlin — no blocking calls, no Java SDK adapters.

-   :material-power-plug:{ .lg .middle } **Spring Boot native**

    One auto-configured starter per service, shared `awskotlin.*` configuration properties, and constructor-injected templates.

-   :material-puzzle:{ .lg .middle } **Modular**

    Use only the services you need — each starter pulls in just its own service module and the shared core.

</div>

## Modules

| Module | Artifact | Description |
|--------|----------|-------------|
| **Core** | `awskotlin-core` | Shared auto-configuration, `awskotlin.*` properties, credentials provider support |
| **S3** | `awskotlin-s3` | `S3Template` with bucket- and key-scoped operations |
| **Secrets Manager** | `awskotlin-secrets-manager` | `SecretsManagerTemplate` for secret retrieval and management |
| **SQS** | `awskotlin-sqs` | `SqsTemplate`, `@SqsListener`, kotlinx.serialization converter |
| **SNS** | `awskotlin-sns` | `SnsTemplate` and SNS notification parsing |
| **SNS–SQS fan-out** | `awskotlin-sns-sqs-fanout` | `initializeFanOut` for SNS → SQS fan-out |
| **Starters** | `awskotlin-{service}-spring-boot-starter` | Spring Boot auto-configuration per service |

All artifacts are published under the group id `io.github.awskotlin`.

## Quick example

Add a starter (snapshots are published to GitHub Packages on every push to `main`):

```kotlin
dependencies {
    implementation("io.github.awskotlin:awskotlin-sqs-spring-boot-starter:0.1.0-SNAPSHOT")
}
```

Send and receive messages with the auto-configured `SqsTemplate`:

```kotlin
@Service
class OrderMessaging(private val sqs: SqsTemplate) {
    suspend fun send(event: OrderEvent) = sqs.queue("orders").send(event)
}

@Component
class OrderListener {
    @SqsListener("orders")
    suspend fun onMessage(message: String) {
        // handle the payload; the message is deleted on successful return
    }
}
```

See the [getting started guide](documentation/getting-started.md) for repository setup and all configuration options.

## Examples

Explore the [example applications](https://github.com/aws-sdk-kotlin-spring/examples) for runnable Spring Boot applications against LocalStack.