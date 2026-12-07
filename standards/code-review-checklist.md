# Azure Integration — Pull Request & Code Review Checklist

Every Pull Request targeting `main` or `release/*` must satisfy these engineering checks before approval.

## 1. Security, Authentication & Access Management

- [ ] **Zero Hardcoded Secrets:** No connection strings, SAS tokens, API keys, tenant IDs, or passwords in `workflow.json`, `connections.json`, ADF JSON, Bicep, or source code.

- [ ] **Managed Identities First:** System-assigned or User-assigned Managed Identities are used for Blob Storage, Service Bus, Key Vault, Azure OpenAI, and Azure SQL wherever supported.

- [ ] **API Governance (APIM):** External APIs enforce OAuth 2.0 / OIDC JWT validation (`validate-jwt`), rate limiting, and least-privilege scopes.

- [ ] **Sensitive Payload Protection:** Workflows handling PII or financial data enable **Secure Inputs** and **Secure Outputs** on relevant Logic App actions.

## 2. Resilience, Error Handling & Idempotency

- [ ] **Explicit Try / Catch Pattern:** Every Logic App wraps core actions inside a `Scope - Try` followed by a `Scope - Catch` configured with `runAfter: ["Failed", "TimedOut"]`.

- [ ] **Bounded Retry Policies:** Transient HTTP/SQL/ERP actions specify bounded exponential retries; `400 Bad Request` validation failures fail fast without retrying.

- [ ] **Idempotency:** Replaying a failed run or duplicate Service Bus message will not insert duplicate records into SQL or ERP tables.

- [ ] **Dead-Letter Strategy:** Poison messages do not block queues and are routed to the DLQ with diagnostic context.

## 3. Data Transformation & Performance

- [ ] **Right Tool for Volume:** High-volume batch processing uses Azure Data Factory or streaming/chunking in Azure Functions rather than loading massive arrays into Logic App memory.

- [ ] **Maintainable Transformations:** XML/SOAP/JSON conversions use validated XSLT or Liquid maps rather than fragile inline string expressions.

- [ ] **Concurrency Limits:** `For each` loops explicitly configure concurrency limits to protect downstream APIs and database connection pools.

## 4. Testing, Observability & CI/CD

- [ ] **End-to-End Correlation ID:** A `x-correlation-id` header is generated at APIM and propagated through Service Bus, Logic Apps (`clientTrackingId`), and Azure Functions logs.

- [ ] **Automated Tests:** Custom C# / Python functions include unit tests (`xUnit` / `pytest`) covering valid payloads, malformed inputs, and timeout handling.

- [ ] **Parameterized Promotion:** All environment-specific endpoints and resource names are parameterized for automated Dev -> UAT -> Prod CI/CD pipelines.
 
