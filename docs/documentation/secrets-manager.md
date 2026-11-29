# Secrets Manager

The `awskotlin-secrets-manager-spring-boot-starter` auto-configures a `SecretsManagerTemplate`. Scope operations to a secret with `secret(secretId)`, then read or manage it through fluent specs — options are chained methods, terminals are outcome-shaped. There is no `build()`, no generic `execute()`, and no property-assignment lambdas.

```kotlin
@Service
class ConfigService(private val secrets: SecretsManagerTemplate) {

    suspend fun apiKey(): String? =
        secrets.secret("prod/payments/api-key").get().string()
}
```

## Reading a secret

`secrets.secret(secretId).get()` returns a `GetSecretSpec`:

| `GetSecretSpec` option | Description |
|------------------------|-------------|
| `versionId(versionId)` | Requests a specific version of the secret |
| `versionStage(stage)` | Requests the version assigned to the given staging label |

Two terminals execute the request:

| Terminal | Result |
|----------|--------|
| `string()` | The secret as a `String`; `null` for binary secrets or an absent value |
| `bytes()` | The secret as a `ByteArray`; `null` for string secrets |

```kotlin
val secret = secrets.secret("prod/payments/api-key")

val value = secret.get().string()
val oldValue = secret.get().versionId("v-1").string()
```

## Managing a secret

`secret(secretId)` returns `SecretOperations`:

| Operation | Description |
|-----------|-------------|
| `get()` | Returns a fluent `GetSecretSpec`; call `string()` or `bytes()` |
| `create(secretValue)` | Returns a fluent `CreateSecretSpec`; call `send()` |
| `update(secretValue)` | Returns a fluent `UpdateSecretSpec`; call `send()` |
| `delete()` | Returns a fluent `DeleteSecretSpec`; call `send()` |

`CreateSecretSpec` options:

| Option | Description |
|--------|-------------|
| `description(description)` | The secret description |
| `kmsKeyId(keyId)` | The KMS key used to encrypt the secret |
| `forceOverwriteReplicaSecret(force)` | Allows overwriting an existing replica secret; when unset the SDK default (`false`) applies |

`send()` returns `CreateSecretResult(arn, name, versionId)`:

```kotlin
secret.create("initial-value")
    .description("Payments API key")
    .kmsKeyId("alias/payments")
    .forceOverwriteReplicaSecret(true)
    .send()
```

`UpdateSecretSpec` options: `description(...)` and `kmsKeyId(...)`; `send()` returns `UpdateSecretResult(arn, name, versionId)`:

```kotlin
secret.update("new-value").description("Rotated payments API key").send()
```

`DeleteSecretSpec` options:

| Option | Description |
|--------|-------------|
| `forceDeleteWithoutRecovery(force = true)` | Deletes immediately, without the recovery window |
| `recoveryWindowInDays(days)` | Sets the recovery window (in days) during which the secret can be restored |

`send()` returns `DeleteSecretResult(arn, name, deletionDate)`:

```kotlin
// Remove immediately, without the recovery window:
secret.delete().forceDeleteWithoutRecovery().send()

// Or schedule deletion with a recovery window:
secret.delete().recoveryWindowInDays(7).send()
```

The `secretId` can be a secret name or its full ARN. All requests execute on the AWS SDK for Kotlin's `SecretsManagerClient` and SDK exceptions propagate unchanged (e.g. `ResourceNotFoundException` for a missing secret); configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).
