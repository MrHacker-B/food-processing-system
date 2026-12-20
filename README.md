# Food Processing Systems — STRIDE Risk Assessment

A defensive cybersecurity risk assessment and threat model for a **representative** food-processing and packaging environment with converged IT and OT. The primary Word deliverable is provided separately for the assignment upload; this repository contains a readable project summary and risk model.

> **Scope:** No plant diagrams, asset inventory, interviews, production recipes, or security evidence were supplied. The architecture and ratings are illustrative assumptions—not verified findings, a site audit, a penetration test, food-safety determination, or compliance certification. Validate with plant operations, OT engineering, IT/security, QA/food safety, procurement, and compliance owners before use.

## Objective and method

Apply STRIDE—Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege—to representative trust boundaries, data flows, and control actions. Prioritize cyber scenarios by qualitative likelihood × impact (each 1–5). Ratings support prioritization, not statistical probability. Inherent controls are unverified; residual scores are estimates conditional on treatments being implemented and tested.

## Reference architecture

Enterprise identity/email and ERP/MES connect through explicitly permitted services to an OT DMZ (brokered vendor jump host, historian replica, patch staging). The process-control cell contains HMI/SCADA, an engineering workstation, and segmented controllers; sensors/actuators connect to production equipment. Safety functions are independently engineered. Vendor access should be named, approved, MFA-protected, time-limited, least-privileged, and logged. No direct internet-to-controller path is assumed acceptable. Actual topology and safe-state behavior require site engineering validation.

## STRIDE coverage

| STRIDE | Example food-processing concern | Linked risks |
| --- | --- | --- |
| Spoofing | Impersonated operator, supplier, service account, controller, or telemetry source | R01, R08, R12 |
| Tampering | Unapproved logic, recipe, setpoint, sensor, audit, or quality-record change | R03, R04, R05, R08, R10, R12 |
| Repudiation | Incomplete or alterable logs and timestamps prevent attribution | R05, R09, R11 |
| Information Disclosure | Exposure of recipes, production, supplier/customer data, credentials | R01, R02, R07 |
| Denial of Service | Malware, outage, or service failure interrupts production, quality release, or recovery | R02, R06, R09, R11 |
| Elevation of Privilege | Excessive rights or vulnerable systems expose engineering/controller functions | R01, R03, R06, R10 |

## Highest inherent priorities

- **Critical (20/25):** R01 vendor-access compromise; R02 ransomware crossing IT/OT; R06 legacy OT weakness.
- **High (12–19):** R03 recipe/logic tampering; R04 insider/physical-access threat; R05 quality/traceability record manipulation; R08 sensor/telemetry falsification; R09 backup/restore failure; R10 supplier/update compromise; R11 identity/time/logging outage.
- **Moderate (6–11):** R07 confidential production data exposure; R12 uncontrolled wireless/physical access.

The detailed register, scenario impacts, control treatments, and estimated residual scores are in [risk-model.md](risk-model.md). Risk bands: Low 1–5, Moderate 6–11, High 12–19, Critical 20–25.

## Practical treatment sequence

1. **0–30 days:** inventory critical OT assets and conduits; identify remote paths; remove unauthorized access; establish named MFA-protected vendor access; confirm backups and risk owners.
2. **31–90 days:** document segmentation rules; separate privileged identities; baseline recipes/controller logic; approve and independently verify changes; create safe incident isolation and communication runbooks.
3. **3–6 months:** protect offline/immutable backups; conduct representative restoration; stage supplier updates; verify critical measurement integrity; close high-risk segmentation gaps.
4. **6–12 months:** exercise a joint cyber/food-safety incident; review unsupported OT lifecycle; validate manual continuity; re-score and govern residual risk.

Production changes, patching, isolation, and recovery tests require approval by operations and process engineering. QA/food safety—not cybersecurity alone—decides product holds, traceability, and release. Never bypass safety interlocks as a cyber workaround.

## Evidence and references

Recommendations draw on NIST OT security and supply-chain guidance, CISA Cross-Sector Cybersecurity Performance Goals and ransomware guidance, MITRE ATT&CK for ICS, and FDA food-defense resources. A historical 2022 CISA/FBI/NSA/partner advisory reported 2021 ransomware observations across multiple critical-infrastructure sectors, including Food and Agriculture; it is not evidence of plant-specific likelihood or a current incident count. See [risk-model.md](risk-model.md#evidence-and-references) for sources.

The FDA Intentional Adulteration rule applies only to covered facilities within its scope and exemptions. This cyber assessment does not establish regulatory applicability or compliance.