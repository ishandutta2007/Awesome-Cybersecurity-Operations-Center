# Awesome-Cybersecurity-Operations-Center

## Top Cybersecurity Operations Center (SOC) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on SIEM, XDR/EDR, SOAR Incident Response, CNAPP/CSPM Cloud Security, Vulnerability Management & Network Threat Detection*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Cybersecurity Operations Centers (SOC)**. These tools centralize real-time security telemetry across endpoints, cloud workloads, networks, and edge WAFs—enabling SOC analysts and incident responders to detect intrusions, hunt threats, automate SOAR playbooks, remediate vulnerabilities, and enforce zero-trust posture across hybrid infrastructure.



**Examples** include Cloudflare Cyber Security Center, Wiz, CrowdStrike Falcon, Palo Alto Prisma Cloud, SentinelOne, Microsoft Defender, Rapid7, Tenable, Splunk Enterprise Security, and Datadog Cloud Security (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for unified SIEM/XDR & endpoint detection (`Wazuh`, `Velociraptor`, `OSSEC`, `osquery`), SOAR & incident case management (`TheHive & Cortex`, `Shuffle`, `DFIR-IRIS`), cloud security posture & runtime defense (`Falco`, `Prowler`, `Kubescape`, `Trivy`), vulnerability scanning (`OpenVAS / Greenbone`, `Nuclei`), and network IDS/IPS & WAF (`Suricata`, `Zeek`, `CrowdSec`, `SafeLine`) — ideal for SOC analysts, blue teams, and security engineers building sovereign, end-to-end defensive stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Microsoft Defender XDR & Microsoft Sentinel](https://microsoft.com)** | Unified cloud SIEM and XDR suite correlating endpoint, identity, email, and multi-cloud telemetry with Security Copilot automated investigation workflows. | Sentinel: $4.30/GB pay-as-you-go (or $161.25/day for 50 GB/day commitment); Defender XDR bundled in M365 E5 ($57/user/mo). | 31-day free trial for Sentinel (first 10 GB/day waived, max 20 workspaces/tenant); 30-day free trial for M365 E5/Defender. | $214B+ FY26 Microsoft Cloud revenue |
| **[Splunk Enterprise Security (Cisco)](https://splunk.com)** | Industry-standard enterprise SIEM and SOAR platform powered by SPL analytics, risk-based alerting (RBA), and thousands of security technology add-ons. | Core Splunk starts ~$2,000+/GB/day/yr (5–9 GB/day) plus ES add-on (roughly 2x core cost). | 14-day free trial for Splunk Cloud; 60-day free trial for self-hosted Splunk Enterprise (ES trial via sales). | $53B–$57B/yr Cisco revenue (Splunk acquired for $28B; ~$4B/yr) |
| **[Palo Alto Networks (Prisma Cloud & Cortex XSIAM)](https://paloaltonetworks.com)** | Enterprise autonomous SOC and CNAPP suite combining AI-driven SIEM/SOAR automation (`Cortex XSIAM`) with full-lifecycle code-to-cloud security (`Prisma Cloud`). | Prisma Cloud: ~$25,000+/yr (credit-based); Cortex XSIAM: enterprise quote per GB/day or endpoint. | No self-serve free tier; guided Proof of Concept (PoC) evaluations (typically 14–30 days) via sales. | $11.48B FY26 revenue |
| **[CrowdStrike Falcon](https://crowdstrike.com)** | Cloud-native XDR, EDR, and Next-Gen SIEM platform unifying lightweight endpoint sensors, identity threat detection, cloud security, and managed threat hunting (`Falcon OverWatch`). | Falcon Go: $7.99/device/mo ($59.99/device/yr); Falcon Pro: $14.99/device/mo; Falcon Enterprise: $19.99/device/mo. | 15-day free trial (core modules: NGAV, Device Control, Mobile; no credit card required). | $4.81B FY26 revenue |
| **[Datadog Cloud Security](https://datadoghq.com)** | Unified observability and security operations suite combining Cloud SIEM, eBPF Workload Security, CSPM, and Application Vulnerability Management in one platform. | Cloud SIEM: $5.00 per 1M analyzed events (annual) + $0.10/GB log ingestion + $15/host/mo (Infra Pro). | 14-day free trial (full access to Cloud SIEM, CSPM, and Infrastructure; no credit card required). | ~$4.51B FY26E revenue (~$40B+ market cap) |
| **[Cloudflare Cyber Security Center (Cloudflare One & WAF)](https://cloudflare.com)** | Global edge security operations console uniting DDoS mitigation, Web Application Firewall (WAF), Zero Trust Network Access (ZTNA), and real-time bot/threat analytics. | WAF Pro: $20/mo/domain; Cloudflare One: $7/user/mo (pay-as-you-go). | Free forever: WAF ($0/mo, 5 custom rules, 1 rate-limit rule); Cloudflare One ($0/mo up to 50 users, 24h log retention, 150k DNS queries/seat/mo). | ~$2.5B+ FY26 TTM revenue ($2.17B FY25) |
| **[Tenable One](https://tenable.com)** | Exposure management and vulnerability intelligence platform unifying Nessus scanning, cloud security posture, Active Directory security, and cyber risk quantification. | Core VM starts ~$37/asset/yr (~$3,700/yr for 100 assets); Tenable One suites start ~$25,000+/yr. | 30-day free trial for cloud-based Vulnerability Management / Web App Scanning. | ~$1.06B TTM revenue (~$5B market cap) |
| **[Wiz](https://wiz.io)** | Cloud-Native Application Protection Platform (CNAPP) providing agentless multi-cloud visibility, attack-path graph analysis, vulnerability prioritization, and eBPF runtime defense. | Entry-level plans start ~$24,000–$25,000/yr (typically ~100 cloud workloads). | 14-day free trial (full agentless deployment and risk-graph access via sales/cloud marketplace). | >$1.0B ARR (acquired by Alphabet for ~$29.5B–$32B in 2026) |
| **[SentinelOne Singularity](https://sentinelone.com)** | Autonomous AI-powered XDR and SIEM platform delivering real-time endpoint, cloud workload, and identity protection with automated rollback remediation. | Singularity Complete: $179.99/endpoint/yr (5–100 workstations); Commercial: $229.99/endpoint/yr. | No self-serve free tier; 14-to-30-day PoC evaluation trials available via sales or MSSP partners. | $1.00B FY26 revenue |
| **[Rapid7 InsightIDR & InsightVM](https://rapid7.com)** | Cloud SIEM, XDR, and vulnerability risk management suite built for streamlined SOC threat detection, user behavior analytics (UEBA), and automated response. | InsightVM: ~$1.62–$1.93/asset/mo (500-asset min, ~$9,720/yr); InsightIDR: ~$5.89/asset/mo (500-asset min). | 14-to-30-day free trial for InsightVM and InsightIDR (via registration/sales). | ~$842M FY26E revenue ($860M FY25) |



## Open-Source GitHub Projects



- **[Wazuh](https://github.com)**  

  Leading unified open-source XDR and SIEM platform providing endpoint/cloud agent telemetry, file integrity monitoring (FIM), vulnerability detection, compliance auditing, and active response.



- **[TheHive](https://github.com)** & **[Cortex](https://github.com)**  

  Scalable open-source Security Incident Response Platform (SIRP) paired with Cortex's observable enrichment engine for collaborative SOC case management and triage.



- **[Shuffle SOAR](https://github.com)**  

  Open-source Security Orchestration, Automation, and Response (SOAR) platform featuring a visual workflow builder to automate SOC alert triage, enrichment, and containment.



- **[Velociraptor](https://github.com)**  

  Advanced open-source digital forensics and incident response (DFIR) endpoint monitoring framework allowing SOC teams to hunt across thousands of hosts using VQL queries.



- **[Falco](https://github.com)**  

  CNCF-graduated cloud-native runtime security engine inspecting Linux kernel syscalls via eBPF to detect container escapes, privilege escalations, and anomalous behavior in real time.



- **[Suricata](https://github.com)** & **[Zeek](https://github.com)**  

  High-performance open-source network Intrusion Detection/Prevention Systems (IDS/IPS) and deep network security monitors extracting rich protocol logs and threat alerts.



- **[OpenVAS / Greenbone Vulnerability Management](https://github.com)**  

  Comprehensive open-source vulnerability scanning and exposure management engine (open-source Tenable Nessus alternative) backed by continuously updated NVT feeds.



- **[Prowler](https://github.com)**  

  Leading open-source Cloud Security Posture Management (CSPM) tool auditing AWS, Azure, GCP, and Kubernetes against CIS, NIST, ISO 27001, PCI-DSS, and SOC 2 benchmarks.



- **[Trivy](https://github.com)**  

  All-in-one open-source security scanner detecting CVEs, misconfigurations, secrets, and SBOM risks across container images, filesystems, Git repos, and Kubernetes clusters.



- **[Nuclei (ProjectDiscovery)](https://github.com)**  

  Fast, YAML-template vulnerability and attack-surface scanner enabling SOC and red/blue teams to verify exposed CVEs and misconfigurations across external assets.



- **[CrowdSec](https://github.com)**  

  Collaborative, open-source behavioral IPS and WAF engine analyzing logs to block malicious IPs in real time while sharing crowdsourced threat intelligence across peers.



- **[SafeLine WAF (Chaitin)](https://github.com)**  

  Self-hosted, semantic-analysis Web Application Firewall (open-source Cloudflare WAF alternative) protecting web apps and APIs against SQLi, XSS, zero-days, and bot abuse.



- **[DFIR-IRIS](https://github.com)**  

  Collaborative open-source incident response platform built by DFIR analysts to track timelines, IOCs, compromised assets, and investigation tasks during active breaches.



- **[Graylog](https://github.com)** & **[OpenSearch Security Analytics](https://github.com)**  

  Scalable open-source log management and SIEM analytics engines featuring native Sigma detection rule support, correlation engines, and alerting pipelines.



- **[OpenCTI (Filigran)](https://github.com)** & **[MISP](https://github.com)**  

  Foundational open-source Threat Intelligence Platforms (TIP) structuring STIX 2.1 indicators, MITRE ATT&CK TTPs, and automated IOC feeds for SOC tools.



- **[Kubescape](https://github.com)**  

  CNCF-incubating Kubernetes security platform delivering NSA/MITRE hardening posture scans, RBAC attack-path visualization, and eBPF runtime relevancy filtering.



- **[osquery](https://github.com)** & **[Fleet](https://github.com)**  

  SQL-powered operating system instrumentation framework paired with Fleet's open-source device management and live-query server for cross-platform endpoint visibility.



- **[Sigma Rules (SigmaHQ)](https://github.com)**  

  Generic, vendor-agnostic open signature format enabling SOC teams to write detection rules once and transpile them across Wazuh, OpenSearch, Splunk, and Elastic.



### Additional Strong Open-Source Options



- **[BloodHound](https://github.com)** for graph-based Active Directory and Azure/Entra ID privilege-escalation attack-path analysis.

- **[YARA](https://github.com)** and **[CAPEv2 Sandbox](https://github.com)** for automated malware classification and dynamic behavioral detonation inside SOC triage workflows.

- **[Grafana](https://github.com)** + **[Grafana Loki](https://github.com)** for high-scale, low-cost security log retention and SOC operational metric dashboards.

- **[Authentik](https://github.com)** and **[Keycloak](https://github.com)** for enforcing Zero Trust SSO, MFA, and identity governance across internal applications.

- Many community **CERT-In / CISA KEV** automated alerting scripts for prioritizing actively exploited vulnerabilities in SOC patching queues.
