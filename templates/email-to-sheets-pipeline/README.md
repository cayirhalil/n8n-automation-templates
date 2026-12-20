# 📧 Email-to-Sheets Pipeline

> Captures inbound email data via webhook and logs it to Google Sheets in real time.

## Flow Diagram

```mermaid
flowchart LR
    A["📨 Webhook<br/>POST /email-intake"] --> B["⚙️ Set Node<br/>Extract Fields"]
    B --> C["📊 Google Sheets<br/>Append Row"]
    C --> D["✅ Response<br/>Success Confirmation"]
```

## Overview

This workflow provides a simple, reliable pipeline for capturing email metadata and content into a Google Sheet. Common use cases include:

- **Lead capture** — log inbound sales emails from a web form
- **Support ticket intake** — record customer emails for triage
- **Form submission logging** — archive form data sent as email

## Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Webhook - Email Intake | `n8n-nodes-base.webhook` | Receives POST requests with email payload |
| 2 | Set - Extract Email Fields | `n8n-nodes-base.set` | Maps sender, subject, body, timestamp, attachment flag |
| 3 | Google Sheets - Append Row | `n8n-nodes-base.googleSheets` | Appends extracted data as a new row |
| 4 | Set - Response | `n8n-nodes-base.set` | Returns success confirmation |

## Setup Instructions

### 1. Import the Workflow

Import `workflow.json` into your n8n instance via **Workflows → Import from File**.

### 2. Configure Credentials

- Create a **Google Sheets OAuth2** credential in n8n
- Assign it to the "Google Sheets - Append Row" node

### 3. Create the Google Sheet

Create a spreadsheet with these column headers in Row 1:

| sender | subject | body | received_at | has_attachments |
|--------|---------|------|-------------|-----------------|

### 4. Update Spreadsheet ID

Replace `YOUR_SPREADSHEET_ID` in the Google Sheets node with your actual spreadsheet ID (from the URL: `https://docs.google.com/spreadsheets/d/{SPREADSHEET_ID}/edit`).

### 5. Configure Webhook Auth (Recommended)

The webhook uses Header Auth by default. Configure an authentication header to prevent unauthorized access:

```
Header Name: X-Webhook-Secret
Header Value: your-secret-token-here
```

### 6. Activate

Toggle the workflow to **Active** and test with a POST request:

```bash
curl -X POST https://your-n8n-instance.com/webhook/email-intake \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-secret-token-here" \
  -d '{
    "from": "alice@example.com",
    "subject": "Partnership Inquiry",
    "text": "Hi, I would like to discuss a potential partnership.",
    "attachments": false
  }'
```

## Expected Input

```json
{
  "from": "sender@example.com",
  "subject": "Email Subject Line",
  "text": "Plain text body of the email",
  "attachments": true
}
```

## Error Handling

- Missing fields default to safe fallbacks (`unknown@example.com`, `(No Subject)`, empty body)
- Pair with the [Error Handler Pattern](../error-handler-pattern/) for production use
