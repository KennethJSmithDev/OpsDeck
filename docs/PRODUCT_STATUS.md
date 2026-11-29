# OpsDeck Product Status

This is a documentation review snapshot based on main commit `56f4258b2c3bed87f692c7ab56c1fa9439f82f63` and repository evidence available on 2026-11-29.

## Source and released product

- **Current source:** OpsDeck 1.1.0 — Guided Contextual Learning is merged into `main`.
- **Latest GitHub release:** [v1.0.0](https://github.com/KennethJSmithDev/OpsDeck/releases/tag/v1.0.0). The exact release artifact and its qualified scope are described in [v1.0.0 qualification](RC_1_0_0_QUALIFICATION_20261004.md).
- **Safe Demo:** a separately deployed experience using deterministic sample data. Demo delivery does not establish an installed package's behavior.

## Version 1.1.0 qualification

Scoped native package build, installation, upgrade, preservation, uninstall, and restart checks passed. Authenticated learning checks used exact 1.1.0 presentation assets on a separate backend registered as 1.0.0. Full authenticated browser qualification of the independently installed 1.1.0 package remains **UNVERIFIED**; no overall 1.1.0 native release-candidate PASS is claimed.

See [Guided Learning Acceptance](GUIDED_LEARNING_ACCEPTANCE_20261016.md), [Native 1.1.0 Qualification](NATIVE_1_1_0_QUALIFICATION_20261016.md), and [Qualification Status](QUALIFICATION_STATUS.md) for environments, identities, artifacts, and remaining limits.

## Open Exchange and package identity

The repository's October 29, 2026 observation records an Open Exchange listing displaying 1.1.0 and linking an archive named `opsdeck-1.1.0.tgz`. That observation did not verify the archive contents, package registration, bytes, or registry-route installation. The earlier October 8 observation recorded a 1.0.1 listing whose linked archive registered as 1.0.0. These are dated observations; they do not establish present registry behavior.

See [v1.1.0 Release Notes](RELEASE_NOTES_1_1_0.md) for both observations and their evidence. A source version, listing, archive filename, GitHub release, and observed installation each describe a different surface.

## Roadmap

The [roadmap to 1.0](ROADMAP.md) preserves historical planning. The remaining qualification boundary described above is not a promise of a release date.
