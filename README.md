# hermes-agent-gates

Quality-gate engine and governance tooling for an autonomous coding-agent fleet.

Extracted as a curated subset of the private `hermes-orchestration` repository:
the governance scripts (tiered quality gates, merge-claim checking, review-family
checks, CI evidence, cron breakers, tier backfill, waiver candidates ...), the
pre-push PR-branch guard, and their offline unit tests.

## Layout

- `scripts/governance/` — governance scripts (`gate_engine.py`, `gate_tick.py`, `configctl.py`, `secret_refs.py`, ...)
- `scripts/git/pr-branch-guard.sh` — pre-push branch-naming guard (single source of truth for the exempt set)
- `tests/` — offline unit tests for the governance scripts

## Running the tests

```bash
python3 -m pytest tests/
```

The tests are pure/offline (they use temporary directories, no network).

## Scope note

This is a reference subset, not the whole orchestration system. Fleet-specific
playbooks, inventory, runtime state, skills and secret stores are deliberately
not included.

## Licence

MIT. See `LICENSE`.
