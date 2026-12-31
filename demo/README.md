# Project Demonstration

This folder contains the recorded walkthrough of the **AI-Powered Business Operations Assistant**, an n8n project that uses Google Gemini and PostgreSQL to process natural-language order requests.

## Watch the Demonstration

**[▶ Watch the project demo (MP4)](business-operations-assistant-demo.mp4)**

| Video detail | Information |
|---|---|
| Duration | Approximately 2 minutes 34 seconds |
| Resolution | 1280 × 720 (HD) |
| Format | MP4 (H.264 video / AAC audio) |
| Demonstration | n8n workflow architecture and a Postman webhook request |

## What the Video Shows

The recording is a guided, on-screen walkthrough of the project. It includes the presenter on camera while the n8n workflows and API test are demonstrated.

### 1. Main workflow overview

The video introduces the **Business Operations Assistant** workflow in n8n and shows its main components:

- **Webhook** — receives the incoming HTTP request.
- **Order Management Agent** — interprets the natural-language message and coordinates the request.
- **Google Gemini Chat Model** — provides the language-model connection for the agent.
- **BOA - Order Management Tool** — connects the agent to the order-management sub-workflow.
- **Respond to Webhook** — returns the result to the API caller.

### 2. Order-management sub-workflow

The recording then shows the **BOA - Order Management Tool** workflow. It starts with the **When Executed by Another Workflow** trigger and uses a **Switch** node to route the requested operation to the appropriate PostgreSQL query:

| Route | Purpose |
|---|---|
| Get Pending Orders | Retrieves orders with PENDING status. |
| Get Order by ID | Retrieves an order using its ID. |
| List by status | Retrieves orders matching the supplied status. |

The video also opens a database query node and shows returned order records, illustrating how the sub-workflow obtains data from PostgreSQL.

### 3. End-to-end Postman demonstration

The final API demonstration sends this request to the main workflow:

**HTTP method:** POST

**Request body:**

```json
{
  "message": "Show me all pending orders."
}
```

Postman displays a **200 OK** response. The response contains the assistant result and pending-order information returned through the workflow.

This demonstrates the request path:

```text
Postman
   |
   | POST request
   v
n8n Webhook
   |
   v
Order Management Agent
   |
   | Google Gemini
   v
BOA - Order Management Tool
   |
   v
PostgreSQL
   |
   v
Respond to Webhook
   |
   v
Postman: 200 OK + response data
```

## Demonstration Scope

The video shows the workflow architecture, the order-management routing structure, a database query/result view, and a successful end-to-end request for pending orders.

The recording should not be interpreted as a complete live demonstration of every supported operation or every validation/error scenario. The other routes are visible in the sub-workflow, but the Postman request shown in the recording is the pending-orders request.

## Project Files

The related implementation files are available in the repository:

- [Main workflow export](../workflows/business-operations-assistant.json)
- [Order-management sub-workflow export](../workflows/boa-order-management-tool.json)
- [Project architecture diagram](../docs/architecture.png)
- [Workflow overview diagram](../docs/workflow-overview.png)
- [Main project README](../README.md)

## Notes

- The video is a demonstration of the portfolio project in its recorded development environment.
- The workflow exports require environment-specific credential configuration before they can run in another n8n instance.
- Do not use the example request as evidence of production deployment or production data access.
- API credentials, database passwords, and other secrets should never be committed to this repository.

---

**Project:** AI-Powered Business Operations Assistant  
**Workflow platform:** n8n  
**AI model integration:** Google Gemini  
**Database:** PostgreSQL  
**API testing:** Postman
