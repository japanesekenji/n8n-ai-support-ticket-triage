# AI Support Ticket Triage Automation

An AI-powered support ticket triage workflow built with **n8n**, **Google Gemini**, **JavaScript**, **Slack**, **Trello**, and **Docker**.

This project receives support ticket requests through a webhook, classifies the ticket using an LLM, parses the AI output into structured JSON, and routes the ticket based on priority.

Critical tickets are sent to Slack for immediate attention. Non-critical tickets are created as Trello cards for tracking.

## Workflow

```text
Webhook
   ↓
Google Gemini LLM
   ↓
JavaScript Parser
   ↓
IF priority == critical
   ├── True  → Slack urgent alert
   └── False → Trello card creation
```

## Tech Stack
- n8n
- Google Gemini
- JavaScript
- Slack API
- Trello API
- Docker
- Webhooks
- JSON parsing

## Features
- Webhook-based ticket intake
- AI ticket classification
- Priority, category, sentiment, and summary extraction
- JavaScript-based JSON parsing and fallback handling
- Slack alert for critical tickets
- Trello card creation for non-critical tickets
- Docker-ready local setup
- Sample test payloads

## AI Output Format
```json
{
  "category": "urgent_incident",
  "priority": "critical",
  "sentiment": "angry",
  "summary": "The production portal is down, preventing all users from logging in."
}
```

## Screenshots

### Workflow Overview
![Workflow Overview](docs/screenshots/workflow-overview.png)

### Slack Critical Alert
![Slack Critical Alert](docs/screenshots/slack-alert.png)

### Trello Card Created
![Trello Card Created](docs/screenshots/trello-card.png)

### Execution History
![Execution History](docs/screenshots/execution-history.png)

## How to Run Locally

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/n8n-ai-support-ticket-triage.git
cd n8n-ai-support-ticket-triage
```

2. Create your local environment file:
```bash
copy .env.example .env
```

3. Start n8n:
```bash
docker compose up -d
```

4. Open n8n:
```text
http://localhost:5678
```

5. Import the workflow:
```text
workflows/ai-support-ticket-triage.json
```

6. Configure your own credentials in n8n:
- Google Gemini
- Slack
- Trello

## Test Scenarios

### Critical Ticket
Expected result:
- AI classifies priority as critical
- Workflow goes to the true branch
- Slack alert is sent

### Normal Ticket
Expected result:
- AI classifies priority as low
- Workflow goes to the false branch
- Trello card is created

## Security Notes
This repository does not include real API keys, tokens, credentials, or production webhook URLs.

Do not commit:
- `.env`
- Slack bot tokens
- Trello tokens
- Gemini API keys
- n8n credential exports
- Production webhook URLs

## What I Learned
- Building AI-powered automation workflows
- Using LLMs for business process classification
- Handling structured JSON responses from AI
- Debugging OAuth scopes and API permissions
- Integrating Slack and Trello with n8n
- Creating a Docker-ready automation portfolio project