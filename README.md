# QuietLoop

> **A reflection loop for personal agents that can show its work.**
>
> *Observe → decide → stage → approve → apply → verify → receipt.*

[![CI](https://github.com/zealxz/quietloop/actions/workflows/ci.yml/badge.svg)](https://github.com/zealxz/quietloop/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-0b9.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776ab.svg)](pyproject.toml)

**QuietLoop** is a local-first Python toolkit and [Hermes Agent](https://hermes-agent.nousresearch.com/) skill that turns structured agent reflections into idempotent, receipt-backed proposals and bounded local changes.

## Architecture

```text
   private observation
           │
           ▼
  explicit structured action ── no action / already receipted ──► sleep
           │
           ▼
  deterministic gate ──► isolated proposal (staged, never live)
                                      │
                                      ▼
                              human local approval
                                      │
                                      ▼
                     bounded apply + backup + receipt
                                      │
                                      ▼
                        independent outcome verification
```

## Components

- **Structured action parser** — extracts explicit action items in English or Chinese.
- **Receipt-aware gate** — skips repeated model calls when a source/action pair already has a final decision.
- **Local state primitives** — atomic JSON persistence with inter-process POSIX file locking.
- **Redaction layer** — strips common secrets, emails, home paths, long IDs, and bearer tokens from diagnostics.
- **Retry queue** — idempotent, redacted pending-delivery events with explicit acknowledgement.
- **Bounded apply primitive** — applies human-approved proposals to allowlisted config/doc files with SHA-256 preimage verification and backup.
- **Hermes skill** — standalone Markdown operational guide in [`SKILL.md`](SKILL.md).

## Quick Start

Requires Python **3.11+** on Linux or macOS (POSIX file locking).

```bash
git clone https://github.com/zealxz/quietloop.git
cd quietloop
uv venv
uv pip install -e '.[dev]'
pytest
```

Run the gate against the included sample reflection:

```bash
mkdir -p /tmp/quietloop-receipts
quietloop gate \
  --reflection examples/synthetic-reflection.md \
  --receipts /tmp/quietloop-receipts
# {"wakeAgent": true, "reason": "unresolved_system_action", "action_id": "delivery-summary"}
```

Once a final receipt exists for the same `action_id` and `source_digest`, subsequent runs stay quiet (see [`tests/test_gate.py`](tests/test_gate.py) for a full receipt example).

### Install the Hermes Skill

Install only the skill markdown and references into `~/.hermes/skills/quietloop/`:

```bash
mkdir -p ~/.hermes/skills/quietloop
rsync -a --delete \
  --include='SKILL.md' \
  --include='references/***' \
  --include='templates/***' \
  --exclude='*' \
  ./ ~/.hermes/skills/quietloop/
```

## Reflection Format

Only explicit list items carrying a recognized status (`pending-system`, `pending-automation`, `pending-auto`) enter the action gate:

```markdown
## Action loop

1. id: delivery-summary; title: Add a compact recovery notice;
   owner: agent; status: pending-system;
   verification: a synthetic retry succeeds and emits no private content.
```

## Apply Guardrails

| Guardrail | Default Behavior |
| --- | --- |
| Approval | Required for the exact proposal ID |
| Target | Existing regular file under `config/` or `docs/` |
| File types | `.md`, `.toml`, `.yaml`, `.yml` only |
| Code / shell | Refused |
| Path traversal / symlinks | Refused |
| Stale proposal | Refused via preimage SHA-256 |
| Write budget | 8 KiB replacement maximum |
| Recovery | Local backup and immutable receipt |

## Hermes Notification Recovery

Core QuietLoop has zero messaging dependencies. Provider adapters implement delivery recovery under this contract:

1. A failed delivery writes one redacted local event.
2. Operators choose whether a fallback channel receives a summary.
3. Renewed provider send capability is passed as a boolean (`context_available`), keeping tokens outside core APIs.
4. At most one compact summary is emitted per event.
5. The queue event is acknowledged only after delivery succeeds.

Details: [`references/hermes-integration.md`](references/hermes-integration.md) · [`docs/data-flow.md`](docs/data-flow.md).

## Development

```bash
uv pip install -e '.[dev]'
pytest
ruff check .
python -m build
```

## Roadmap

- [ ] Explicit Hermes adapter protocol with contract tests
- [ ] Consent-aware notification adapter examples
- [ ] Receipt signer interface for multi-operator deployments
- [ ] Benchmarks measuring reflection cost versus verified outcomes

## Boundaries, Privacy & Security

- [Scope & boundaries](docs/BOUNDARIES.md)
- [Privacy promise](PRIVACY.md)
- [Security policy](SECURITY.md)
- [Threat model](docs/threat-model.md)
- [Data-flow boundaries](docs/data-flow.md)

## Star History

<a href="https://www.star-history.com/?repos=zealxz%2Fquietloop&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=zealxz/quietloop&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=zealxz/quietloop&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=zealxz/quietloop&type=date&legend=top-left" />
 </picture>
</a>

## Contributing & Credits

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

Created by **[zealx](https://github.com/zealxz) × NOVA** ([AUTHORS.md](AUTHORS.md)). Licensed under [MIT](LICENSE).
