# ADR-10: Make account secrets read-only with a controller-wide setting

Date: 2026-11-30

## Problem statement

NAuth creates account root and signing Secrets when it bootstraps an `Account`, so it can mint a new account identity while another controller is still restoring the original Secrets. This ADR decides how operators stop NAuth from writing account Secrets and where that restriction is enforced ([issue #382](https://github.com/WirelessCar/nauth/issues/382)).

## Status

Accepted

## Context

The public key of the account root seed is the account ID. When NAuth reconciles an `Account` that is not bound to an ID and finds no Secrets, it generates root and signing keys, stores them, and binds the `Account` to the new ID. Every Account JWT, import, export, and stored JetStream stream belongs to that ID.

[ADR-2](0002-where-to-store-keys-and-credentials.md) stores all keys as Kubernetes Secrets and leaves backup and restore to tools such as External Secrets. A typical restore pushes seeds to an external store with a `PushSecret`, then restores them with an `ExternalSecret` while GitOps restores the `Account` manifests without NAuth's binding labels. NAuth discovers account Secrets by labels, so restored Secrets are found regardless of their names. The two restores run independently, so NAuth can reconcile an `Account` before its Secrets exist.

Today NAuth writes account Secrets in four places:

- Bootstrap creates the root and implicit signing Secrets.
- `Account` deletion deletes both Secrets.
- The deprecated name-based lookup adds discovery labels to the Secrets it finds.
- A managed `AccountSigningKey` generates its Secret and sets itself as the owner.

Platform operators run NAuth and the NATS clusters. Teams own their `Account` resources and their restore workflows. The restriction must hold for every `Account`, including ones created after it is enabled, without each team opting in. User credential Secrets are out of scope: NAuth regenerates them from `User` resources and no identity depends on them.

The existing observe mode (`nauth.io/management-policy: observe`) is per resource. For an `Account` it also stops NAuth from managing the Account JWT, so it does not fit accounts that NAuth must keep managing.

## Options

### Option 1 - Controller-wide setting

One controller setting turns every account Secret write into an error, for all `Account` and `AccountSigningKey` resources that the controller reconciles.

- **Pros:** Operators enforce it centrally; teams cannot opt out by omission, and it covers new `Account` resources. Turning it off restores the default behavior without changing any resource.
- **Cons:** One controller cannot mix NAuth-managed and externally managed account Secrets.

### Option 2 - Per-resource label or field

A label or field, such as `nauth.io/secret-policy: external`, on each `Account` and `AccountSigningKey`.

- **Pros:** Mixed ownership within one controller.
- **Cons:** Teams control it, so operators cannot enforce it. A restored manifest that lacks the label brings back key generation, which is the failure this ADR prevents.

### Option 3 - Field on `NatsCluster`

A field such as `spec.accountSecrets: ReadOnly` on the `NatsCluster` that an `Account` binds to.

- **Pros:** Owned by platform operators; a controller that serves several clusters can mix policies.
- **Cons:** `AccountSigningKey` resources do not reference a `NatsCluster`, so the policy cannot reach them. Adds a CRD field for a policy about Kubernetes Secrets rather than about the NATS cluster.

### Option 4 - Remove Secret write permissions through RBAC

Deny NAuth `create`, `update`, `patch`, and `delete` on Secrets.

- **Pros:** Enforced by the API server.
- **Cons:** NAuth must still write user credential Secrets, so the permission cannot be removed. NAuth would still generate keys in memory and report a permission error instead of an actionable status.

## Decision

NAuth uses Option 1.

- The setting is the `ACCOUNT_SECRETS_READ_ONLY` environment variable, exposed as the Helm value `nats.accountSecretsReadOnly`. It defaults to `false`.
- The account secret manager enforces it. All root and signing Secret writes go through that component, so it refuses creates, updates, label changes, and deletes, and new code paths cannot bypass the setting.
- The `AccountSigningKey` manager never generates or writes a Secret while the setting is active.
- [ADR-11](0011-reconcile-against-read-only-account-secrets.md) defines how reconciliation behaves while the setting is active.

## Consequences

- Operators can hand account Secret lifecycles to another controller for every `Account` at once.
- NAuth never establishes a new account identity while the setting is active; teams must provide the Secrets for every `Account`.
- User credential Secrets remain NAuth-managed, so NAuth keeps its Secret write permissions.
- Mixed ownership within one controller is not supported; it requires a separate controller instance.
