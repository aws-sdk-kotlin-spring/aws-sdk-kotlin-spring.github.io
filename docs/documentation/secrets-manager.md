# Secrets Manager

The `awskotlin-secrets-manager-spring-boot-starter` auto-configures a `SecretsManagerTemplate`. Scope operations to a secret with `secret(secretId)`, then read or manage it with direct `suspend` functions.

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
| `create(secretValue) { … }` | Suspend; creates the secret. Options set as properties in the optional lambda |
| `update(secretValue) { … }` | Suspend; updates the secret value. Options set as properties in the optional lambda |
| `delete(forceDeleteWithoutRecovery)` | Deletes the secret; `forceDeleteWithoutRecovery = true` skips the recovery window |

All operations are direct `suspend` functions. `create()` and `update()` accept rich options as properties in an optional trailing lambda (`CreateSecretSpec` / `UpdateSecretSpec` receiver). There is no `build()` and no generic `execute()`.

`CreateSecretSpec` properties:

| Property | Description |
|----------|-------------|
| `description` | The secret description |
| `kmsKeyId` | The KMS key used to encrypt the secret |
| `forceOverwriteReplicaSecret` | Allows overwriting an existing replica secret; when unset the SDK default (`false`) applies |

`UpdateSecretSpec` properties: `description` and `kmsKeyId`.

```kotlin
val secret = secrets.secret("prod/payments/api-key")

// read
val value = secret.get().secretString

// create with options
secret.create("initial-value") {
    description = "Payments API key"
    kmsKeyId = "alias/payments"
    forceOverwriteReplicaSecret = true
}

// rotate
secret.update("new-value")

// rotate and update metadata
secret.update("new-value") {
    description = "Rotated payments API key"
    kmsKeyId = "alias/payments-v2"
}

// remove immediately, without the recovery window
secret.delete(forceDeleteWithoutRecovery = true)
```

The `secretId` can be a secret name or its full ARN. All requests execute on the AWS SDK for Kotlin's `SecretsManagerClient` and SDK exceptions propagate unchanged; configure region, credentials, and endpoint overrides under the shared [`awskotlin.*` properties](getting-started.md#configuration).