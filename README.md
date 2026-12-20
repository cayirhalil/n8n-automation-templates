<p align="center">
  <img src="https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-logo.png" alt="n8n" width="120" />
</p>

<h1 align="center">n8n Automation Templates</h1>

<p align="center">
  <strong>Production-ready n8n workflow templates for common integration patterns</strong>
</p>

<p align="center">
  <a href="#templates"><img src="https://img.shields.io/badge/templates-5-blue?style=flat-square" alt="Templates" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License" /></a>
  <a href="https://n8n.io"><img src="https://img.shields.io/badge/platform-n8n-orange?style=flat-square" alt="n8n" /></a>
  <a href="https://github.com/cayirhalil"><img src="https://img.shields.io/badge/author-cayirhalil-purple?style=flat-square" alt="Author" /></a>
  <img src="https://img.shields.io/badge/n8n-%3E%3D1.20-brightgreen?style=flat-square" alt="n8n version" />
</p>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Templates](#templates)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Best Practices](#best-practices)
- [Contributing](#contributing)
- [License](#license)

## Overview

A curated collection of **production-tested n8n workflow templates** built from real-world integration experience across 15+ automation projects. Each template is fully importable into n8n, uses generic placeholder credentials, and follows enterprise-grade patterns for error handling, logging, and scalability.

**What's inside:**

| Template | Category | Key Integrations |
|----------|----------|-----------------|
| [Email-to-Sheets Pipeline](#-email-to-sheets-pipeline) | Data Ingestion | Webhook, Google Sheets |
| [Document OCR Classifier](#-document-ocr-classifier) | Document Processing | HTTP Request, Document AI, Routing |
| [CRM Contact Sync](#-crm-contact-sync) | Data Synchronization | CRM API, Google Sheets, Slack |
| [AI Content Pipeline](#-ai-content-pipeline) | AI/Content | OpenAI, Slack, Webhooks |
| [Error Handler Pattern](#-error-handler-pattern) | Infrastructure | Error Workflow, Google Sheets, Slack |

## Architecture

### High-Level Integration Map

```mermaid
graph TB
    subgraph "Trigger Layer"
        W[Webhook Triggers]
        C[Cron / Schedule]
        E[Event-Based]
    end

    subgraph "Processing Layer"
        T[Transform & Map]
        V[Validate & Filter]
        AI[AI Processing]
        OCR[OCR / Document AI]
    end

    subgraph "Output Layer"
        GS[Google Sheets]
        SL[Slack Notifications]
        API[External APIs]
        WH[Outbound Webhooks]
    end

    subgraph "Cross-Cutting"
        ERR[Error Handler]
        LOG[Audit Logging]
        RT[Retry Logic]
    end

    W --> T
    C --> V
    E --> T
    T --> AI
    T --> OCR
    V --> GS
    AI --> SL
    AI --> WH
    OCR --> API
    T --> GS

    ERR -.-> LOG
    ERR -.-> SL
    RT -.-> T
```

### Template Interaction Pattern

```mermaid
flowchart LR
    A[Inbound Event] --> B{Router}
    B -->|Email| C[Email-to-Sheets]
    B -->|Document| D[OCR Classifier]
    B -->|Schedule| E[CRM Sync]
    B -->|Content Request| F[AI Pipeline]

    C --> G[Google Sheets]
    D --> H[Categorized Output]
    E --> G
    F --> I[Published Content]

    C & D & E & F -.->|on failure| J[Error Handler]
    J --> K[Slack Alert]
    J --> L[Error Log]
```

## Templates

### 📧 Email-to-Sheets Pipeline

**Path:** `templates/email-to-sheets-pipeline/`

Receives inbound emails via webhook, extracts structured data (sender, subject, body, timestamp), and appends rows to a Google Sheet — ideal for lead capture, support ticket intake, or form submission logging.

```mermaid
flowchart LR
    A[Webhook] --> B[Extract Fields]
    B --> C[Format Data]
    C --> D[Google Sheets]
```

**Key Features:** Webhook authentication, field extraction with fallback defaults, timestamp normalization

[→ Full Documentation](templates/email-to-sheets-pipeline/README.md)

---

### 📄 Document OCR Classifier

**Path:** `templates/document-ocr-classifier/`

Processes document URLs through OCR, classifies the extracted text by category (invoice, contract, ID document, other), and routes results to category-specific endpoints.

```mermaid
flowchart LR
    A[Webhook] --> B[Fetch Document]
    B --> C[OCR / Document AI]
    C --> D[Classify]
    D -->|Invoice| E[Invoice Handler]
    D -->|Contract| F[Contract Handler]
    D -->|ID Doc| G[ID Handler]
    D -->|Other| H[Default Handler]
```

**Key Features:** Multi-format support, confidence scoring, conditional routing, error recovery

[→ Full Documentation](templates/document-ocr-classifier/README.md)

---

### 🔄 CRM Contact Sync

**Path:** `templates/crm-contact-sync/`

Scheduled workflow that fetches contacts from a CRM API, compares them against a Google Sheet master list, creates/updates missing or stale records, and posts a sync summary to Slack.

```mermaid
flowchart LR
    A[Cron Trigger] --> B[Fetch CRM Contacts]
    B --> C[Fetch Sheet Data]
    C --> D[Compare & Diff]
    D --> E[Update Sheet]
    E --> F[Slack Summary]
```

**Key Features:** Incremental sync, deduplication, conflict resolution, audit trail

[→ Full Documentation](templates/crm-contact-sync/README.md)

---

### 🤖 AI Content Pipeline

**Path:** `templates/ai-content-pipeline/`

Accepts a content brief via webhook, generates content using OpenAI's GPT API, formats the output, and distributes to Slack and/or an outbound webhook.

```mermaid
flowchart LR
    A[Webhook] --> B[OpenAI API]
    B --> C[Format Output]
    C --> D[Slack Post]
    C --> E[Webhook Delivery]
```

**Key Features:** Prompt templating, token limit management, multi-channel output, rate limiting

[→ Full Documentation](templates/ai-content-pipeline/README.md)

---

### 🛡️ Error Handler Pattern

**Path:** `templates/error-handler-pattern/`

Reusable error-handling workflow that catches failures from any connected workflow, implements retry logic, logs errors to Google Sheets, and sends Slack alerts for critical failures.

```mermaid
flowchart LR
    A[Error Trigger] --> B{Retry?}
    B -->|Yes| C[Wait & Retry]
    C -->|Success| D[Log Success]
    C -->|Fail| E[Log Error]
    B -->|Max Retries| E
    E --> F[Slack Alert]
    E --> G[Google Sheets Log]
```

**Key Features:** Configurable retry count, exponential backoff, severity classification, structured error logging

[→ Full Documentation](templates/error-handler-pattern/README.md)

---

## Quick Start

### Prerequisites

- **n8n** ≥ 1.20 (self-hosted or n8n Cloud)
- Credentials configured for the services you need (Google Sheets, Slack, OpenAI, etc.)

### Import a Template

1. **Copy the workflow JSON** from any `templates/*/workflow.json` file
2. In n8n, go to **Workflows → Import from File** (or paste JSON)
3. **Update credentials** — each workflow uses placeholder credential names like `google-sheets-credentials` or `slack-credentials`; map them to your actual saved credentials
4. **Update placeholder URLs/IDs** — replace `YOUR_SPREADSHEET_ID`, `YOUR_CHANNEL`, etc.
5. **Activate** the workflow

### Clone & Browse Locally

```bash
git clone https://github.com/cayirhalil/n8n-automation-templates.git
cd n8n-automation-templates
```

## Project Structure

```
n8n-automation-templates/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── n8n-best-practices.md
│   └── architecture-patterns.md
└── templates/
    ├── email-to-sheets-pipeline/
    │   ├── workflow.json
    │   └── README.md
    ├── document-ocr-classifier/
    │   ├── workflow.json
    │   └── README.md
    ├── crm-contact-sync/
    │   ├── workflow.json
    │   └── README.md
    ├── ai-content-pipeline/
    │   ├── workflow.json
    │   └── README.md
    └── error-handler-pattern/
        ├── workflow.json
        └── README.md
```

## Best Practices

See the full [Best Practices Guide](docs/n8n-best-practices.md) covering:

- ✅ Error handling & retry strategies
- ✅ Credential management & security
- ✅ Webhook security (HMAC, IP allow-listing)
- ✅ Performance optimization & memory management
- ✅ Logging & observability
- ✅ Version control for workflows

## Contributing

Contributions are welcome! To add a new template:

1. Fork this repository
2. Create a folder in `templates/` with your workflow name
3. Include a `workflow.json` (importable, placeholder credentials) and `README.md`
4. Update the root `README.md` table
5. Open a Pull Request

## Author

**Halil Can Çayır** — Automation & Integration Developer

- GitHub: [@cayirhalil](https://github.com/cayirhalil)

Built with experience from 15+ production n8n workflows spanning document processing, CRM synchronization, AI-powered pipelines, and enterprise integration patterns.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
