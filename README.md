# Azure Integration — Architecture & Engineering Playbook

This repository documents production-tested reference architectures, Architecture Decision Records (ADRs), security and code review checklists, and Application Insights KQL queries for governing enterprise **Azure Integration Services (AIS)** solutions.

## End-to-End Enterprise Integration Reference Architecture

```mermaid

flowchart LR

    subgraph Consumers["External & Internal Consumers"]

        C1["Web / Mobile Apps"]

        C2["Legacy SOAP / ERP Systems"]

        C3["Partner SFTP / Batch Files"]

    end

    subgraph Edge["API, AI Gateway & Security"]

        APIM["Azure API Management<br/>OAuth 2.0 / SOAP-to-REST / AI Gateway"]

        KV[("Azure Key Vault")]

    end

    subgraph Messaging["Event & Messaging Backbone"]

        SB["Azure Service Bus<br/>Topics, Sessions & DLQ"]

        EG["Azure Event Grid"]

    end

    subgraph Compute["Orchestration, Compute, Data & AI"]

        LA["Azure Logic Apps Standard<br/>Workflows, XSLT / Liquid & Agent Loop"]

        FN["Azure Functions<br/>C# .NET 8 / Python"]

        ADF["Azure Data Factory<br/>Batch Pipelines"]

        AI_MOD["Microsoft Foundry /<br/>Azure OpenAI"]

    end

    subgraph Storage["Data & Observability"]

        BLOB[("Azure Blob Storage")]

        SQL[("Azure SQL / Dynamics 365")]

        MON["Application Insights &<br/>Log Analytics KQL"]

    end

    C1 --> APIM

    C2 --> APIM

    C3 --> BLOB

    APIM --> SB

    APIM --> FN

    APIM --> AI_MOD

    BLOB --> EG

    EG --> ADF

    EG --> LA

    SB --> LA

    LA --> FN

    LA --> SQL

    LA <--> APIM

    ADF --> SQL

    KV -. Managed Identity .-> APIM

    KV -. Managed Identity .-> LA

    KV -. Managed Identity .-> FN

    APIM -. Correlation ID .-> MON

    LA -. Correlation ID .-> MON

    FN -. Correlation ID .-> MON

```

## Repository Contents

| Folder / File | Purpose |

| :--- | :--- |

| `docs/adr/001-messaging-service-bus-vs-event-grid.md` | Decision framework for selecting Azure Service Bus vs. Azure Event Grid. |

| `docs/adr/002-logic-apps-standard-vs-azure-functions.md` | Guidelines on when to use Logic Apps Standard vs. Azure Functions (and hybrid patterns). |

| `standards/code-review-checklist.md` | Pull Request governance checklist covering security, Managed Identities, error handling, and performance. |

| `monitoring/app-insights-kql-queries.kql` | Production KQL queries for end-to-end distributed tracing, exception triage, and latency optimization. |
 
