# Project Demo

This folder is reserved for the public demonstration of the AI-Powered Business Operations Assistant.

## Planned walkthrough

The demo recording should show the complete request-to-result flow:

1. Briefly introduce the project and its purpose.
2. Show the main **Business Operations Assistant** workflow in n8n.
3. Send a request through Postman (for example, “Show all pending orders.”).
4. Show the AI Agent interpreting the request and invoking the order-management tool.
5. Show the sub-workflow retrieving matching records from PostgreSQL.
6. Show the JSON response returned by the webhook.
7. Demonstrate a second scenario, such as looking up an order by ID or filtering by status.
8. Briefly show a validation case, such as a missing order ID or unsupported status.

## Adding the recording

Recommended approach:

- Upload the video to YouTube as an unlisted or public video, or attach it to a GitHub Release.
- Add the final video URL to the **Project Demo** section in the root `README.md`.
- If you commit a video file directly, keep it reasonably compressed; for larger recordings, use YouTube or GitHub Releases instead.
- Hide API keys, credentials, database passwords, private URLs, and real customer information before recording or publishing.

Do not add secrets or production customer data to this repository.
