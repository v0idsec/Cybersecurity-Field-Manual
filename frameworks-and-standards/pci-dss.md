
# PCI DSS

## Payment Card Industry Data Security Standard

PCI DSS is a security standard designed to protect payment card data.

It applies to organisations that store, process or transmit cardholder data, as well as entities that can affect the security of the cardholder data environment.

The standard is maintained by the PCI Security Standards Council (PCI SSC).

PCI DSS is particularly relevant to:
- Online retailers.
- Payment processors.
- Financial service providers.
- SaaS platforms handling payment information.
- Organisations operating payment infrastructure.
- Service providers supporting payment environments.

## 1. What is PCI DSS?

PCI DSS establishes technical and operational requirements for protecting payment account data.

Its requirements address areas such as:
- Network security.
- Secure configurations.
- Protection of stored account data.
- Encryption.
- Access control.
- Authentication.
- Logging and monitoring.
- Vulnerability management.
- Security testing.
- Security policies and governance.

PCI DSS is an industry security standard. Its applicability and enforcement generally arise through payment card industry relationships, acquiring banks, payment brands and contractual arrangements.

## 2. PCI DSS v4.0.1

PCI DSS v4.0.1 is the current published version referenced in this guide.

It contains 12 principal requirements organised into six broader goals.

### The six goals

| Goal | Description |
|---|---|
| Build and Maintain a Secure Network and Systems | Secure network infrastructure and system configurations |
| Protect Account Data | Protect stored and transmitted payment information |
| Maintain a Vulnerability Management Program | Identify, assess and remediate vulnerabilities |
| Implement Strong Access Control Measures | Restrict access to payment environments |
| Regularly Monitor and Test Networks | Detect suspicious activity and assess security controls |
| Maintain an Information Security Policy | Establish organisational security responsibilities and policies |

## 3. The 12 PCI DSS requirements

| # | Requirement | Focus |
|---:|---|---|
| 1 | Install and Maintain Network Security Controls | Network security and traffic restrictions |
| 2 | Apply Secure Configurations to All System Components | Secure system configuration |
| 3 | Protect Stored Account Data | Protection of stored payment information |
| 4 | Protect Cardholder Data with Strong Cryptography During Transmission Over Open, Public Networks | Secure transmission |
| 5 | Protect All Systems and Networks from Malicious Software | Malware protection |
| 6 | Develop and Maintain Secure Systems and Software | Secure development and vulnerability management |
| 7 | Restrict Access to System Components and Cardholder Data by Business Need to Know | Access restrictions |
| 8 | Identify Users and Authenticate Access to System Components | Authentication and identity management |
| 9 | Restrict Physical Access to Cardholder Data | Physical security |
| 10 | Log and Monitor All Access to System Components and Cardholder Data | Logging and monitoring |
| 11 | Test Security of Systems and Networks Regularly | Security testing |
| 12 | Support Information Security with Organizational Policies and Programs | Security governance and policies |

These requirements are supported by detailed sub-requirements and testing procedures.

## 4. Cardholder Data Environment (CDE)

The Cardholder Data Environment is the environment containing system components that store, process or transmit cardholder data, or that are otherwise included in the defined CDE scope.

Correctly defining the CDE is critical to PCI DSS.

An organisation should identify:
- Systems storing payment data.
- Systems processing payment data.
- Systems transmitting payment data.
- Connected systems that can affect CDE security.
- Network boundaries and security controls.
- Relevant service providers.

Reducing unnecessary systems and connectivity within scope can simplify security management and assessment.

## 5. Important PCI DSS concepts

### Cardholder data

Cardholder data includes:
- Primary Account Number (PAN).
- Cardholder name.
- Expiration date.
- Service code.

The PAN is the defining element of cardholder data.

### Sensitive authentication data

Sensitive authentication data includes information such as:
- Full track data.
- Card verification codes.
- PINs and PIN blocks.

Sensitive authentication data has particularly strict handling requirements. It must not be stored after authorisation, even if encrypted, subject to the specific requirements and exceptions defined in PCI DSS.

### Service providers

A service provider may store, process, transmit or otherwise impact the security of payment card data on behalf of another organisation.

Outsourcing payment processing does not automatically remove all PCI DSS responsibilities from the organisation.

Responsibility depends on the services provided, contractual arrangements and the resulting scope.

## 6. Assessment and validation

PCI DSS validation requirements depend on the organisation's payment environment and the applicable payment brand, acquirer and contractual requirements.

Common validation methods include:

| Method | Description |
|---|---|
| Self-Assessment Questionnaire (SAQ) | A questionnaire used by eligible organisations to assess applicable requirements |
| Report on Compliance (ROC) | A formal assessment report |
| Attestation of Compliance (AOC) | A formal attestation of compliance |
| Approved Scanning Vendor (ASV) scan | External vulnerability scanning performed by an approved provider |
| Qualified Security Assessor (QSA) | An assessor qualified to conduct applicable PCI DSS assessments |

Not every organisation can choose any assessment method. Eligibility and validation requirements must be confirmed with the relevant acquirer or payment brand.

## 7. Practical security examples

| PCI DSS area | Example implementation |
|---|---|
| Network security | Firewall rules and segmentation |
| Secure configuration | Hardened operating systems and network devices |
| Stored data protection | Data minimisation and encryption |
| Transmission security | Strong cryptographic protocols |
| Malware defence | Endpoint protection and monitoring |
| Secure development | Code review and vulnerability testing |
| Access control | Least privilege and role-based access |
| Authentication | MFA and secure authentication |
| Physical security | Restricted access to payment infrastructure |
| Logging | Centralised security monitoring |
| Testing | Vulnerability scanning and penetration testing |
| Governance | Security policies and staff awareness |

## 8. Official resources

- [PCI Security Standards Council – Document Library](https://www.pcisecuritystandards.org/document_library/)
- [PCI DSS v4.0.1](https://www.pcisecuritystandards.org/document_library/)
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/)

The official document library provides the full standard, supporting documents, assessment guidance and other resources.

## 9. What to remember

- PCI DSS protects payment account data.
- Scope identification is fundamental to compliance.
- PCI DSS contains 12 principal requirements.
- Outsourcing payment processing does not automatically remove responsibility.
- Assessment methods depend on the organisation's circumstances and applicable validation requirements.
- PCI DSS compliance is not a guarantee against payment data breaches.
- Always consult the current PCI SSC documentation and relevant acquirer or payment brand requirements.
