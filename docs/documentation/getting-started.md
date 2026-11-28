# Getting Started

## Requirements

- Java 21 or later
- Spring Boot 4.2+
- Kotlin 2.4+ (the templates expose `suspend` functions)

## Adding dependencies

Snapshots are published to GitHub Packages on every push to `main`. GitHub Packages requires authentication even for public packages, so add the repository with credentials:

```kotlin
repositories {
    mavenCentral()
    maven {
        name = "github-awskotlin-spring"
        url = uri("https://maven.pkg.github.com/aws-sdk-kotlin-spring/*")
        mavenContent { snapshotsOnly() }
        credentials {
            username = (findProperty("gpr.user") as String?) ?: System.getenv("GITHUB_ACTOR")
            password = (findProperty("gpr.key") as String?) ?: System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    implementation("io.github.awskotlin:awskotlin-s3-spring-boot-starter:0.1.0-SNAPSHOT")
    implementation("io.github.awskotlin:awskotlin-secrets-manager-spring-boot-starter:0.1.0-SNAPSHOT")
    implementation("io.github.awskotlin:awskotlin-sqs-spring-boot-starter:0.1.0-SNAPSHOT")
    implementation("io.github.awskotlin:awskotlin-sns-spring-boot-starter:0.1.0-SNAPSHOT")
}
```

`gpr.user` is your GitHub username and `gpr.key` a personal access token with the `read:packages` scope (in CI, `GITHUB_ACTOR` / `GITHUB_TOKEN` are used automatically). Releases will be published to Maven Central under the same coordinates.

## Configuration

All services share the `awskotlin` prefix:

```properties
awskotlin.region=us-east-1
```

| Property | Description |
|----------|-------------|
| `awskotlin.enabled` | Master switch for the auto-configuration (default `true`) |
| `awskotlin.region` | AWS region for all clients |
| `awskotlin.endpoint` | Endpoint override — point all clients at LocalStack or another compatible endpoint |
| `awskotlin.access-key-id` | Static access key (optional; falls back to the SDK credentials chain) |
| `awskotlin.secret-access-key` | Static secret key (optional) |
| `awskotlin.profileName` | Shared credentials profile name (optional) |

When no static credentials are configured, the AWS SDK's default credentials provider chain applies (environment variables, system properties, shared credentials file, container/instance credentials).

### LocalStack

For local development, point the endpoint at LocalStack and provide dummy credentials:

```properties
awskotlin.region=us-east-1
awskotlin.endpoint=http://localhost:4566
awskotlin.access-key-id=test
awskotlin.secret-access-key=test
```

## Injecting templates

Each starter auto-configures its template as a bean — inject it via the constructor:

```kotlin
@Service
class StorageService(
    private val s3: S3Template,
    private val secrets: SecretsManagerTemplate,
) {
    suspend fun hello(): ByteArray? =
        s3.bucket("my-bucket").`object`("hello.txt").get().bytes()
}
```

!!! note "`object` is a Kotlin keyword"
    The object-scoped accessor is named `` `object` `` and must be backtick-escaped at call sites.

## Next steps

- [S3](s3.md) — buckets and objects
- [Secrets Manager](secrets-manager.md) — secret retrieval and management
- [SQS](sqs.md) — messaging and `@SqsListener`
- [SNS](sns.md) — topics, subscriptions, and notification parsing