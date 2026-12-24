![Awesome IT & Cloud Workflow Automation](./assets/banner.svg)

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&lggoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-IT-Cloud-Workflow-Automation

## 🌐 Top IT & Cloud Workflow Automation Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud Runbook Automation, Event-Driven Remediation, iPaaS / API Integration Flows, SOAR & Self-Healing Infrastructure*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **IT & Cloud Workflow Automation**. These platforms connect cloud providers (AWS, GCP, Azure, Kubernetes), observability alerts, ticketing tools, identity providers, and SaaS APIs—automating incident remediation, cloud resource provisioning, user onboarding/offboarding, scheduled maintenance runbooks, and AI-assisted operational pipelines.

**Examples** include Dynatrace Automation Engine, Tines, Torq, Shoreline.io, Datadog Workflow Automation, PagerDuty Automation (Rundeck), Workato, Zapier, n8n, and ServiceNow Flow Designer (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted visual workflow & iPaaS engines (`n8n`, `Activepieces`, `Kestra`, `Windmill`, `Node-RED`, `Automatisch`), event-driven cloud & Kubernetes remediation (`StackStorm`, `Robusta`, `Argo Events`, `Argo Workflows`, `Cloud Custodian`), runbook & IaC execution servers (`Rundeck Community`, `Semaphore UI`, `AWX`), data/AI orchestration (`Apache Airflow`, `Prefect`, `Dagster`, `Dify`), and open SOAR automation (`Shuffle`, `Tracecat`) — ideal for DevOps engineers, SREs, cloud architects, and IT automation builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global IT & Cloud Workflow Automation market is estimated at **$18B–$25B+ in 2026** (spanning enterprise iPaaS, ITSM/runbook automation, AIOps remediation, and SOAR), growing at a **15%–20%+ CAGR** as organizations adopt AI-assisted, self-healing cloud operations. The sector is **moderately fragmented**: while mega-cap platform incumbents (ServiceNow, Datadog, Dynatrace) anchor enterprise IT and observability suites, specialized iPaaS, security hyperautomation, and developer-first workflow engines (Workato, Zapier, n8n, Tines, Torq) continue to capture significant share with no single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[ServiceNow Flow Designer](https://servicenow.com)** | Low-code enterprise process automation platform uniting ITSM incident workflows, cloud provisioning, CMDB updates, and automated approvals. | Included in core Now Platform (custom enterprise per-fulfiller quotes); standalone *Flow by ServiceNow* starts at $10,000/yr min ($2/conversation + $1/automation run) | Core platform: no self-serve free tier (sales-guided PoC/demo); *Flow by ServiceNow*: 30-day free trial | ~$80B market cap (~$13.28B FY25 revenue) |
| **[Datadog Workflow Automation](https://datadoghq.com)** | Event-driven automation platform linking Datadog monitors and cloud signals directly to automated AWS/Kubernetes remediation actions, runbooks, and Slack approvals. | Billed per workflow run (committed blocks or on-demand); workflows triggered by Incident Mgmt, On-Call, App Builder & Security SKUs are included | Free forever tier: up to 5 hosts, 1-day metric retention (core monitoring); Workflow Automation evaluated via 14-day Pro/Enterprise trial | ~$65B–$73B market cap (~$4.28B TTM revenue) |
| **[Dynatrace Automation Engine](https://dynatrace.com)** | AI-driven workflow orchestration engine reacting to Davis AI root-cause problems and cloud events to trigger self-healing remediation, Kubernetes rollbacks, and Jira/Slack actions. | Dynatrace Platform Subscription (DPS) hourly rate cards: ~$0.01/host-hr (~$7/mo) Foundation, ~$0.04/host-hr (~$29/mo) Infra, ~$0.01/GiB-hr Full-Stack | 15-day free trial with full-stack monitoring, Davis AI, and Automation Engine access (no permanent free tier) | ~$13B valuation (~$2.2B LTM revenue) |
| **[Workato](https://workato.com)** | Enterprise iPaaS and workflow automation platform connecting IT, HR, cloud, and business applications with low-code recipes and governance controls. | Pro Plan starts at ~$75–$100/mo (~2,500–3,500 credits, up to 3 workspace users); Enterprise contracts typically $27,000–$65,000+/yr | Free forever tier: one-time grant of 50,000 Workato Credits for building and testing recipes | ~$5.7B valuation (~$150M est. ARR) |
| **[n8n Cloud](https://n8n.io)** | Managed cloud hosting for the fair-code n8n workflow engine offering visual node-based automation, AI agent orchestration, and 400+ integrations. | Starter Plan starts at ~$20–$24/mo (billed annually) for 2,500 workflow executions/mo and unlimited users/workflows | 14-day free trial (Pro features) capped at 1,000 workflow executions, 5 concurrent executions, and 180s timeout | ~$5.2B valuation (>$100M est. ARR) |
| **[Zapier](https://zapier.com)** | No-code workflow automation and AI orchestration platform connecting 7,000+ cloud and SaaS tools for rapid IT operations, ticketing, and webhook routing. | Professional Plan starts at $19.99/mo (billed annually) for 750 tasks/mo; Team starts at $69/mo for 2,000 tasks/mo | Free forever tier: 100 tasks/mo, 2-step Zaps only (1 trigger + 1 action), 15-minute polling interval | ~$5.0B valuation (~$310M+ est. ARR) |
| **[PagerDuty Automation (Process Automation / Rundeck)](https://pagerduty.com)** | Self-service runbook automation platform allowing on-call responders and automated alert triggers to execute cloud diagnostic and remediation jobs safely. | Platform tiers start at $2,800/yr (Starter), $12,000/yr (Essential), $48,000/yr (Plus) + per-user seats / runbook add-ons | Rundeck OSS is free forever (self-hosted, core job scheduling/webhooks); PagerDuty SaaS offers a 14-day free trial | ~$1.25B–$1.3B market cap (~$500M ARR) |
| **[Torq](https://torq.io)** | Hyperautomation platform built for security and cloud operations uniting visual no-code workflows, AI alert triage, and deep AWS/GCP/Azure/EDR integrations. | Enterprise tiers (Essential/Enterprise/Elite) listed on AWS Marketplace around ~$450,000 for 12-month commitments | Sales-guided PoC trial workspaces provisioned with 50–500 monthly AI task credits (no self-serve public free tier) | ~$1.2B valuation (~$24M+ ARR) |
| **[Tines](https://tines.com)** | No-code/low-code security and IT workflow automation platform enabling teams to orchestrate multi-step cloud API playbooks, AI agents, and human-in-the-loop approvals. | Starter Plan begins around ~$500/mo (billed annually); Business/Enterprise via custom quotes | Community Edition (free forever): capped at 3 live workflows, ~25,000 events/mo, ~$50 one-time AI allowance, unlimited users/connectors | ~$1.125B valuation (>$100M ARR) |
| **[Shoreline.io (NVIDIA)](https://shoreline.io)** | Real-time incident automation and fleet debugging platform allowing SREs to execute automated remediation scripts across thousands of Linux and Kubernetes nodes. | Integrated into NVIDIA enterprise data center/cloudops ecosystem (historically custom enterprise quotes per fleet scale) | Sales-guided PoC evaluations only (no self-serve public free tier) | ~$100M acquisition valuation (acquired by NVIDIA in June 2024) |

## 🛠️ Open-Source GitHub Projects

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable fair-code workflow automation platform featuring a visual node editor, 400+ cloud/SaaS integrations, webhook triggers, custom Python/JS nodes, and AI agent workflows.

- **[Dify (`langgenius/dify`)](https://github.com/langgenius/dify)** [![GitHub_Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)  
  Visual AI agent and RAG workflow automation platform integrating LLM reasoning into IT helpdesk, incident triage, and cloud operations pipelines.

- **[Huginn (`huginn/huginn`)](https://github.com/huginn/huginn)** [![GitHub_Stars](https://img.shields.io/github/stars/huginn/huginn?style=social&color=white)](https://github.com/huginn/huginn/stargazers)  
  Classic MIT-licensed self-hosted autonomous agent system monitoring web/API events and triggering automated actions.

- **[Apache Airflow (`apache/airflow`)](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Apache-2.0 industry-standard Python-based platform to programmatically author, schedule, and monitor complex cloud and data workflows as DAGs.

- **[Conductor (`conductor-oss/conductor`)](https://github.com/conductor-oss/conductor)** [![GitHub_Stars](https://img.shields.io/github/stars/conductor-oss/conductor?style=social&color=white)](https://github.com/conductor-oss/conductor/stargazers)  
  Apache-2.0 distributed workflow orchestration engine supporting JSON DSL pipelines and polyglot cloud workers.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Apache-2.0 declarative YAML workflow and event-driven orchestrator with a built-in low-code UI and hundreds of plugins for AWS, GCP, Azure, Kubernetes, and data pipelines.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** [![GitHub_Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  MIT-licensed open-source no-code business and IT automation platform (Zapier alternative) featuring a clean visual builder, TypeScript pieces, and AI workflow nodes.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  MIT-licensed durable execution engine ensuring long-running cloud provisioning, multi-step rollbacks, and microservice workflows survive crashes and API timeouts.

- **[Prefect (`PrefectHQ/prefect`)](https://github.com/PrefectHQ/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Apache-2.0 modern Python workflow orchestration framework with dynamic retries, event-driven triggers, and hybrid cloud/self-hosted execution.

- **[Node-RED (`node-red/node-red`)](https://github.com/node-red/node-red)** [![GitHub_Stars](https://img.shields.io/github/stars/node-red/node-red?style=social&color=white)](https://github.com/node-red/node-red/stargazers)  
  Apache-2.0 low-code flow-based programming runtime for wiring cloud APIs, MQTT/IoT devices, webhooks, and IT operational alerts visually.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  AGPL-3.0 open-source developer platform turning Python, TypeScript, Go, Bash, and SQL scripts into high-speed DAG runbooks, approval flows, and internal IT self-service UIs.

- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com/triggerdotdev/trigger.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=social&color=white)](https://github.com/triggerdotdev/trigger.dev/stargazers)  
  Apache-2.0 open-source background job and long-running TypeScript cloud workflow platform with retries and observability.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Apache-2.0 cloud-native orchestrator for data and infrastructure pipelines featuring asset-centric lineage, declarative scheduling, and Kubernetes execution.

- **[AWX (`ansible/awx`)](https://github.com/ansible/awx)** [![GitHub_Stars](https://img.shields.io/github/stars/ansible/awx?style=social&color=white)](https://github.com/ansible/awx/stargazers)  
  Apache-2.0 open-source upstream project for Red Hat Ansible Automation Platform providing a web UI, REST API, credential vault, and workflow templates for fleet automation.

- **[Semaphore UI (`semaphoreui/semaphore`)](https://github.com/semaphoreui/semaphore)** [![GitHub_Stars](https://img.shields.io/github/stars/semaphoreui/semaphore?style=social&color=white)](https://github.com/semaphoreui/semaphore/stargazers)  
  MIT-licensed modern web UI and automation server for Ansible, OpenTofu/Terraform, and Bash playbooks enabling scheduled and webhook-triggered cloud operations.

- **[Automatisch (`automatisch/automatisch`)](https://github.com/automatisch/automatisch)** [![GitHub_Stars](https://img.shields.io/github/stars/automatisch/automatisch?style=social&color=white)](https://github.com/automatisch/automatisch/stargazers)  
  AGPL-3.0 self-hosted Zapier alternative enabling teams to automate webhooks, internal APIs, and SaaS workflows inside private cloud infrastructure.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![GitHub_Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Apache-2.0 open-source AIOps and alert management platform deduplicating and routing cloud monitoring alerts into declarative YAML remediation workflows.

- **[StackStorm (`StackStorm/st2`)](https://github.com/StackStorm/st2)** [![GitHub_Stars](https://img.shields.io/github/stars/StackStorm/st2?style=social&color=white)](https://github.com/StackStorm/st2/stargazers)  
  Apache-2.0 event-driven automation platform ("IFTTT for Ops") wiring cloud sensors, monitoring alerts, and webhooks to automated enrichment and self-healing remediation rules.

- **[Rundeck Community (`rundeck/rundeck`)](https://github.com/rundeck/rundeck)** [![GitHub_Stars](https://img.shields.io/github/stars/rundeck/rundeck?style=social&color=white)](https://github.com/rundeck/rundeck/stargazers)  
  Apache-2.0 open-source runbook automation and job scheduler enabling teams to turn complex CLI, Ansible, and cloud API procedures into self-service RBAC-controlled workflows.

- **[Cloud Custodian (`cloud-custodian/cloud-custodian`)](https://github.com/cloud-custodian/cloud-custodian)** [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers)  
  CNCF open-source rules engine for cloud governance and automated remediation enforcing real-time YAML policies across AWS, Azure, and GCP accounts.

- **[HolmesGPT (`robusta-dev/holmesgpt`)](https://github.com/robusta-dev/holmesgpt)** [![GitHub_Stars](https://img.shields.io/github/stars/robusta-dev/holmesgpt?style=social&color=white)](https://github.com/robusta-dev/holmesgpt/stargazers)  
  MIT-licensed AI troubleshooting agent investigating cloud and Kubernetes alerts to recommend remediation steps.

- **[Tracecat (`TracecatHQ/tracecat`)](https://github.com/TracecatHQ/tracecat)** [![GitHub_Stars](https://img.shields.io/github/stars/TracecatHQ/tracecat?style=social&color=white)](https://github.com/TracecatHQ/tracecat/stargazers)  
  AGPL-3.0 modern open-source Tines alternative built for security and cloud engineers with visual YAML/UI workflows, AI alert enrichment, and case management.

- **[Robusta (`robusta-dev/robusta`)](https://github.com/robusta-dev/robusta)** [![GitHub_Stars](https://img.shields.io/github/stars/robusta-dev/robusta?style=social&color=white)](https://github.com/robusta-dev/robusta/stargazers)  
  MIT-licensed Kubernetes troubleshooting and automated remediation engine intercepting Prometheus alerts to capture diagnostics and execute auto-healing cloud playbooks.

- **[Argo Events & Argo Workflows (`argoproj/argo-events`)](https://github.com/argoproj/argo-events)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-events?style=social&color=white)](https://github.com/argoproj/argo-events/stargazers)  
  Apache-2.0 Kubernetes-native event-driven dependency manager and container workflow engine triggering cloud automation pipelines from webhooks, S3, Kafka, and cron events.

- **[Shuffle (`Shuffle/Shuffle`)](https://github.com/Shuffle/Shuffle)** [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  AGPL-3.0 open-source SOAR and IT automation platform featuring visual drag-and-drop playbooks, OpenAPI app generation, and cloud/security integrations.

**💡 Frameworks for building custom systems**: Combine **n8n / Activepieces / Kestra** (for visual cloud & API workflow orchestration) with **Windmill / Rundeck / Semaphore UI** (for RBAC-gated script & Ansible runbooks), **Robusta + Cloud Custodian** (for Kubernetes & multi-cloud auto-remediation), and **Temporal** (for durable state) for a complete, vendor-independent IT & cloud automation platform.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IT-Cloud-Workflow-Automation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IT-Cloud-Workflow-Automation&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-IT-Cloud-Workflow-Automation**! 🙏 If this curated list helped you discover the right workflow automation, runbook, or remediation tool, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your DevOps, SRE, and cloud engineering community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

All trademarks, logos, and brand names are the property of their respective owners. Pricing, free-tier limits, and company valuation/revenue figures are based on publicly available information and may change over time.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-IT-Cloud-Workflow-Automation&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-IT-Cloud-Workflow-Automation_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-IT-Cloud-Workflow-Automation_growth.svg">
  </picture>
</a>
