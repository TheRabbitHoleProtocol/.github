# Project naming and development standards

Adopted December 3, 2026.

Every project has a permanent identifier, a descriptive name and an optional codename. New identifiers normally follow `RHP-XXX-NN`, where XXX is a classification and NN is a sequential number within that classification (01, 02, etc.). Reserve IDs in the [project register](PROJECT_REGISTER.md); never recycle retired identifiers. Existing designations such as RGC-01 are preserved. Repository names should match project identifiers where practical.

## Classifications

| Code | Classification |
|---|---|
| CDK | Cyberdecks |
| BDG | Electronic badges |
| COM | Communications and mesh networking |
| SEC | Cybersecurity research |
| EMB | Embedded systems |
| ELC | Electronics |
| FAB | Fabrication and 3D printing |
| SFT | Software |
| IOT | Internet of Things |
| LAB | Laboratory infrastructure |
| EXP | General experimentation |

Additional classifications may be introduced as needed and documented here.

## Research lifecycle

| Phase | Stage | Meaning |
|---|---|---|
| 00 | Concept | Ideas, sketches and initial research |
| 01 | Feasibility | Parts research and technical evaluation |
| 02 | Prototype | Initial physical or software implementation |
| 03 | Testing | Validation and controlled experimentation |
| 04 | Refinement | Improvements based on test results |
| 05 | Research release | Documented, reproducible experimental design |
| 06 | Maintenance | Corrections and continued experimentation |
| 99 | Archived | Inactive, preserved for reference |

Phases describe maturity, not version numbers. Projects may revisit earlier phases as needed. No phase implies production readiness or certification. Record the evidence and date for phase changes.

## Experiment records

Record the objective, configuration, method, observations, results, limitations and next steps. Outcomes: Successful, Partially successful, Failed, Inconclusive, Abandoned, or Superseded. “Magic blue smoke” is an unofficial failure label; record the actual incident and any safety implications as well. Preserve unsuccessful experiments and superseded designs.

See [versioning](VERSIONING.md), [project register](PROJECT_REGISTER.md), [research policy](RESEARCH_POLICY.md), [licensing](LICENSING.md) and [disclaimer](DISCLAIMER.md).
