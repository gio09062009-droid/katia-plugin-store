# Katia Plugin Store

Repository foundation for the Katia plugin registry and publication workflow.

## Current status

This repository currently defines a proposed registry contract only. It does not host a live catalog API, package storage, approval workflow, signing service, or user installation service. It is not connected to deployed Workers or D1 databases.

## Contracts

- [Registry v1 contract](docs/registry-contract-v1.md)
- [Canonical signed manifest v1](https://github.com/gio09062009-droid/katia-plugin-docs/blob/main/specs/plugin-manifest-v1.md)

## Security

A submitted package is untrusted until the exact manifest bytes have a valid signature from an authenticated trusted key, the manifest passes schema and semantic validation, the package digest matches, and archive inspection passes resource/path checks. Publication approval and user permission grants are separate states.

Do not execute plugin-supplied code in the Store.
