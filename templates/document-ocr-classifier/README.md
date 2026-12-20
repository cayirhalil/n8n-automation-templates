# 📄 Document OCR Classifier

> Fetches documents, extracts text via OCR, classifies by category, and routes to the appropriate handler.

## Flow Diagram

```mermaid
flowchart TD
    A["📨 Webhook<br/>POST /document-ocr"] --> B["🌐 HTTP Request<br/>Fetch Document"]
    B --> C["🔍 HTTP Request<br/>OCR / Document AI"]
    C --> D["⚙️ Set Node<br/>Classify Text"]
    D --> E{"🔀 Switch<br/>Route by Category"}
    E -->|Invoice| F["💰 Invoice Handler"]
    E -->|Contract| G["📋 Contract Handler"]
    E -->|ID Document| H["🪪 ID Handler"]
    E -->|Other| I["📁 Default Handler"]
```

## Overview

This workflow automates document intake and classification — a common bottleneck in operations, HR, and finance teams. It:

1. Accepts a document URL via webhook
2. Downloads the document (PDF, image, etc.)
3. Sends it to an OCR/Document AI API for text extraction
4. Classifies the content based on keyword matching
5. Routes the extracted data to category-specific endpoints

### Supported Categories

| Category | Detection Keywords | Example Documents |
|----------|-------------------|-------------------|
| `invoice` | invoice, total due, payment | Supplier invoices, receipts |
| `contract` | agreement, hereby, parties | Employment contracts, NDAs |
| `id_document` | passport, identity, national id | ID cards, passports |
| `other` | (fallback) | Unrecognized documents |

## Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Webhook - Document Input | `n8n-nodes-base.webhook` | Receives document URL via POST |
| 2 | HTTP Request - Fetch Document | `n8n-nodes-base.httpRequest` | Downloads the document as binary |
| 3 | HTTP Request - OCR API | `n8n-nodes-base.httpRequest` | Sends document to OCR service |
| 4 | Set - Classify Document | `n8n-nodes-base.set` | Extracts text, scores confidence, assigns category |
| 5 | Switch - Route by Category | `n8n-nodes-base.switch` | Routes to category-specific output |
| 6–9 | HTTP Request - Handlers | `n8n-nodes-base.httpRequest` | Category-specific downstream endpoints |

## Setup Instructions

### 1. Import & Configure OCR API

Replace `YOUR_OCR_API_ENDPOINT` and `YOUR_OCR_API_KEY` in the "HTTP Request - OCR API" node. Compatible with:

- **Google Document AI** — `https://documentai.googleapis.com/v1/projects/{PROJECT}/locations/{LOC}/processors/{PROC}:process`
- **Azure Form Recognizer** — `https://{endpoint}.cognitiveservices.azure.com/formrecognizer/documentModels/{model}:analyze`
- **AWS Textract** — via HTTP endpoint or n8n AWS nodes
- Any OCR API that returns extracted text in JSON

### 2. Configure Downstream Handlers

Replace `YOUR_ENDPOINT` in each handler node with your actual API endpoints:

- Invoice Handler → your invoice processing system
- Contract Handler → your contract management system
- ID Document Handler → your identity verification system
- Default Handler → a catch-all queue for manual review

### 3. Test

```bash
curl -X POST https://your-n8n-instance.com/webhook/document-ocr \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-secret-token-here" \
  -d '{"document_url": "https://example.com/sample-invoice.pdf"}'
```

## Expected Input

```json
{
  "document_url": "https://example.com/path/to/document.pdf"
}
```

## Customizing Classification

The classification logic lives in the "Set - Classify Document" node. To add new categories or use ML-based classification:

1. Add new keyword groups in the JavaScript expression
2. Add corresponding outputs in the Switch node
3. Add new handler nodes for each category

For ML-based classification, replace the keyword logic with an HTTP call to a classification model endpoint.

## Error Handling

- Document fetch has a 30-second timeout
- OCR API has a 60-second timeout
- Pair with the [Error Handler Pattern](../error-handler-pattern/) for retry logic and alerting
