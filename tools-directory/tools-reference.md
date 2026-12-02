# Cybersecurity Tools Reference

A reference directory of commonly used tools across penetration testing, security operations, digital forensics and security research.

---

## Reconnaissance & OSINT

Tools used to collect information about organisations, infrastructure, domains, exposed services and publicly available information.

| Tool | Description |
|---|---|
| [theHarvester](https://github.com/laramies/theHarvester) | Collects publicly available information such as email addresses, domains, hosts and employee names. |
| [SpiderFoot](https://github.com/smicallef/spiderfoot) | Automated OSINT platform for gathering and correlating information about digital assets. |
| [Recon-ng](https://github.com/lanmaster53/recon-ng) | Modular reconnaissance framework for conducting structured OSINT investigations. |
| [Maltego](https://www.maltego.com/) | Visual link-analysis platform for investigating relationships between people, domains, infrastructure and other entities. |
| [Shodan](https://www.shodan.io/) | Search engine for internet-connected devices and exposed services. |
| [Censys](https://censys.com/) | Internet intelligence platform for discovering and analysing exposed infrastructure. |
| [Amass](https://github.com/owasp-amass/amass) | Attack surface mapping and external asset discovery. |
| [Subfinder](https://github.com/projectdiscovery/subfinder) | Passive subdomain discovery tool. |
| [httpx](https://github.com/projectdiscovery/httpx) | HTTP probing utility for identifying and analysing web services. |
| [Katana](https://github.com/projectdiscovery/katana) | Web crawling and endpoint discovery tool. |
| [FOCA](https://github.com/ElevenPaths/FOCA) | Extracts metadata and discovers information from publicly available documents. |
| [ExifTool](https://exiftool.org/) | Reads, writes and analyses metadata in files and digital media. |

## Network Discovery & Scanning

Tools for discovering hosts, identifying services, analysing network traffic and assessing network security.

| Tool | Description |
|---|---|
| [Nmap](https://nmap.org/) | Network discovery and port scanning utility. |
| [Masscan](https://github.com/robertdavidgraham/masscan) | High-speed TCP port scanner. |
| [RustScan](https://github.com/RustScan/RustScan) | Fast port scanner designed to integrate with Nmap. |
| [Wireshark](https://www.wireshark.org/) | Network protocol analyser for inspecting packet captures and network communications. |
| [tcpdump](https://www.tcpdump.org/) | Command-line packet capture and network traffic analysis utility. |
| [Netcat](https://nmap.org/ncat/) | Network utility for reading and writing data across network connections. |
| [Socat](http://www.dest-unreach.org/socat/) | Multipurpose relay utility for network connections and data streams. |
| [Netdiscover](https://github.com/netdiscover-scanner/netdiscover) | Network address discovery utility commonly used on local networks. |
| [Angry IP Scanner](https://angryip.org/) | Graphical network scanner for identifying active hosts and open ports. |
| [Zeek](https://zeek.org/) | Network security monitoring platform that generates detailed network activity logs. |
| [Suricata](https://suricata.io/) | Network threat detection engine supporting IDS, IPS and network security monitoring. |
| [OpenVAS](https://www.greenbone.net/en/community-edition/) | Vulnerability scanning and assessment platform. |

## Web Application Security

Tools for assessing web applications, APIs, authentication mechanisms and application security weaknesses.

| Tool | Description |
|---|---|
| [Burp Suite](https://portswigger.net/burp) | Web application security testing platform with proxy, scanner and testing utilities. |
| [OWASP ZAP](https://www.zaproxy.org/) | Open-source web application security scanner and interception proxy. |
| [Caido](https://caido.io/) | Web security testing platform for inspecting and manipulating HTTP traffic. |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | Template-based vulnerability and security issue scanner. |
| [Nikto](https://github.com/sullo/nikto) | Web server scanner that identifies potentially dangerous files, configurations and outdated software. |
| [ffuf](https://github.com/ffuf/ffuf) | Web fuzzer used for discovering directories, files, parameters and virtual hosts. |
| [Gobuster](https://github.com/OJ/gobuster) | Directory, DNS and virtual host discovery utility. |
| [Feroxbuster](https://github.com/epi052/feroxbuster) | Recursive content discovery tool for web servers. |
| [SQLmap](https://sqlmap.org/) | Automated SQL injection detection and exploitation tool. |
| [Dalfox](https://github.com/hahwul/dalfox) | Parameter analysis and XSS testing utility. |
| [Kiterunner](https://github.com/assetnote/kiterunner) | API endpoint discovery and content discovery tool. |
| [Arjun](https://github.com/s0md3v/Arjun) | HTTP parameter discovery tool. |
| [JWT.io](https://jwt.io/) | Tooling and reference for inspecting and understanding JSON Web Tokens. |
| [Postman](https://www.postman.com/) | API development and testing platform useful for security assessment workflows. |

## Exploitation & Penetration Testing

Frameworks and utilities used for controlled exploitation, payload testing and penetration testing activities.

| Tool | Description |
|---|---|
| [Metasploit Framework](https://github.com/rapid7/metasploit-framework) | Penetration testing framework containing exploit, payload and auxiliary modules. |
| [Impacket](https://github.com/fortra/impacket) | Collection of Python classes for working with network protocols, particularly Windows and Active Directory environments. |
| [NetExec](https://github.com/Pennyw0rth/NetExec) | Network service enumeration and assessment framework. |
| [SearchSploit](https://www.exploit-db.com/searchsploit) | Command-line interface for searching the Exploit Database. |
| [Exploit Database](https://www.exploit-db.com/) | Public archive of exploits and vulnerability research. |
| [Responder](https://github.com/lgandx/Responder) | Network protocol analysis and assessment tool commonly used in authorised Windows network testing. |
| [Evil-WinRM](https://github.com/Hackplayers/evil-winrm) | Windows Remote Management shell for authorised Windows security assessments. |
| [Chisel](https://github.com/jpillora/chisel) | TCP/UDP tunnelling utility. |
| [Ligolo-ng](https://github.com/Nicocha30/ligolo-ng) | Tunnelling and pivoting tool for authorised network assessments. |
| [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | Reference collection of payloads and techniques used in security testing. |

## Active Directory

Tools for Windows domain enumeration, configuration assessment and Active Directory security testing.

| Tool | Description |
|---|---|
| [BloodHound](https://github.com/SpecterOps/BloodHound) | Visualises relationships and attack paths within Active Directory and other identity environments. |
| [SharpHound](https://github.com/SpecterOps/SharpHound) | Data collection tool used with BloodHound for Active Directory analysis. |
| [PowerView](https://github.com/PowerShellMafia/PowerSploit) | PowerShell framework containing Active Directory enumeration capabilities. |
| [ADRecon](https://github.com/adrecon/ADRecon) | Collects and generates reports about Active Directory environments. |
| [PingCastle](https://www.pingcastle.com/) | Active Directory security assessment and risk analysis tool. |
| [Purple Knight](https://www.semperis.com/purple-knight/) | Identity security assessment tool for identifying Active Directory weaknesses. |
| [ROADtools](https://github.com/dirkjanm/ROADtools) | Toolkit for analysing and interacting with Microsoft Entra ID environments. |
| [Maester](https://maester.dev/) | Automated security configuration testing framework for Microsoft 365 and Entra ID. |

## Password Auditing

Tools for password strength assessment, hash identification and authorised password auditing.

| Tool | Description |
|---|---|
| [Hashcat](https://hashcat.net/hashcat/) | Password recovery and password strength auditing utility supporting numerous hash formats. |
| [John the Ripper](https://www.openwall.com/john/) | Password auditing and recovery tool. |
| [Hydra](https://github.com/vanhauser-thc/thc-hydra) | Network login auditing tool supporting multiple authentication protocols. |
| [CeWL](https://github.com/digininja/CeWL) | Custom wordlist generator that extracts words from websites. |
| [Name-That-Hash](https://github.com/HashPals/Name-That-Hash) | Utility for identifying potential hash types. |
| [Pwned Passwords](https://haveibeenpwned.com/Passwords) | Service for checking whether passwords have appeared in known data breaches. |

## Wireless Security

Tools for analysing wireless networks, assessing configurations and investigating wireless security issues.

| Tool | Description |
|---|---|
| [Aircrack-ng](https://www.aircrack-ng.org/) | Suite of tools for wireless network monitoring and security assessment. |
| [Kismet](https://www.kismetwireless.net/) | Wireless network detector, sniffer and intrusion detection system. |
| [WiFi Analyzer](https://vremsoftwaredevelopment.github.io/WiFiAnalyzer/) | Android application for analysing nearby wireless networks and signal conditions. |
| [Bettercap](https://www.bettercap.org/) | Network security assessment framework with wireless and network analysis capabilities. |
| [Wifite](https://github.com/derv82/wifite2) | Automated wireless security assessment utility. |
| [hcxdumptool](https://github.com/ZerBea/hcxdumptool) | Wireless capture utility used in authorised Wi-Fi security research. |

## Linux & Windows Administration

General-purpose tools used for system administration, troubleshooting, automation and security investigation.

| Tool | Description |
|---|---|
| [Sysinternals Suite](https://learn.microsoft.com/en-us/sysinternals/) | Microsoft utilities for Windows process, system, network and security investigation. |
| [PowerShell](https://learn.microsoft.com/en-us/powershell/) | Cross-platform shell and scripting language for administration and automation. |
| [Windows Terminal](https://github.com/microsoft/terminal) | Modern terminal application for Windows. |
| [Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon) | Monitors real-time file system, registry and process activity. |
| [Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) | Advanced process inspection and troubleshooting utility. |
| [Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) | Identifies applications and components configured to start automatically. |
| [osquery](https://osquery.io/) | Exposes operating system information through SQL-based queries. |
| [Lynis](https://github.com/CISOfy/lynis) | Security auditing tool for Unix-like systems. |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) | Windows system monitoring service that records detailed event information. |
| [Ansible](https://www.ansible.com/) | Automation platform for configuration management and system administration. |

## Digital Forensics

Tools used to acquire, preserve, examine and analyse digital evidence.

| Tool | Description |
|---|---|
| [Autopsy](https://www.autopsy.com/) | Digital forensics platform for analysing disk images and digital evidence. |
| [The Sleuth Kit](https://www.sleuthkit.org/) | Collection of command-line tools for forensic analysis of disk images and file systems. |
| [Volatility 3](https://github.com/volatilityfoundation/volatility3) | Framework for analysing memory dumps and investigating running system activity. |
| [Magnet AXIOM](https://www.magnetforensics.com/products/magnet-axiom/) | Digital investigation platform for analysing computer, mobile and cloud evidence. |
| [FTK Imager](https://www.exterro.com/ftk-imager) | Tool for acquiring and examining forensic disk images. |
| [KAPE](https://github.com/EricZimmerman/KapeFiles) | Framework for collecting and processing Windows forensic artefacts. |
| [Eric Zimmerman's Tools](https://ericzimmerman.github.io/) | Collection of Windows forensic utilities for analysing registry, event logs and other artefacts. |
| [Plaso](https://github.com/log2timeline/plaso) | Framework for creating timelines from digital forensic artefacts. |
| [ALEAPP](https://github.com/abrignoni/ALEAPP) | Android Logs Events And Protobuf Parser for Android forensic analysis. |
| [iLEAPP](https://github.com/abrignoni/iLEAPP) | iOS Logs, Events, And Properties Parser for iOS forensic analysis. |

## Malware Analysis & Reverse Engineering

Tools for examining suspicious files, analysing program behaviour and reverse engineering software.

| Tool | Description |
|---|---|
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | Software reverse engineering framework developed by the NSA. |
| [IDA Free](https://hex-rays.com/ida-free/) | Disassembler and analysis environment for examining compiled software. |
| [x64dbg](https://x64dbg.com/) | Open-source debugger for Windows applications. |
| [dnSpyEx](https://github.com/dnSpyEx/dnSpy) | .NET debugger and assembly editor. |
| [Cutter](https://cutter.re/) | Graphical reverse engineering platform built around Rizin. |
| [Rizin](https://rizin.re/) | Reverse engineering framework for analysing binaries. |
| [YARA](https://github.com/VirusTotal/yara) | Pattern-matching tool used to identify and classify malware. |
| [FLOSS](https://github.com/mandiant/flare-floss) | Extracts obfuscated strings from malware and other binaries. |
| [PE-bear](https://github.com/hasherezade/pe-bear) | Portable executable inspection tool for Windows binaries. |
| [Detect It Easy](https://github.com/horsicq/Detect-It-Easy) | Identifies file types, compilers, packers and other executable characteristics. |
| [CAPE Sandbox](https://github.com/kevoreilly/CAPEv2) | Malware analysis sandbox for automated behavioural analysis. |
| [REMnux](https://remnux.org/) | Linux distribution containing tools for malware analysis and reverse engineering. |
| [FLARE-VM](https://github.com/mandiant/flare-vm) | Windows environment containing tools for malware analysis and reverse engineering. |

## SIEM, EDR & Detection

Platforms and utilities used for security monitoring, endpoint visibility, event analysis and detection engineering.

| Tool | Description |
|---|---|
| [Splunk Enterprise Security](https://www.splunk.com/en_us/products/enterprise-security.html) | SIEM platform for security monitoring, investigation and threat detection. |
| [Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview) | Cloud-native SIEM and security orchestration platform. |
| [Microsoft Defender XDR](https://www.microsoft.com/en-us/security/business/microsoft-defender) | Extended detection and response platform covering endpoints, identities, email and applications. |
| [Wazuh](https://wazuh.com/) | Open-source security monitoring platform with SIEM and XDR capabilities. |
| [Elastic Security](https://www.elastic.co/security) | Security analytics and detection platform built on the Elastic Stack. |
| [Security Onion](https://securityonionsolutions.com/) | Platform for threat hunting, network security monitoring and log management. |
| [Velociraptor](https://docs.velociraptor.app/) | Endpoint visibility and digital forensic investigation platform. |
| [Sigma](https://github.com/SigmaHQ/sigma) | Generic rule format for describing SIEM detection logic. |
| [Hayabusa](https://github.com/Yamato-Security/hayabusa) | Windows event log fast forensics timeline generator and threat hunting tool. |
| [Chainsaw](https://github.com/WithSecureLabs/chainsaw) | Rapid Windows event log analysis and threat hunting utility. |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) | Provides detailed Windows telemetry useful for detection engineering. |
| [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Library of small tests for validating security controls and detection coverage. |

## Threat Intelligence

Resources for researching indicators of compromise, analysing threats and gathering intelligence about malicious infrastructure.

| Tool | Description |
|---|---|
| [MISP](https://www.misp-project.org/) | Open-source threat intelligence sharing platform. |
| [OpenCTI](https://filigran.io/solutions/opencti/) | Threat intelligence platform for collecting, structuring and analysing threat information. |
| [VirusTotal](https://www.virustotal.com/) | Service for analysing files, URLs, domains and IP addresses using multiple security engines and data sources. |
| [URLhaus](https://urlhaus.abuse.ch/) | Threat intelligence resource tracking URLs used to distribute malware. |
| [AbuseIPDB](https://www.abuseipdb.com/) | Database of reported malicious and abusive IP addresses. |
| [GreyNoise](https://www.greynoise.io/) | Internet intelligence platform for identifying background scanning and suspicious internet activity. |
| [AlienVault OTX](https://otx.alienvault.com/) | Open threat intelligence community and indicator-sharing platform. |
| [MalwareBazaar](https://bazaar.abuse.ch/) | Community resource for sharing malware samples and associated intelligence. |
| [MITRE ATT&CK](https://attack.mitre.org/) | Knowledge base of adversary tactics, techniques and procedures. |

## Cloud Security

Tools for assessing cloud environments, identifying misconfigurations and improving cloud security posture.

| Tool | Description |
|---|---|
| [Prowler](https://github.com/prowler-cloud/prowler) | Cloud security assessment tool supporting AWS, Azure, Google Cloud and other environments. |
| [ScoutSuite](https://github.com/nccgroup/ScoutSuite) | Multi-cloud security auditing tool. |
| [Pacu](https://github.com/RhinoSecurityLabs/pacu) | AWS exploitation framework for authorised cloud security assessments. |
| [Cloudsplaining](https://github.com/salesforce/cloudsplaining) | Identifies overly permissive AWS IAM policies. |
| [Steampipe](https://steampipe.io/) | Queries cloud infrastructure and other services using SQL. |
| [Checkov](https://github.com/bridgecrewio/checkov) | Infrastructure-as-code security scanning tool. |
| [Trivy](https://github.com/aquasecurity/trivy) | Vulnerability and misconfiguration scanner for containers, filesystems and cloud infrastructure. |
| [ScoutSuite](https://github.com/nccgroup/ScoutSuite) | Audits cloud account configurations across supported providers. |

## Reporting & Documentation

Tools that support vulnerability reporting, evidence management, collaboration and technical documentation.

| Tool | Description |
|---|---|
| [Dradis](https://dradis.com/) | Security assessment collaboration and reporting platform. |
| [Faraday](https://faradaysec.com/) | Collaborative vulnerability management and penetration testing platform. |
| [SysReptor](https://docs.sysreptor.com/) | Penetration testing reporting platform with customisable report templates. |
| [Ghostwriter](https://github.com/GhostManager/Ghostwriter) | Reporting and project management platform for penetration testing engagements. |
| [Serpico](https://github.com/SerpicoProject/Serpico) | Reporting platform designed to assist penetration testing report creation. |
| [CherryTree](https://www.giuspen.com/cherrytree/) | Hierarchical note-taking application useful for organising assessment notes. |
| [Obsidian](https://obsidian.md/) | Markdown-based knowledge management and documentation application. |
| [Joplin](https://joplinapp.org/) | Open-source note-taking and documentation application. |

---

## Tool Selection Considerations

Before selecting or deploying a tool, consider:

- **Purpose:** Does the tool address the specific security task?
- **Maintenance:** Is the project actively maintained?
- **Trust:** Is the source reputable and the download authentic?
- **Compatibility:** Does it support the target operating system and environment?
- **Licensing:** Are there commercial, open-source or usage restrictions?
- **Operational impact:** Could the tool disrupt services, alter evidence or expose sensitive information?
- **Authorisation:** Is its use permitted within the relevant engagement or organisation?

*Tool capabilities, availability, licensing and project maintenance status can change. Consult official documentation before use.*

*Only use offensive security tools against systems where you have explicit authorisation.*
