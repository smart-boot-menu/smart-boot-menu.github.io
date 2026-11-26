# AGENTS.md — `smart-boot-menu.github.io`

Follow the universal Smart Boot Menu agent rules in [`smart-boot-menu/.github/AGENTS.md`](https://github.com/smart-boot-menu/.github/blob/main/AGENTS.md) (locally `../.github/AGENTS.md`).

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
- Run formatting, clippy, unit tests, and integration hooks before committing.
- Never silently diverge from `sbm-common` types or `docs/specifications/`; follow the Interface Change Protocol in `../.github/agent-reference.md`.
