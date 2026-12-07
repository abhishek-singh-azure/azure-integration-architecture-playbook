# ADR-003: Selecting Azure Logic Apps Consumption vs. Standard

* **Status:** Accepted

* **Context:** Enterprise Azure integration estates rarely rely on a single Logic Apps hosting tier. Selecting Standard for low-frequency scheduled tasks wastes fixed compute budget, while selecting Consumption for high-volume or VNet-isolated workloads introduces network exposure and unpredictable per-action costs.

## Decision

Evaluate every new workflow against the following hosting criteria:

| Criteria | Use Logic Apps Consumption | Use Logic Apps Standard |
| :--- | :--- | :--- |
| **Hosting & Pricing** | Multi-tenant, serverless pay-per-action execution (scales to zero) | Single-tenant App Service Plan (`WS1`–`WS3`), predictable fixed billing |
| **Best Workload Fit** | Low-frequency scheduled jobs, lightweight event triggers, ad-hoc notifications, infrequent ERP syncs | High-volume integrations, low-latency APIs, multi-workflow domains, AI Agent Loops |
| **Networking & Security** | Public multi-tenant endpoints (relies on IP restrictions / On-Premises Data Gateway) | Native VNet integration, Private Endpoints, and isolated internal traffic |
| **Workflow Modes** | Stateful only (full run history persisted for every run) | Both **Stateful** and **Stateless** (in-memory, lower latency, reduced storage overhead) |
| **XML / XSLT / Liquid Maps** | Requires a separate **Azure Integration Account** resource | Built-in local `/Artifacts/Maps` and `/Artifacts/Schemas` (no separate Integration Account needed) |
| **Local Development & CI/CD** | ARM / Bicep templates with parameterized API Connections (`Microsoft.Web/connections`) | VS Code local runtime, multiple workflows per app, `workflow.json` + `connections.json` zip/pipeline deploy |

## Architectural Rules Enforced

1. **Default to Consumption for Low-Volume / Infrequent Triggers:** Workflows running hourly, daily, or processing low message volumes without strict VNet requirements use Consumption to eliminate idle compute cost.

2. **Mandate Standard for VNet, High-Throughput, or Enterprise Domains:** Any workflow connecting to private Storage Accounts, private SFTP/ERP endpoints, requiring Stateless execution, or grouping related inbound/child/outbound workflows uses Standard.

3. **Incremental CI/CD Safety:** Consumption Logic App pipelines must deploy incrementally with parameterized `parameters.json` and API Connection references so existing production workflows are never overwritten or orphaned.

## Consequences

* **Positive:** Optimizes monthly Azure spend while guaranteeing strict network isolation and predictable performance for mission-critical integrations.

* **Trade-off:** DevOps pipelines must maintain deployment templates for both hosting models (ARM/Bicep workflow templates for Consumption, and App Service artifact deployments for Standard).
 
