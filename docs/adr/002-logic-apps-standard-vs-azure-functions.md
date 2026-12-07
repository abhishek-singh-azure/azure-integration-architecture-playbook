# ADR-002: Azure Logic Apps Standard vs. Azure Functions Selection
* **Status:** Accepted
* **Context:** Enterprise integration teams frequently debate whether a workflow belongs in low-code orchestration (Logic Apps Standard) or pro-code serverless compute (Azure Functions). Standardizing boundaries prevents over-engineering simple flows and prevents hitting low-code bottlenecks on heavy payloads.
## Decision
Adopt a **hybrid orchestration-first** architecture:
| Scenario | Primary Service | Rationale |
| :--- | :--- | :--- |
| **Multi-system orchestration & connectors** (ERP, SFTP, Service Bus, SharePoint, Teams) | **Logic Apps Standard** | Built-in managed/built-in connectors, visual run history, stateful persistence, and rapid delivery. |
| **Complex JSON/XML parsing, cryptography (PGP/HMAC), custom loops, or high-volume batching** | **Azure Functions (C# / Python)** | Faster execution, lower cost at high throughput, full unit-testing support (`xUnit` / `pytest`), and clean code maintainability. |
| **Autonomous AI Agent workflows with multi-connector tools** | **Logic Apps Standard (Agent Loop) + Python/C# Guardrail Functions** | Combines native connector/MCP tooling with deterministic code guardrails. |
| **Bulk ETL / tabular file-to-database ingestion** | **Azure Data Factory** | Purpose-built for high-volume batch copy, schema mapping, and staging-table loads. |
## Enforced Architectural Rules
1. **Avoid Deeply Nested Loops in Logic Apps:** Offload heavy array transformations (>5,000 items) to an Azure Function or Azure Data Factory.
2. **Co-located Deployment:** Deploy custom C#/.NET or Python helper functions alongside Logic Apps Standard in the same VNet/Private Endpoint boundary when handling internal ERP traffic.
3. **Stateless vs. Stateful:** Default to **Stateless** Logic App workflows for synchronous request/response APIs requiring low latency; use **Stateful** workflows for long-running asynchronous processes needing full run history.
