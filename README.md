# Awesome-Audit-Compliance-Logging

# Awesome Audit & Compliance Logging [![Awesome](https://awesome.re)](https://awesome.re)



Top Audit Compliance Logging (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source audit & compliance logging software, tamper-evident & cryptographically verifiable audit trail databases (immudb / Trillian alternatives), Governance, Risk, and Compliance (GRC) automation platforms (Vanta / Drata / AuditBoard alternatives), SIEM & centralized compliance log collectors (Splunk / Sumo Logic alternatives), host/database audit daemons, and commercial SaaS audit & compliance platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Governance, Risk & Compliance (GRC) & Audit Automation Platforms (Vanta / Drata / AuditBoard Alternatives)](#governance-risk--compliance-grc--audit-automation-platforms-vanta--drata--auditboard-alternatives)

  - [Tamper-Evident, Immutable & Cryptographic Audit Trail Databases](#tamper-evident-immutable--cryptographic-audit-trail-databases)

  - [SIEM, Centralized Security Log Management & Compliance Retention (Splunk / Sumo Logic Alternatives)](#siem-centralized-security-log-management--compliance-retention-splunk--sumo-logic-alternatives)

  - [System, Kubernetes, Database & Application Audit Trail Engines](#system-kubernetes-database--application-audit-trail-engines)

  - [Log Collectors, Pipelines & PII Redaction / Compliance Routing](#log-collectors-pipelines--pii-redaction--compliance-routing)

  - [Continuous Cloud Compliance & Policy-as-Code Auditing](#continuous-cloud-compliance--policy-as-code-auditing)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Governance, Risk & Compliance (GRC) & Audit Automation Platforms (Vanta / Drata / AuditBoard Alternatives)



* [CISO Assistant](https://intuitem.com) - Leading open-source GRC (Governance, Risk, and Compliance) platform supporting SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS, NIST CSF, and continuous audit evidence tracking. ([Source Code](https://github.com))

* [Eramba (Community Edition)](https://eramba.org) - Mature open-source enterprise GRC web application covering compliance management, internal audits, risk registers, policy reviews, and third-party risk. ([Source Code](https://github.com))

* [Comply (StrongDM)](https://github.com) - Open-source policy-as-code compliance automation framework generating SOC 2 and ISO 27001 audit documentation and ticketing workflows from Markdown.

* [OSCAL (NIST Open Security Controls Assessment Language)](https://nist.gov) - Open-source machine-readable standard by NIST for automating security control assessments, audit plans, and compliance artifacts. ([Source Code](https://github.com))

* [OpenControl](https://github.com) - Open-source compliance-as-code schema and CLI toolkit for assembling auditable control documentation across cloud systems.



### Tamper-Evident, Immutable & Cryptographic Audit Trail Databases



* [immudb](https://immudb.io) - Open-source, lightweight, high-speed immutable database with built-in cryptographic verification (Merkle trees) engineered specifically for tamper-proof audit trails and compliance logs. ([Source Code](https://github.com))

* [Trillian (Google)](https://transparency.dev) - Open-source transparent, highly scalable, and cryptographically verifiable append-only data store backing Certificate Transparency and tamper-evident audit logs. ([Source Code](https://github.com))

* [Rekor (Sigstore)](https://sigstore.dev) - Open-source immutable, tamper-resistant ledger for storing cryptographic metadata and supply-chain audit attestations. ([Source Code](https://github.com))

* [Bemi](https://bemi.io) - Open-source automatic database audit trail tracker for PostgreSQL that captures row-level changes alongside application-level user context. ([Source Code](https://github.com))



### SIEM, Centralized Security Log Management & Compliance Retention (Splunk / Sumo Logic Alternatives)



* [Wazuh](https://wazuh.com) - Unified open-source XDR and SIEM platform providing log data analysis, file integrity monitoring (FIM), intrusion detection, and PCI-DSS/HIPAA/GDPR compliance dashboards. ([Source Code](https://github.com))

* [Graylog Open](https://graylog.org) - Centralized open-source log management platform engineered for high-volume compliance log ingestion, archiving, search, and alerting. ([Source Code](https://github.com))

* [OpenSearch](https://opensearch.org) - Community-driven open-source search and log analytics suite featuring Security Analytics, ISM index retention policies, and immutable audit logging. ([Source Code](https://github.com))

* [Grafana Loki](https://grafana.com) - Horizontally scalable, multi-tenant open-source log aggregation system inspired by Prometheus for cost-effective long-term compliance log retention. ([Source Code](https://github.com))

* [SigNoz](https://signoz.io) - Open-source OpenTelemetry observability platform built on ClickHouse for unified audit logs, traces, and metrics with configurable retention rules. ([Source Code](https://github.com))



### System, Kubernetes, Database & Application Audit Trail Engines



* [Linux Audit Framework (`auditd`)](https://github.com) - Native Linux kernel auditing subsystem recording system calls, file access, privilege escalations, and user authentication events for regulatory compliance.

* [osquery (Linux Foundation)](https://osquery.io) - Open-source SQL-powered operating system instrumentation, monitoring, and compliance auditing framework for Linux, macOS, and Windows fleets. ([Source Code](https://github.com))

* [pgAudit](https://pgaudit.org) - Open-source PostgreSQL Audit Extension providing detailed session and object audit logging required for government, financial, and ISO/SOC2 certifications. ([Source Code](https://github.com))

* [Falco (CNCF)](https://falco.org) - Cloud-native runtime security and audit engine using eBPF to detect and log anomalous container, host, and Kubernetes API audit events in real time. ([Source Code](https://github.com))

* [Teleport](https://goteleport.com) - Open-source identity-native infrastructure access platform recording full SSH, Kubernetes, database, and web session audit logs. ([Source Code](https://github.com))

* [Retraced (BoxyHQ)](https://boxyhq.com) - Open-source enterprise-ready audit logging service allowing SaaS developers to ingest, search, and export tamper-evident customer audit trails. ([Source Code](https://github.com))



### Log Collectors, Pipelines & PII Redaction / Compliance Routing



* [Vector (Datadog)](https://vector.dev) - High-performance, memory-safe open-source observability data pipeline written in Rust for collecting, transforming, redacting PII, and routing audit logs to WORM storage. ([Source Code](https://github.com))

* [Fluent Bit](https://fluentbit.io) - CNCF graduated super-fast, lightweight log processor and forwarder designed for cloud-native compliance log routing and filtering. ([Source Code](https://github.com))

* [Microsoft Presidio](https://github.io) - Open-source context-aware PII detection and anonymization SDK used to scrub sensitive personal data from application audit logs for GDPR/HIPAA compliance. ([Source Code](https://github.com))



### Continuous Cloud Compliance & Policy-as-Code Auditing



* [Prowler](https://prowler.com) - Leading open-source Cloud Security Posture Management (CSPM) tool performing continuous compliance audits (CIS, SOC 2, ISO 27001, HIPAA, GDPR) across AWS, Azure, GCP, and Kubernetes. ([Source Code](https://github.com))

* [Steampipe & Powerpipe](https://powerpipe.io) - Open-source compliance-as-code dashboarding engines using SQL to run automated audit benchmarks across cloud providers, GitHub, and SaaS tools. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| [Intuit Audit Trail (QuickBooks Online)](https://intuit.com) | Built-in financial compliance and internal control ledger inside QuickBooks that chronologically logs every user login, transaction creation, edit, and deletion. | $38/mo (Simple Start; Essentials $85/mo, Plus $140/mo, Advanced $340/mo) | QuickBooks Free ($0/mo: 1 user, 2 invoices/mo, 1 bank connection) or 30-day free trial of paid tiers | ~$21.45B annual revenue (Intuit) |
| [Splunk Cloud & Splunk Enterprise Security](https://splunk.com) | Enterprise SIEM and security analytics platform widely used for high-volume compliance log retention, forensic audit trails, and regulatory reporting. | Ingest-based or SVC workload pricing (custom enterprise quote; typically starts ~$150/mo for 1 GB/day) | 14-day free trial (Splunk Cloud, up to 5 GB/day); 60-day trial (Splunk Enterprise); Splunk Free (500 MB/day, restricted features) | $28B acquisition by Cisco (~$4.3B ARR) |
| [Vanta](https://vanta.com) | Automated security and compliance trust management platform streamlining SOC 2, ISO 27001, HIPAA, GDPR, and PCI-DSS audit readiness with continuous evidence collection. | Starts ~$7,500–$12,000/yr (Essentials, <50 employees, 1 framework) | No self-serve free tier or trial (sales-guided demo only) | $4.15B–$4.2B valuation ($300M+ ARR) |
| [AuditBoard](https://auditboard.com) | Cloud-based connected risk platform unifying internal audit management, SOX compliance, IT risk, and ESG reporting workflows. | Starts ~$20,000–$30,000/yr (mid-market/enterprise typically $40,000–$150,000+/yr) | No self-serve free tier or trial (sales-guided demo only) | ~$3B acquisition valuation (~$200M ARR) |
| [Drata](https://drata.com) | Continuous security and compliance automation platform offering real-time control monitoring, automated audit evidence collection, and auditor collaboration portals. | Starts ~$7,500–$10,000/yr (Foundation, <50 employees, 1 framework) | No self-serve free tier or trial (sales-guided demo/POC only) | $2B valuation ($100M+ ARR) |
| [Sumo Logic](https://sumologic.com) | Cloud-native log management, Cloud SIEM, and continuous intelligence platform offering PCI-DSS/HIPAA compliance reporting and tamper-proof audit log archiving. | Credit Flex / Essentials (custom quote; billed on storage & search scan volume) | Free tier: 1 GB/day logs, 3,000 DPM metrics, 1.5 GB/day traces, 7-day retention, up to 3 users (+ 30-day full trial) | $1.7B acquisition valuation (~$300.7M revenue) |
| [Secureframe](https://secureframe.com) | End-to-end security, privacy, and AI compliance automation platform simplifying SOC 2, ISO 27001, FedRAMP, and NIST audits. | Starts at $7,500/yr (Fundamentals, 1 framework; median ~$20,000/yr) | No self-serve free tier or trial (sales-guided demo only) | ~$79M VC funding (private) |
