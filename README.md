![Awesome Audit & Compliance Logging](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Audit & Compliance Logging

> **Top Open-Source & Enterprise Audit Compliance Logging, Immutable Audit Trails, GRC Automation, and SIEM Tools** 🌟 *Star this repo if you find it useful!* 🌟

A curated, SEO-indexed directory of the best **open-source audit & compliance logging software**, **tamper-evident & cryptographically verifiable audit trail databases** (`immudb` / `Trillian` alternatives), **Governance, Risk, and Compliance (GRC) automation platforms** (`Vanta` / `Drata` / `AuditBoard` alternatives), **SIEM & centralized compliance log collectors** (`Splunk` / `Sumo Logic` alternatives), **host, Kubernetes, and database audit daemons**, and **commercial SaaS audit & compliance platforms** for **SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS, and NIST** readiness.

---

## 📑 Contents

- [🚀 Open-Source Software](#-open-source-software)
  - [🏛️ Governance, Risk & Compliance (GRC) & Audit Automation Platforms](#️-governance-risk--compliance-grc--audit-automation-platforms)
  - [🔐 Tamper-Evident, Immutable & Cryptographic Audit Trail Databases](#-tamper-evident-immutable--cryptographic-audit-trail-databases)
  - [📊 SIEM, Centralized Security Log Management & Compliance Retention](#-siem-centralized-security-log-management--compliance-retention)
  - [🖥️ System, Kubernetes, Database & Application Audit Trail Engines](#️-system-kubernetes-database--application-audit-trail-engines)
  - [🔄 Log Collectors, Pipelines & PII Redaction / Compliance Routing](#-log-collectors-pipelines--pii-redaction--compliance-routing)
  - [☁️ Continuous Cloud Compliance & Policy-as-Code Auditing](#️-continuous-cloud-compliance--policy-as-code-auditing)
- [💼 SaaS / Hosted Platforms](#-saas--hosted-platforms)
  - [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🚀 Open-Source Software

### 🏛️ Governance, Risk & Compliance (GRC) & Audit Automation Platforms

* [CISO Assistant](https://intuitem.com) [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers) - Leading open-source GRC (Governance, Risk, and Compliance) platform supporting SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS, NIST CSF, and continuous audit evidence tracking.
* [Comply (StrongDM)](https://github.com/strongdm/comply) [![GitHub_Stars](https://img.shields.io/github/stars/strongdm/comply?style=social&color=white)](https://github.com/strongdm/comply/stargazers) - Open-source policy-as-code compliance automation framework generating SOC 2 and ISO 27001 audit documentation and ticketing workflows from Markdown.
* [OSCAL (NIST Open Security Controls Assessment Language)](https://nist.gov) [![GitHub_Stars](https://img.shields.io/github/stars/usnistgov/OSCAL?style=social&color=white)](https://github.com/usnistgov/OSCAL/stargazers) - Open-source machine-readable standard by NIST for automating security control assessments, audit plans, and compliance artifacts.
* [OpenControl](https://github.com/opencontrol/compliance-masonry) [![GitHub_Stars](https://img.shields.io/github/stars/opencontrol/compliance-masonry?style=social&color=white)](https://github.com/opencontrol/compliance-masonry/stargazers) - Open-source compliance-as-code schema and CLI toolkit for assembling auditable control documentation across cloud systems.
* [Eramba (Community Edition)](https://eramba.org) - Mature open-source enterprise GRC web application covering compliance management, internal audits, risk registers, policy reviews, and third-party risk.

### 🔐 Tamper-Evident, Immutable & Cryptographic Audit Trail Databases

* [immudb](https://immudb.io) [![GitHub_Stars](https://img.shields.io/github/stars/codenotary/immudb?style=social&color=white)](https://github.com/codenotary/immudb/stargazers) - Open-source, lightweight, high-speed immutable database with built-in cryptographic verification (Merkle trees) engineered specifically for tamper-proof audit trails and compliance logs.
* [Trillian (Google)](https://transparency.dev) [![GitHub_Stars](https://img.shields.io/github/stars/google/trillian?style=social&color=white)](https://github.com/google/trillian/stargazers) - Open-source transparent, highly scalable, and cryptographically verifiable append-only data store backing Certificate Transparency and tamper-evident audit logs.
* [Rekor (Sigstore)](https://sigstore.dev) [![GitHub_Stars](https://img.shields.io/github/stars/sigstore/rekor?style=social&color=white)](https://github.com/sigstore/rekor/stargazers) - Open-source immutable, tamper-resistant ledger for storing cryptographic metadata and supply-chain audit attestations.
* [Bemi](https://bemi.io) [![GitHub_Stars](https://img.shields.io/github/stars/BemiHQ/bemi?style=social&color=white)](https://github.com/BemiHQ/bemi/stargazers) - Open-source automatic database audit trail tracker for PostgreSQL that captures row-level changes alongside application-level user context.

### 📊 SIEM, Centralized Security Log Management & Compliance Retention

* [SigNoz](https://signoz.io) [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) - Open-source OpenTelemetry observability platform built on ClickHouse for unified audit logs, traces, and metrics with configurable retention rules.
* [Grafana Loki](https://grafana.com/oss/loki/) [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers) - Horizontally scalable, multi-tenant open-source log aggregation system inspired by Prometheus for cost-effective long-term compliance log retention.
* [Wazuh](https://wazuh.com) [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers) - Unified open-source XDR and SIEM platform providing log data analysis, file integrity monitoring (FIM), intrusion detection, and PCI-DSS/HIPAA/GDPR compliance dashboards.
* [OpenSearch](https://opensearch.org) [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers) - Community-driven open-source search and log analytics suite featuring Security Analytics, ISM index retention policies, and immutable audit logging.
* [Graylog Open](https://graylog.org) [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers) - Centralized open-source log management platform engineered for high-volume compliance log ingestion, archiving, search, and alerting.

### 🖥️ System, Kubernetes, Database & Application Audit Trail Engines

* [osquery (Linux Foundation)](https://osquery.io) [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers) - Open-source SQL-powered operating system instrumentation, monitoring, and compliance auditing framework for Linux, macOS, and Windows fleets.
* [Teleport](https://goteleport.com) [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers) - Open-source identity-native infrastructure access platform recording full SSH, Kubernetes, database, and web session audit logs.
* [Falco (CNCF)](https://falco.org) [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers) - Cloud-native runtime security and audit engine using eBPF to detect and log anomalous container, host, and Kubernetes API audit events in real time.
* [KubeArmor (CNCF)](https://kubearmor.io) [![GitHub_Stars](https://img.shields.io/github/stars/kubearmor/KubeArmor?style=social&color=white)](https://github.com/kubearmor/KubeArmor/stargazers) - Cloud-native runtime security enforcement system that restricts and audits pod/container behavior at the Linux kernel level using eBPF and LSMs.
* [pgAudit](https://pgaudit.org) [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers) - Open-source PostgreSQL Audit Extension providing detailed session and object audit logging required for government, financial, and ISO/SOC2 certifications.
* [Linux Audit Framework (`auditd`)](https://github.com/linux-audit/audit-userspace) [![GitHub_Stars](https://img.shields.io/github/stars/linux-audit/audit-userspace?style=social&color=white)](https://github.com/linux-audit/audit-userspace/stargazers) - Native Linux kernel auditing subsystem recording system calls, file access, privilege escalations, and user authentication events for regulatory compliance.
* [Retraced (BoxyHQ)](https://boxyhq.com) - Open-source enterprise-ready audit logging service allowing SaaS developers to ingest, search, and export tamper-evident customer audit trails.

### 🔄 Log Collectors, Pipelines & PII Redaction / Compliance Routing

* [Vector (Datadog)](https://vector.dev) [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) - High-performance, memory-safe open-source observability data pipeline written in Rust for collecting, transforming, redacting PII, and routing audit logs to WORM storage.
* [Microsoft Presidio](https://microsoft.github.io/presidio/) [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers) - Open-source context-aware PII detection and anonymization SDK used to scrub sensitive personal data from application audit logs for GDPR/HIPAA compliance.
* [Fluent Bit](https://fluentbit.io) [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers) - CNCF graduated super-fast, lightweight log processor and forwarder designed for cloud-native compliance log routing and filtering.

### ☁️ Continuous Cloud Compliance & Policy-as-Code Auditing

* [Prowler](https://prowler.com) [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers) - Leading open-source Cloud Security Posture Management (CSPM) tool performing continuous compliance audits (CIS, SOC 2, ISO 27001, HIPAA, GDPR) across AWS, Azure, GCP, and Kubernetes.
* [Open Policy Agent (OPA)](https://www.openpolicyagent.org) [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) - CNCF graduated general-purpose policy engine enabling unified, auditable policy-as-code enforcement across Kubernetes, CI/CD, APIs, and microservices.
* [Steampipe & Powerpipe](https://powerpipe.io) [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers) - Open-source compliance-as-code dashboarding engines using SQL to run automated audit benchmarks across cloud providers, GitHub, and SaaS tools.

---

## 💼 SaaS / Hosted Platforms

### 📈 Sector Overview & Market Dynamics

The global **GRC, Audit Management, and SIEM / Compliance Logging** market is valued at **$25B–$35B+ annually** (with GRC software alone exceeding $15B and SIEM/log management exceeding $10B, growing at ~12–15% CAGR). The sector is **moderately fragmented**: enterprise SIEM is concentrated among a few giants (Splunk/Cisco, Microsoft Sentinel, Datadog), whereas automated compliance & GRC is actively contested by fast-growing SaaS platforms (Vanta, Drata, AuditBoard, Secureframe) alongside specialized open-source alternatives.

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| [Intuit Audit Trail (QuickBooks Online)](https://intuit.com) | Built-in financial compliance and internal control ledger inside QuickBooks that chronologically logs every user login, transaction creation, edit, and deletion. | $38/mo (Simple Start; Essentials $85/mo, Plus $140/mo, Advanced $340/mo) | QuickBooks Free ($0/mo: 1 user, 2 invoices/mo, 1 bank connection) or 30-day free trial of paid tiers | ~$21.45B annual revenue (Intuit) |
| [Splunk Cloud & Splunk Enterprise Security](https://splunk.com) | Enterprise SIEM and security analytics platform widely used for high-volume compliance log retention, forensic audit trails, and regulatory reporting. | Ingest-based or SVC workload pricing (custom enterprise quote; typically starts ~$150/mo for 1 GB/day) | 14-day free trial (Splunk Cloud, up to 5 GB/day); 60-day trial (Splunk Enterprise); Splunk Free (500 MB/day, restricted features) | $28B acquisition by Cisco (~$4.3B ARR) |
| [Vanta](https://vanta.com) | Automated security and compliance trust management platform streamlining SOC 2, ISO 27001, HIPAA, GDPR, and PCI-DSS audit readiness with continuous evidence collection. | Starts ~$7,500–$12,000/yr (Essentials, <50 employees, 1 framework) | No self-serve free tier or trial (sales-guided demo only) | $4.15B–$4.2B valuation ($300M+ ARR) |
| [AuditBoard](https://auditboard.com) | Cloud-based connected risk platform unifying internal audit management, SOX compliance, IT risk, and ESG reporting workflows. | Starts ~$20,000–$30,000/yr (mid-market/enterprise typically $40,000–$150,000+/yr) | No self-serve free tier or trial (sales-guided demo only) | ~$3B acquisition valuation (~$200M ARR) |
| [Drata](https://drata.com) | Continuous security and compliance automation platform offering real-time control monitoring, automated audit evidence collection, and auditor collaboration portals. | Starts ~$7,500–$10,000/yr (Foundation, <50 employees, 1 framework) | No self-serve free tier or trial (sales-guided demo/POC only) | $2B valuation ($100M+ ARR) |
| [Sumo Logic](https://sumologic.com) | Cloud-native log management, Cloud SIEM, and continuous intelligence platform offering PCI-DSS/HIPAA compliance reporting and tamper-proof audit log archiving. | Credit Flex / Essentials (custom quote; billed on storage & search scan volume) | Free tier: 1 GB/day logs, 3,000 DPM metrics, 1.5 GB/day traces, 7-day retention, up to 3 users (+ 30-day full trial) | $1.7B acquisition valuation (~$300.7M revenue) |
| [Secureframe](https://secureframe.com) | End-to-end security, privacy, and AI compliance automation platform simplifying SOC 2, ISO 27001, FedRAMP, and NIST audits. | Starts at $7,500/yr (Fundamentals, 1 framework; median ~$20,000/yr) | No self-serve free tier or trial (sales-guided demo only) | ~$79M VC funding (private) |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Audit-Compliance-Logging&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Audit-Compliance-Logging&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Audit & Compliance Logging**! 🙏  
If this curated list helped you discover the right audit trail, GRC, or SIEM tool:
- ⭐ **Star** this repository to help others find it
- 🍴 **Fork** it to customize your own compliance stack
- 📢 **Share** it with your security, DevOps, and compliance teams

☕ **Buy me a coffee / Sponsor my open-source work:** [Sponsor @ishandutta2007 on GitHub](https://github.com/sponsors/ishandutta2007)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to add new open-source audit & compliance logging tools, update Stars_Counts, or refine SaaS pricing details.

## 📄 License

This project is licensed under the MIT License.
