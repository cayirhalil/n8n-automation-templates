# 🤖 AI Content Pipeline

> Generates AI-powered content from a brief, formats the output, and distributes to Slack and webhooks.

## Flow Diagram

```mermaid
flowchart LR
    A["📨 Webhook<br/>Content Brief"] --> B["⚙️ Parse Request"]
    B --> C["🧠 OpenAI API<br/>GPT-4o-mini"]
    C --> D["📝 Format Output"]
    D --> E["💬 Slack Post"]
    D --> F["🌐 Webhook Delivery"]
```

## Overview

A production-ready content generation pipeline that:

1. Accepts a content brief via webhook (topic, type, tone, word limit)
2. Calls OpenAI's Chat Completions API with a structured prompt
3. Formats the response with metadata (model, tokens, timestamp)
4. Distributes in parallel to Slack and an outbound webhook

### Supported Content Types

| Type | Description |
|------|-------------|
| `blog_post` | Long-form blog article (default) |
| `social_post` | Short social media copy |
| `email_copy` | Email marketing content |
| `product_description` | Product/feature descriptions |
| `summary` | Summarize provided text |

## Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Webhook - Content Request | `n8n-nodes-base.webhook` | Receives content brief |
| 2 | Set - Parse Request | `n8n-nodes-base.set` | Extracts and defaults parameters |
| 3 | HTTP Request - OpenAI | `n8n-nodes-base.httpRequest` | Calls GPT API |
| 4 | Set - Format Output | `n8n-nodes-base.set` | Structures the response |
| 5 | Slack - Post Content | `n8n-nodes-base.slack` | Posts to Slack channel |
| 6 | HTTP Request - Webhook Delivery | `n8n-nodes-base.httpRequest` | Forwards to external endpoint |

## Setup Instructions

### 1. Configure OpenAI Credentials

Create an **HTTP Header Auth** credential in n8n:
- **Header Name:** `Authorization`
- **Header Value:** `Bearer sk-your-openai-api-key`

### 2. Configure Slack

Replace `YOUR_CHANNEL_ID` with your Slack channel ID and set up a Slack OAuth2 credential.

### 3. Configure Webhook Delivery (Optional)

Replace `YOUR_ENDPOINT` in the webhook delivery node, or remove it if you only need Slack output.

### 4. Test

```bash
curl -X POST https://your-n8n-instance.com/webhook/ai-content \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-secret-token-here" \
  -d '{
    "prompt": "Write about the benefits of workflow automation for small businesses",
    "type": "blog_post",
    "tone": "professional",
    "max_words": 300
  }'
```

## Expected Input

```json
{
  "prompt": "Your content topic or brief",
  "type": "blog_post",
  "tone": "professional",
  "max_words": 500
}
```

All fields except `prompt` have defaults and are optional.

## Customization

### Change the Model

Edit the `jsonBody` in the OpenAI node. Supported models:
- `gpt-4o-mini` (default — fast, cost-effective)
- `gpt-4o` (higher quality, higher cost)
- `gpt-3.5-turbo` (fastest, lowest cost)

### Add More Output Channels

Duplicate the Slack or HTTP Request node and connect it to "Set - Format Output" for additional distribution (email, Google Docs, CMS API, etc.).

### Token/Cost Management

The workflow caps `max_tokens` at `min(max_words * 2, 4096)`. Adjust this formula for your budget.

## Error Handling

- OpenAI API has a 60-second timeout
- Slack message truncates content at 2000 characters
- Pair with the [Error Handler Pattern](../error-handler-pattern/) for production use
