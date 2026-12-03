# Project documentation standards

Adopted December 3, 2026.

Documentation is engineering. Keep records proportionate to the experiment and distinguish proposed, observed and verified results.

## Repository structure

Root: README.md, applicable LICENSE and LICENSES/ for mixed licensing, LICENSING.md, DISCLAIMER.md, RESEARCH.md, SAFETY.md where risks exist, CHANGELOG.md, ROADMAP.md and THIRD_PARTY_NOTICES.md where applicable.

Use relevant directories: docs/architecture/, docs/assembly/, docs/decisions/, docs/experiments/, docs/troubleshooting/, hardware/bom/, hardware/schematics/, hardware/pcb/, hardware/datasheets/ (links or redistributable files only), hardware/enclosures/, firmware/, software/, tests/, assets/, releases/. Omit irrelevant directories.

## Lifecycle expectations

| Phase | Documentation |
|---|---|
| 00 Concept | README, research objectives, initial ideas |
| 01 Feasibility | BOM, parts research, decisions, risk assessment |
| 02 Prototype | Architecture, assembly, configuration |
| 03 Testing | Experiment logs, tests, failure reports |
| 04 Refinement | Revised designs, changelog, decisions |
| 05 Research release | Reproducible documentation, licenses, release manifest |
| 06 Maintenance | Corrections, revisions, additional research |
| 99 Archived | Final status and preserved history |

Research notices and applicable licensing must be clear from initial publication, not deferred until release. Assess hazards before experiments.

## Rules

- Record evidence, dates, units, versions, sources, limitations and uncertainty.
- Preserve failed and superseded experiments; do not fabricate measurements.
- Never publish secrets, private inventory identifiers, personal data or unauthorized research data.
- Prefer open formats: Markdown, CSV, SVG and native KiCad files.
- Record third-party licenses and attribution; link to materials that cannot be redistributed.
- Review documentation alongside engineering changes.
- Use the [templates](templates/) as starting points; replace placeholders before publication. Mark unknowns TBD, not verified. Use ISO dates (YYYY-MM-DD) and stable record IDs (ADR-001, EXP-001, TEST-001, FAIL-001).

See [project standards](PROJECT_STANDARDS.md), [versioning](VERSIONING.md), [licensing](LICENSING.md), [disclaimer](DISCLAIMER.md) and [research policy](RESEARCH_POLICY.md).
