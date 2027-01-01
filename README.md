# AI-Powered Business Operations Assistant

**From a plain-English request to a real database result — orchestrated with an AI Agent.**

An n8n-based AI workflow that interprets natural-language order requests, routes supported operations to a dedicated sub-workflow, queries PostgreSQL, and returns structured results through a webhook. It combines **Google Gemini, n8n, PostgreSQL, and API integration** in one modular portfolio project.

<p align="center">
  <a href="demo/business-operations-assistant-demo.mp4"><strong>▶ WATCH THE 2:34 PROJECT DEMO</strong></a>
  &nbsp; · &nbsp;
  <a href="#how-it-works">Explore the architecture</a>
  &nbsp; · &nbsp;
  <a href="#quick-start">Run the project</a>
</p>

<p align="center">
  <img src="docs/architecture.png" alt="Architecture diagram showing the user request flowing through the n8n AI Agent, order-management sub-workflow, PostgreSQL, and webhook response" width="900">
</p>

> **Portfolio project** · AI Agents · Workflow Automation · API Integration · PostgreSQL

## At a glance

| | |
|---|---|
| **Problem** | Retrieving order information can require users or staff to know which database operation to run. |
| **Approach** | Let users describe an order request in natural language and use an AI Agent to route supported operations. |
| **Automation** | n8n orchestrates the webhook, AI Agent, sub-workflow, database query, and response. |
| **Data source** | PostgreSQL — order information comes from query results, not fabricated examples. |
| **Interface** | HTTP POST webhook; tested with Postman. |
| **Current scope** | Order retrieval and status filtering. |

## Watch the project in action

**[▶ Open the 2-minute, 34-second demonstration](demo/business-operations-assistant-demo.mp4)**

The walkthrough introduces the main n8n workflow, explores the order-management sub-workflow and its routes, shows a PostgreSQL query/result, and finishes with a successful Postman request for pending orders.

For a detailed breakdown of what is shown — and what is not shown — visit the **[Demo Documentation](demo/README.md)**.

## What it can do

A user sends a message such as:

- “Show me all pending orders.”
- “Retrieve order SAMPLE-BOA-001.”
- “Show all completed orders.”
- “Find all cancelled orders.”

The AI Agent interprets the request and invokes the connected order-management tool with the required operation and parameters. The sub-workflow routes the request to the appropriate PostgreSQL query and passes the result back to the main workflow.

### Supported operations

| Operation | Function | Example |
|---|---|---|
| `list_pending` | Retrieves orders with PENDING status. | “Show me all pending orders.” |
| `get_by_id` | Retrieves an order using its exact order ID. | “Retrieve order SAMPLE-BOA-001.” |
| `list_by_status` | Retrieves orders matching a supported status. | “Show all completed orders.” |

**Supported statuses:** `PENDING`, `PROCESSING`, `COMPLETED`, and `CANCELLED`.

Requests with missing required information should be clarified. Unsupported statuses should be rejected rather than passed to the order-management tool.

## How it works

The project separates request interpretation from database execution into two n8n workflows.

1. **Business Operations Assistant (main workflow)** receives the webhook request, uses the Google Gemini-powered AI Agent to interpret the user's message, and calls the connected order-management tool when the request is supported.
2. **BOA - Order Management Tool (sub-workflow)** receives the operation parameters, routes the operation through a Switch node, and executes the corresponding PostgreSQL query.
3. **Response handling** returns the assistant's result to the caller through the Respond to Webhook node.

### Request lifecycle

```text
User / Postman
      |
      | POST + natural-language message
      v
n8n Webhook
      |
      v
Order Management Agent <---- Google Gemini
      |
      | Supported operation + parameters
      v
BOA - Order Management Tool
      |
      | Switch: select operation route
      v
PostgreSQL
      |
      | Database result
      v
Main workflow
      |
      v
Respond to Webhook
      |
      v
Structured response to caller
```

### Workflow screenshots

<details>
<summary><strong>View the main workflow</strong></summary>

![Business Operations Assistant main workflow in n8n](screenshots/main-workflow.png)

The main workflow receives the request and coordinates the AI Agent, model, order-management tool, and webhook response.
</details>

<details>
<summary><strong>View the order-management sub-workflow</strong></summary>

![BOA Order Management Tool sub-workflow in n8n](screenshots/order-management-workflow.png)

The sub-workflow routes supported order operations to their PostgreSQL query paths.
</details>

### Architecture and workflow diagrams

- [System architecture](docs/architecture.png)
- [Workflow overview](docs/workflow-overview.png)

## API example

The main workflow exposes an HTTP webhook that accepts a JSON request. An optional `sessionId` keeps follow-up requests in the same conversation. Use a unique, stable value for each user conversation; never reuse one across unrelated users. If it is omitted, the workflow uses the current execution ID, so each request is isolated and conversation context is not carried across requests.

**Method:** `POST`

**Header:** `Content-Type: application/json`

**Request body:**

```json
{
  "sessionId": "demo-session-001",
  "message": "Show me all pending orders."
}
```

**Local test endpoint:**

```text
http://localhost:5678/webhook-test/business-operations-assistant
```

Use the exact URL shown in your n8n Webhook node. The test endpoint is for manual testing; use the production webhook URL only after activating the workflow.

The returned order records depend on the contents of the connected PostgreSQL database. The published video shows a successful `200 OK` response for the pending-orders request.

## Technology

| Technology | Role in this project |
|---|---|
| [n8n](https://n8n.io/) | Workflow automation and orchestration |
| [Google Gemini](https://ai.google.dev/) | Language model connected to the AI Agent |
| [PostgreSQL](https://www.postgresql.org/) | Order data storage and retrieval |
| Webhook | HTTP entry point and response interface |
| JSON | Request and response format |
| [Postman](https://www.postman.com/) | API testing |

## Quick start

### Prerequisites

- A running n8n instance.
- A Google AI Studio API key and Google Gemini credentials configured in n8n.
- A PostgreSQL database and an order table compatible with the SQL queries in the sub-workflow.
- Postman or another HTTP client.

### 1. Clone the repository

```bash
git clone https://github.com/belioautomation/AI-Powered-Business-Operations-Assistant.git
cd AI-Powered-Business-Operations-Assistant
```

### 2. Import the workflows

Import both workflow JSON files into your n8n instance:

- Main workflow: `workflows/business-operations-assistant.json`
- Sub-workflow: `workflows/boa-order-management-tool.json`

Check that the main workflow's tool node references the imported order-management sub-workflow.

### 3. Configure Google Gemini

1. Create an API key in [Google AI Studio](https://aistudio.google.com/).
2. Add the corresponding Google Gemini credentials in n8n.
3. Confirm the selected model in the Gemini Chat Model node.
4. Verify that the model node is connected to the AI Agent.

### 4. Configure PostgreSQL

1. Add your PostgreSQL credentials in n8n.
2. Confirm that the target database and order table exist.
3. Check that the table columns match the SQL queries in the sub-workflow.
4. Test the database connection.

### 5. Send a test request

1. Open the main workflow in n8n.
2. Start the Webhook node in test mode.
3. Send the API example above from Postman.
4. Inspect the execution and JSON response.

**Environment note:** Credentials, database configuration, and webhook URLs are environment-specific. They must be configured locally and are not included in the exported workflows.

## Testing and evidence

The following scenarios were exercised during development:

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

The **recorded video demonstrates the pending-orders request end to end**. It does not show every scenario in the table. The other routes are visible in the workflow structure; the table describes development testing, not additional footage.

## Project structure

```text
AI-Powered-Business-Operations-Assistant/
├── demo/
│   ├── business-operations-assistant-demo.mp4
│   └── README.md
├── docs/
│   ├── architecture.png
│   └── workflow-overview.png
├── screenshots/
│   ├── main-workflow.png
│   ├── order-management-workflow.png
│   └── postman-tests/
├── workflows/
│   ├── business-operations-assistant.json
│   └── boa-order-management-tool.json
├── LICENSE
└── README.md
```

## Scope and next steps

**Implemented:** Order Management — pending-order retrieval, lookup by order ID, and filtering by supported status.

**Not connected yet:** Customer Management, Email Management, and Business Reporting.

Potential next enhancements include authentication and role-based access, additional order operations, customer and email integrations, reporting, and production monitoring.

## Security considerations

- Never commit API keys, passwords, tokens, or database credentials.
- Store service credentials using n8n credential management.
- Review workflow exports before sharing them publicly.
- Restrict access to production webhook endpoints.
- Use least-privilege permissions for the PostgreSQL account.
- Use parameterized PostgreSQL queries for user-supplied order IDs and status filters.
- Keep private customer information out of screenshots, recordings, logs, and sample responses.

## Author

**Belio Sinangote**

Built as a practical portfolio project demonstrating AI Agent integration, modular workflow automation, API communication, and relational database operations.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for the complete license text.

**Built with n8n · Google Gemini · PostgreSQL**
