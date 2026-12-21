# SmartNest workflow demo

This case study shows the seven n8n workflows and the outputs captured during testing. The walkthrough follows support requests from classification through escalation and reporting. Email addresses, message and ticket identifiers, and thread URLs in the ticket log and email screenshots have been redacted.

## What the system produces

### Ticket log and first response

The ticket log in Google Sheets records category, priority, owner, SLA deadline, status, and the classifier’s rationale. These examples come from the case study’s test runs.

| Test request | Classification | Owner | First-response SLA |
| --- | --- | --- | --- |
| Wrong thermostat model delivered | Support / P3 | Support lead | 24 hours |
| Smart home hub offline since morning | Technical / P2 | Tech lead | 2 hours |
| Security camera offline for two days | Technical / P1 | Tech lead | 15 minutes |

![Google Sheets ticket log with email addresses and identifiers redacted](12-ticket-log-redacted.png)

[Ticket Routing](../workflows/01-ticket-routing.json) writes the ticket. [Response Watcher](../workflows/03-response-watcher.json) matches the first valid sent reply to its Gmail thread, records the response time, and removes that ticket from first-response SLA monitoring.

![Updated ticket row showing first response and close timestamps](13-response-row-redacted.png)

### Escalation in Slack and Gmail

[The escalation workflow](../workflows/02-sla-escalation.json) checks for overdue open tickets. The screenshots show a test case involving repeated payment failures on an order for 12 hubs.

**L0 · Owner reminder in Slack.** The alert shows the priority and how long the ticket has been overdue.

![Slack reminders to the assigned team for an overdue P1 ticket](08-owner-alert.png)

**L1 · Team lead alert in Slack.** The alert adds context so a lead can act or reassign the ticket.

![Slack escalation to the team lead with the ticket summary and priority rationale](09-team-lead.png)

**L2 · Director email.** In a separate P1 camera test, the escalation generated one email with the ticket category, delay, summary, and rationale. The workflow records the notification time to keep this step from sending again for that ticket.

![Redacted L2 escalation email sent to the director](14-director-email-redacted.png)

### Support analytics

[A Slack analytics agent](../workflows/05-analytics-agent.json) answers questions about a selected period and sends a scheduled weekly summary. This test report includes totals, overdue tickets, priority and sentiment distributions, recurring issues, and recommendations.

![Slack analytics report from the SmartNest test data](10-slack-report.png)

### Execution errors

[The shared error workflow](../workflows/04-error-handler.json) posts the workflow name, failed node, error, and an execution link. This screenshot shows a test failure in the first-message filter.

![Slack alert showing the failed workflow and node](11-error-alert.png)

## Workflow screenshots

Expand a workflow to see its n8n node graph and the matching JSON export.

<details>
<summary>AI ticket routing</summary>

![n8n canvas for AI ticket routing](01-routing.png)

[View JSON export](../workflows/01-ticket-routing.json)

</details>

<details>
<summary>SLA monitoring and escalation</summary>

![n8n canvas for SLA monitoring and escalation](02-escalation.png)

[View JSON export](../workflows/02-sla-escalation.json)

</details>

<details>
<summary>First-response watcher</summary>

![n8n canvas for First-response watcher](03-response.png)

[View JSON export](../workflows/03-response-watcher.json)

</details>

<details>
<summary>Shared error handler</summary>

![n8n canvas for Shared error handler](04-errors.png)

[View JSON export](../workflows/04-error-handler.json)

</details>

<details>
<summary>Slack analytics agent</summary>

![n8n canvas for Slack analytics agent](05-agent.png)

[View JSON export](../workflows/05-analytics-agent.json)

</details>

<details>
<summary>Metrics subworkflow</summary>

![n8n canvas for Metrics subworkflow](06-metrics.png)

[View JSON export](../workflows/06-calculate-metrics.json)

</details>

<details>
<summary>Issue analysis subworkflow</summary>

![n8n canvas for Issue analysis subworkflow](07-analysis.png)

[View JSON export](../workflows/07-analyze-tickets.json)

</details>

See the [setup guide](../workflows/SETUP.md) to import the workflows into a test workspace.
