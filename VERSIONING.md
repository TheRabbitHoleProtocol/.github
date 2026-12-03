# Versioning and Git conventions

Adopted December 3, 2026.

## Software, firmware and project releases

Use `vMAJOR.MINOR.PATCH` with semantic versioning for software and firmware where an API or compatibility contract exists; use the same format for project research releases. The leading v is the Git tag prefix. Version numbers and research lifecycle phases are independent.

| Example | Meaning |
|---|---|
| v0.0.1 | Initial experiment |
| v0.1.0 | First functional research prototype (illustrative milestone) |
| v0.1.1 | Correction or bug fix |
| v0.2.0 | New functionality |
| v1.0.0 | First documented stable research release |
| v2.0.0 | Major incompatible redesign |

During 0.x development, compatibility may change. After 1.0.0, increment MAJOR for incompatible API changes, MINOR for backward-compatible functionality, and PATCH for backward-compatible fixes. Stable research releases are not production certification. Prereleases may use suffixes such as `v0.2.0-alpha.1`. Preserve previously issued versions and tags; publish corrections as new versions. Existing historical version labels (including 0.01) may be preserved and mapped explicitly instead of silently renamed.

## Independent component revisions

Use `HW-REV-A`, `ENC-REV-A`, and `PCB-REV-A` for hardware assemblies, enclosures and PCB designs respectively, incrementing revisions when designs change. Firmware and software maintain their own versions. Mark unassigned or unbuilt components explicitly; do not assign a revision as if a build exists. Document compatibility and exact component revisions in each project release manifest, with bill of materials and test references where applicable.

## Git conventions

- Repository: project ID, e.g. `RGC-01`.
- Default branch: `main`.
- Branches: `feature/enclosure-design`, `research/power-management`, `experiment/display-interface`, `fix/battery-monitoring`.
- Release tags: `v0.1.0`.
- Commit examples: `docs: update assembly instructions`, `hardware: revise mounting bracket`, `fix: correct battery reading`.
- Record material changes in a changelog and preserve experiment history. Do not commit secrets or sensitive data.

See [project standards](PROJECT_STANDARDS.md) and [research policy](RESEARCH_POLICY.md).
