# Secrets Manager

The `awskotlin-secrets-manager-spring-boot-starter` auto-configures a `SecretsManagerTemplate`. Scope operations to a secret with `secret(secretId)`, then read or manage it: reads go through a spec with outcome-shaped terminals, writes are direct suspend terminals whose options are set by calling the option methods in an optional trailing lambda. There is no `build()`, no generic `execute()`, and no property-assignment lambdas.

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
| `create(secretValue)` | Suspend; creates the secret. Options set by calling methods in the optional trailing lambda |
| `update(secretValue)` | Suspend; updates the secret value. Options set by calling methods in the optional trailing lambda |
| `delete()` | Suspend; deletes the secret. Options set by calling methods in the optional trailing lambda |

`CreateSecretSpec` options:

| Option | Description |
|--------|-------------|
| `description(description)` | The secret description |
| `kmsKeyId(keyId)` | The KMS key used to encrypt the secret |
| `forceOverwriteReplicaSecret(force)` | Allows overwriting an existing replica secret; when unset the SDK default (`false`) applies |

The call returns `CreateSecretResult(arn, name, versionId)`:

```kotlin
secret.create("initial-value") {
    description("Payments API key")
    kmsKeyId("alias/payments")
    forceOverwriteReplicaSecret(true)
}
```

`UpdateSecretSpec` options: `description(...)` and `kmsKeyId(...)`; the call returns `UpdateSecretResult(arn, name, versionId)`:

```kotlin
secret.update("new-value") { description("Rotated payments API key") }
```

`DeleteSecretSpec` options:

| Option | Description |
|--------|-------------|
| `forceDeleteWithoutRecovery(force = true)` | Deletes immediately, without the recovery window |
| `recoveryWindowInDays(days)` | Sets the recovery window (in days) during which the secret can be restored |

The call returns `DeleteSecretResult(arn, name, deletionDate)`:

```kotlin
// Remove immediately, without the recovery window:
secret.delete { forceDeleteWithoutRecovery() }

// Or schedule deletion with a recovery window:
secret.delete { recoveryWindowInDays(7) }
```

The `secretId` can be a secret name or its full ARN. All requests execute on the AWS SDK for Kotlin's `SecretsManagerClient` and SDK exceptions propagate unchanged (e.g. `ResourceNotFoundException` for a missing secret); configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).
