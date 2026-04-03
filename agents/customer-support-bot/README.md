# Customer Support Bot

> An AI-powered n8n agent that automatically handles incoming customer queries and routes or resolves them without human intervention.

## Overview

This agent listens for incoming customer support messages (via webhook, email, or chat), uses an LLM to understand intent, and either responds automatically with a helpful answer or escalates to a human agent. It reduces response time and support load significantly.

## How It Works

1. **Trigger** – A customer sends a message (webhook / email / chat platform)
2. **Intent Classification** – The AI node classifies the query (billing, technical, general, etc.)
3. **Knowledge Lookup** – Searches a knowledge base or FAQ for a relevant answer
4. **Response Generation** – Drafts a context-aware reply using an LLM
5. **Output** – Sends the reply back to the customer, or escalates to a human if confidence is low

## Tools / Integrations Used

- n8n AI Agent node
- OpenAI GPT-4o (or Anthropic Claude)
- Webhook trigger
- (Optional) Slack / Email for escalation

## Setup

### Prerequisites
- n8n version: `>=1.30.0`
- An OpenAI or Anthropic API key

### Environment Variables / Credentials

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | Your OpenAI API key |
| `SUPPORT_EMAIL` | Email address to escalate tickets to (optional) |

### Import Steps
1. Import `workflow.json` into n8n via **Workflows → Import from file**
2. Add your OpenAI credential in n8n settings
3. Update the webhook URL in the Trigger node
4. (Optional) Configure the escalation Slack / Email node with your details
5. Activate the workflow

## Screenshots

<!-- Add screenshots of the n8n workflow canvas here -->

## Notes / Limitations

- Add your own FAQ / knowledge base content to the Knowledge Base node for best results
- Low-confidence responses are automatically flagged for human review
- Designed for single-language (English) support out of the box; can be extended for multilingual
