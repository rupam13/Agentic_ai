# n8n AI Agents Showcase

A collection of AI agents built with [n8n](https://n8n.io/) — covering automation, customer support, data processing, and more.

Each agent folder contains:
- A `README.md` describing what it does, how it works, and how to use it
- A `workflow.json` you can import directly into n8n
- Screenshots (where applicable)

---

## Agents

| Agent | Description | Category |
|-------|-------------|----------|
| [Customer Support Bot](./agents/customer-support-bot/) | AI-powered agent that handles customer queries automatically | Support |

> More agents coming soon. Check back often!

---

## Getting Started

### Prerequisites
- [n8n](https://n8n.io/) (self-hosted or cloud)
- An OpenAI / Anthropic API key (depending on the agent)

### Import a Workflow
1. Open your n8n instance
2. Go to **Workflows → Import from file**
3. Select the `workflow.json` from any agent folder
4. Configure your credentials and environment variables as described in the agent's `README.md`
5. Activate the workflow

---

## Repository Structure

```
Agentic_ai/
├── README.md                        ← You are here
└── agents/
    ├── _template/                   ← Copy this to create a new agent entry
    │   ├── README.md
    │   └── workflow.json
    └── customer-support-bot/
        ├── README.md
        ├── workflow.json
        └── screenshots/
```

---

## Contributing / Adding a New Agent

1. Copy `agents/_template/` and rename it to your agent name (use kebab-case)
2. Fill in the `README.md` template
3. Export your n8n workflow as JSON and save it as `workflow.json`
4. Add a row to the table above
5. Open a pull request

---

## License

MIT
