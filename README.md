# AI-Powered Business Operations Assistant

An AI-powered order operations assistant built with **n8n, Google Gemini, and PostgreSQL**. It accepts natural-language requests, identifies the requested order operation, validates the required inputs, retrieves records through a modular workflow, and returns a structured response.

> **Portfolio project** · AI Agents · Workflow Automation · API Integration · Database Operations

## Project Demo

**Demo video:** *Coming soon — a recorded walkthrough will be added here.*

The demonstration will show the assistant receiving a request, interpreting the intent, calling the order-management workflow, retrieving real records from PostgreSQL, and returning the result through the webhook.

<!-- Replace this section with the published demo URL when the video is available. -->

## What It Does

Instead of manually querying a database, a user can send requests such as:

- “Show me all pending orders.”
- “Retrieve order SAMPLE-BOA-001.”
- “Show all completed orders.”
- “Find all cancelled orders.”

The AI Agent interprets the request and calls the order-management tool when the request is supported and the required parameters are valid.

### Key Features

- Natural-language order requests handled by an AI Agent.
- Google Gemini integration for request understanding.
- PostgreSQL order retrieval.
- Lookup by exact order ID.
- Filtering by supported order status.
- Input validation before tool execution.
- Structured JSON responses through a webhook.
- Modular main and sub-workflow architecture.
- Guardrails against fabricated records and unsupported operations.

## Architecture

The project is organized into two n8n workflows:

1. **Business Operations Assistant** — receives the webhook request, interprets the user's message, validates the request, and coordinates the operation.
2. **BOA - Order Management Tool** — executes the supported order operation and retrieves matching records from PostgreSQL.

```text
Client / Postman
      |
      v
POST Webhook
      |
      v
AI Agent <---- Google Gemini Chat Model
      |
      v
Intent + Parameter Validation
      |
      v
BOA - Order Management Tool
      |
      v
PostgreSQL
      |
      v
Tool Result
      |
      v
Structured JSON Response
      |
      v
Respond to Webhook
```

### Workflow Exports

| Workflow | File |
|---|---|
| Business Operations Assistant | [business-operations-assistant.json](workflows/business-operations-assistant.json) |
| BOA - Order Management Tool | [boa-order-management-tool.json](workflows/boa-order-management-tool.json) |

## Supported Operations

| Operation | Description | Example |
|---|---|---|
| `list_pending` | Retrieve pending orders | “Show all pending orders.” |
| `get_by_id` | Retrieve one order by exact ID | “Retrieve order SAMPLE-BOA-001.” |
| `list_by_status` | Retrieve orders with a supported status | “Show completed orders.” |

Supported statuses:

- `PENDING`
- `PROCESSING`
- `COMPLETED`
- `CANCELLED`

Unsupported statuses (for example, `REFUNDED`) should be rejected before the order-management tool is called. If an order ID is missing, the assistant should ask for clarification rather than execute a lookup.

## Technology Stack

| Technology | Role |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | Natural-language understanding |
| PostgreSQL | Order data storage and retrieval |
| Webhook | HTTP entry point for requests |
| JSON | Request and response format |
| Postman | API testing |

## Example API Request

**Method:** `POST`

**Header:** `Content-Type: application/json`

**Body:**

```json
{
  "message": "Show all pending orders."
}
```

For local testing, the configured n8n test endpoint may look like:

```text
http://localhost:5678/webhook-test/business-operations-assistant
```

Use the exact URL shown by your own n8n Webhook node. The production webhook requires the workflow to be active.

## Example Response Structure

The workflow returns structured JSON. The following is an illustrative response shape; actual order data comes from the connected workflow and database.

```json
{
  "intent": "list_by_status",
  "understood_request": "Show all orders with COMPLETED status.",
  "parameters": {
    "operation": "list_by_status",
    "order_id": "",
    "status": "COMPLETED"
  },
  "requires_action": false,
  "requires_clarification": false,
  "response": "Results based on the records returned by the order-management tool."
}
```

The assistant must not claim an operation succeeded unless the connected tool returns a successful result. When no records match, it should report that no matching records were found.

## Testing

The following functional scenarios were reported as tested during development:

| Scenario | Expected behavior |
|---|---|
| List pending orders | Returns pending records |
| Retrieve an existing order | Returns the matching record |
| Retrieve a nonexistent order | Reports no matching record |
| List processing orders | Returns processing records |
| List cancelled orders | Returns cancelled records |
| Missing order ID | Requests clarification |
| List completed orders | Returns completed records |
| Unsupported status | Rejects the status |

**Verification note:** Review the n8n execution history for the unsupported-status case to confirm that the order-management and PostgreSQL nodes were not executed. Re-run the full end-to-end tests after importing the workflow into another environment.

## Setup

### Prerequisites

- A working n8n instance.
- A Google AI Studio API key.
- A PostgreSQL database with the expected order table and columns.
- Postman or another HTTP client.

### 1. Clone the repository

```bash
git clone https://github.com/belioautomation/AI-Powered-Business-Operations-Assistant.git
cd AI-Powered-Business-Operations-Assistant
```

### 2. Import the workflows

1. Open your n8n instance.
2. Import `workflows/business-operations-assistant.json`.
3. Import `workflows/boa-order-management-tool.json`.
4. Review the workflow connections and confirm that the main workflow references the correct sub-workflow.
5. Check node settings and credentials before executing.

### 3. Configure Google Gemini

1. Create an API key in [Google AI Studio](https://aistudio.google.com/).
2. Add the appropriate Google Gemini credentials in n8n.
3. Select the model configured for your environment.
4. Confirm that the Gemini Chat Model is connected to the AI Agent.

### 4. Configure PostgreSQL

1. Configure PostgreSQL credentials in n8n.
2. Confirm that the database and order table exist.
3. Ensure the table schema matches the SQL queries in the sub-workflow.
4. Test the database connection.

### 5. Test the webhook

Send a `POST` request with a JSON body containing a `message` field. Use the test URL while testing and the production URL only after activating the workflow.

## Current Scope

The implemented module is **Order Management**.

| Module | Status |
|---|---|
| Order Management | Implemented |
| Customer Management | Not connected |
| Email Management | Not connected |
| Business Reporting | Not connected |

The assistant should only claim capabilities that are connected and available in the workflow.

## Security

- Never commit API keys, passwords, or database credentials.
- Use n8n credentials for external services.
- Review workflow exports before publishing them.
- Restrict access to production webhook endpoints.
- Apply least-privilege permissions to the PostgreSQL user.
- Avoid exposing real customer information in public screenshots, demo recordings, or logs.

## Future Improvements

- Customer record management.
- Email notifications and automation.
- Business reporting and summaries.
- Additional order operations.
- Authentication and role-based access control.
- Improved monitoring, logging, and production deployment.

## Project Goal

This project demonstrates how an AI Agent can connect natural-language requests to practical business workflows using automation, APIs, and a relational database.

**Built as an educational and professional portfolio project.**
