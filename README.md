# Ezkey SMS — Twilio (shell)

## Status

**Shell repository.** There is **no Ezkey-facing integration contract finalized** yet. Follow [`V-2026-0007`](https://github.com/mgagp/ezkey/blob/main/product-docs/global/vision/product-orientation-notes.md) (SMS peripheral strategy + SPI framing) and related backlog **`I-2026-0020`**. Until core exposes a documented adapter surface, nothing here is runnable against production Ezkey workloads.

This repository intentionally exists to show **planned integrability posture** (“business card”), not shipped features.

## Purpose

Corporate and cloud-native deployments eventually need Ezkey workflows to relay **OTP or enrollment signalling** via **SMS**. Twilio is a common baseline provider. Once an SPI-shaped contract lands in Ezkey Admin API/core, `ezkey-sms-twilio` will encapsulate credential handling, outbound Twilio API calls, retries, telemetry hooks, and admin-facing setup notes—not core domain logic.

## Relationship to Ezkey core

The **Ezkey platform** stays self-contained in the **[main Ezkey repository](https://github.com/mgagp/ezkey)** (`Admin API`, Auth API, mobile, compose stack). Operators can run Ezkey entirely without SMS. This satellite repo binds **Ezkey outbound SMS intents** → **Twilio** when wired by configuration and policy.

Ezkey enrolment lifecycle, tenant semantics, audit chain, and security guarantees remain authoritative in [`LIFECYCLE_GOVERNANCE.md`](https://github.com/mgagp/ezkey/blob/main/docs/LIFECYCLE_GOVERNANCE.md) in core — this adapter executes delivery only.

Topic alignment: Ezkey backlog vision **`V-2026-0007`** in [`product-orientation-notes.md`](https://github.com/mgagp/ezkey/blob/main/product-docs/global/vision/product-orientation-notes.md).

Catalog entry: **`docs/ECOSYSTEM_REPOSITORIES.md`** in the core repository.

## Planned responsibilities (stub)

Twilio credential management (outside git), SDK or REST calls, Ezkey-aligned adapter stubs once contract exists.

## Non-goals

- SLA or certification claims.
- Implied delivery dates — publish via core roadmap + promoted vision notes only.

## Security

Never commit SMS credentials, SID tokens, or logging containing live destination numbers beyond test fixtures. Maintain least-privilege API keys rotated per organisational policy.

## Suggested GitHub topics

`ezkey`, `ezkey-ecosystem`, `shell`, `sms`, `twilio`, `mfa`
