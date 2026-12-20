# Week 2 — Security Controls Framework for Automated Food Processing

**Assessment date:** 20 December 2026 · **Version:** 1.0

This control design extends the illustrative Week 1 STRIDE assessment for a representative food-processing facility. It targets preventive, detective, response, and recovery controls across IT/OT boundaries, remote support, process controls, quality data, physical access, and supplier dependencies.

> **Assumptions:** No site diagram, inventory, interviews, operating procedures, or control evidence was provided. Risk mappings and impact estimates are planning assumptions, not verified findings. The design is not a site audit, penetration test, safety study, food-hazard analysis, or compliance attestation. Validate with site owners before implementation.

## Design basis

Use defense in depth and least privilege; define zones and documented conduits; restrict writes to controllers and product-critical records; detect policy deviations; keep known-good backups; and exercise recovery. Architecture separates enterprise IT, an OT DMZ, process-control cells, production/quality systems, and independently engineered safety functions. Broker supplier access at the DMZ; avoid direct internet-to-controller routes and broad enterprise write access into OT. Use passive network monitoring where active probing could disrupt industrial devices.

Control design is informed by NIST SP 800-82 Rev. 3, NIST CSF 2.0, ISA/IEC 62443 concepts, CISA Cross-Sector Cybersecurity Performance Goals and ransomware guidance, FDA food-defense resources, MITRE ATT&CK for ICS, and NIST supply-chain guidance.

## Control catalogue

| ID / control area | Type | Risk links | Design and verification |
| --- | --- | --- | --- |
| C01 Governance, ownership, inventory | Prevent / detect | R01–R12 | Maintain OT asset/owner/criticality inventory, zone map, risk register, exceptions and suppliers; review quarterly. |
| C02 Network segmentation | Prevent / detect | R01, R02, R06, R08, R12 | Separate IT, OT DMZ, process cells and safety-related zones; deny by default at boundaries; allow only documented flows; monitor rule changes. Test approved reachability safely. |
| C03 Identity and privileged access | Prevent / detect | R01, R03, R05, R11 | Named role-based identities, separate admin accounts, MFA at remote boundaries, managed secrets, time-limited permissions, tested emergency access, quarterly access review. |
| C04 Vendor remote support | Prevent / detect | R01, R10 | Owner-approved ticket, MFA, approved device, broker/jump host, narrow target and time window, session logging, immediate revocation. No persistent unattended tunnel. |
| C05 OT hardening and vulnerabilities | Prevent / detect | R02, R06, R10 | Inventory hardware/software/firmware and support status; prioritize advisories; test patches off-line or on representative equipment; use compensating segmentation for unsafe-to-patch assets. |
| C06 Recipe/logic/configuration integrity | Prevent / detect | R03, R05, R08, R10 | Separate author/approver roles; peer review; approved change window; versioned known-good baseline and backup; post-change process/QA validation and rollback. |
| C07 OT-aware monitoring and logging | Detect | R01–R03, R05–R06, R08, R10–R12 | Collect available identity, broker, firewall, engineering, controller, historian and backup events. Alert on new assets, unusual remote access, logic downloads/writes, log loss and backup failures; tune with operators. |
| C08 Data protection and encryption | Prevent / detect | R01, R05, R07, R11 | Classify recipes, quality, traceability and credentials; encrypt supported business/remote transfers; manage keys; limit exports/removable media. For incompatible legacy protocols, compensate with segmentation and monitoring. |
| C09 Backup, continuity, recovery | Prevent / recover | R02, R03, R05, R09, R11 | Maintain isolated/immutable, access-controlled copies of controller/HMI configurations, recipes and necessary records. Set site-approved recovery objectives; test restores with engineering and QA at least annually. |
| C10 Physical security and food defense | Prevent / detect | R04, R08, R12 | Badge/visitor controls, escort, cabinet/port protection, device checks and access logs. Coordinate with facility-specific food-defense plans and monitoring/corrective-action procedures where applicable. |
| C11 Supplier/update assurance | Prevent / detect | R01, R06, R10 | Inventory suppliers and components; define access/incident terms; verify update source/integrity; stage and validate before production; revoke temporary access after work. |
| C12 Incident response and safe operation | Respond / detect / recover | R02–R05, R08–R09, R11 | Joint playbooks for ransomware, compromised support access, suspicious control changes and lost traceability; define safe isolation, stop/hold/restart authority, escalation and manual continuity. |

## Implementation plan

| Period | Priority work | Completion evidence |
| --- | --- | --- |
| 0–30 days | Assign owners; reconcile critical assets and vendor paths; remove unauthorized remote access; establish named MFA-protected broker sessions; locate backups; document incident contacts and safe stop/hold authority. | Asset/path register; approved access workflow; exceptions tracked; backup inventory and contact tree. |
| 31–90 days | Approve zones/conduits; separate privileged identities; baseline recipes/logic; adopt approval, peer review and rollback records; identify monitoring sources and escalation owners. | Approved flow matrix/rules; sampled access and change evidence; alert escalation tested. |
| 3–6 months | Stage patch/hardening tests; protect logs/backups; perform representative restoration; validate supplier-update staging and sensor checks. | Restore results against site-approved RTO/RPO; update provenance and exception evidence. |
| 6–12 months | Exercise integrated cyber/food-safety response; close segmentation gaps; review legacy-system lifecycle; tune alerts; track corrective actions. | Exercise after-action plan; lifecycle decisions; metrics trend and accepted residual risks. |

All firewall, patch, endpoint-agent, failover, and controller changes require management-of-change, vendor/engineering review, a safe test plan, approved maintenance window, and rollback. Avoid active scans or security tools that could disrupt production unless specifically validated.

## Safety, food safety, and quality integration

- Integrate cybersecurity into management of change, preventive maintenance, quality, food-defense, and functional-safety processes.
- Process safety and food-safety owners assess whether a cyber failure changes hazards, limits, alarms, or safe operation. Never suppress alarms, bypass interlocks, or make safety logic dependent on enterprise identity/cloud services.
- Protect batch genealogy, lab results, hold/release decisions and audit trails. If integrity is uncertain, use established product-hold, reconciliation, sampling, traceability and escalation procedures; QA authorizes release.
- Translate detection alerts into clear operator/engineering actions. A cyber alert may lead to investigation or a controlled hold; it should not automatically change setpoints unless validated safety logic requires it.
- Where applicable, coordinate physical controls with the facility's FDA FSMA Intentional Adulteration food-defense plan. This report does not replace that plan.

## Expected mitigation impact

Week 1's illustrative portfolio includes **3 Critical, 7 High, and 2 Moderate** inherent scenarios. If all proposed controls are implemented and proven effective, the planning target is **12 Moderate residual scenarios**. This category shift is not a measured reduction or guarantee; severe process impacts may remain high even when likelihood is reduced. Reassess using site exposure, test evidence, incident history, business-impact analysis, and accountable risk-owner approval.

Suggested measures: all known critical OT assets assigned an owner/zone; all sampled vendor sessions approved, named, MFA-protected, time-limited and logged; quarterly access/segmentation reviews; all sampled critical logic changes backed up and independently verified; annual restore test for each critical system class; annual joint IT/OT/QA exercise; High/Critical risks tracked monthly to closure or time-bound acceptance.

## References

- NIST SP 800-82 Rev. 3, *Guide to Operational Technology Security*: https://csrc.nist.gov/pubs/sp/800/82/r3/final
- NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
- ISA/IEC 62443 series overview: https://www.isa.org/standards/isa-62443-series-of-standards
- CISA Cross-Sector Cybersecurity Performance Goals: https://www.cisa.gov/cross-sector-cybersecurity-performance-goals
- CISA #StopRansomware Guide: https://www.cisa.gov/stopransomware/ransomware-guide
- FDA FSMA Intentional Adulteration rule: https://www.fda.gov/food/food-safety-modernization-act-fsma/fsma-final-rule-mitigation-strategies-protect-food-against-intentional-adulteration
- FDA Food Defense Plan Builder: https://www.fda.gov/food/food-defense-tools/food-defense-plan-builder
- MITRE ATT&CK for ICS: https://attack.mitre.org/matrices/ics/
- NIST SP 800-161 Rev. 1 Update 1, supply-chain risk management: https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final

The FDA rule applies only to covered facilities within its scope and exemptions. Confirm current standards, applicable law, and site-specific requirements before implementation.