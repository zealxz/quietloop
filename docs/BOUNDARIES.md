# Scope & Boundaries

QuietLoop provides a private, idempotent, evidence-driven loop for turning explicitly stated reflection items into bounded, reviewable local changes. It does not claim unrestricted self-improvement or autonomous code modification.

## Intentionally Out of Scope

- Real chat messages, user IDs, account IDs, tokens, databases, cron outputs, backups, or reflection archives.
- Network delivery clients, telemetry, analytics, or hidden provider calls.
- Automatic discovery of `$HERMES_HOME`, chat databases, or account/token caches.
- Arbitrary code execution or LLM-authorized self-modification.
- Guaranteeing that a receipt equals a successful user outcome.

## Operational Guardrails

- The built-in `apply` primitive is disabled by default unless a local reviewer approves an exact proposal ID.
- Default policy restricts edits to existing regular `.md`, `.toml`, `.yaml`, or `.yml` files under `config/` or `docs/` within an 8 KiB budget, with SHA-256 preimage verification and local backup.
- If your deployment requires broader write permissions, extend the policy explicitly with independent regression tests rather than disabling safety checks.
- No roadmap item adds telemetry, automatic chat-store discovery, or unrestricted code mutation.

## Related Security & Privacy Docs

- [Privacy promise](../PRIVACY.md)
- [Security policy](../SECURITY.md)
- [Threat model](threat-model.md)
- [Data-flow boundaries](data-flow.md)
