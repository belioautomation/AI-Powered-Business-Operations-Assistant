# AI-Powered Business Operations Assistant

**Turn natural-language order requests into real database operations.**

An AI-powered business operations assistant built with **n8n, Google Gemini, and PostgreSQL**. It receives requests through a webhook, interprets the user's intent, validates the required parameters, calls a dedicated order-management workflow, and returns a structured response based on database results.

> **Portfolio project** · AI Agents · n8n Automation · API Integration · PostgreSQL

<p align="center">
  <a href="demo/business-operations-assistant-demo.mp4"><strong>▶ Watch the Project Demo</strong></a>
  &nbsp; · &nbsp;
  <a href="#getting-started">Getting Started</a>
  &nbsp; · &nbsp;
  <a href="#project-structure">Project Structure</a>
</p>

---

## Demo

See the assistant's architecture and a working request-to-response example in the recorded walkthrough.

**[▶ Watch the 2-minute, 34-second demonstration](demo/business-operations-assistant-demo.mp4)**

The recording covers:
- The main **Business Operations Assistant** workflow in n8n.
- The **BOA - Order Management Tool** sub-workflow and its operation routes.
- PostgreSQL query execution and returned order records.
- A Postman request to retrieve pending orders and its successful HTTP response.

For a detailed walkthrough, see the [demo documentation](demo/README.md).

## Why This Project?

Business teams often need to retrieve order information from databases. This project demonstrates how a user can ask for that information in plain language instead of manually preparing database queries.

For example, a user can send:

- “Show me all pending orders.”
- “Retrieve order SAMPLE-BOA-001.”
- “Show all completed orders.”
- “Find all cancelled orders.”

The AI Agent interprets the request and routes supported order operations to the connected workflow. Database-backed answers are based on tool results rather than invented records.

## Key Features

- **Natural-language interaction** — accepts everyday-language order requests.
- **AI-powered intent understanding** — uses Google Gemini through an n8n AI Agent.
- **Modular workflow design** — separates request interpretation from order execution.
- **Order retrieval** — supports pending-order lists, lookup by order ID, and status filtering.
- **Input validation** — checks required parameters and supported statuses before execution.
- **PostgreSQL integration** — retrieves order information from a relational database.
- **Webhook API** — accepts HTTP requests and returns structured JSON.
- **Reliable result handling** — designed to avoid claiming an operation succeeded without tool results.

## How It Works

The system is composed of two n8n workflows:

1. **Business Operations Assistant** — receives the incoming webhook request, interprets the message with the AI Agent and Google Gemini, determines the operation, and invokes the connected tool when appropriate.
2. **BOA - Order Management Tool** — receives the operation parameters, routes the request, and executes the relevant PostgreSQL query.

### Request flow

```text
User / Postman
      |
      | POST request
      v
n8n Webhook
      |
      v
Order Management Agent <---- Google Gemini Chat Model
      |
      | Identify intent and parameters
      v
BOA - Order Management Tool
      |
      | Route operation
      v
PostgreSQL
      |
      | Query result
      v
Main workflow response
      |
      v
Respond to Webhook
      |
      v
JSON response to caller
```

### Architecture

![AI-Powered Business Operations Assistant architecture](docs/architecture.png)

See the [workflow overview diagram](docs/workflow-overview.png) for the workflow-level view.

## Supported Operations

| Operation | What it does | Example request |
|---|---|---|
| `list_pending` | Retrieves orders with pending status. | “Show me all pending orders.” |
| `get_by_id` | Retrieves an order using its exact order ID. | “Retrieve order SAMPLE-BOA-001.” |
| `list_by_status` | Retrieves orders matching a supported status. | “Show all completed orders.” |

Supported order statuses:

- `PENDING`
- `PROCESSING`
- `COMPLETED`
- `CANCELLED`

A request with a missing order ID should prompt for clarification. Unsupported statuses, such as `REFUNDED`, should be rejected rather than sent to the order-management tool.

## Technology Stack

| Technology | Purpose |
|---|---|
| [n8n](https://n8n.io/) | Workflow automation and orchestration |
| [Google Gemini](https://ai.google.dev/) | Natural-language understanding for the AI Agent |
| [PostgreSQL](https://www.postgresql.org/) | Order data storage and retrieval |
| Webhook | HTTP entry point for incoming requests |
| JSON | Request and response data format |
| [Postman](https://www.postman.com/) | API request testing |

## Project Structure

```text
AI-Powered-Business-Operations-Assistant/
├── demo/
│   ├── business-operations-assistant-demo.mp4
│   └── README.md
├── docs/
│   ├── architecture.png
│   └── workflow-overview.png
├── workflows/
│   ├── business-operations-assistant.json
│   └── boa-order-management-tool.json
└── README.md
```

| Path | Description |
|---|---|
| `demo/` | Recorded project demonstration and its walkthrough documentation. |
| `docs/` | Architecture and workflow overview diagrams. |
| `workflows/` | Exported n8n main workflow and order-management sub-workflow. |
| `README.md` | Project overview, architecture, setup, and usage documentation. |

## API Usage

The main workflow exposes a webhook that accepts a JSON request.

**Method:** `POST`

**Header:** `Content-Type: application/json`

**Example request:**

```json
{
  "message": "Show me all pending orders."
}
```

**Local test endpoint:**

```text
http://localhost:5678/webhook-test/business-operations-assistant
```

Use the exact URL displayed by your n8n Webhook node. The test endpoint is for manual testing; use the production webhook URL only after activating the workflow.

The workflow returns a structured JSON response containing the interpreted request and the result produced by the assistant. The actual order records depend on the data in the connected PostgreSQL database.

## Getting Started

### Prerequisites

Before importing the workflows, prepare:

- A running n8n instance.
- A Google AI Studio API key and the required Google Gemini credentials in n8n.
- A PostgreSQL database with an order table matching the queries used in the sub-workflow.
- Postman or another HTTP client.

### 1. Clone this repository

```bash
git clone https://github.com/belioautomation/AI-Powered-Business-Operations-Assistant.git
cd AI-Powered-Business-Operations-Assistant
```

### 2. Import the n8n workflows

Import both workflow exports into your n8n instance:

- Main workflow: `workflows/business-operations-assistant.json`
- Sub-workflow: `workflows/boa-order-management-tool.json`

After importing, check that the main workflow's tool node references the correct order-management sub-workflow.

### 3. Configure Google Gemini

1. Create an API key through [Google AI Studio](https://aistudio.google.com/).
2. Create or configure the corresponding Google Gemini credentials in n8n.
3. Check the model selection in the Gemini Chat Model node.
4. Confirm that the model node is connected to the AI Agent.

### 4. Configure PostgreSQL

1. Configure PostgreSQL credentials in n8n.
2. Confirm that the target database and order table exist.
3. Check that the table columns match the SQL queries in the order-management sub-workflow.
4. Test the database connection.

### 5. Test the webhook

1. Open the main workflow in n8n.
2. Start the webhook in test mode.
3. Send the example POST request from the [API Usage](#api-usage) section using Postman.
4. Inspect the n8n execution and returned JSON response.

Credential names, database details, and webhook URLs may differ between environments. Configure these locally; they are not supplied by the exported workflow files.

## Testing

The following scenarios were exercised during project development:

| Scenario | Expected behavior |
|---|---|
| List pending orders | Retrieves pending order records. |
| Retrieve an existing order | Returns the matching order. |
| Retrieve a nonexistent order | Reports that no matching order was found. |
| List processing orders | Retrieves processing orders. |
| List cancelled orders | Retrieves cancelled orders. |
| Missing order ID | Requests the required ID. |
| List completed orders | Retrieves completed orders. |
| Unsupported status | Rejects the unsupported status. |

The published video demonstrates the pending-orders request end to end. It does not show every test scenario listed above.

## Current Scope

Order Management is the implemented and connected business module.

| Module | Status |
|---|---|
| Order Management | Implemented |
| Customer Management | Not connected |
| Email Management | Not connected |
| Business Reporting | Not connected |

The assistant should only perform or claim operations supported by connected tools.

## Security Notes

- Do not commit API keys, passwords, tokens, or database credentials.
- Store external-service credentials using n8n's credential management.
- Review workflow exports before publishing them.
- Restrict access to production webhook endpoints.
- Use least-privilege permissions for the PostgreSQL account.
- Do not expose private customer information in screenshots, recordings, logs, or example responses.

## Future Enhancements

- Customer record search and management.
- Email notifications and email workflow integration.
- Business reporting and operational summaries.
- Additional order-management operations.
- Authentication and role-based access control.
- Improved monitoring, logging, and production deployment.

## About

This project was developed as an educational and professional portfolio project to demonstrate practical integration of AI Agents, workflow automation, API communication, and relational database operations.

**Built with n8n, Google Gemini, and PostgreSQL.**
