# Food Processing Systems — STRIDE Risk Model

**Assessment date:** 20 December 2026 · **Version:** 1.0 · **Assessment type:** Scenario-based desktop assessment.

## Assumptions and limitations

The modeled facility is a representative medium-sized food-processing and packaging site using enterprise identity/email, ERP/MES and quality records, an OT DMZ, historian, HMI/SCADA, engineering workstations, PLCs, sensors/actuators, vendor support, and a safety layer. Facility type, products, automation vendor, jurisdiction, network topology, asset condition, security controls, incident history, and recovery targets were not supplied. Unknown controls are not evidence of absence. Scores are planning estimates, not measured probabilities. Residual risk assumes that proposed controls become effective. Site owners must validate and accept residual risk.

This is not a penetration test, vulnerability scan, site-specific safety study, food-hazard analysis, legal opinion, or compliance statement. Cybersecurity supports but does not replace food safety, food defense, or functional-safety programs.

## Trust boundaries and data flows

1. Supplier/vendor to remote-access broker: explicit approval, MFA, named accounts, time-limited and least-privilege access, recorded sessions; no standing tunnel.
2. Enterprise IT to OT DMZ: only documented and monitored conduits; no unrestricted enterprise-to-controller traffic.
3. Process-control cell to historian/MES: scoped and validated operational data; avoid broad write-back to control.
4. Engineering station to controller: approved change, versioned backup, peer review, safe change window, post-change verification, rollback plan.
5. Sensors/controllers to equipment and safety layer: validated measurements and commands; independently engineered safe-state behavior.

## STRIDE scenarios

- **Spoofing:** impersonated operator, supplier, account, controller, or telemetry source. Defenses: unique identities, MFA, device identity, credential vaulting, session approval, independent checks.
- **Tampering:** unauthorized logic, recipe, setpoint, firmware, audit, quality-data, or update change. Defenses: role-separated write access, peer-reviewed change tickets, verified packages, versioned baselines, independent QA approval.
- **Repudiation:** incomplete logs or mutable clocks obscure who made a change. Defenses: protected logs, synchronized/monitored time, unique identities, session and change records.
- **Information Disclosure:** exposure of recipes, schedules, supplier/customer records, credentials, or security architecture. Defenses: data minimization, access reviews, encryption where supported, secrets management, monitored exports.
- **Denial of Service:** ransomware, destructive malware, network or identity/time service outage interrupts production, quality release, traceability, or recovery. Defenses: segmented conduits, tested offline/immutable backups, OT-aware containment, approved manual continuity.
- **Elevation of Privilege:** compromised account or vulnerable device reaches engineering/controller functions. Defenses: least privilege, separate admin identities, time-bound approvals, tested application controls, compensating controls and lifecycle plans.

## Risk scoring

Risk = qualitative Likelihood (L) × Impact (I), with both scored 1–5. Bands: **Low 1–5; Moderate 6–11; High 12–19; Critical 20–25.** Likelihood is not an annual probability. Impact combines potential safety, product integrity, availability, regulatory, and financial consequences. Re-score using site evidence, business impact analysis, and accountable owner approval.

| ID | Scenario / STRIDE | Inherent | Potential impact | Priority treatment | Estimated residual |
| --- | --- | ---: | --- | --- | ---: |
| R01 | Supplier credentials or remote path compromise (S,E,I) | 4×5 Critical | Unauthorized controller access, interruption, product hold, data exposure | Broker-only access; MFA; named/time-boxed sessions; least privilege; recording; remove dormant accounts | 2×5 Moderate |
| R02 | Ransomware crossing IT/OT boundary (D,I) | 4×5 Critical | Production outage; loss of batch/traceability availability; delayed release or recall investigation | Segmentation/allow-listing; separate admin identities; OT-tested endpoint controls; offline backups; rehearsed recovery | 2×5 Moderate |
| R03 | Unauthorized or erroneous recipe/setpoint/PLC logic change (T,E) | 3×5 High | Out-of-spec product, equipment damage, unsafe conditions, rework/recall | Dual approval for critical recipes; controlled engineering workflow; logic baseline; independent QA/process verification; rollback | 2×5 Moderate |
| R04 | Insider or physical interference with actionable process step (T,S) | 3×5 High | Potential consumer harm, withdrawal, investigation, regulatory/reputation impact | Facility-specific food-defense assessment; badge/visitor controls; two-person verification; monitoring and corrective action | 2×5 Moderate |
| R05 | Manipulated or unattributable quality/traceability records (T,R) | 3×4 High | Incorrect release/hold; delayed or broad recall; weak accountability | Separate QA release role; audited changes; protected time/logs; reconcile process and quality records | 2×3 Moderate |
| R06 | Unsupported/unpatched OT asset or exposed service (E,D) | 4×5 Critical | Loss of control/visibility; lengthy outage; unsafe operation if response fails | Asset/software inventory; vendor advisories; safe change windows; segmentation; disable unused paths; compensating controls and replacement plan | 2×5 Moderate |
| R07 | Exposure of recipes, customer/supplier, or production information (I) | 3×3 Moderate | Commercial, privacy/contract, or competitive harm; follow-on risk | Classify/minimize data; least privilege; encrypted transfers; review exports/service accounts; notification process | 2×3 Moderate |
| R08 | False, faulty, or untrusted sensor measurement accepted (S,T) | 3×5 High | Incorrect process/quality decision, hidden deviation, product hold or safety concern | Validate critical measurements; plausibility/alarm checks; independent sampling; restrict paths; calibrate/document | 2×4 Moderate |
| R09 | Backups incomplete, reachable, or untested for restoration (D,R) | 3×5 High | Extended downtime; loss of validated configurations/history; unsafe resumption | Separate offline/immutable copies; back up PLC/HMI/config and records; access-controlled retention; periodic engineering/QA restore tests | 2×5 Moderate |
| R10 | Supplier product/update/integrator compromise (T,E) | 3×5 High | Persistent access, disruption, integrity failure, difficult recovery | Supplier inventory/risk tiers; provenance checks; contract controls; staging/validation; revoke access after work | 2×5 Moderate |
| R11 | Loss/manipulation of identity, time, or logging service (D,R) | 3×4 High | Lockout, unsafe workaround, inability to reconstruct changes | Local fallback; monitored time; protected local event capture; tested break-glass and post-event review | 2×3 Moderate |
| R12 | Uncontrolled wireless, device, visitor, or physical port (S,T) | 2×5 Moderate | Unapproved access or concealed change in production/control area | Device/wireless inventory; restricted/escorted access; physical port controls; review exceptions and alert on new connections | 2×4 Moderate |

## Phased improvement plan

| Period | Work | Evidence of completion |
| --- | --- | --- |
| 0–30 days | Validate OT inventory/zones; identify remote paths; remove unauthorized access; require named MFA-protected vendor sessions; check backups; assign owners. | Critical assets have owner/zone; approved remote-access register; verified restore record; High/Critical items assigned. |
| 31–90 days | Document conduits; separate privileged accounts; baseline logic/recipes; approve and verify changes; protect logs/time; write safe isolation/notification runbooks. | Sampled changes have approval and rollback; quarterly privileged review; tabletop actions documented. |
| 3–6 months | Protect offline/immutable backups; test representative restore; stage supplier updates; validate sensors; close major segmentation gaps. | Recovery test meets site-approved RTO/RPO; supplier access expiry and approved segmentation tests recorded. |
| 6–12 months | Exercise integrated cyber/food-safety response; plan unsupported OT lifecycle; test manual continuity; review threat changes and risk treatments. | Exercise report; approved lifecycle plan; quarterly risk reviews and tracked corrective actions. |

## Response and recovery safeguards

- Co-own response across plant operations, OT engineering, IT/security, QA/food safety, communications, and leadership.
- Preserve evidence without delaying safe operational response. Isolate only under approved OT procedures; do not impulsively reboot, patch, or alter controllers.
- QA/food safety decides product holds, traceability, sampling, release, and notifications. Use approved safe-state and manual procedures; never bypass interlocks as a cyber workaround.
- Restore known-good configurations and records; verify clocks, alarms, recipes, measurements, and historical data with engineering and QA before restart.
- Follow applicable local reporting obligations; conduct lessons learned and update threat, food-defense, supplier, and recovery plans.

## Governance and measures

Plant leadership accepts documented, time-bound residual risk. OT engineering approves control-asset changes. QA/food safety owns product disposition decisions. IT/security coordinates enterprise controls and incidents. Procurement/vendor owners enforce supplier access terms. Suggested checks: all known critical assets assigned an owner/zone; all vendor sessions approved/MFA-protected/time-limited/logged; annual recovery tests per critical system class; quarterly privileged-access review; sampled production changes have approvals/backups/independent verification; annual joint IT/OT and food-safety tabletop; monthly tracking of High/Critical risks.

## Evidence and references

- NIST SP 800-82 Rev. 3, *Guide to Operational Technology (OT) Security* (2023): https://csrc.nist.gov/pubs/sp/800/82/r3/final
- CISA, *Cross-Sector Cybersecurity Performance Goals 2.0*: https://www.cisa.gov/cross-sector-cybersecurity-performance-goals
- FDA, *FSMA Final Rule for Mitigation Strategies to Protect Food Against Intentional Adulteration*: https://www.fda.gov/food/food-safety-modernization-act-fsma/fsma-final-rule-mitigation-strategies-protect-food-against-intentional-adulteration
- FDA, *Food Defense Plan Builder*: https://www.fda.gov/food/food-defense-tools/food-defense-plan-builder
- CISA and partners, *#StopRansomware Guide*: https://www.cisa.gov/stopransomware/ransomware-guide
- MITRE, *ATT&CK for ICS Matrix*: https://attack.mitre.org/matrices/ics/
- NIST SP 800-161 Rev. 1 Update 1, *Cybersecurity Supply Chain Risk Management Practices*: https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final
- U.S. eCFR, 21 CFR Part 121. Applicability and exemptions depend on the actual facility and jurisdiction: https://www.ecfr.gov/current/title-21/chapter-I/subchapter-B/part-121
- CISA/FBI/NSA/partners, AA22-040A (2022), *2021 Trends Show Increased Globalized Threat of Ransomware* (historical, archived evidence): https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-040a

The 2022 advisory described ransomware observations across multiple U.S. critical-infrastructure sectors during 2021, including Food and Agriculture. It is historical sector-wide context, not a current count, food-plant-specific likelihood, or evidence of an incident at this modeled facility. FDA Intentional Adulteration requirements apply only to covered facilities subject to the rule and exemptions; consult qualified compliance staff.