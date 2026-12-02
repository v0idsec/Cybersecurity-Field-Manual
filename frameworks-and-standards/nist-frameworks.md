
# NIST Cybersecurity Frameworks

The National Institute of Standards and Technology (NIST) publishes widely used cybersecurity guidance, standards and control catalogues.

NIST publications are used across government, commercial organisations, critical infrastructure and security consulting.

Three particularly useful resources are:

1. NIST Cybersecurity Framework (CSF) 2.0.
2. NIST Special Publication 800-53.
3. NIST Special Publication 800-171.

They serve different purposes and should not be treated as interchangeable.

---

## 1. NIST Cybersecurity Framework (CSF) 2.0

The NIST Cybersecurity Framework provides a structured approach to understanding, assessing, prioritising and communicating cybersecurity risk.

It is designed to be adaptable across organisations of different sizes and industries.

Unlike a detailed control catalogue, CSF describes cybersecurity outcomes rather than prescribing one specific technical implementation.

### The six CSF Functions

| Function | Purpose |
|---|---|
| Govern | Establish and monitor cybersecurity risk management strategy, expectations and policy |
| Identify | Understand assets, risks, vulnerabilities and business context |
| Protect | Implement safeguards to manage cybersecurity risks |
| Detect | Identify potential cybersecurity incidents |
| Respond | Take action regarding detected cybersecurity incidents |
| Recover | Restore capabilities and services following an incident |

### Example applications

| Function | Example activity |
|---|---|
| Govern | Establish security policies and risk ownership |
| Identify | Maintain an asset inventory |
| Protect | Enforce MFA and harden endpoints |
| Detect | Monitor authentication and endpoint alerts |
| Respond | Investigate and contain a compromised account |
| Recover | Restore systems and validate recovery |

### CSF Profiles and Tiers

CSF Profiles describe an organisation's current and target cybersecurity outcomes.

They can be used to identify gaps and prioritise improvements.

CSF Tiers describe the characteristics of an organisation's cybersecurity risk governance and management practices.

They range from Partial through to Adaptive.

Tiers are not maturity scores or certification levels.

Official resource:

- [NIST CSF 2.0](https://www.nist.gov/cyberframework)

---

## 2. NIST SP 800-53

### Security and Privacy Controls for Information Systems and Organizations

NIST SP 800-53 is a detailed catalogue of security and privacy controls.

It is particularly relevant to organisations that require structured, comprehensive security control requirements.

It contains controls across 20 families.

### Control families

| Family | Focus |
|---|---|
| AC | Access Control |
| AT | Awareness and Training |
| AU | Audit and Accountability |
| CA | Assessment, Authorization and Monitoring |
| CM | Configuration Management |
| CP | Contingency Planning |
| IA | Identification and Authentication |
| IR | Incident Response |
| MA | Maintenance |
| MP | Media Protection |
| PE | Physical and Environmental Protection |
| PL | Planning |
| PM | Program Management |
| PS | Personnel Security |
| PT | PII Processing and Transparency |
| RA | Risk Assessment |
| SA | System and Services Acquisition |
| SC | System and Communications Protection |
| SI | System and Information Integrity |
| SR | Supply Chain Risk Management |

### Example controls

| Control | Example subject |
|---|---|
| AC-2 | Account Management |
| AC-3 | Access Enforcement |
| AC-6 | Least Privilege |
| AU-2 | Event Logging |
| AU-6 | Audit Record Review, Analysis and Reporting |
| CM-6 | Configuration Settings |
| IA-2 | Identification and Authentication |
| IR-4 | Incident Handling |
| RA-5 | Vulnerability Monitoring and Scanning |
| SI-2 | Flaw Remediation |

Control identifiers and requirements should always be checked against the current publication.

### Baselines

NIST SP 800-53B provides security and privacy control baselines.

These include:
- Low-impact systems.
- Moderate-impact systems.
- High-impact systems.
- Privacy baselines.

Baselines provide a starting point for selecting controls. Organisations still need to tailor them to their environment and requirements.

### Assessment

NIST SP 800-53A provides assessment procedures for evaluating controls.

It supports examining whether controls are:
- Implemented correctly.
- Operating as intended.
- Producing the desired security outcomes.

Official resources:

- [NIST SP 800-53 control catalogue and downloads](https://csrc.nist.gov/Projects/risk-management/sp800-53-controls/downloads)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)
- [NIST SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/r5/final)

Note: NIST published a minor release of the SP 800-53 Rev. 5 control catalogue, version 5.2.0, in August 2025. Check the current publication and supplemental material when working with control identifiers.

---

## 3. NIST SP 800-171

### Protecting Controlled Unclassified Information

NIST SP 800-171 provides security requirements for protecting Controlled Unclassified Information (CUI) in non-federal systems and organisations.

It is particularly relevant to contractors and organisations handling information subject to US government contractual requirements.

It focuses on protecting the confidentiality of CUI.

### Key subject areas

- Access control.
- Awareness and training.
- Audit and accountability.
- Configuration management.
- Identification and authentication.
- Incident response.
- Media protection.
- Personnel security.
- Risk assessment.
- System and communications protection.
- System and information integrity.
- Supply chain risk management.

### SP 800-171 vs SP 800-53

| Publication | Purpose |
|---|---|
| SP 800-53 | Comprehensive security and privacy control catalogue |
| SP 800-171 | Security requirements for protecting CUI in non-federal systems |

SP 800-171 draws from the broader NIST security control ecosystem but is tailored to its specific purpose.

Official resources:

- [NIST SP 800-171 Rev. 3](https://csrc.nist.gov/pubs/sp/800/171/r3/final)
- [NIST SP 800-171A Rev. 3](https://csrc.nist.gov/pubs/sp/800/171/a/r3/final)
- [NIST SP 1318 – Small Business Primer](https://csrc.nist.gov/pubs/sp/1318/final)

---

## 4. Which NIST publication should I use?

| Situation | Starting point |
|---|---|
| Building a general cybersecurity programme | CSF 2.0 |
| Assessing organisational cybersecurity posture | CSF 2.0 Profiles |
| Selecting detailed security controls | SP 800-53 |
| Assessing control implementation | SP 800-53A |
| Selecting NIST control baselines | SP 800-53B |
| Protecting US government CUI | SP 800-171 |

## 5. What to remember

- CSF provides high-level cybersecurity outcomes.
- SP 800-53 provides a comprehensive control catalogue.
- SP 800-171 addresses CUI protection in non-federal environments.
- NIST publications are not automatically legal requirements for every organisation.
- Contractual and regulatory obligations may make particular NIST requirements mandatory.
- Always check the current revision and applicable baseline.
