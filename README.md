# Awesome Blue Team

> A curated, practical map of platforms, tools, references, and learning paths for defenders: SOC analysts, incident responders, threat hunters, detection engineers, and DFIR practitioners.

Everything here is something you can open today and use. Defensive focus only; the few emulation tools included are for testing your own detections.

**Legend:** 🆓 free · 💲 paid or freemium · 🧪 hands-on lab · 📖 reading/reference · 🎧 audio · 🎥 video

---

## Contents

1. [How to use this list](#how-to-use-this-list)
2. [Learning paths by role](#learning-paths-by-role)
3. [Foundations](#foundations)
4. [Practice: labs, challenges, and datasets](#practice-labs-challenges-and-datasets)
5. [Frameworks and knowledge bases](#frameworks-and-knowledge-bases)
6. [Visibility: collecting and monitoring](#visibility-collecting-and-monitoring)
7. [Detection engineering](#detection-engineering)
8. [Threat hunting](#threat-hunting)
9. [Threat intelligence and reputation](#threat-intelligence-and-reputation)
10. [Incident response and DFIR](#incident-response-and-dfir)
11. [Malware analysis](#malware-analysis)
12. [Phishing and email security](#phishing-and-email-security)
13. [Hardening and secure configuration](#hardening-and-secure-configuration)
14. [Cloud, container, and supply chain security](#cloud-container-and-supply-chain-security)
15. [Deception](#deception)
16. [Adversary emulation and purple teaming](#adversary-emulation-and-purple-teaming)
17. [Build your home lab](#build-your-home-lab)
18. [Certifications and exam prep](#certifications-and-exam-prep)
19. [Reading and listening](#reading-and-listening)
20. [Cheat sheets](#cheat-sheets)
21. [Related awesome lists](#related-awesome-lists)
22. [Contributing](#contributing)

---

## How to use this list

The list follows the way defensive work actually flows: **learn → practice → see → detect → hunt → respond → analyze → harden → improve.**

- Short on time? Use the role table below, then the task table.
- Every tool appears once in the section where it is most useful. Tools that matter in several places are cross-referenced instead of repeated.
- Tools marked 💲 usually have a free tier, trial, or community edition; check current terms.

### Pick a tool by task

| I need to... | Start with |
|---|---|
| Collect logs and alert on them | [Security Onion](https://securityonionsolutions.com/), [Wazuh](https://wazuh.com/), [Elastic Security](https://www.elastic.co/security) |
| See what processes ran on a Windows host | [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) + [sysmon-modular](https://github.com/olafhartong/sysmon-modular) |
| Query many endpoints at once | [Velociraptor](https://docs.velociraptor.app/), [osquery](https://osquery.io/) |
| Triage Windows event logs fast | [Hayabusa](https://github.com/Yamato-Security/hayabusa), [Chainsaw](https://github.com/WithSecureLabs/chainsaw) |
| Collect evidence from a Windows machine | [KAPE](https://www.kroll.com/en/services/cyber-risk/incident-response-litigation-support/kroll-artifact-parser-extractor-kape), [Velociraptor](https://docs.velociraptor.app/) |
| Parse Windows artifacts (MFT, prefetch, registry) | [Eric Zimmerman's Tools](https://ericzimmerman.github.io/) |
| Examine a disk image | [Autopsy](https://www.sleuthkit.org/autopsy/), [Eric Zimmerman's Tools](https://ericzimmerman.github.io/) |
| Build a timeline | [Plaso](https://github.com/log2timeline/plaso) + [Timesketch](https://timesketch.org/) |
| Analyze a memory image | [Volatility 3](https://github.com/volatilityfoundation/volatility3), [MemProcFS](https://github.com/ufrisk/MemProcFS) |
| Analyze a PCAP | [Wireshark](https://www.wireshark.org/), [Zeek](https://zeek.org/), [NetworkMiner](https://www.netresec.com/?page=NetworkMiner) |
| Check a suspicious file or hash | [VirusTotal](https://www.virustotal.com/), [MalwareBazaar](https://bazaar.abuse.ch/browse/) |
| Detonate a sample safely | [CAPE](https://github.com/kevoreilly/CAPEv2), [Triage](https://tria.ge/), [Any.Run](https://any.run/) |
| Write a portable detection rule | [Sigma](https://github.com/SigmaHQ/sigma), [YARA](https://virustotal.github.io/yara/) |
| Test that detections fire | [Atomic Red Team](https://atomicredteam.io/) |
| Track a case | [DFIR-IRIS](https://dfir-iris.org/), [TheHive](https://github.com/TheHive-Project/TheHive) |
| Practice network design before touching real gear | [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) |

---

## Learning paths by role

| If you are... | Do this first | Then |
|---|---|---|
| **New to security** | Build [foundations](#foundations) in networking and operating systems, then a beginner SOC path on [TryHackMe](https://tryhackme.com) | Move to [CyberDefenders](https://cyberdefenders.org/) and [LetsDefend](https://letsdefend.io/) for realistic alert triage |
| **IT/sysadmin moving into SOC** | Install Sysmon and Wazuh or Security Onion in a lab | Practice alert triage, then learn Sigma and ATT&CK mapping |
| **Aspiring DFIR analyst** | HTB Sherlocks and CyberDefenders Blue Team labs | Eric Zimmerman's tools, Autopsy, Volatility 3, Plaso/Timesketch |
| **Detection engineer** | Learn Sigma, then write detections against Atomic Red Team tests | Build a coverage map in ATT&CK Navigator |
| **Threat hunter** | Read The DFIR Report and turn its TTPs into hunt hypotheses | Hunt in your lab with Velociraptor, Zeek, and a SIEM |
| **Malware analyst** | Set up FLARE-VM and REMnux, then work through Practical Malware Analysis labs | Pull samples from MalwareBazaar and write capa/YARA rules |
| **Cloud defender** | Learn the cloud log sources (CloudTrail, Entra ID, GCP audit) | Run Prowler and Stratus Red Team against a sandbox account |

A reliable progression for most people: **fundamentals → hands-on labs → certifications (optional) → home lab → real-world write-ups.**

---

## Foundations

Most analyst skill gaps trace back to weak fundamentals. Packet analysis, log review, and hardening all get easier once networking and operating systems feel familiar.

### Networking

- 🧪 💲 [Practice Networking](https://practicenetworking.com) - Hands-on networking practice. Subnetting, routing, and TCP/IP behavior underpin packet analysis and network security monitoring.
- 🧪 🆓 [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) - Network simulator for building and testing topologies (routers, switches, VLANs, ACLs) without hardware. Free with a Cisco Networking Academy account.
- 🆓 [Professor Messer Network+](https://www.professormesser.com/network-plus/) - Free video course covering the networking fundamentals.
- 🆓 [Wireshark](https://www.wireshark.org/) - Learn it early; see [Practice](#practice-labs-challenges-and-datasets) for PCAPs to use it on.

### Operating systems

- 🆓 [Sysinternals Suite](https://learn.microsoft.com/en-us/sysinternals/) - Process Explorer, Autoruns, Procmon, TCPView. Learn Windows internals by watching them.
- 🆓 [Microsoft Learn](https://learn.microsoft.com/en-us/training/) - Free official paths for Windows, Azure, and security operations.
- 📖 [Linux Journey](https://linuxjourney.com/) - Free, gentle introduction to the Linux command line and system concepts.
- 📖 [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) - Free command-line game that builds Linux shell confidence.

### Core security concepts

- 📖 [MITRE ATT&CK](https://attack.mitre.org/) and the [Pyramid of Pain](https://www.sans.org/tools/pyramid-of-pain/) - Learn how attackers behave and why behavior is harder to evade than indicators. Details in [Frameworks](#frameworks-and-knowledge-bases).

---

## Practice: labs, challenges, and datasets

Hands-on practice beats passive reading.

### Guided platforms and SOC simulation

- 🧪 💲 [TryHackMe](https://tryhackme.com) - Browser-based rooms and paths. SOC Level 1 and Cyber Defense paths cover Splunk, Wireshark, phishing analysis, and incident handling.
- 🧪 💲 [LetsDefend](https://letsdefend.io/) - Simulated SOC where you triage alerts, investigate endpoints, and write case notes.
- 🧪 💲 [Hack The Box: Sherlocks](https://app.hackthebox.com/sherlocks) - Defensive investigations built from real artifacts (logs, memory, disk, PCAPs), from very easy to hard.
- 🧪 💲 [Hack The Box Academy](https://academy.hackthebox.com/) - Structured modules, including SOC-focused job-role paths.

### Challenge-based blue team labs

- 🧪 🆓/💲 [CyberDefenders](https://cyberdefenders.org/) - Blue team CTF-style labs across DFIR, hunting, malware analysis, and network forensics.
- 🧪 💲 [Blue Team Labs Online](https://blueteamlabs.online/) - Investigation challenges (phishing, memory, network, SIEM) that mirror analyst tasks.
- 🧪 💲 [Cold Case Labs](https://coldcaselabs.com) - Wireshark and blue team scenarios focused on packet analysis and investigation skills.
- 🧪 🆓 [Kusto Detective Agency](https://detective.kusto.io/) - Puzzle game that teaches KQL.

### Free datasets and sample data

- 🧪 🆓 [Malware-Traffic-Analysis.net](https://www.malware-traffic-analysis.net/) - Real infection PCAPs and exercises by Brad Duncan. Excellent free Wireshark practice.
- 🧪 🆓 [Splunk BOTS](https://github.com/splunk/botsv3) - Boss of the SOC datasets for practicing SPL against realistic attacks.
- 🧪 🆓 [Security Datasets](https://github.com/OTRF/Security-Datasets) - Pre-recorded telemetry from simulated attacks.
- 🧪 🆓 [Digital Corpora](https://digitalcorpora.org/) - Forensic disk and memory images and scenarios.
- 🧪 🆓 [CFReDS (NIST)](https://cfreds.nist.gov/) - Reference forensic images and datasets.
- 🧪 🆓 [Volatility sample memory images](https://github.com/volatilityfoundation/volatility/wiki/Memory-Samples) - Memory images for practicing analysis.
- 🧪 🆓 [EVTX-ATTACK-SAMPLES](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES) - Windows event logs from attack techniques, mapped to ATT&CK.

### Getting the most from labs

- Write up every lab. Notes on what you saw, tried, and would change make you better and give you something to show employers.
- Redo easy labs with different tools. Solved a PCAP in Wireshark? Solve it again with Zeek and `tshark`.
- Map each investigation to ATT&CK techniques.

---

## Frameworks and knowledge bases

### Adversary and defense models

- 📖 🆓 [MITRE ATT&CK](https://attack.mitre.org/) - Standard knowledge base of adversary tactics, techniques, and procedures.
- 📖 🆓 [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) - Visualize detection coverage and annotate technique layers.
- 📖 🆓 [MITRE D3FEND](https://d3fend.mitre.org/) - Defensive countermeasures mapped to ATT&CK.
- 📖 🆓 [MITRE CAR](https://car.mitre.org/) - Repository of detection analytics.
- 📖 🆓 [MITRE Engage](https://engage.mitre.org/) - Adversary engagement and deception framework.
- 📖 🆓 [Lockheed Martin Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html) · [Diamond Model](https://www.activeresponse.org/wp-content/uploads/2013/07/diamond.pdf) · [Unified Kill Chain](https://www.unifiedkillchain.com/) - Intrusion analysis models.
- 📖 🆓 [Pyramid of Pain](https://www.sans.org/tools/pyramid-of-pain/) - Why detecting behavior beats blocking hashes.

### Standards and program guidance

- 📖 🆓 [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) - Computer Security Incident Handling Guide (a Rev. 3 aligned to CSF 2.0 may supersede it; check NIST).
- 📖 🆓 [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) - Govern, Identify, Protect, Detect, Respond, Recover.
- 📖 🆓 [CIS Controls](https://www.cisecurity.org/controls) - Prioritized, practical defensive controls.
- 📖 🆓 [OCSF](https://ocsf.io/) - Open schema for normalizing security data.
- 📖 🆓 [FIRST CSIRT Services Framework](https://www.first.org/standards/frameworks/csirts/) and [FIRST guides](https://www.first.org/resources/guides) - Building and running an incident response team.
- 📖 🆓 [MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center](https://www.mitre.org/news-insights/publication/11-strategies-world-class-cybersecurity-operations-center) - Free book on building a SOC.

### Attacker-abused tooling references

- 📖 🆓 [LOLBAS](https://lolbas-project.github.io/) · [GTFOBins](https://gtfobins.github.io/) · [LOLDrivers](https://www.loldrivers.io/) - Living-off-the-land binaries, scripts, and drivers. Essential for detection.

---

## Visibility: collecting and monitoring

You cannot detect what you cannot see. Start with telemetry, then pipe it somewhere searchable.

### SIEM and log analytics

- 🆓 [Security Onion](https://securityonionsolutions.com/) - Free Linux distribution for threat hunting, network security monitoring, and log management. Bundles Suricata, Zeek, Elastic, and more. A superb lab platform.
- 🆓 [Wazuh](https://wazuh.com/) - Open-source XDR/SIEM with agent monitoring, file integrity, vulnerability detection, and compliance checks.
- 🆓/💲 [Elastic Security](https://www.elastic.co/security) - Elastic Stack with prebuilt detection rules.
- 🆓/💲 [Splunk](https://www.splunk.com/) - Industry-standard SIEM. Free trial and developer licenses suit labs.
- 🆓 [Graylog](https://graylog.org/) - Log management with a free open edition.
- 🆓 [OpenSearch](https://opensearch.org/) - Open-source search and analytics, usable as a SIEM backend.
- 🆓 [Grafana Loki](https://grafana.com/oss/loki/) - Lightweight log aggregation.
- 🆓 [Logging Made Easy (LME)](https://www.cisa.gov/resources-tools/services/logging-made-easy) - CISA's free logging and protective monitoring for small organizations.
- 🆓 [HELK](https://github.com/Cyb3rWard0g/HELK) - Elastic-based hunting platform with Jupyter notebooks (less actively maintained; still useful for learning).
- 📖 [Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/) and [KQL reference](https://learn.microsoft.com/en-us/kusto/query/) - Cloud-native SIEM and its query language.

### Endpoint visibility

- 🆓 [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) - Logs process creation, network connections, and more. A must-have on Windows.
- 🆓 Sysmon configs: [SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config) · [sysmon-modular](https://github.com/olafhartong/sysmon-modular) - Well-known starting points.
- 🆓 [osquery](https://osquery.io/) - Query endpoints with SQL on Windows, macOS, and Linux.
- 🆓 [Velociraptor](https://docs.velociraptor.app/) - Endpoint visibility, hunting, and DFIR at scale using VQL. One of the most capable free tools here.
- 🆓 [Auditd](https://linux.die.net/man/8/auditd) + [Neo23x0 auditd rules](https://github.com/Neo23x0/auditd) - Linux audit framework and a solid ruleset.
- 🆓 [Falco](https://falco.org/) - Runtime threat detection for Linux hosts and containers.
- 🆓 [Tetragon](https://tetragon.io/) - eBPF-based runtime security observability.
- 🆓 [OSSEC](https://www.ossec.net/) - Classic host-based intrusion detection.
- 🆓 [Elastic Defend](https://www.elastic.co/guide/en/security/current/install-endpoint.html) - Endpoint protection within the Elastic Stack.
- 🆓 [Fail2ban](https://www.fail2ban.org/) - Bans IPs showing malicious behavior such as brute-forcing.

### Network security monitoring

- 🆓 [Zeek](https://zeek.org/) - Turns traffic into rich, searchable logs.
- 🆓 [Suricata](https://suricata.io/) - IDS/IPS and NSM engine. Rules: [Emerging Threats Open](https://rules.emergingthreats.net/).
- 🆓 [Snort](https://www.snort.org/) - Widely deployed IDS/IPS.
- 🆓 [Arkime](https://arkime.com/) - Large-scale full packet capture and indexed search.
- 🆓 [Stenographer](https://github.com/google/stenographer) - High-performance full-packet capture.
- 🆓 [RITA](https://github.com/activecm/rita) - Detects beaconing, DNS tunneling, and long connections from Zeek logs.
- 🆓 [Maltrail](https://github.com/stamparm/maltrail) - Malicious traffic detection using public blacklists and heuristics.
- 🆓 [JA4 fingerprinting](https://github.com/FoxIO-LLC/ja4) · [HASSH](https://github.com/salesforce/hassh) - TLS and SSH client fingerprints for identifying tooling.
- 🆓 [Respounder](https://github.com/codeexpress/respounder) - Detects the Responder LLMNR/NBT-NS poisoner.
- 🆓 [Tcpreplay](https://tcpreplay.appneta.com/) - Replay captured traffic against sensors for testing.

### Packet analysis tools

- 🆓 [Wireshark](https://www.wireshark.org/) with the [display filter reference](https://www.wireshark.org/docs/dfref/) - The standard packet analyzer.
- 🆓 [tshark](https://www.wireshark.org/docs/man-pages/tshark.html) · [tcpdump](https://www.tcpdump.org/) - Command-line capture and analysis.
- 🆓 [NetworkMiner](https://www.netresec.com/?page=NetworkMiner) - Extract files and artifacts from PCAPs.

---

## Detection engineering

### Rule formats and translation

- 📖 🆓 [Sigma](https://github.com/SigmaHQ/sigma) - Vendor-neutral detection rule format. Convert with [sigma-cli](https://github.com/SigmaHQ/sigma-cli) or [pySigma](https://github.com/SigmaHQ/pySigma).
- 🆓 [Uncoder.IO](https://uncoder.io/) - Translate detection rules between SIEM query languages.
- 🆓 [YARA](https://virustotal.github.io/yara/) - Pattern matching for files and memory. Community rules: [Yara-Rules](https://github.com/Yara-Rules/rules), [Neo23x0/signature-base](https://github.com/Neo23x0/signature-base).

### Rule libraries

- 🆓 [Splunk Security Content](https://github.com/splunk/security_content) - Tested detections and analytic stories.
- 🆓 [Elastic detection-rules](https://github.com/elastic/detection-rules) - Production rules with documentation.
- 🆓 [Microsoft Sentinel Content](https://github.com/Azure/Azure-Sentinel) - Detections, hunting queries, and workbooks.
- 🆓 [Google SecOps detection rules](https://github.com/chronicle/detection-rules) - YARA-L examples.

### Validation and coverage

- 🆓 [Atomic Red Team](https://atomicredteam.io/) - Small, ATT&CK-mapped tests that prove detections fire.
- 🆓 [DeTT&CT](https://github.com/rabobank-cdc/DeTTECT) - Map data source visibility and detection coverage to ATT&CK.
- 📖 [MITRE Top ATT&CK Techniques Calculator](https://top-attack-techniques.mitre-engenuity.org/) - Prioritize which techniques to cover first.

### Learning the discipline

- 📖 [Awesome Detection Engineering](https://github.com/infosecB/awesome-detection-engineering) · [Awesome Threat Detection](https://github.com/0x4D31/awesome-threat-detection) - Curated reading.
- 📖 [Detection Engineering Weekly](https://www.detectionengineering.net/) - Newsletter.
- 🎧 [Detection at Scale](https://www.detectionatscale.com/) - Interviews with practitioners.
- 📖 [Florian Roth's projects and talks](https://github.com/Neo23x0) - Practical lessons from a Sigma and YARA maintainer.

---

## Threat hunting

- 📖 [TaHiTI](https://www.betaalvereniging.nl/wp-content/uploads/TaHiTI-Threat-Hunting-Methodology.pdf) - Structured hunting methodology integrating threat intelligence.
- 📖 [Threat Hunter Playbook](https://threathunterplaybook.com/) - Hunt hypotheses with data and notebooks (OTRF).
- 📖 [ThreatHunting Project](https://www.threathunting.net/) - Techniques and hypothesis libraries.
- 🆓 [Velociraptor](https://docs.velociraptor.app/) - Hunt across endpoints with VQL.
- 🆓 [Hayabusa](https://github.com/Yamato-Security/hayabusa) - Fast Windows event log timelines and hunting.
- 🆓 [Chainsaw](https://github.com/WithSecureLabs/chainsaw) - Search Windows event logs and apply Sigma rules.
- 🆓 [DeepBlueCLI](https://github.com/sans-blue-team/DeepBlueCLI) - PowerShell module for hunting through event logs.
- 🆓 [APT-Hunter](https://github.com/ahmedkhlief/APT-Hunter) - Event log hunting tool.
- 🆓 [LogonTracer](https://github.com/JPCERTCC/LogonTracer) - Visualize Windows logons to spot lateral movement.
- 🆓 [Zeek + RITA](https://github.com/activecm/rita) - Network-level hunting for C2 beaconing.
- 🆓 [MSTICPy](https://github.com/microsoft/msticpy) - Python threat-hunting library for Jupyter notebooks.
- 🆓 [GRR Rapid Response](https://github.com/google/grr) - Remote live forensics framework.
- 🆓 [PowerForensics](https://github.com/Invoke-IR/PowerForensics) - Live disk forensic analysis with PowerShell.

---

## Threat intelligence and reputation

### Malware and file reputation

- 🆓 [VirusTotal](https://www.virustotal.com/) - Check files, hashes, URLs, and domains against dozens of engines and community context. Uploaded files can be seen by others, so never submit anything sensitive.
- 🆓 [MalwareBazaar](https://bazaar.abuse.ch/browse/) - Browse and search a large, community-fed repository of malware samples by hash, signature, tag, or file type. Handle samples only inside an isolated analysis VM.
- 🆓 [Hybrid Analysis](https://www.hybrid-analysis.com/) · [Triage](https://tria.ge/) · [Any.Run](https://any.run/) - Online sandboxes (submissions may be public).

### Indicators and feeds

- 🆓 [abuse.ch](https://abuse.ch/) - Free projects: [URLhaus](https://urlhaus.abuse.ch/), [ThreatFox](https://threatfox.abuse.ch/), [Feodo Tracker](https://feodotracker.abuse.ch/), [SSLBL](https://sslbl.abuse.ch/).
- 🆓 [AlienVault OTX](https://otx.alienvault.com/) - Community threat exchange with IOC pulses.
- 🆓 [AbuseIPDB](https://www.abuseipdb.com/) - Crowdsourced IP reputation.
- 🆓 [GreyNoise](https://www.greynoise.io/) - Separate internet background noise from targeted activity.
- 🆓 [Pulsedive](https://pulsedive.com/) - Free community threat intelligence.
- 🆓 [ESET Malware IOCs](https://github.com/eset/malware-ioc) · [Mandiant Rules](https://github.com/mandiant/Rules) - Public IOCs and rules from vendor research.

### Infrastructure and exposure

- 🆓 [Shodan](https://www.shodan.io/) · [Censys](https://search.censys.io/) - Internet-wide scanning search engines for pivoting.
- 🆓 [urlscan.io](https://urlscan.io/) - Scan URLs and analyze the pages they load.
- 🆓 [ThreatMiner](https://www.threatminer.org/) - Pivoting and passive DNS research (availability varies).

### Vulnerability intelligence

- 🆓 [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - Vulnerabilities exploited in the wild; patch these first.
- 🆓 [EPSS](https://www.first.org/epss/) - Probability that a vulnerability will be exploited.
- 🆓 [OSV](https://osv.dev/) - Open-source vulnerability database.
- 🆓 [AttackerKB](https://attackerkb.com/) - Crowdsourced vulnerability assessments.

### Platforms and profiles

- 🆓 [MISP](https://www.misp-project.org/) - Open-source threat intelligence sharing platform.
- 🆓 [OpenCTI](https://www.opencti.io/) - Structure and share CTI using STIX.
- 📖 [MITRE ATT&CK Groups](https://attack.mitre.org/groups/) - Adversary profiles with technique mappings.
- 📖 [Awesome Threat Intelligence](https://github.com/hslatman/awesome-threat-intelligence) - Curated CTI list.

---

## Incident response and DFIR

### Process and playbooks

- 📖 [NIST SP 800-61](https://csrc.nist.gov/pubs/sp/800/61/r2/final) - The baseline IR lifecycle.
- 📖 [PagerDuty Incident Response documentation](https://response.pagerduty.com/) - Free, battle-tested incident management process.
- 📖 [Counteractive IR plan template](https://github.com/counteractive/incident-response-plan-template) - Plan and playbook templates.
- 📖 [CISA Incident Response Playbooks](https://www.cisa.gov/sites/default/files/2024-08/Federal_Government_Cybersecurity_Incident_and_Vulnerability_Response_Playbooks_508C.pdf) - Government playbooks adaptable to any organization.

### Case management and SOAR

- 🆓 [DFIR-IRIS](https://dfir-iris.org/) - Collaborative platform for cases, assets, IOCs, and timelines.
- 🆓 [TheHive](https://github.com/TheHive-Project/TheHive) - Incident response platform. Check licensing: recent versions moved to a commercial model, while 4.x remains open source. Integrates with [Cortex](https://github.com/TheHive-Project/Cortex).
- 🆓 [Shuffle](https://shuffler.io/) - Open-source SOAR with a visual workflow builder.
- 🆓 [n8n](https://n8n.io/) - General workflow automation used for lightweight SOAR (check license terms).
- 🆓 [Fast Incident Response (FIR)](https://github.com/certsocietegenerale/FIR) - Lightweight incident tracking.
- A popular open-source DFIR stack: Velociraptor (collect) → Plaso/Timesketch (analyze) → DFIR-IRIS (track).

### Triage and evidence collection

- 🆓 [KAPE](https://www.kroll.com/en/services/cyber-risk/incident-response-litigation-support/kroll-artifact-parser-extractor-kape) - Targeted artifact collection and parsing for Windows (free for personal and internal use).
- 🆓 [Velociraptor](https://docs.velociraptor.app/) - Collect artifacts across your fleet.
- 🆓 [DFIR-ORC](https://dfir-orc.github.io/) - Windows artifact collection (ANSSI).
- 🆓 [CyLR](https://github.com/orlikoski/CyLR) - Lightweight live-response collector.
- 🆓 [Hoarder](https://github.com/muteb/Hoarder) - Collect high-value artifacts from Windows endpoints.
- 🆓 [UAC](https://github.com/tclahr/uac) - Live-response collection for Linux, macOS, and Unix-like systems.
- 🆓 [AutoMacTC](https://github.com/CrowdStrike/automactc) · [OSXCollector](https://github.com/Yelp/osxcollector) - macOS triage collection.
- 🆓 [FTK Imager](https://www.exterro.com/digital-forensics-software/ftk-imager) - Disk and memory acquisition.
- 🆓 [WinPmem](https://github.com/Velocidex/WinPmem) · [AVML](https://github.com/microsoft/avml) · [LiME](https://github.com/504ensicsLabs/LiME) - Memory acquisition for Windows and Linux.
- 🆓 [Microsoft Extractor Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) - Collect Microsoft 365 and Entra ID logs.
- 🆓 [Untitled Goose Tool](https://github.com/cisagov/untitledgoosetool) - Export Microsoft cloud artifacts for investigation.

### Disk, timeline, and artifact analysis

- 🆓 [Eric Zimmerman's Tools](https://ericzimmerman.github.io/) - The gold-standard free Windows forensics toolkit. Key tools: MFTECmd (MFT/USN), PECmd (Prefetch), AmcacheParser, LECmd (LNK), JLECmd (Jump Lists), RECmd and Registry Explorer, EvtxECmd, SQLECmd, and Timeline Explorer for reviewing the output.
- 🆓 [Autopsy / The Sleuth Kit](https://www.sleuthkit.org/autopsy/) - Open-source digital forensics platform for disk images: file system browsing, deleted file recovery, keyword search, timeline, and web/artifact modules.
- 🆓 [Plaso (log2timeline)](https://github.com/log2timeline/plaso) - Super-timelines from many artifact sources.
- 🆓 [Timesketch](https://timesketch.org/) - Collaborative forensic timeline analysis.
- 🆓 [RegRipper](https://github.com/keydet89/RegRipper3.0) - Windows registry analysis.
- 🆓 [SIFT Workstation](https://www.sans.org/tools/sift-workstation/) - SANS's free forensic Linux distribution.
- 🆓 [CAINE](https://www.caine-live.net/) - Forensic live distribution.
- 🆓 [Thor Lite](https://www.nextron-systems.com/thor-lite/) · [Loki](https://github.com/Neo23x0/Loki) - IOC and YARA scanners for triage.
- 🆓 [ForensicArtifacts](https://github.com/ForensicArtifacts/artifacts) - Machine-readable artifact definitions.
- 📖 [SANS DFIR Posters](https://www.sans.org/posters/?focus-area=digital-forensics) - Artifact reference posters.

### Memory forensics

- 🆓 [Volatility 3](https://github.com/volatilityfoundation/volatility3) - The leading memory forensics framework.
- 🆓 [MemProcFS](https://github.com/ufrisk/MemProcFS) - Mount memory as a virtual filesystem.
- 🆓 [Rekall](https://github.com/google/rekall) - Archived; historical reference only.
- 📖 [SANS Memory Forensics Cheat Sheet](https://www.sans.org/posters/memory-forensics-cheat-sheet/)

### Windows event log triage

- 🆓 [Hayabusa](https://github.com/Yamato-Security/hayabusa) · [Chainsaw](https://github.com/WithSecureLabs/chainsaw) · EvtxECmd (in [Zimmerman's Tools](https://ericzimmerman.github.io/)) - Fast evtx parsing and detection.
- 📖 [Windows Security Log Encyclopedia](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/) - What each Event ID means.
- 📖 [JPCERT Tool Analysis Result Sheet](https://jpcertcc.github.io/ToolAnalysisResultSheet/) - Which logs common attack tools leave behind.
- 📖 [Malware Archaeology Logging Cheat Sheets](https://www.malwarearchaeology.com/cheat-sheets) - What to enable and what to look for.

---

## Malware analysis

### Analysis environments

- 🆓 [FLARE-VM](https://github.com/mandiant/flare-vm) - Windows-based malware analysis distribution.
- 🆓 [REMnux](https://remnux.org/) - Linux toolkit for malware analysis.
- 🆓 [CAPE Sandbox](https://github.com/kevoreilly/CAPEv2) - Self-hosted sandbox with config extraction.
- 🆓 [Dangerzone](https://dangerzone.rocks/) - Convert untrusted documents to safe PDFs.

### Static and dynamic analysis

- 🆓 [Ghidra](https://ghidra-sre.org/) - Open-source reverse engineering suite.
- 🆓 [x64dbg](https://x64dbg.com/) - Windows debugger.
- 🆓 [capa](https://github.com/mandiant/capa) - Identify capabilities in executables.
- 🆓 [FLOSS](https://github.com/mandiant/flare-floss) - Extract obfuscated strings.
- 🆓 [Detect It Easy](https://github.com/horsicq/Detect-It-Easy) - Packer and compiler identification.
- 🆓 [PE-bear](https://github.com/hasherezade/pe-bear) · [PEStudio](https://www.winitor.com/) - Static PE analysis.
- 🆓 [oletools](https://github.com/decalage2/oletools) · [peepdf](https://github.com/jesparza/peepdf) - Malicious Office documents and PDFs.
- 🆓 [CyberChef](https://gchq.github.io/CyberChef/) - Decoding, deobfuscation, and data transformation.

### Samples and online analysis

- 🆓 [MalwareBazaar](https://bazaar.abuse.ch/browse/) - Source of real samples for practice. Isolated VM only.
- 🆓 [VirusTotal](https://www.virustotal.com/) - First-look reputation and behavior reports.
- 🆓 [Any.Run](https://any.run/) · [Hybrid Analysis](https://www.hybrid-analysis.com/) · [Triage](https://tria.ge/) - Online sandboxes.

### Learning

- 📖 [Practical Malware Analysis labs](https://practicalmalwareanalysis.com/labs/) - Companion labs for the classic book.
- 📖 [Malware Unicorn workshops](https://malwareunicorn.org/) - Free reverse engineering workshops.
- 🎥 [OALabs](https://www.youtube.com/@OALABS) - Malware analysis tutorials.

---

## Phishing and email security

- 🆓 [PhishTool](https://www.phishtool.com/) - Email analysis (free community edition).
- 🆓 [Google Admin Toolbox: Messageheader](https://toolbox.googleapps.com/apps/messageheader/) - Parse email headers.
- 🆓 [MXToolbox](https://mxtoolbox.com/) - DNS, SPF, DKIM, DMARC, and blacklist lookups.
- 🆓 [dmarcian DMARC Inspector](https://dmarcian.com/dmarc-inspector/) - Inspect DMARC records.
- 🆓 [mailspoof](https://github.com/serain/mailspoof) - Check SPF/DMARC for spoofing exposure.
- 🆓 [dnstwist](https://github.com/elceef/dnstwist) - Find lookalike and typosquatted domains.
- 🆓 [CertSpotter](https://github.com/SSLMate/certspotter) - Alert on certificates issued for your domains.
- 🆓 [phishing_catcher](https://github.com/x0rz/phishing_catcher) - Spot suspicious certificates through CT logs.
- 🆓 [PhishTank](https://phishtank.org/) · [OpenPhish](https://openphish.com/) - Phishing URL feeds.
- 🆓 [urlscan.io](https://urlscan.io/) - Safely inspect suspicious links.
- 🆓 [Gophish](https://getgophish.com/) - Phishing simulation for awareness training.

---

## Hardening and secure configuration

### Baselines and auditing (cross-platform)

- 🆓 [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) with [CIS-CAT Lite](https://www.cisecurity.org/cis-cat-lite) - Consensus hardening guides and assessment.
- 🆓 [DISA STIGs](https://public.cyber.mil/stigs/) - Baselines used across U.S. defense environments.
- 🆓 [OpenSCAP](https://www.open-scap.org/) - Compliance scanning against SCAP profiles.
- 🆓 [Chef InSpec](https://github.com/inspec/inspec) - Compliance as code.
- 🆓 [dev-sec.io](https://dev-sec.io/) - Hardening baselines (Ansible, Chef, Puppet, InSpec).
- 🆓 [Ansible Lockdown](https://ansiblelockdown.io/) - Roles for CIS and STIG hardening.

### Linux

- 🧪 💲 [Practice Linux](https://practicelinux.com) - Hands-on command-line practice. Comfort with permissions, services, logs, `grep`/`awk`, and systemd underpins nearly every Linux investigation and hardening task.
- 🆓 [Lynis](https://cisofy.com/lynis/) - Security auditing for Unix-like systems.
- 🆓 [ssh-audit](https://github.com/jtesta/ssh-audit) - Audit SSH configuration.
- 🆓 [AIDE](https://aide.github.io/) - File integrity monitoring.
- 🆓 [rkhunter](https://rkhunter.sourceforge.net/) · [chkrootkit](http://chkrootkit.org/) - Rootkit scanners.
- 🆓 [Firejail](https://github.com/netblue30/firejail) · [Bubblewrap](https://github.com/containers/bubblewrap) - Sandboxing.
- 📖 [Linux Hardening Guide (madaidans)](https://madaidans-insecurities.github.io/guides/linux-hardening.html) - Detailed desktop hardening discussion.

### Windows

- 🆓 [Microsoft Security Compliance Toolkit](https://www.microsoft.com/en-us/download/details.aspx?id=55319) - Official baselines and policy analyzers.
- 🆓 [HardeningKitty](https://github.com/scipag/HardeningKitty) - Audit and apply hardening settings (CIS and Microsoft baselines).
- 🆓 [Windows Secure Host Baseline](https://github.com/nsacyber/Windows-Secure-Host-Baseline) - NSA/CISA-aligned baseline resources.
- 🆓 [Hardentools](https://github.com/securitywithoutborders/hardentools) - Disable risky Windows features quickly.
- 🆓 [Attack Surface Reduction rules](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction) - Block common attacker behaviors.
- 🆓 [LAPS](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) - Unique managed local admin passwords.
- 🆓 [Sigcheck](https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck) - Verify signatures and audit the root certificate store.
- 🆓 [WMI Monitor](https://github.com/realparisi/WMI_Monitor) - Log WMI persistence activity.
- 🆓 [CobaltStrikeScan](https://github.com/Apr4h/CobaltStrikeScan) - Scan files and memory for Cobalt Strike beacons.
- 🆓 [Sandboxie-Plus](https://sandboxie-plus.com/) - Application sandboxing.

### Active Directory

- 🆓 [PingCastle](https://www.pingcastle.com/) - AD security assessment (free for self-assessment).
- 🆓 [Purple Knight](https://www.purple-knight.com/) - AD security posture assessment.
- 🆓 [BloodHound Community Edition](https://github.com/SpecterOps/BloodHound) - Map attack paths so defenders can remove them first.
- 🆓 [PlumHound](https://github.com/PlumHound/PlumHound) - Turn BloodHound data into repeatable reports.
- 🆓 [ADRecon](https://github.com/adrecon/ADRecon) - Extract and report on AD configuration.
- 🆓 [AD Control Paths](https://github.com/ANSSI-FR/AD-control-paths) - Visualize permission relationships.
- 🆓 [BadBlood](https://github.com/davidprowe/BadBlood) - Populate a test domain with realistic objects.
- 📖 [adsecurity.org](https://adsecurity.org/) - Deep AD attack and defense reference.
- 📖 [Microsoft: Best Practices for Securing Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory)

### macOS

- 🆓 [Objective-See tools](https://objective-see.org/tools.html) - LuLu, BlockBlock, KnockKnock, and more.
- 🆓 [Santa](https://github.com/northpolesec/santa) - Binary authorization.
- 🆓 [macOS Security Compliance Project](https://github.com/usnistgov/macos_security) - NIST-supported baselines.
- 📖 [macOS Security and Privacy Guide](https://github.com/drduh/macOS-Security-and-Privacy-Guide)

### Network perimeter and transport

- 🆓 [OPNsense](https://opnsense.org/) · [pfSense CE](https://www.pfsense.org/) · [IPFire](https://www.ipfire.org/) - Open-source firewalls. Great for lab segmentation.
- 🆓 [CrowdSec](https://www.crowdsec.net/) - Collaborative, behavior-based intrusion prevention.
- 🆓 [Pi-hole](https://pi-hole.net/) · [AdGuard Home](https://adguard.com/adguard-home.html) - DNS filtering and visibility.
- 🆓 [WireGuard](https://www.wireguard.com/) · [OpenVPN](https://openvpn.net/community/) - VPNs.
- 🆓 [Headscale](https://github.com/juanfont/headscale) · [Nebula](https://github.com/slackhq/nebula) · [Netbird](https://netbird.io/) · [OpenZiti](https://openziti.io/) - Self-hosted mesh and zero-trust networking.
- 🆓 [fwknop](https://www.cipherdyne.org/fwknop/) - Single Packet Authorization.
- 🆓 [Certbot](https://certbot.eff.org/) - Automated TLS certificates.
- 🆓 [testssl.sh](https://testssl.sh/) · [SSL Labs](https://www.ssllabs.com/ssltest/) - Test TLS configurations.
- 🆓 [Mozilla Observatory](https://developer.mozilla.org/en-US/observatory) - Web security header checks.
- 🆓 [MITMEngine](https://github.com/cloudflare/mitmengine) - Detect TLS interception server-side.
- 🆓 [Gatekeeper](https://github.com/AltraMayor/gatekeeper) - Open-source DDoS protection.

---

## Cloud, container, and supply chain security

### Posture and auditing

- 🆓 [Prowler](https://github.com/prowler-cloud/prowler) - Assessments for AWS, Azure, GCP, and Kubernetes.
- 🆓 [ScoutSuite](https://github.com/nccgroup/ScoutSuite) - Multi-cloud auditing.
- 🆓 [CloudSploit](https://github.com/aquasecurity/cloudsploit) - Posture scanning.
- 🆓 [Steampipe](https://steampipe.io/) - Query cloud APIs with SQL.
- 🆓 [Principal Mapper](https://github.com/nccgroup/PMapper) · [Aaia](https://github.com/rams3sh/Aaia) - Analyze AWS IAM.

### Containers and Kubernetes

- 🆓 [Trivy](https://trivy.dev/) - Vulnerability and misconfiguration scanner for containers, IaC, and code.
- 🆓 [Grype](https://github.com/anchore/grype) + [Syft](https://github.com/anchore/syft) - Vulnerability scanning and SBOMs.
- 🆓 [kube-bench](https://github.com/aquasecurity/kube-bench) · [kube-hunter](https://github.com/aquasecurity/kube-hunter) · [Kubescape](https://kubescape.io/) - Benchmarks and risk scanning.
- 🆓 [Kyverno](https://kyverno.io/) · [Open Policy Agent](https://www.openpolicyagent.org/) - Policy enforcement.
- 🆓 [Falco](https://falco.org/) - Runtime detection (see [Visibility](#visibility-collecting-and-monitoring)).
- 🆓 [kube-forensics](https://github.com/keikoproj/kube-forensics) - Dump pod state for offline analysis.
- 🆓 [gVisor](https://gvisor.dev/) · [Kata Containers](https://katacontainers.io/) - Stronger isolation.
- 📖 [Kubernetes Security Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)

### Infrastructure as code and secrets

- 🆓 [Checkov](https://www.checkov.io/) · [tfsec](https://github.com/aquasecurity/tfsec) · [Terrascan](https://runterrascan.io/) - IaC scanning.
- 🆓 [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) · [SOPS](https://github.com/getsops/sops) · [Vault](https://www.vaultproject.io/) - Secrets management.
- 🆓 [Gitleaks](https://github.com/gitleaks/gitleaks) · [TruffleHog](https://github.com/trufflesecurity/trufflehog) · [git-secrets](https://github.com/awslabs/git-secrets) - Find leaked credentials.

### Supply chain

- 🆓 [Dependency-Track](https://dependencytrack.org/) · [OSV-Scanner](https://github.com/google/osv-scanner) · [OpenSSF Scorecard](https://github.com/ossf/scorecard) - Software supply chain risk.

### Cloud logs and detection testing

- 📖 [Entra ID sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins) and AWS CloudTrail - Essential log sources to know and ingest.
- 🆓 [Stratus Red Team](https://stratus-red-team.cloud/) - Atomic Red Team for the cloud.
- 📖 [flaws.cloud](http://flaws.cloud/) · [flaws2.cloud](http://flaws2.cloud/) - Learn AWS misconfigurations hands-on (understanding the attack helps you defend).

---

## Deception

- 🆓 [Canarytokens](https://canarytokens.org/) - Free tripwires (documents, URLs, AWS keys) that alert when touched.
- 🆓 [OpenCanary](https://github.com/thinkst/opencanary) - Daemon that mimics services and alerts on interaction.
- 🆓 [T-Pot](https://github.com/telekom-security/tpotce) - All-in-one multi-honeypot platform.
- 🆓 [Cowrie](https://github.com/cowrie/cowrie) - SSH/Telnet honeypot that logs attacker sessions.
- 🆓 [Honeyd](https://github.com/DataSoft/Honeyd) · [Dionaea](https://github.com/DinoTools/dionaea) - Classic honeypots for services and malware collection.
- 🆓 [Kushtaka](https://kushtaka.org/) - Honeypot and honeytoken orchestrator for small teams.
- 🆓 [Endlessh](https://github.com/skeeto/endlessh) · [LaBrea](http://labrea.sourceforge.net/labrea-info.html) - Tarpits.
- 📖 [Awesome Honeypots](https://github.com/paralax/awesome-honeypots)

---

## Adversary emulation and purple teaming

Defenders improve when they can reproduce what they want to catch. Use these only in environments you own or have explicit permission to test.

- 🆓 [Atomic Red Team](https://atomicredteam.io/) · [Invoke-AtomicRedTeam](https://github.com/redcanaryco/invoke-atomicredteam) - ATT&CK technique tests and a PowerShell runner.
- 🆓 [MITRE Caldera](https://caldera.mitre.org/) - Automated adversary emulation.
- 🆓 [Stratus Red Team](https://stratus-red-team.cloud/) - Cloud technique emulation.
- 🆓 [Splunk Attack Range](https://github.com/splunk/attack_range) - Build a lab, simulate attacks, test detections.
- 🆓 [Purple Team Exercise Framework](https://github.com/scythe-io/purple-team-exercise-framework) - Structure for exercises.
- 🆓 [Vectr](https://vectr.io/) - Track and report purple team exercises.
- 🆓 [RedEye](https://github.com/cisagov/RedEye) - Visualize and report on red team operations.
- 🆓 [Network Flight Simulator](https://github.com/alphasoc/flightsim) - Generate malicious-looking traffic to test visibility.
- 🆓 [Infection Monkey](https://www.akamai.com/infectionmonkey) - Breach and attack simulation.
- 🆓 [DumpsterFire](https://github.com/TryCatchHCF/DumpsterFire) - Repeatable security events for drills.

---

## Build your home lab

A small lab is the fastest way to turn theory into skill.

**Minimal useful setup**

1. **Hypervisor:** [Proxmox VE](https://www.proxmox.com/), [VirtualBox](https://www.virtualbox.org/), VMware Workstation, or Hyper-V.
2. **Windows domain:** a domain controller plus one or two clients, using [evaluation ISOs](https://www.microsoft.com/en-us/evalcenter/).
3. **Telemetry:** Sysmon on endpoints, forwarded with the Wazuh agent, Elastic Agent, or Splunk Universal Forwarder.
4. **Detection stack:** [Security Onion](https://securityonionsolutions.com/), or Wazuh + Elastic.
5. **Network tap:** a span port or virtual switch mirror feeding Zeek and Suricata.
6. **Attack simulation:** Atomic Red Team or Caldera against lab hosts.
7. **Analysis VMs:** FLARE-VM, REMnux, and SIFT Workstation on an isolated network.

**Ready-made lab projects**

- 🆓 [Splunk Attack Range](https://github.com/splunk/attack_range) - Build, attack, detect, repeat.
- 🆓 [Game of Active Directory (GOAD)](https://github.com/Orange-Cyberdefense/GOAD) - Vulnerable AD lab; instrument it and practice detection.
- 🆓 [DetectionLab](https://github.com/clong/DetectionLab) - Archived; useful for reference.
- 🆓 [Community blue team lab builds](https://github.com/topics/blue-team-lab) - Browse lab designs.
- 📖 [Security Onion documentation](https://docs.securityonion.net/) - Thorough install and tuning guides.

**Safety:** keep malware and attack tooling on isolated, host-only or internal networks, snapshot before testing, and never run live samples on a machine connected to your real data.

---

## Certifications and exam prep

Certifications are optional but help with HR filters and structured learning. Demonstrated skills matter most.

### Foundational

- [CompTIA Security+](https://www.comptia.org/certifications/security) - Broad baseline, widely requested.
- [CompTIA CySA+](https://www.comptia.org/certifications/cybersecurity-analyst) - Analyst-focused defensive skills.
- [CompTIA Network+](https://www.comptia.org/certifications/network) - Networking foundation.
- [Microsoft SC-200](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst/) - Security Operations Analyst (Sentinel, Defender, KQL).
- [ISC2 CC](https://www.isc2.org/certifications/cc) - Entry-level Certified in Cybersecurity.

### Practical blue team

- [Blue Team Level 1 (BTL1)](https://securityblue.team/certifications/blue-team-level-1/) - Hands-on practical exam.
- [HTB CDSA](https://academy.hackthebox.com/preview/certifications/htb-certified-defensive-security-analyst) - Practical SOC analyst certification.
- [CyberDefenders CCD](https://cyberdefenders.org/certifications/) - Practical blue team exam.
- [TCM Security](https://certifications.tcm-sec.com/) - Check their current defensive offerings.
- [INE eCIR and eCTHPv2](https://ine.com/security) - Incident response and threat hunting.

### Advanced (GIAC / SANS)

- [GSEC](https://www.giac.org/certifications/security-essentials-gsec/) - Security essentials.
- [GCIH](https://www.giac.org/certifications/certified-incident-handler-gcih/) - Incident handler.
- [GCIA](https://www.giac.org/certifications/certified-intrusion-analyst-gcia/) - Intrusion analyst.
- [GCFE](https://www.giac.org/certifications/certified-forensic-examiner-gcfe/) · [GCFA](https://www.giac.org/certifications/certified-forensic-analyst-gcfa/) - Forensic examiner and analyst.
- [GNFA](https://www.giac.org/certifications/network-forensic-analyst-gnfa/) - Network forensics.
- [GMON](https://www.giac.org/certifications/continuous-monitoring-certification-gmon/) - Continuous monitoring and detection.
- [GREM](https://www.giac.org/certifications/reverse-engineering-malware-grem/) - Malware reverse engineering.
- [GCTI](https://www.giac.org/certifications/cyber-threat-intelligence-gcti/) - Cyber threat intelligence.

### Exam readiness

- 🧪 💲 [Practice PBQ](https://practicepbq.com) - Performance-based question practice. Exams such as Security+ and CySA+ include hands-on, simulation-style questions that differ from multiple-choice drills.
- 🆓 [Professor Messer](https://www.professormesser.com/) - Free video courses for CompTIA exams.
- 🆓 [CompTIA exam objectives](https://www.comptia.org/training/resources/exam-objectives) - Always study against the current objectives for your exam.
- 🆓 [Microsoft Learn](https://learn.microsoft.com/en-us/training/) - Free official paths for SC-200 and others.

---

## Reading and listening

### Write-ups and research (read regularly)

- 🆓 [The DFIR Report](https://thedfirreport.com/) - Detailed real-world intrusions with timelines, IOCs, and detection ideas. Probably the best free resource for learning how intrusions unfold.
- 🆓 [SANS Internet Storm Center](https://isc.sans.edu/) - Daily diaries and handler analysis.
- 🆓 Vendor research worth following: [Huntress](https://www.huntress.com/blog) · [Red Canary](https://redcanary.com/blog/) · [Elastic Security Labs](https://www.elastic.co/security-labs) · [Microsoft Security](https://www.microsoft.com/en-us/security/blog/) · [Unit 42](https://unit42.paloaltonetworks.com/) · [Google Threat Intelligence](https://cloud.google.com/blog/topics/threat-intelligence)
- 🆓 [Blue Team Notes](https://github.com/Purp1eW0lf/Blue-Team-Notes) - Practical command snippets for analysts (Windows and Linux).
- 🆓 [Krebs on Security](https://krebsonsecurity.com/) · [BleepingComputer](https://www.bleepingcomputer.com/) - Security news.

### Newsletters and podcasts

- 📖 [Detection Engineering Weekly](https://www.detectionengineering.net/)
- 📖 [This Week in 4n6](https://thisweekin4n6.com/) - DFIR news roundup.
- 📖 [tl;dr sec](https://tldrsec.com/) - Weekly security newsletter.
- 🎧 [Risky Business](https://risky.biz/) - Security news.
- 🎧 [Defensive Security Podcast](https://defensivesecurity.org/) - Weekly defender-focused discussion.
- 🎧 [Detection at Scale](https://www.detectionatscale.com/) - Detection practitioner interviews.

### Video

- 🎥 [13Cubed](https://www.youtube.com/@13Cubed) - Clear, concise DFIR and tooling walkthroughs.
- 🎥 [SANS Institute](https://www.youtube.com/@SANSInstitute) - Webcasts and conference talks.
- 🎥 [John Hammond](https://www.youtube.com/@_JohnHammond) - Malware analysis and threat walkthroughs.
- 🎥 [Black Hills Information Security](https://www.youtube.com/@BlackHillsInformationSecurity) - Webcasts and free training; many sessions are defender-relevant.
- 🎥 [DFIR Science](https://www.youtube.com/@DFIRScience) - Forensic tutorials.
- 🎥 [Hexordia](https://www.youtube.com/@Hexordia) - Mobile and digital forensics.
- 🎥 [CTF Walkthroughs](https://www.youtube.com/@CTFWalkthroughs) - TryHackMe walkthroughs.

### Books

**Core defense**

- *Blue Team Handbook: Incident Response Edition* - Don Murdoch
- *Blue Team Handbook: SOC, SIEM, and Threat Hunting Use Cases* - Don Murdoch
- *Blue Team Field Manual (BTFM)* - Alan White and Ben Clark
- *Applied Incident Response* - Steve Anson
- *The Practice of Network Security Monitoring* - Richard Bejtlich
- *Intelligence-Driven Incident Response* - Rebekah Brown and Scott Roberts
- *Crafting the InfoSec Playbook* - Jeff Bollinger, Brandon Enright, Matthew Valites
- *Practical Threat Detection Engineering* - Megan Roddie, Jason Deyalsingh, Gary J. Katz

**Forensics, networks, and malware**

- *Investigating Windows Systems* - Harlan Carvey
- *Windows Forensic Analysis Toolkit* - Harlan Carvey
- *The Art of Memory Forensics* - Michael Hale Ligh et al.
- *Practical Malware Analysis* - Michael Sikorski and Andrew Honig
- *Practical Packet Analysis* - Chris Sanders
- *Placing the Suspect Behind the Keyboard* - Brett Shavers

**Strategy and data**

- *Practical Threat Intelligence and Data-Driven Threat Hunting* - Valentina Palacín
- *Security Chaos Engineering* - Kelly Shortridge and Aaron Rinehart
- *Network Security Through Data Analysis* - Michael Collins

---

## Cheat sheets

- 📖 [SANS Posters and Cheat Sheets](https://www.sans.org/posters/) - Windows event logs, DFIR artifacts, memory forensics, Zeek, and more.
- 📖 [Malware Archaeology Cheat Sheets](https://www.malwarearchaeology.com/cheat-sheets) - Windows logging and hunting.
- 📖 [Windows Security Log Encyclopedia](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/) - Event ID lookup.
- 📖 [Wireshark display filter reference](https://www.wireshark.org/docs/dfref/) - Official reference.
- 📖 [Sigma specification](https://sigmahq.io/docs/) - Rule syntax.
- 📖 [Splunk SPL Quick Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Search-reference-quickref) · [KQL Quick Reference](https://learn.microsoft.com/en-us/kusto/query/kql-quick-reference) - Query languages.
- 📖 [ATT&CK Persistence tactic](https://attack.mitre.org/tactics/TA0003/) - Persistence techniques at a glance.
- 📖 [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) - Secure development and configuration.
- 📖 [Blue Team Notes](https://github.com/Purp1eW0lf/Blue-Team-Notes) - Command-line triage on Windows and Linux.
- 📖 [CyberChef](https://gchq.github.io/CyberChef/) - Browse example recipes for common decoding tasks.

---

## Related awesome lists

- [awesome-incident-response](https://github.com/meirwah/awesome-incident-response)
- [awesome-threat-detection](https://github.com/0x4D31/awesome-threat-detection)
- [awesome-detection-engineering](https://github.com/infosecB/awesome-detection-engineering)
- [awesome-threat-intelligence](https://github.com/hslatman/awesome-threat-intelligence)
- [awesome-soc](https://github.com/cyb3rxp/awesome-soc)
- [awesome-lists (SOC/DFIR/CTI)](https://github.com/mthcht/awesome-lists)
- [awesome-honeypots](https://github.com/paralax/awesome-honeypots)
- [awesome-malware-analysis](https://github.com/rshipp/awesome-malware-analysis)
- [awesome-forensics](https://github.com/cugu/awesome-forensics)
- [awesome-pcaptools](https://github.com/caesar0301/awesome-pcaptools)
- [awesome-sysadmin: monitoring](https://github.com/awesome-foss/awesome-sysadmin#monitoring)
- [awesome-devsecops](https://github.com/devsecops/awesome-devsecops)
- [awesome-pentest](https://github.com/enaqx/awesome-pentest) - For understanding offensive techniques.

---

## Contributing

Suggestions are welcome. A good entry is actively maintained, genuinely useful to defenders, and described in one clear sentence. Prefer primary sources (official docs, project pages, original research) over reposts, and flag anything that has become paid, archived, or abandoned. If you are affiliated with a project you are suggesting, please say so in the pull request.
