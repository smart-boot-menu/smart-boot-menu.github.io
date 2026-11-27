# AGENTS.md — `smart-boot-menu.github.io`

## Canonical Organization Policy (Read First)

Before designing or implementing changes, read the canonical organization-wide engineering rules in [`smart-boot-menu/.github/AGENTS.md`](https://github.com/smart-boot-menu/.github/blob/main/AGENTS.md) (local workspace: `../.github/AGENTS.md`), the operational checklists in [`.github/agent-reference.md`](https://github.com/smart-boot-menu/.github/blob/main/agent-reference.md) (`../.github/agent-reference.md`), and the **Open-Source Reuse & Engineering Principles** in [`ADR-010`](https://github.com/smart-boot-menu/docs/blob/main/architecture-decisions/ADR-010-open-source-reuse-and-engineering-principles.md) (`../docs/architecture-decisions/ADR-010-open-source-reuse-and-engineering-principles.md`).

> **Standalone / Single-Repo Agents:** If you were launched inside this repository alone and `../.github/AGENTS.md` is not present locally, fetch and follow the GitHub URLs above before proceeding. Do not recreate inferior versions of existing software; apply proportional build-versus-reuse evaluation for new components, major dependencies, architectural changes, or replacements.

## Assigned Repository & Role

- **Repository:** `smart-boot-menu/smart-boot-menu.github.io`
- **Primary Dependencies & Specs:** `sbm`, `docs`, `research`, `sbm-catalog`

## Responsibilities (What You Own)

- Clean static documentation and landing site with zero third-party analytics/tracking/telemetry.
- Honest hardware compatibility matrix separating Verified, Experimental/WIP, and Unsupported platforms.
- Verified download portal consuming `ReleaseManifest` JSON from `sbm/releases/` with SHA-256 and TUF/Cosign instructions.

## Strict Boundaries (Do NOT Duplicate or Violate)

Do NOT fork normative specifications out of `docs`. Do NOT claim unverified hardware support or unmeasured performance figures. Do NOT publish/deploy without explicit maintainer approval.

## Engineering & Performance Targets

Fast static pages, 100% accessible, zero telemetry.

*(Targets are goals, not claims; follow `../docs/testing/benchmarks.md` and archive real measurements in `../research/validation/evidence/`.)*

## Security, Testing & Interface Coordination

- Enforce all invariants in `../docs/threat-model/README.md` (offline-first, no secrets committed, bounded timeouts, safe storage plans).
- Run repository formatting, linting, static build, and automated checks before committing.
- Never silently diverge from `sbm-common` types or `docs/specifications/`; follow the Interface Change Protocol in `../.github/agent-reference.md`.
