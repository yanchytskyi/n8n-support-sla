# SmartNest n8n workflow setup

These seven workflows implement ticket routing, SLA monitoring, response tracking, error reporting, and support analytics. The exports start inactive and use placeholders for service-specific resources.

| Workflow | Role |
| --- | --- |
| [Ticket routing](01-ticket-routing.json) | Classify inbound Gmail messages, assign priority and ownership, and log tickets. |
| [SLA escalation](02-sla-escalation.json) | Check open tickets and escalate overdue requests through Slack and Gmail. |
| [Response watcher](03-response-watcher.json) | Match sent replies to tracked tickets and update their status. |
| [Error handler](04-error-handler.json) | Notify a Slack channel when a workflow fails. |
| [Analytics agent](05-analytics-agent.json) | Answer support analytics questions in Slack. |
| [Calculate metrics](06-calculate-metrics.json) | Calculate ticket and SLA metrics for the analytics agent. |
| [Analyze tickets](07-analyze-tickets.json) | Summarize patterns and issues for the analytics agent. |

## Configure a test workspace

1. Import all seven files using **Import JSON** in the n8n workflow editor. Reconnect Gmail, Google Sheets, Slack, and OpenAI credentials in their respective nodes.
2. Select your test spreadsheet and ticket tab in every Google Sheets node. Use the field names from the column mappings and filters in the workflows. Include the fields used for response tracking and escalation, such as first_response_at, first_response_message_id, and director_notified_at.
3. Create the **Ticketed** and **AI-Spam** Gmail labels and select them in the labeling nodes. Keep the Gmail query aligned with those label names.
4. Replace the Slack channel placeholders in the routing expression and Slack nodes. Select the appropriate channel for each notification and use a test mailbox for the director email.
5. In the analytics agent, point **analyze_ticket_issues** to workflow 07 and **get_ticket_statistics** to workflow 06. In the settings of workflows 01, 02, and 03, select workflow 04 as the error workflow.
6. Send a synthetic support request. Check the ticket row, priority and owner, and Slack destination. Send a reply and verify the status update. Use a separate overdue test ticket to check escalation before enabling schedules.

The workflow files were checked for valid JSON and internal node connections. Live runs require configured test services.
