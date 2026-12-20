# Integration Architecture Patterns

> Common patterns for building reliable, scalable n8n integrations.

## Table of Contents

- [Webhook Intake Pattern](#webhook-intake-pattern)
- [Scheduled Sync Pattern](#scheduled-sync-pattern)
- [Fan-Out / Fan-In Pattern](#fan-out--fan-in-pattern)
- [Event Router Pattern](#event-router-pattern)
- [Error Workflow Pattern](#error-workflow-pattern)
- [Data Pipeline Pattern](#data-pipeline-pattern)
- [API Gateway Pattern](#api-gateway-pattern)
- [Saga / Compensation Pattern](#saga--compensation-pattern)

---

## Webhook Intake Pattern

**Use when:** You need to receive and process inbound data from external systems.

```mermaid
flowchart LR
    A["🌐 External System"] -->|POST| B["📨 Webhook"]
    B --> C["✅ Validate"]
    C --> D["⚙️ Transform"]
    D --> E["💾 Store"]
    E --> F["📤 Respond"]
```

### Key Considerations

- **Authentication:** Always require a secret header or HMAC signature
- **Validation:** Check required fields before processing
- **Idempotency:** Use a unique ID from the payload to prevent duplicate processing
- **Response:** Return quickly — do heavy processing asynchronously if needed

### n8n Implementation

```
Webhook (headerAuth) → IF (validate) → Set (transform) → Google Sheets / DB → Set (response)
```

---

## Scheduled Sync Pattern

**Use when:** You need to keep two systems in sync on a regular cadence.

```mermaid
flowchart TD
    A["⏰ Schedule Trigger"] --> B["📥 Fetch Source"]
    A --> C["📥 Fetch Target"]
    B --> D["🔀 Compare / Diff"]
    C --> D
    D --> E{"Changes?"}
    E -->|New| F["➕ Create in Target"]
    E -->|Updated| G["✏️ Update in Target"]
    E -->|Deleted| H["🗑️ Remove / Flag"]
    E -->|None| I["⏭️ Skip"]
    F & G & H --> J["📊 Summary Report"]
```

### Key Considerations

- **Incremental sync:** Fetch only records updated since the last run (use `updated_since` or modification timestamps)
- **Conflict resolution:** Define a "source of truth" — usually the upstream system wins
- **Deduplication:** Merge on a unique key (email, external ID)
- **Idempotency:** Running the sync twice should produce the same result

### n8n Implementation

```
Schedule Trigger → [Fetch Source, Fetch Target] → Merge (compare by key) → Switch (new/update/delete) → Target API → Slack Summary
```

---

## Fan-Out / Fan-In Pattern

**Use when:** You need to process items in parallel and then aggregate results.

```mermaid
flowchart TD
    A["📥 Input<br/>N items"] --> B["🔀 Split"]
    B --> C1["⚙️ Process 1"]
    B --> C2["⚙️ Process 2"]
    B --> C3["⚙️ Process N"]
    C1 --> D["🔀 Merge"]
    C2 --> D
    C3 --> D
    D --> E["📊 Aggregate"]
```

### Key Considerations

- **Batch size:** Split large datasets into manageable chunks (10–50 items)
- **Rate limiting:** Add waits between batches to respect API limits
- **Partial failure:** Decide if one failure should stop all processing or just skip that item
- **Result ordering:** Merge results maintain input order in n8n

### n8n Implementation

```
Trigger → Split In Batches (size: 10) → HTTP Request → Wait (1s) → Loop back → Merge → Summary
```

---

## Event Router Pattern

**Use when:** Different event types need different processing paths.

```mermaid
flowchart TD
    A["📨 Incoming Event"] --> B["⚙️ Parse & Classify"]
    B --> C{"🔀 Switch<br/>by event_type"}
    C -->|"user.created"| D["👤 User Onboarding"]
    C -->|"order.placed"| E["📦 Order Processing"]
    C -->|"payment.failed"| F["💳 Payment Recovery"]
    C -->|"unknown"| G["📁 Dead Letter Queue"]
```

### Key Considerations

- **Dead letter queue:** Always have a fallback for unknown event types
- **Schema validation:** Validate the payload matches the expected schema for each type
- **Logging:** Log every event for debugging, even before routing
- **Versioning:** Handle multiple API versions if event schemas evolve

### n8n Implementation

```
Webhook → Set (parse type) → Switch (event_type) → [Handler A, Handler B, ...Default Handler]
```

---

## Error Workflow Pattern

**Use when:** Any production workflow needs resilient error handling.

```mermaid
flowchart TD
    A["⚡ Error Trigger"] --> B["⚙️ Parse Error"]
    B --> C["🏷️ Classify Severity"]
    C --> D{"🔀 Severity?"}
    D -->|Warning| E["🔄 Retry<br/>Exponential Backoff"]
    D -->|Error| F["📊 Log + 🔄 Retry"]
    D -->|Critical| G["📊 Log + 🚨 Alert<br/>No Retry"]
    E -->|Max retries| F
    F --> H["💬 Slack Notification"]
    G --> I["📧 Page On-Call"]
```

### Key Considerations

- **Severity classification:** Not all errors deserve the same response
- **Exponential backoff:** 5s → 10s → 20s → (stop) prevents thundering herds
- **Structured logging:** Store errors with context for post-incident analysis
- **Escalation path:** Critical errors need immediate human attention

### n8n Implementation

See the full [Error Handler Pattern template](../templates/error-handler-pattern/).

---

## Data Pipeline Pattern

**Use when:** Data needs to flow through multiple transformation stages.

```mermaid
flowchart LR
    subgraph "Extract"
        A1["API Source"]
        A2["File Source"]
        A3["Webhook Source"]
    end

    subgraph "Transform"
        B1["Clean & Validate"]
        B2["Enrich"]
        B3["Normalize"]
    end

    subgraph "Load"
        C1["Database"]
        C2["Google Sheets"]
        C3["Data Warehouse"]
    end

    A1 & A2 & A3 --> B1
    B1 --> B2
    B2 --> B3
    B3 --> C1 & C2 & C3
```

### Key Considerations

- **Idempotency:** Each stage should be safe to re-run
- **Checkpointing:** For long pipelines, save intermediate results
- **Data quality:** Validate at each stage, not just at input
- **Backpressure:** If a downstream system is slow, batch and queue upstream

### n8n Implementation

```
Trigger → HTTP Request (extract) → Set (clean) → HTTP Request (enrich) → Set (normalize) → Google Sheets / DB (load) → Summary
```

---

## API Gateway Pattern

**Use when:** You need to expose a unified API that orchestrates multiple backend services.

```mermaid
flowchart TD
    A["🌐 Client Request"] --> B["📨 Webhook<br/>/api/v1/resource"]
    B --> C["🔑 Auth Check"]
    C --> D["📋 Validate Input"]
    D --> E["⚙️ Business Logic"]
    E --> F["🌐 Service A"]
    E --> G["🌐 Service B"]
    F --> H["🔀 Merge Responses"]
    G --> H
    H --> I["📤 Format & Respond"]
```

### Key Considerations

- **Authentication:** Validate tokens/keys before any processing
- **Input validation:** Return 400 errors early for bad requests
- **Timeout handling:** Set timeouts on all outbound calls
- **Response formatting:** Return consistent JSON structures

### n8n Implementation

```
Webhook → IF (auth check) → IF (validate) → [HTTP Request A, HTTP Request B] → Merge → Set (format response) → Respond to Webhook
```

---

## Saga / Compensation Pattern

**Use when:** A multi-step process needs rollback capability if any step fails.

```mermaid
flowchart TD
    A["Start Transaction"] --> B["Step 1: Create Order"]
    B -->|Success| C["Step 2: Reserve Inventory"]
    C -->|Success| D["Step 3: Charge Payment"]
    D -->|Success| E["✅ Complete"]

    B -->|Fail| F["❌ Abort"]
    C -->|Fail| G["↩️ Cancel Order"]
    D -->|Fail| H["↩️ Release Inventory"]
    H --> G
    G --> F
```

### Key Considerations

- **Compensation actions:** Each step needs a defined rollback
- **Ordering:** Rollbacks execute in reverse order
- **Logging:** Record each step's outcome for audit
- **Partial state:** Handle the case where rollback itself fails

### n8n Implementation

```
Trigger → Step 1 (try) → IF (success?) → Step 2 (try) → IF (success?) → Step 3 (try) → IF (success?) → Done
                              ↓ (fail)                       ↓ (fail)                       ↓ (fail)
                           Log Error               Compensate Step 1              Compensate Steps 1+2
```

---

## Choosing the Right Pattern

| Scenario | Recommended Pattern |
|----------|-------------------|
| Receiving data from external services | Webhook Intake |
| Keeping two systems in sync | Scheduled Sync |
| Processing batches of items | Fan-Out / Fan-In |
| Handling multiple event types | Event Router |
| Production error resilience | Error Workflow |
| Multi-stage data processing | Data Pipeline |
| Building internal APIs | API Gateway |
| Multi-step transactions | Saga / Compensation |

Most production workflows combine 2–3 of these patterns. For example, a CRM sync might use **Scheduled Sync** + **Error Workflow** + **Fan-Out/Fan-In** for batch processing.
