# AI-Powered Business Operations Assistant

An AI-powered business operations assistant built with **n8n,
OpenRouter, and PostgreSQL**. It uses an AI Agent to interpret
natural-language requests, select the appropriate business operation,
validate inputs, execute connected workflows, and return structured JSON
responses based on actual database results.

> **Project purpose:** Educational and portfolio project demonstrating
> AI agents, workflow automation, API integration, database operations,
> and input validation.

## Overview

The assistant allows users to request order information using everyday
language instead of manually querying a database.

Example requests:

-   Show me all pending orders.
-   Retrieve order `SAMPLE-BOA-001`.
-   Show all completed orders.
-   Find all cancelled orders.

The AI Agent interprets each request, extracts the required parameters,
validates them, and calls the order-management workflow when
appropriate.

The system is designed to avoid fabricated records and to distinguish
input-validation issues from database execution errors.

## Features

-   **Natural-language requests:** Understands supported business
    requests through an AI Agent.
-   **Order management:** Retrieves order records from PostgreSQL.
-   **Order lookup:** Searches for a specific order using its exact
    order ID.
-   **Status filtering:** Retrieves orders by supported status.
-   **Input validation:** Checks required order IDs and validates
    statuses before tool execution.
-   **Structured responses:** Returns consistent JSON output.
-   **Error handling:** Reports missing information, unsupported input,
    and tool/database errors appropriately.
-   **Modular workflows:** Separates the main assistant workflow from
    the order-management sub-workflow.

## Technology Stack

  Technology    Purpose
  ------------- ---------------------------------------------------
  n8n           Workflow automation and orchestration
  OpenRouter    AI model connectivity
  GPT-4o-mini   Natural-language understanding (configured model)
  PostgreSQL    Order data storage and retrieval
  Webhook       Receives incoming requests
  JSON          Data exchange and structured responses
  Postman       API testing

## Workflow Architecture

The project consists of a main Business Operations Assistant workflow
and an order-management sub-workflow.

### Main workflow: Business Operations Assistant

The main workflow receives the user's request, interprets the intent,
and coordinates the appropriate business operation.

Typical flow:

1.  A webhook receives the request.
2.  The AI Agent interprets the user's message.
3.  The configured OpenRouter Chat Model supports intent understanding.
4.  The AI Agent identifies the operation and extracts its parameters.
5.  Required inputs are validated.
6.  The assistant calls the connected order-management tool when the
    request is valid.
7.  The tool returns the execution result.
8.  The assistant produces a structured JSON response.
9.  The webhook returns the response to the caller.

### Sub-workflow: BOA - Order Management Tool

The order-management sub-workflow handles supported order operations and
retrieves records from PostgreSQL.

### Architecture diagram

``` text
                 USER REQUEST
                       |
                       v
                    WEBHOOK
                       |
                       v
                    AI AGENT
                       |
                       v
              OPENROUTER CHAT MODEL
                       |
                       v
              INTENT IDENTIFICATION
                       |
                       v
                INPUT VALIDATION
                       |
                       v
          BOA ORDER MANAGEMENT TOOL
                       |
                       v
             ORDER MANAGEMENT
               SUB-WORKFLOW
                       |
                       v
                  POSTGRESQL
                       |
                       v
               DATABASE RESULTS
                       |
                       v
                 AI RESPONSE
                       |
                       v
                STRUCTURED JSON
                       |
                       v
              RESPOND TO WEBHOOK
```

## Supported Operations

The current implementation focuses on order management.

### 1. List pending orders

Retrieves orders with a `PENDING` status.

Example user request:

``` text
Show all pending orders.
```

Tool parameters:

``` json
{
  "operation": "list_pending",
  "order_id": "",
  "status": ""
}
```

### 2. Get an order by ID

Retrieves a specific order using the exact order ID supplied by the
user.

Example user request:

``` text
Retrieve order SAMPLE-BOA-001.
```

Tool parameters:

``` json
{
  "operation": "get_by_id",
  "order_id": "SAMPLE-BOA-001",
  "status": ""
}
```

If the order ID is missing, the assistant must request clarification
rather than calling the tool.

### 3. List orders by status

Retrieves orders matching a validated status.

Example user request:

``` text
Show all completed orders.
```

Tool parameters:

``` json
{
  "operation": "list_by_status",
  "order_id": "",
  "status": "COMPLETED"
}
```

Supported statuses:

-   `PENDING`
-   `PROCESSING`
-   `COMPLETED`
-   `CANCELLED`

The requested status is converted to uppercase and validated before tool
execution. Unsupported statuses, such as `REFUNDED`, must be rejected
without calling the order-management tool.

## Parameter Configuration

The assistant uses the following parameter structures when calling the
order-management tool:

  Operation          `order_id`                     `status`
  ------------------ ------------------------------ ----------------------------
  `list_pending`     `""`                           `""`
  `get_by_id`        Exact order ID from the user   `""`
  `list_by_status`   `""`                           Validated uppercase status

**Important:** Unused parameters are passed as empty strings (`""`), not
`null`. Required parameters must be present and valid before the tool is
called.

## JSON Response Format

The assistant returns a structured JSON response.

Example:

``` json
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

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  `intent`                            Identifies the detected operation.

  `understood_request`                Summarizes the interpreted request.

  `parameters`                        Contains the extracted operation
                                      parameters.

  `requires_action`                   Indicates whether an operation is
                                      still pending.

  `requires_clarification`            Indicates whether required
                                      information is missing, ambiguous,
                                      or invalid.

  `response`                          Contains the actual result or an
                                      appropriate explanation.
  -----------------------------------------------------------------------

The assistant must not claim that an operation succeeded unless the
connected tool returns a successful result. If no matching records are
returned, it must report that no matching records were found.

## Setup and Configuration

### Prerequisites

Before setting up the project, prepare:

-   A working n8n instance.
-   An OpenRouter account and API key.
-   A PostgreSQL database containing the required order data.
-   Postman or another HTTP client for testing.

### 1. Clone the repository

Replace the placeholder with the actual repository URL:

``` bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_DIRECTORY
```

### 2. Import the n8n workflows

If workflow export files are included in the repository:

1.  Open your n8n instance.
2.  Import the main Business Operations Assistant workflow.
3.  Import the BOA Order Management Tool sub-workflow.
4.  Review the workflow connections and node configurations.
5.  Confirm that the main workflow calls the correct sub-workflow.

### 3. Configure OpenRouter

1.  Create an API key in OpenRouter.
2.  Add the credentials to the OpenRouter Chat Model node in n8n.
3.  Select the model configured for the project:

``` text
openai/gpt-4o-mini
```

4.  Confirm that the AI Agent is connected to the chat model.
5.  Configure the system message and order-management tool.

Do not place API keys directly in workflow exports or commit them to
GitHub.

### 4. Configure PostgreSQL

1.  Create or select the PostgreSQL database.
2.  Ensure the required order table and columns exist.
3.  Configure PostgreSQL credentials in n8n.
4.  Review the SQL queries used by the order-management sub-workflow.
5.  Test the database connection and confirm that the expected records
    can be retrieved.

The exact table structure and SQL queries must match the database schema
used by your workflow.

### 5. Configure the webhook

For local testing, use the webhook test URL configured in your n8n
workflow. For example:

``` text
http://localhost:5678/webhook-test/business-operations-assistant
```

The path above is an example and must match your actual webhook
configuration.

Activate the workflow before using its production webhook URL.

## Testing with Postman

Use Postman to send requests to the configured webhook.

**HTTP method:**

``` text
POST
```

**Header:**

``` text
Content-Type: application/json
```

**Example request body:**

``` json
{
  "message": "Show all pending orders."
}
```

### Functional test checklist

  -----------------------------------------------------------------------
  Test                    Request or scenario     Expected behavior
  ----------------------- ----------------------- -----------------------
  List pending orders     Show all pending        Returns pending
                          orders.                 records.

  Get existing order      Provide an existing     Returns the matching
                          order ID.               order.

  Get nonexistent order   Provide an unknown      Reports no matching
                          order ID.               order.

  List processing orders  Show processing orders. Returns processing
                                                  records.

  List cancelled orders   Show cancelled orders.  Returns cancelled
                                                  records.

  Missing order ID        Ask for an order        Requests clarification;
                          without providing its   does not call the tool.
                          ID.                     

  List completed orders   Show completed orders.  Returns completed
                                                  records.

  Unsupported status      Show refunded orders.   Rejects the status
                                                  before tool execution.
  -----------------------------------------------------------------------

### Testing progress

The following functional test cases have been reported as successful
during development:

-   Listing pending orders.
-   Retrieving an existing order by ID.
-   Handling a nonexistent order ID.
-   Listing processing orders.
-   Listing cancelled orders.
-   Handling a missing order ID.
-   Listing completed orders.
-   Rejecting an unsupported `REFUNDED` status.

The unsupported-status test should also be checked in n8n execution
history to confirm that the order-management tool and PostgreSQL nodes
were not executed.

Complete the final end-to-end and error-handling checks before
considering the project fully finalized.

## Current Limitations

The current implementation focuses on order management.

  Business module       Availability
  --------------------- -------------------
  Order Management      Implemented
  Customer Management   Not yet connected
  Email Management      Not yet connected
  Business Reporting    Not yet connected

The assistant must not claim to perform operations for modules that are
not connected to their required tools.

## Future Improvements

Potential improvements include:

-   Customer record search and retrieval.
-   Automated email notifications and responses.
-   Business activity summaries and reporting.
-   Additional order-management operations.
-   More comprehensive error handling.
-   Conversation context and follow-up request handling.
-   Authentication and role-based access control.
-   Production deployment, monitoring, and logging.

## Security Considerations

-   Never commit API keys, passwords, or database credentials.
-   Use n8n credentials or environment variables for secrets.
-   Restrict access to production webhook endpoints.
-   Apply appropriate PostgreSQL permissions.
-   Validate incoming requests before database operations.
-   Avoid exposing sensitive customer information in logs or public
    repositories.
-   Review exported workflow files before publishing them.

## Project Purpose

This project demonstrates the practical integration of AI agents with
workflow automation and relational databases.

It explores:

-   AI-powered workflow automation.
-   Natural-language intent recognition.
-   API and tool integration.
-   PostgreSQL data retrieval.
-   Input validation.
-   Structured JSON responses.
-   Modular workflow architecture.

**Developed for educational and portfolio purposes.**
