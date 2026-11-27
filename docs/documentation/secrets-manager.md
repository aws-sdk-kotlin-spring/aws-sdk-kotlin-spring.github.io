# Secrets Manager

The `awskotlin-secrets-manager-spring-boot-starter` auto-configures a `SecretsManagerTemplate`. Scope operations to a secret with `secret(secretId)`, then call suspend functions to read or manage it.

```kotlin
@Service
class ConfigService(private val secrets: SecretsManagerTemplate) {

    suspend fun apiKey(): String? =
        secrets.secret("prod/payments/api-key").get().secretString
}
```

## Secret operations

`secrets.secret(secretId)` returns `SecretOperations`:

| Operation | Description |
|-----------|-------------|
| `get()` | Retrieves the secret value (`GetSecretValueResponse`) |
| `create(secretValue)` | Creates the secret with the given value |
| `update(secretValue)` | Updates the secret value |
| `delete(forceDeleteWithoutRecovery)` | Deletes the secret; `forceDeleteWithoutRecovery = true` skips the recovery window |

```kotlin
val secret = secrets.secret("prod/payments/api-key")

// read
val value = secret.get().secretString

// rotate
secret.update("new-value")

// remove immediately, without the recovery window
secret.delete(forceDeleteWithoutRecovery = true)
```

The `secretId` can be a secret name or its full ARN. All operations are `suspend` functions on the AWS SDK for Kotlin's `SecretsManagerClient`; configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).