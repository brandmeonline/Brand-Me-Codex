# Brand-Me-Codex — audit status

> Audited 2026-08-31 as part of a review across all four Brand.Me / Lux
> repositories. Full findings:
> `Brand-Me-Labs/docs/audit/BRANDME_AUDIT.md`.

## What this repo is

A **skeleton**, and by its own README an intentional one: *"A separate repo
from Brand Me Labs to test different LLM developers."* It is a comparison
harness, not a production line.

| Measure | This repo | Brand-Me-Labs |
|---|---:|---:|
| Tracked files | 45 | 339 |
| Python LOC | 472 | 20,934 |
| TypeScript LOC | 209 | 5,653 |
| Tests | 0 | 533 LOC |

Present: `brandme-core/{policy_safety,ai_brain_hub,orchestrator}`, a gateway
with NATS, Helm charts for each service, one Terraform file, one SQL
migration, a seed script. Every service duplicates a Brand-Me-Labs service
name at roughly 2% of its size.

## The risk

Duplicated service names across two repos with no shared code invites drift
into a **second source of truth**. Anyone reading `brandme-core/orchestrator`
here will find something quite different from the one in Brand-Me-Labs.

## Recommendation

Keep it, but mark it. It is useful as a comparison harness and cheap to
retain. It should not accumulate implementation that Brand-Me-Labs then has
to reconcile.

Concretely: state the harness role in `README.md` so the next reader does not
mistake it for a parallel implementation, and do not let it grow a service
that Brand-Me-Labs does not have.

## Not audited for

Test coverage, CI gating, and tenancy were not assessed here — a 45-file
scaffold with no tests has nothing to assess. Those findings are recorded
against Brand-Me-Labs, where they matter.
