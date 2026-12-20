# 🛡️ Error Handler Pattern

> Reusable error workflow with retry logic, structured logging, and Slack alerts.

## Flow Diagram

```mermaid
flowchart TD
    A["⚡ Error Trigger<br/>Catches workflow failures"] --> B["⚙️ Parse Error Details<br/>Extract context & classify"]
    B --> C{"🔀 Should Retry?<br/>retries < 3 AND<br/>not critical"}
    C -->|Yes| D["⏳ Wait<br/>Exponential Backoff"]
    D --> E["🔄 Retry Execution"]
    C -->|No| F["📊 Google Sheets<br/>Log Error"]
    F --> G["🚨 Slack Alert"]
```

## Overview

A foundational error-handling workflow that every production n8n deployment should use. It:

1. **Catches errors** from any workflow that sets this as its Error Workflow
2. **Classifies severity** — `warning` (timeouts), `critical` (auth failures), `error` (everything else)
3. **Retries automatically** with exponential backoff (5s → 10s → 20s), up to 3 attempts
4. **Logs all errors** to a Google Sheet for audit and analysis
5. **Alerts via Slack** with severity-appropriate messaging

### Severity Classification

| Severity | Trigger | Auto-Retry | Slack Emoji |
|----------|---------|------------|-------------|
| `warning` | Timeout errors | ✅ Yes | 🔄 |
| `error` | General failures | ✅ Yes | ⚠️ |
| `critical` | 401/403 auth errors | ❌ No | ⛔ |

## Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Error Trigger | `n8n-nodes-base.errorTrigger` | Catches errors from connected workflows |
| 2 | Set - Parse Error Details | `n8n-nodes-base.set` | Extracts error context, classifies severity |
| 3 | IF - Should Retry | `n8n-nodes-base.if` | Decides retry vs. log-and-alert |
| 4 | Wait - Exponential Backoff | `n8n-nodes-base.wait` | Waits 2^n × 5 seconds |
| 5 | HTTP Request - Retry Execution | `n8n-nodes-base.httpRequest` | Retries the failed execution |
| 6 | Google Sheets - Log Error | `n8n-nodes-base.googleSheets` | Appends error to log sheet |
| 7 | Slack - Alert | `n8n-nodes-base.slack` | Sends formatted alert |

## Setup Instructions

### 1. Import the Workflow

Import `workflow.json` and activate it.

### 2. Create Error Log Spreadsheet

Create a Google Sheet with an "Error Log" tab and these headers:

| workflow_name | workflow_id | error_message | error_node | execution_id | execution_url | timestamp | retry_count | severity |
|---------------|------------|---------------|------------|--------------|---------------|-----------|-------------|----------|

Replace `YOUR_ERROR_LOG_SPREADSHEET_ID` in the Google Sheets node.

### 3. Configure Slack

Replace `YOUR_ALERTS_CHANNEL_ID` with your alerts/ops channel ID.

### 4. Connect to Other Workflows

In any workflow you want to protect:
1. Go to **Settings** (gear icon)
2. Under **Error Workflow**, select "Error Handler Pattern"
3. Save

Now any unhandled error in that workflow triggers this handler.

### 5. Configure Credentials

- **Google Sheets OAuth2** for error logging
- **Slack OAuth2** for alert posting

## Retry Logic

The retry system uses **exponential backoff**:

| Retry # | Wait Time | Total Elapsed |
|---------|-----------|---------------|
| 1st | 5 seconds | 5s |
| 2nd | 10 seconds | 15s |
| 3rd | 20 seconds | 35s |
| (max) | — | Logs & alerts |

Critical errors (authentication failures) skip retries entirely — these require credential updates, not waiting.

## Customization

### Adjust Max Retries

Change the `rightValue` in the IF node's first condition (default: `3`).

### Add Email Alerts

Add an email node after the Slack node for critical errors:

```
IF severity === 'critical' → Send Email to ops@company.com
```

### Add PagerDuty / Opsgenie Integration

For on-call escalation, add an HTTP Request node that calls your incident management API when severity is `critical`.

## Best Practices

- Set this as the Error Workflow for **every** production workflow
- Review the error log spreadsheet weekly for patterns
- Set up Slack channel alerts to go to `#ops-alerts` or similar
- Consider archiving the error log monthly to keep the sheet manageable
