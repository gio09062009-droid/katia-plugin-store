# Katia Plugin Registry v1 — Proposed Contract

## Status

This document defines a proposed registry boundary for review. It is not an implemented service or database migration. The canonical manifest shape is maintained in [katia-plugin-docs](https://github.com/gio09062009-droid/katia-plugin-docs/blob/main/specs/plugin-manifest-v1.md).

## Registry records

The registry should distinguish these records instead of storing a single mutable plugin row:

### Plugin identity

- `plugin_id`: canonical reverse-domain identifier.
- `created_at`: server timestamp.
- `owner_subject`: authenticated publisher subject, not a user-supplied display name.
- `state`: active, suspended, or retired.

### Immutable release

- `plugin_id` and `version`: composite identity.
- `manifest_bytes`: exact UTF-8 bytes submitted and signed.
- `manifest_signature`: Ed25519 signature over those exact bytes.
- `signing_key_id`: key identifier resolved through an authenticated trusted key registry.
- `package_digest`: SHA-256 digest from the signed manifest.
- `package_object_key`: opaque storage key for the package bytes.
- `submitted_at`: server timestamp.
- `review_state`: pending, approved, rejected, or revoked.
- `reviewed_at` and `reviewer_subject`: nullable review metadata.

A published release is immutable. A change to package bytes, manifest bytes, permissions, actions, or signature creates a new release/version. Do not overwrite an existing version in place.

### Signing key registry

- `key_id`: stable key identifier.
- `algorithm`: Ed25519 only for manifest v1.
- `public_key`: public key material.
- `purpose`: manifest-signing.
- `status`: active or revoked.
- `not_before` and `not_after`: validity window.
- `created_at`, `revoked_at`, and authenticated actor metadata.

Key distribution and updates must be authenticated and pinned by the Runtime. A key record stored in the same untrusted request as the signature is not a trust anchor.

## Submission sequence

1. Authenticate the publisher and authorize ownership of the plugin ID.
2. Enforce request, manifest, package, and upload size limits before buffering.
3. Resolve the key ID from the authenticated key registry; reject unknown, expired, or revoked keys.
4. Verify Ed25519 over the exact manifest bytes before parsing them.
5. Decode strict UTF-8 and parse JSON.
6. Validate the canonical manifest v1 schema and cross-field action-permission rules.
7. Hash the exact package bytes and compare the signed SHA-256 digest.
8. Inspect the ZIP structure under bounded entry, path, compression, and decompression limits.
9. Store immutable manifest/signature/package references as pending review.
10. Require a separate authenticated review action to approve or reject the release.

## State separation

These are distinct concepts and must not be conflated:

- **Signature validity:** a trusted key signed the exact manifest bytes.
- **Package integrity:** package bytes match the signed digest.
- **Structural validity:** manifest and archive pass validators.
- **Publication approval:** an authorized reviewer approved the release.
- **User installation consent:** the user chose to install and grant specific permissions.
- **Runtime authorization:** every action call passes current approval, installation, version, digest, and permission checks.

An approved release does not automatically install or enable a plugin. Installation begins disabled. User grants must be a subset of manifest-declared permissions. Revocation must be rechecked during activation and every invocation.

## API boundary proposal

The future service may expose authenticated routes for publisher submission, release retrieval, review decisions, key lifecycle, and public approved catalog discovery. Exact route schemas, authentication mechanism, rate limits, pagination, and audit events must be specified before implementation. This document deliberately does not invent endpoints or claim compatibility with the existing deployed Workers.

## Audit and operational requirements

- Append-only reviewer decisions with actor, timestamp, reason code, and release identity.
- No raw secrets, private signing keys, or authentication tokens in logs.
- Generic client-facing errors; detailed diagnostics only in access-controlled server logs.
- Rate limits and request-size limits on publisher and review routes.
- Key revocation and release revocation must be independently represented.
- Backup and recovery must preserve immutable release identity and audit history.
- Registry metadata is not trusted by Runtime until obtained through an authenticated channel.

## Explicit non-goals

The Store must not execute, import, evaluate, or dynamically load plugin code. It must not infer grants from requested permissions, approve its own submissions without a separately authorized reviewer, or treat CORS as authentication.
