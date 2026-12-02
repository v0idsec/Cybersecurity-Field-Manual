# Blue Team Labs

Hands-on environments and training platforms for developing defensive cybersecurity skills.

These resources cover security monitoring, SIEM operations, incident response, threat hunting, digital forensics, malware analysis and detection engineering.

## General Blue Team Training

| Resource | Description | Level |
|---|---|---|
| [CyberDefenders](https://cyberdefenders.org/) | Practical blue team challenges covering digital forensics, threat hunting, malware analysis and incident response. | Beginner–Advanced |
| [TryHackMe](https://tryhackme.com/) | Guided defensive security rooms covering SOC operations, SIEM, incident response and threat intelligence. | Beginner–Advanced |
| [LetsDefend](https://letsdefend.io/) | SOC analyst training through simulated security alerts and investigation workflows. | Beginner–Intermediate |
| [Blue Team Labs Online](https://blueteamlabs.online/) | Practical investigations involving logs, network traffic, malware and digital forensics. | Beginner–Advanced |
| [KC7 Cyber](https://kc7cyber.com/) | Investigation-based exercises focused on analysing security events and identifying threats. | Beginner–Intermediate |

## SIEM & Detection Engineering

| Resource | Description | Level |
|---|---|---|
| [Splunk Boss of the SOC](https://github.com/splunk/botsv3) | Practical security investigation datasets and challenges for Splunk users. | Intermediate–Advanced |
| [Elastic Security](https://www.elastic.co/security) | Security monitoring and detection capabilities with opportunities to explore SIEM workflows. | Intermediate–Advanced |
| [Sigma](https://github.com/SigmaHQ/sigma) | Open detection rule format for developing and sharing SIEM detection logic. | Intermediate–Advanced |
| [DetectionLab](https://github.com/clong/DetectionLab) | Lab environment designed for learning Windows enterprise security monitoring and detection. | Intermediate–Advanced |
| [Splunk](https://www.splunk.com/) | SIEM platform with free learning resources and hands-on training options. | Beginner–Advanced |

## Digital Forensics & Incident Response

| Resource | Description | Level |
|---|---|---|
| [Autopsy](https://www.autopsy.com/) | Digital forensics platform for examining disk images and investigating digital evidence. | Beginner–Advanced |
| [SANS DFIR](https://www.sans.org/cyber-security-courses/digital-forensics-incident-response/) | Training and resources covering forensic investigation and incident response. | Intermediate–Advanced |
| [13Cubed](https://www.youtube.com/@13Cubed) | Excellent educational content and practical exercises focused on Windows forensic artefacts. | Intermediate–Advanced |
| [Digital Corpora](https://digitalcorpora.org/) | Research datasets and forensic evidence collections for practising digital investigations. | Intermediate–Advanced |
| [NIST CFReDS](https://cfreds.nist.gov/) | Computer forensic reference datasets for testing and validating forensic tools. | Intermediate–Advanced |

## Malware Analysis

| Resource | Description | Level |
|---|---|---|
| [Malware Traffic Analysis](https://www.malware-traffic-analysis.net/) | Malware-related network traffic exercises and practical analysis resources. | Intermediate–Advanced |
| [FLARE-VM](https://github.com/mandiant/flare-vm) | Windows-based reverse engineering and malware analysis environment. | Intermediate–Advanced |
| [REMnux](https://remnux.org/) | Linux toolkit and environment for malware analysis and reverse engineering. | Intermediate–Advanced |
| [ANY.RUN](https://any.run/) | Interactive malware sandbox for observing suspicious file and network behaviour. | Beginner–Advanced |
| [Hybrid Analysis](https://www.hybrid-analysis.com/) | Public malware analysis sandbox providing behavioural analysis reports. | Beginner–Advanced |

## Threat Hunting & Threat Intelligence

| Resource | Description | Level |
|---|---|---|
| [MITRE ATT&CK](https://attack.mitre.org/) | Framework for understanding adversary behaviour and developing detection strategies. | Beginner–Advanced |
| [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Small, focused tests that simulate adversary techniques and help validate defensive detections. | Intermediate–Advanced |
| [Mordor](https://github.com/OTRF/Security-Datasets) | Security datasets for threat hunting, detection engineering and analytics development. | Intermediate–Advanced |
| [CyberChef](https://github.com/gchq/CyberChef) | Browser-based tool for decoding, transforming and analysing data during investigations. | Beginner–Advanced |
| [URLhaus](https://urlhaus.abuse.ch/) | Threat intelligence feed focused on URLs distributing malware. | Beginner–Intermediate |
| [AbuseIPDB](https://www.abuseipdb.com/) | Community-driven reporting and reputation information for suspicious IP addresses. | Beginner–Intermediate |

## Practical Exercises

Suggested exercises for building practical defensive skills:

1. **SOC investigation:** Investigate a simulated alert and determine whether it represents malicious activity.
2. **Log analysis:** Identify suspicious authentication activity, unusual processes and abnormal network connections.
3. **Phishing investigation:** Analyse email headers, URLs, attachments and indicators of compromise.
4. **Memory forensics:** Examine a memory image for suspicious processes, injected code and network connections.
5. **Malware analysis:** Safely examine a known sample in an isolated analysis environment.
6. **Detection engineering:** Develop a detection rule for a known adversary technique.
7. **Threat hunting:** Use available telemetry to investigate a hypothesis based on MITRE ATT&CK.
8. **Incident response:** Work through containment, eradication, recovery and post-incident review.

## Additional References

- [MITRE ATT&CK](https://attack.mitre.org/) – Adversary tactics and techniques.
- [MITRE D3FEND](https://d3fend.mitre.org/) – Defensive countermeasure knowledge base.
- [SigmaHQ](https://github.com/SigmaHQ) – Open detection engineering resources.
- [The DFIR Report](https://thedfirreport.com/) – Detailed incident investigations and attacker tradecraft.
- [DFIR Diva](https://dfirdiva.com/) – Digital forensics and incident response learning resources.

---

*Use isolated environments when analysing malware or suspicious files. Never execute unknown samples on production systems or personal devices.*
