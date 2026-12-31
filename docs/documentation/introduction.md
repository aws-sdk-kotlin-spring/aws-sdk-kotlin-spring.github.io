# Introduction

**awskotlin** is an integration of the [AWS SDK for Kotlin](https://github.com/awslabs/aws-sdk-kotlin) with Spring Boot. It provides fluent, coroutine-friendly templates and one auto-configured starter per service, so AWS services feel like first-class Spring citizens.

## Design goals

- **Coroutine-first** — every template operation is a `suspend` function backed by the AWS SDK for Kotlin's native async clients. No blocking calls and no Java SDK adapters.
- **Fluent, scoped APIs** — templates hand out scope objects (`bucket(...).key(...)`, `queue(...)`, `topic(...)`, `secret(...)`) instead of long parameter lists. Writes are direct `suspend` verbs with an optional trailing lambda; multi-outcome reads (SQS `receive`, S3 `list`) use a chained fluent spec ending in an outcome-shaped terminal.
- **Spring Boot auto-configuration** — add a starter, set a few properties, and inject the template. Credentials and region resolution follow the AWS SDK defaults unless you override them.
- **Modular** — each service is a separate module and starter; pull in only what you use.

## Modules

| Module | Artifact | Contents |
|--------|----------|----------|
| Core | `awskotlin-core` | Shared auto-configuration, `awskotlin.*` configuration properties, credentials provider support |
| S3 | `awskotlin-s3` | `S3Template`, `BucketOperations` (`key`, `list`), `ObjectOperations` |
| Secrets Manager | `awskotlin-secrets-manager` | `SecretsManagerTemplate`, `SecretOperations` |
| SQS | `awskotlin-sqs` | `SqsTemplate`, `@SqsListener` listeners, `KotlinxMessageConverter` |
| SNS | `awskotlin-sns` | `SnsTemplate`, `TopicOperations`, `SnsNotification` |
| SNS–SQS fan-out | `awskotlin-sns-sqs-fanout` | `initializeFanOut` for SNS → SQS fan-out |

Each service also ships a starter: `awskotlin-s3-spring-boot-starter`, `awskotlin-secrets-manager-spring-boot-starter`, `awskotlin-sqs-spring-boot-starter`, and `awskotlin-sns-spring-boot-starter`.

## Stack

| Component | Version |
|-----------|---------|
| Spring Boot | 4.2.0 |
| Kotlin | 2.4.21 |
| AWS SDK for Kotlin | 1.9.45 |
| Java | 21 |
| Gradle | 9.9.2 |

## Project layout

The organization hosts three repositories:

- [awskotlin](https://github.com/aws-sdk-kotlin-spring/awskotlin) — the library and starters.
- [examples](https://github.com/aws-sdk-kotlin-spring/examples) — runnable Spring Boot applications demonstrating storage, secrets, and messaging against LocalStack.
- [assets](https://github.com/aws-sdk-kotlin-spring/assets) — brand assets used by this site.

Continue with [Getting Started](getting-started.md).