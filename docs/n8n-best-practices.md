# n8n Best Practices Guide

> Lessons learned from building and maintaining 15+ production n8n workflows.

## Table of Contents

- [Error Handling](#error-handling)
- [Credential Management](#credential-management)
- [Webhook Security](#webhook-security)
- [Performance Optimization](#performance-optimization)
- [Data Handling](#data-handling)
- [Workflow Organization](#workflow-organization)
- [Logging & Observability](#logging--observability)
- [Version Control](#version-control)
- [Testing](#testing)

---

## Error Handling

### Always Set an Error Workflow

Every production workflow should have an Error Workflow configured. Use the [Error Handler Pattern](../templates/error-handler-pattern/) as a starting point.

```
Workflow Settings → Error Workflow → Select your error handler
```

### Use Try/Catch Patterns

For critical nodes, route error outputs explicitly rather than relying on the global error handler:

```mermaid
flowchart LR
    A[Node] -->|Success| B[Continue]
    A -->|Error| C[Handle Error]
    C --> D[Log + Alert]
```

### Implement Retry Logic

- Use **exponential backoff** (not fixed intervals) to avoid overwhelming failing services
- Set a **maximum retry count** (3 is a good default)
- **Don't retry** authentication errors (401/403) — they won't self-resolve
- Log every retry attempt for debugging

### Fail Gracefully

- Provide **default values** for optional fields: `{{ $json.name || 'Unknown' }}`
- Use the **IF node** to validate data before passing it to external APIs
- Return meaningful error messages to webhook callers

---

## Credential Management

### Never Hardcode Secrets

- Always use n8n's **Credential system** — never paste API keys into node parameters
- Use **HTTP Header Auth** or **OAuth2** credential types
- For custom APIs, use **Generic Credential Type** with header auth

### Credential Naming Convention

Use descriptive, consistent names:

```
✅ google-sheets-production
✅ slack-ops-channel
✅ openai-api-v1

❌ my credentials
❌ test
❌ Untitled
```

### Rotate Credentials

- Set calendar reminders for API key rotation
- After rotation, test all workflows using the credential
- Keep a record of which workflows use which credentials

### Environment Separation

- Use **separate credentials** for development and production
- Never test with production API keys
- Use n8n's environment variables for instance-level config:

```
N8N_ENCRYPTION_KEY=your-encryption-key
```

---

## Webhook Security

### Authentication

Always protect webhook endpoints:

1. **Header Auth** — Require a secret header (`X-Webhook-Secret: your-token`)
2. **Basic Auth** — Username/password in the Authorization header
3. **HMAC Validation** — Verify request signatures from known senders (GitHub, Stripe, etc.)

### IP Allow-Listing

If your n8n instance is behind a reverse proxy (nginx, Cloudflare):

```nginx
# Only allow known sender IPs
location /webhook/ {
    allow 192.168.1.0/24;
    deny all;
    proxy_pass http://n8n:5678;
}
```

### Rate Limiting

Protect against abuse:

```nginx
limit_req_zone $binary_remote_addr zone=webhooks:10m rate=10r/s;

location /webhook/ {
    limit_req zone=webhooks burst=20 nodelay;
    proxy_pass http://n8n:5678;
}
```

### Webhook Path Naming

Use **non-guessable paths** in production:

```
✅ /webhook/intake-7f3a9b2c-email
❌ /webhook/email
❌ /webhook/test
```

---

## Performance Optimization

### Batch Operations

- Use **Split In Batches** node for large datasets (>100 items)
- Set appropriate batch sizes (10–50 items per batch)
- Add a **Wait** node between batches to avoid rate limits

### Memory Management

- Avoid loading entire large files into memory
- Use **streaming** for file operations when possible
- Clear unnecessary data with **Set** nodes (keep only needed fields)

### Execution Settings

```json
{
  "saveManualExecutions": true,
  "saveDataSuccessExecution": "none",
  "saveDataErrorExecution": "all",
  "executionTimeout": 300
}
```

- Save **error executions** always (for debugging)
- Save **success executions** only when needed (saves storage)
- Set **execution timeouts** to prevent runaway workflows

### Parallel Execution

- n8n processes items in sequence by default
- For independent operations, split into parallel branches
- Use the **Merge** node to rejoin parallel paths

```mermaid
flowchart LR
    A[Data] --> B[Branch 1: API Call A]
    A --> C[Branch 2: API Call B]
    B --> D[Merge Results]
    C --> D
```

### Caching

For data that doesn't change often:
- Cache API responses in a Google Sheet or database
- Check cache before making expensive API calls
- Set a TTL (time-to-live) for cached data

---

## Data Handling

### Validate Early

Add validation nodes near the start of your workflow:

```javascript
// In a Set or Code node
if (!$json.email || !$json.email.includes('@')) {
  throw new Error('Invalid email: ' + $json.email);
}
```

### Sanitize Inputs

- Strip HTML from user input before storing
- Validate URLs before making HTTP requests
- Truncate long strings to prevent storage issues

### Handle Empty Results

Always account for the "no data" case:

```mermaid
flowchart LR
    A[Fetch Data] --> B{Has Items?}
    B -->|Yes| C[Process]
    B -->|No| D[Skip / Notify]
```

### Date/Time Handling

- Always store timestamps in **ISO 8601** format: `{{ $now.toISO() }}`
- Be explicit about timezones
- Use n8n's built-in date functions for manipulation

---

## Workflow Organization

### Naming Convention

```
[Category] - Descriptive Name - Version

Examples:
✅ [Sync] CRM Contact Sync - v2
✅ [Intake] Email to Sheets Pipeline
✅ [Alert] Error Handler - Production

❌ Untitled workflow
❌ test 2
❌ copy of copy of workflow
```

### Use Tags

Organize workflows with consistent tags:

- `production` / `development` / `deprecated`
- Integration name: `google-sheets`, `slack`, `openai`
- Category: `sync`, `intake`, `alert`, `report`

### Keep Workflows Focused

- One workflow = one responsibility
- If a workflow does 5+ unrelated things, split it
- Use **sub-workflows** (Execute Workflow node) for shared logic

### Add Sticky Notes

Use **Sticky Note** nodes to document:
- What the workflow does
- Required credentials
- Expected input format
- Known limitations

---

## Logging & Observability

### Structured Error Logging

Log errors to a persistent store (Google Sheets, database, or logging service):

| Field | Purpose |
|-------|---------|
| `timestamp` | When the error occurred |
| `workflow_name` | Which workflow failed |
| `node_name` | Which node failed |
| `error_message` | What went wrong |
| `execution_id` | Link to the execution |
| `severity` | warning / error / critical |

### Execution Monitoring

- Review the **Executions** list daily/weekly
- Watch for patterns: same node failing, specific time-of-day failures
- Set up alerts for failed executions (use the Error Handler Pattern)

### Audit Trail

For compliance-sensitive workflows:
- Log every incoming webhook payload (redact PII)
- Log every outbound API call
- Track data transformations

---

## Version Control

### Export Workflows as JSON

- Export workflows regularly and store in Git
- Use meaningful commit messages: `feat: add retry logic to CRM sync`
- Review diffs before deploying changes

### Environment-Specific Config

Use n8n's **environment variables** for values that change between environments:

```
{{ $env.CRM_API_URL }}
{{ $env.SLACK_CHANNEL_ID }}
```

### Deployment Process

```mermaid
flowchart LR
    A[Develop Locally] --> B[Export JSON]
    B --> C[Git Commit]
    C --> D[Review / PR]
    D --> E[Import to Production]
    E --> F[Test & Activate]
```

---

## Testing

### Manual Testing Checklist

Before activating a workflow:

- [ ] Test with valid, expected input
- [ ] Test with missing/optional fields
- [ ] Test with invalid input (bad email, wrong format)
- [ ] Test with empty input
- [ ] Test with large input (many items)
- [ ] Verify error handling triggers correctly
- [ ] Check all credentials are set to production values

### Use Test Webhooks

n8n provides test webhook URLs — use them during development:

```
Production: https://your-n8n.com/webhook/path
Test:       https://your-n8n.com/webhook-test/path
```

### Monitor After Activation

- Watch the first 10 executions closely
- Check that data lands correctly in target systems
- Verify error alerts fire when they should
