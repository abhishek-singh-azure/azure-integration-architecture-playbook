# ADR-001: Selecting Azure Service Bus vs. Azure Event Grid
* **Status:** Accepted
* **Context:** Enterprise cloud integrations require decoupled, resilient communication between APIs, ERPs, databases, and serverless workflows. Choosing the wrong messaging backbone causes either unnecessary infrastructure overhead or silent data loss during downstream outages.
## Decision
Standardize service selection using the following criteria:
| Criteria | Use Azure Service Bus | Use Azure Event Grid |
| :--- | :--- | :--- |
| **Workload Type** | Transactional business commands (orders, invoices, ERP syncs, financial updates) | Lightweight reactive event notifications (Blob created, resource state changed) |
| **Delivery Guarantee** | Strict at-least-once / duplicate detection, ordered FIFO via Sessions | At-least-once push delivery (unordered) |
| **Message Size** | Up to 256 KB (Standard) / 100 MB (Premium) | Small metadata payloads (Claim-Check pattern required for large files) |
| **Dead-Lettering** | Built-in Dead-Letter Queue (DLQ) with peek-lock & automated replay workflows | Dead-lettering to Azure Blob Storage |
| **Consumer Pattern** | Pull-based competing consumers with controlled concurrency | High-throughput push fan-out to multiple subscribers |
## Enforced Architectural Rules
1. **Claim-Check Pattern for Large Files:** Never pass raw files exceeding 200 KB inside Service Bus or Event Grid messages. Store the file in **Azure Blob Storage** and transmit only the Blob URI and correlation metadata.
2. **Idempotent Consumers:** Every Logic App and Azure Function consumer must safely handle duplicate delivery using a deterministic `CorrelationId` or `MessageId`.
3. **Dead-Letter Governance:** Every Service Bus queue and subscription must have an Azure Monitor alert configured when `DeadLetterMessageCount > 0`.
## Consequences
* **Positive:** Protects downstream ERP and SQL systems from throttling, prevents transactional data loss during outages, and standardizes replay operations.
* **Trade-off:** Requires implementing dead-letter replay mechanisms and queue-depth monitoring.
