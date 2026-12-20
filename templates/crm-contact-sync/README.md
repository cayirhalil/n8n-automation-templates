# 🔄 CRM Contact Sync

> Scheduled sync that pulls new CRM contacts into Google Sheets and posts a summary to Slack.

## Flow Diagram

```mermaid
flowchart TD
    A["⏰ Schedule Trigger<br/>Every 6 Hours"] --> B["🌐 Fetch CRM Contacts"]
    A --> C["📊 Read Google Sheets"]
    B --> D["🔀 Merge Node<br/>Find New Contacts"]
    C --> D
    D --> E["⚙️ Format Contact Data"]
    E --> F["📊 Append to Sheets"]
    F --> G["💬 Slack Summary"]
```

## Overview

Keeps a Google Sheet in sync with a CRM system by running on a 6-hour schedule. The workflow:

1. Fetches recently updated contacts from the CRM API
2. Reads the existing contact list from Google Sheets
3. Compares by email to identify new/missing entries
4. Appends new contacts with standardized formatting
5. Sends a Slack summary with the sync count

### Use Cases

- **Sales pipeline tracking** — keep a shared sheet current with CRM data
- **Cross-team visibility** — ops/finance teams see contacts without CRM access
- **Audit trail** — timestamped sync records for compliance

## Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Schedule Trigger | `n8n-nodes-base.scheduleTrigger` | Runs every 6 hours |
| 2 | HTTP Request - Fetch CRM Contacts | `n8n-nodes-base.httpRequest` | Pulls contacts updated in the last 6h |
| 3 | Google Sheets - Read Existing | `n8n-nodes-base.googleSheets` | Reads current sheet data for comparison |
| 4 | Merge - Find New Contacts | `n8n-nodes-base.merge` | Identifies contacts not yet in the sheet |
| 5 | Set - Format Contact Data | `n8n-nodes-base.set` | Standardizes fields |
| 6 | Google Sheets - Append New Contacts | `n8n-nodes-base.googleSheets` | Writes new contacts |
| 7 | Slack - Send Summary | `n8n-nodes-base.slack` | Posts sync report |

## Setup Instructions

### 1. Configure CRM API

Replace `YOUR_CRM_API` with your CRM's API base URL. The workflow expects a JSON response with contact objects containing: `first_name`, `last_name`, `email`, `phone`, `company`.

Compatible CRMs (adjust endpoint and auth):
- HubSpot: `https://api.hubapi.com/crm/v3/objects/contacts`
- Pipedrive: `https://api.pipedrive.com/v1/persons`
- Salesforce: `https://your-instance.salesforce.com/services/data/v57.0/query`

### 2. Configure Google Sheets

Create a spreadsheet with a "Contacts" sheet and these headers:

| full_name | email | phone | company | source | synced_at |
|-----------|-------|-------|---------|--------|-----------|

Replace `YOUR_SPREADSHEET_ID` in both Google Sheets nodes.

### 3. Configure Slack

Replace `YOUR_CHANNEL_ID` with your target Slack channel ID.

### 4. Set Up Credentials

Required n8n credentials:
- **HTTP Header Auth** for CRM API (`Authorization: Bearer {token}`)
- **Google Sheets OAuth2** for spreadsheet access
- **Slack OAuth2** for posting messages

### 5. Adjust Schedule

The default is every 6 hours. Modify the Schedule Trigger node to change the frequency. Ensure the `updated_since` query parameter matches your interval.

## Merge Strategy

The Merge node uses `mergeByFields` on the `email` field with `keepNonMatches` from Input 1 (CRM data). This means:

- Contacts in CRM but **not** in Sheets → **added**
- Contacts already in Sheets → **skipped** (no duplicates)
- Contacts deleted from CRM → **not removed** from Sheets (append-only)

For full bidirectional sync, add a second Merge node to detect deletions.

## Error Handling

- CRM API request has a 30-second timeout
- Pair with the [Error Handler Pattern](../error-handler-pattern/) for production resilience
