
# Australian Cybersecurity Frameworks

This guide covers two major Australian Government cybersecurity resources:

1. The Essential Eight.
2. The Australian Government Information Security Manual (ISM).

Both are published by the Australian Signals Directorate (ASD) and provide practical guidance for improving cybersecurity.

They are particularly relevant to Australian organisations, IT professionals, security consultants and government suppliers.

---

## 1. Essential Eight

The Essential Eight is a prioritised set of mitigation strategies developed by ASD to help organisations protect against common cyber threats.

It is designed to provide a practical foundation for reducing the likelihood and impact of common cyber incidents.

### The eight mitigation strategies

| # | Strategy | Purpose |
|---:|---|---|
| 1 | Application Control | Prevent execution of unauthorised or untrusted applications |
| 2 | Patch Applications | Address vulnerabilities in applications |
| 3 | Configure Microsoft Office Macro Settings | Reduce risks associated with malicious macros |
| 4 | User Application Hardening | Reduce exposure to browser and application-based attacks |
| 5 | Restrict Administrative Privileges | Limit privileged access and reduce attack opportunities |
| 6 | Patch Operating Systems | Address vulnerabilities in operating systems |
| 7 | Multi-Factor Authentication | Reduce the risk of compromised credentials |
| 8 | Regular Backups | Support recovery from cyber incidents and data loss |

### Maturity levels

The Essential Eight Maturity Model uses four levels:

| Level | Description |
|---|---|
| Maturity Level 0 | The organisation is not meeting the intended requirements of Maturity Level 1 |
| Maturity Level 1 | Protection against adversaries with limited sophistication |
| Maturity Level 2 | Protection against more capable adversaries |
| Maturity Level 3 | Protection against highly capable adversaries |

The maturity model defines requirements for each mitigation strategy.

An organisation should assess its maturity against the detailed requirements rather than simply counting how many strategies it has deployed.

### Example: Restrict Administrative Privileges

An organisation may implement this strategy through:
- Separate standard and privileged accounts.
- Restricting local administrator access.
- Using privileged access management.
- Limiting privileged account use.
- Reviewing privileged access.
- Monitoring privileged activity.

The maturity requirements specify the expected implementation detail.

### Example: Regular Backups

An organisation may implement this strategy through:
- Regular backups of important data and configurations.
- Restricting access to backup systems.
- Protecting backups from unauthorised modification.
- Testing restoration procedures.
- Retaining backups according to recovery requirements.

Having a backup job configured is not enough. The organisation must also consider whether backups are protected and can actually be restored.

Official resources:

- [Essential Eight – ACSC](https://www.cyber.gov.au/)
- [Essential Eight Maturity Model and ISM Mapping](https://www.cyber.gov.au/publication/essential-eight-maturity-model-and-ism-mapping)

---

## 2. Information Security Manual (ISM)

The Information Security Manual is published by ASD and provides a cybersecurity framework that organisations can apply to protect their information technology and operational technology systems.

The ISM contains security principles, guidance and individual security controls.

It is particularly important in Australian Government environments, but its guidance can also be useful to non-government organisations.

### How the ISM is structured

The ISM covers areas including:

- Cybersecurity governance.
- Security roles and responsibilities.
- Incident management.
- Procurement and outsourcing.
- Security documentation.
- Physical security.
- Personnel security.
- Communications infrastructure.
- Enterprise mobility.
- IT equipment.
- System hardening.
- System access.
- System management.
- Security assurance.
- Software development.
- Database systems.
- Email.
- Networking.
- Cryptography.

### ISM controls

The ISM includes individual controls with identifiers such as:

`ISM-0039`

Each control describes a security requirement or recommendation.

Controls are accompanied by supporting information such as applicability, revision history and implementation context.

When implementing the ISM:
1. Identify the system and its security requirements.
2. Determine the applicable controls.
3. Select and tailor controls based on risk.
4. Implement the selected controls.
5. Assess whether controls are implemented correctly and operating as intended.
6. Authorise the system where required.
7. Monitor the system and reassess controls.

### ISM and government classification

The ISM includes applicability information for different system classifications and environments.

Do not assume every ISM control applies identically to every organisation.

Applicability, classification, contractual requirements and legal obligations must be considered when selecting controls.

### Is the ISM mandatory?

The ISM is not automatically a legal requirement for every Australian organisation.

However, it may become mandatory through:
- Government policy or directions.
- Contractual requirements.
- Applicable legislation or regulatory obligations.
- Specific government or industry arrangements.

Organisations should determine which requirements apply to their particular environment.

Official resources:

- [Information Security Manual – Current publication](https://www.cyber.gov.au/ism)
- [ISM September 2026 edition](https://www.cyber.gov.au/ism/2026-09)
- [Using the Cyber Security Framework](https://www.cyber.gov.au/ism/2026-09/using-the-cyber-security-framework)

---

## 3. Essential Eight vs ISM

| Area | Essential Eight | ISM |
|---|---|---|
| Purpose | Prioritised mitigation strategies | Broader cybersecurity framework |
| Scope | Eight key mitigation strategies | Organisational, personnel, physical and technical security |
| Detail | Maturity requirements | Individual security controls and guidance |
| Common use | Improving baseline cyber resilience | Government and higher-assurance security environments |
| Assessment | Maturity levels | Control selection and assessment |

The Essential Eight is not a replacement for the ISM.

The two resources complement each other and have published mappings between their requirements.

## 4. Australian legal and regulatory context

Cybersecurity frameworks should be considered alongside applicable Australian laws and regulatory requirements.

Depending on the organisation and its activities, relevant legislation or regulatory obligations may include:

- [Privacy Act 1988](https://www.legislation.gov.au/C2004A03712/latest/text)
- [Security of Critical Infrastructure Act 2018](https://www.legislation.gov.au/C2018A00029/latest/text)
- [Notifiable Data Breaches scheme](https://www.oaic.gov.au/privacy/notifiable-data-breaches)
- [Australian Cyber Security Centre](https://www.cyber.gov.au/)

The Privacy Act and other legislation have specific scope and applicability requirements. Not every organisation is subject to every obligation.

Always check the current legislation and relevant regulator guidance.

## 5. What to remember

- The Essential Eight provides eight prioritised mitigation strategies.
- Its maturity model defines progressively stronger implementation requirements.
- The ISM provides a much broader set of cybersecurity controls and guidance.
- The ISM is particularly relevant to Australian Government environments.
- Neither resource automatically creates a legal obligation for every organisation.
- Contractual, regulatory and legislative requirements may make specific controls mandatory.
- Always use the current ASD publication when assessing requirements.
