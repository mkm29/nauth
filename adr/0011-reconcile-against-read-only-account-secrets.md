# ADR-11: Wait for externally managed account secrets instead of replacing them

Date: 2026-11-30

## Problem statement

[ADR-10](0010-read-only-account-secrets.md) makes account Secrets read-only. This ADR defines what NAuth does in each lifecycle step while it may only read them: missing or invalid Secrets, `Account` deletion, managed `AccountSigningKey` resources, and Secrets that appear after reconciliation.

## Status

Accepted

## Context

NAuth looks up account Secrets by labels: first by `account.nauth.io/id`, then by `account.nauth.io/name`, and finally by the deprecated Secret names. Each lookup needs exactly one root and one signing Secret with the `nauth.io/managed=true` label. A bound `Account` also requires the root public key to match its account ID.

The `Account` controller returns reconcile errors to controller-runtime, which retries with exponential backoff. The `AccountSigningKey` controller records errors in status and returns no error. It is triggered only by generation changes and by Secrets it owns, so it never retries on its own and never sees a Secret that it does not own.

`Account` deletion removes the Account JWT from NATS and then deletes the Secrets. A managed `AccountSigningKey` treats an existing Secret that it does not own as a conflict, and points users to observe mode.

## Options

### Missing, incomplete, or invalid Secrets

1. **Block and retry.** Fail before generating any key, report which Secrets are needed, and retry.
2. **Fall back to generation.** Generate keys when the Secrets are still missing after a grace period.
3. **Switch to observe mode.** Treat the `Account` as observed until the Secrets appear.

Option 2 can still create a new identity during a slow restore. Option 3 hides the problem and changes how NAuth manages the Account JWT. Option 1 keeps the identity safe and makes the wait visible.

### `Account` deletion

1. **Keep the Secrets.** Delete the Account JWT and leave the Secrets to their owner.
2. **Block deletion.** Keep the finalizer until the Secrets are gone.

Option 2 couples NAuth's finalizer to another controller's lifecycle. Option 1 matches ownership: the Secrets belong to whoever manages them.

### Managed `AccountSigningKey` resources

1. **Read like observe mode.** Read `spec.secretName`, or the default `<name>-ac-sign`, without an ownership check.
2. **Require observe mode.** Reject `AccountSigningKey` resources without `nauth.io/management-policy: observe`.

Option 2 forces teams to relabel every `AccountSigningKey` before operators enable the setting, and fails resources restored without the label. Option 1 works with unchanged manifests.

### Secrets that appear later

1. **Periodic retry.** Reconcile unresolved `AccountSigningKey` resources again on a fixed interval.
2. **Watch all Secrets.** Map labelled Secret events to `AccountSigningKey` resources.
3. **Error backoff.** Return the error so controller-runtime retries with exponential backoff.

Option 2 adds a Secret index and event mapping for one setting. Option 3 logs every attempt as a reconciler error and stretches the delay to minutes. Option 1 is simple and bounded. `Account` resources already retry through error backoff.

## Decision

While account Secrets are read-only:

- An `Account` without one discoverable root and one discoverable signing Secret fails before any key is generated. The `Ready` condition names the namespace, the `default` data key, and the labels that the Secrets need: `account.nauth.io/name`, `nauth.io/managed`, and `nauth.io/secret-type`. Lookup errors, such as duplicate Secrets, are included. Reconciliation retries through error backoff.
- An `Account` with valid Secrets reconciles normally and takes its identity from the supplied root seed.
- Secrets found by the deprecated name lookup are read without adding labels.
- Deleting an `Account` deletes the Account JWT and keeps the Secrets.
- A managed `AccountSigningKey` reads its Secret like observe mode, without an ownership check, and never creates or replaces it. A missing Secret reports `NotFound` and states that it must be provided externally.
- The `AccountSigningKey` controller retries every 30 seconds while it cannot resolve the Secret. This applies in every mode, so observe mode also picks up Secrets created later.

## Consequences

- A GitOps restore can run in any order: an `Account` that arrives before its Secrets waits and then binds to the restored identity.
- The `Account` status tells teams exactly which Secrets and labels to provide.
- Secrets of deleted `Account` resources remain until their owner removes them; a re-created `Account` with the same name binds to the same identity.
- An unresolved `AccountSigningKey` triggers one Secret read every 30 seconds until it resolves.
- Turning the setting off restores key generation: accounts whose Secrets were restored keep their identities, and accounts without Secrets bootstrap with new identities.
