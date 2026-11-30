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
| `create(secretValue, description)` | Suspend; creates the secret. The common `description` is a direct parameter; other options are set by calling methods in the optional trailing lambda |
| `update(secretValue, description)` | Suspend; updates the secret value. The common `description` is a direct parameter; other options are set by calling methods in the optional trailing lambda |
| `delete(forceDeleteWithoutRecovery)` | Suspend; deletes the secret. The common `forceDeleteWithoutRecovery` is a direct parameter; other options are set by calling methods in the optional trailing lambda |

`CreateSecretSpec` options (besides the direct `description` parameter):

| Option | Description |
|--------|-------------|
| `kmsKeyId(keyId)` | The KMS key used to encrypt the secret |
| `forceOverwriteReplicaSecret(force)` | Allows overwriting an existing replica secret; when unset the SDK default (`false`) applies |

The call returns `CreateSecretResult(arn, name, versionId)`:

```kotlin
secret.create("initial-value", "Payments API key") {
    kmsKeyId("alias/payments")
    forceOverwriteReplicaSecret(true)
}
```

`UpdateSecretSpec` options: `kmsKeyId(...)` (besides the direct `description` parameter); the call returns `UpdateSecretResult(arn, name, versionId)`:

```kotlin
secret.update("new-value", "Rotated payments API key")
```

`DeleteSecretSpec` options (besides the direct `forceDeleteWithoutRecovery` parameter):

| Option | Description |
|--------|-------------|
| `recoveryWindowInDays(days)` | Sets the recovery window (in days) during which the secret can be restored |

The call returns `DeleteSecretResult(arn, name, deletionDate)`:

```kotlin
// Remove immediately, without the recovery window:
secret.delete(forceDeleteWithoutRecovery = true)

// Or schedule deletion with a recovery window:
secret.delete { recoveryWindowInDays(7) }
```

The `secretId` can be a secret name or its full ARN. All requests execute on the AWS SDK for Kotlin's `SecretsManagerClient` and SDK exceptions propagate unchanged (e.g. `ResourceNotFoundException` for a missing secret). A create or update response missing a required ARN or name raises `SecretsManagerClientException`, the base for template-raised Secrets Manager errors. Configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).
