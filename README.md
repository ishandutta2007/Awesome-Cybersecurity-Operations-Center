<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cybersecurity Operations Center Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%44-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cybersecurity-Operations-Center/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cybersecurity-Operations-Center?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cybersecurity-Operations-Center/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Cybersecurity-Operations-Center?style=flat-square&color=blue" alt="Last Commit" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cybersecurity-Operations-Center/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Cybersecurity Operations Center (SOC)

> **The definitive curated directory of SaaS Security Platforms & Open-Source SOC Tools for SIEM, XDR/EDR, SOAR Incident Response, CNAPP/CSPM Cloud Security, Vulnerability Management, Threat Intelligence & Network Threat Detection (NDR/WAF).**

**Last updated: December 2026**

This repository tracks notable **enterprise SaaS platforms** and **open-source GitHub projects** for **Cybersecurity Operations Centers (SOC)**, **Blue Teams**, and **SecOps Engineers**. These tools centralize real-time security telemetry across endpoints, cloud workloads, Kubernetes, identities, networks, and edge WAFs—enabling SOC analysts and incident responders to detect intrusions, hunt threats, automate SOAR playbooks, remediate CVEs, and enforce Zero Trust posture across hybrid infrastructure.

**Keywords:** `Cybersecurity Operations Center`, `SOC Tools`, `SIEM`, `XDR`, `EDR`, `SOAR`, `CNAPP`, `CSPM`, `Threat Hunting`, `Incident Response`, `DFIR`, `Blue Team`, `Open Source Security`, `Wazuh`, `Trivy`, `CrowdStrike`, `Wiz`, `Microsoft Sentinel`.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites or repositories.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Cybersecurity Operations Center (SOC) & Security Operations** market (spanning SIEM, XDR/EDR, SOAR, and CNAPP) is estimated at **$45B–$55B+ in 2026**, growing at **12%–15% CAGR** as enterprises consolidate telemetry and adopt AI-driven autonomous triage.

The sector is **moderately concentrated at the top yet functionally fragmented**—hyperscalers and platform giants (Microsoft, Cisco/Splunk, Palo Alto Networks, CrowdStrike, Alphabet/Wiz) capture a large share of enterprise spend through bundled suites, while specialized SaaS vendors and vibrant open-source ecosystems (Wazuh, Trivy, Nuclei, Falco) thrive in cloud-native, sovereign, and cost-sensitive deployments.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Trivy](https://github.com/aquasecurity/trivy)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  All-in-one open-source security scanner detecting CVEs, misconfigurations, secrets, and SBOM risks across container images, filesystems, Git repos, and Kubernetes clusters.

- **[Nuclei (ProjectDiscovery)](https://github.com/projectdiscovery/nuclei)** [![GitHub_Stars](https://img.shields.io/github/stars/projectdiscovery/nuclei?style=social&color=white)](https://github.com/projectdiscovery/nuclei/stargazers)  
  Fast, YAML-template vulnerability and attack-surface scanner enabling SOC and red/blue teams to verify exposed CVEs and misconfigurations across external assets.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, cost-effective log aggregation system inspired by Prometheus, widely paired with Grafana for high-scale SOC log retention and operational dashboards.

- **[osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation framework exposing endpoint telemetry (processes, sockets, kernel modules, files) as relational tables for threat hunting.

- **[SafeLine WAF (Chaitin)](https://github.com/chaitin/SafeLine)** [![GitHub_Stars](https://img.shields.io/github/stars/chaitin/SafeLine?style=social&color=white)](https://github.com/chaitin/SafeLine/stargazers)  
  Self-hosted, semantic-analysis Web Application Firewall (open-source Cloudflare WAF alternative) protecting web apps and APIs against SQLi, XSS, zero-days, and bot abuse.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Leading unified open-source XDR and SIEM platform providing endpoint/cloud agent telemetry, file integrity monitoring (FIM), vulnerability detection, compliance auditing, and active response.

- **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Collaborative, open-source behavioral IPS and WAF engine analyzing logs to block malicious IPs in real time while sharing crowdsourced threat intelligence across peers.

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Leading open-source Cloud Security Posture Management (CSPM) tool auditing AWS, Azure, GCP, and Kubernetes against CIS, NIST, ISO 27001, PCI-DSS, and SOC 2 benchmarks.

- **[Kubescape](https://github.com/kubescape/kubescape)** [![GitHub_Stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers)  
  CNCF-incubating Kubernetes security platform delivering NSA/MITRE hardening posture scans, RBAC attack-path visualization, and eBPF runtime relevancy filtering.

- **[Sigma Rules (SigmaHQ)](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic, vendor-agnostic open signature format enabling SOC teams to write detection rules once and transpile them across Wazuh, OpenSearch, Splunk, and Elastic.

- **[OpenCTI (Filigran)](https://github.com/OpenCTI-Platform/opencti)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers)  
  Foundational open-source Threat Intelligence Platform (TIP) structuring STIX 2.1 indicators, MITRE ATT&CK TTPs, and automated IOC feeds for SOC tools.

- **[YARA](https://github.com/VirusTotal/yara)** [![GitHub_Stars](https://img.shields.io/github/stars/VirusTotal/yara?style=social&color=white)](https://github.com/VirusTotal/yara/stargazers)  
  The pattern-matching Swiss Army knife for malware researchers and SOC analysts to identify, classify, and hunt malware families across files and memory.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF-graduated cloud-native runtime security engine inspecting Linux kernel syscalls via eBPF to detect container escapes, privilege escalations, and anomalous behavior in real time.

- **[Zeek](https://github.com/zeek/zeek)** [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers)  
  Powerful passive open-source network traffic analyzer turning raw packet streams into rich, structured protocol logs for deep SOC threat hunting.

- **[Graylog](https://github.com/Graylog2/graylog2-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Scalable open-source log management and SIEM platform offering centralized log collection, parsing pipelines, alerting, and investigation dashboards.

- **[Fleet](https://github.com/fleetdm/fleet)** [![GitHub_Stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  Open-source device management and live-query server built on osquery for cross-platform endpoint visibility, vulnerability tracking, and policy enforcement.

- **[Suricata](https://github.com/OISF/suricata)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance, multi-threaded open-source network Intrusion Detection/Prevention System (IDS/IPS) and Network Security Monitoring (NSM) engine.

- **[MISP](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Open-source Threat Intelligence Sharing Platform for collecting, storing, correlating, and distributing IOCs, threat actor data, and cybersecurity indicators.

- **[OSSEC](https://github.com/ossec/ossec-hids)** [![GitHub_Stars](https://img.shields.io/github/stars/ossec/ossec-hids?style=social&color=white)](https://github.com/ossec/ossec-hids/stargazers)  
  Battle-tested open-source Host-based Intrusion Detection System (HIDS) performing log analysis, integrity checking, rootkit detection, and active response.

- **[Security Onion](https://github.com/Security-Onion-Solutions/securityonion)** [![GitHub_Stars](https://img.shields.io/github/stars/Security-Onion-Solutions/securityonion?style=social&color=white)](https://github.com/Security-Onion-Solutions/securityonion/stargazers)  
  Free and open-source Linux distribution for threat hunting, enterprise security monitoring, and log management—integrating Suricata, Zeek, Wazuh, and Kibana/Elastic.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source digital forensics and incident response (DFIR) endpoint monitoring framework allowing SOC teams to hunt across thousands of hosts using VQL queries.

- **[TheHive](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable open-source Security Incident Response Platform (SIRP) designed for collaborative SOC case management, alert triage, and observable enrichment.

- **[BloodHound](https://github.com/SpecterOps/BloodHound)** [![GitHub_Stars](https://img.shields.io/github/stars/SpecterOps/BloodHound?style=social&color=white)](https://github.com/SpecterOps/BloodHound/stargazers)  
  Graph-based Active Directory and Azure/Entra ID privilege-escalation attack-path analysis tool used by both red and blue teams to harden identity perimeters.

- **[Shuffle SOAR](https://github.com/Shuffle/Shuffle)** [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  Open-source Security Orchestration, Automation, and Response (SOAR) platform featuring a visual workflow builder to automate SOC alert triage, enrichment, and containment.

- **[DFIR-IRIS](https://github.com/dfir-iris/iris-web)** [![GitHub_Stars](https://img.shields.io/github/stars/dfir-iris/iris-web?style=social&color=white)](https://github.com/dfir-iris/iris-web/stargazers)  
  Collaborative open-source incident response platform built by DFIR analysts to track timelines, IOCs, compromised assets, and investigation tasks during active breaches.

- **[OpenVAS / Greenbone Vulnerability Management](https://github.com/greenbone/gvmd)** [![GitHub_Stars](https://img.shields.io/github/stars/greenbone/gvmd?style=social&color=white)](https://github.com/greenbone/gvmd/stargazers)  
  Comprehensive open-source vulnerability scanning and exposure management engine (open-source Tenable Nessus alternative) backed by continuously updated NVT feeds.

- **[OpenSearch Security Analytics](https://github.com/opensearch-project/security-analytics)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/security-analytics?style=social&color=white)](https://github.com/opensearch-project/security-analytics/stargazers)  
  Open-source SIEM analytics plugin for OpenSearch featuring native Sigma detection rule support, correlation engines, and automated alerting pipelines.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cybersecurity-Operations-Center&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cybersecurity-Operations-Center&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cybersecurity Operations Center**! 🙏

If you found this curated list helpful for your SOC, Blue Team, or security engineering work:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own SOC stack
- 📢 **Share** it with your security community

You can also support ongoing maintenance and curation by sponsoring on GitHub:  
☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
