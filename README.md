# AI ticket routing and SLA escalation

![Project overview — SmartNest](docs/support-cover.svg)

Seven n8n workflows help a smart home retailer classify support email, assign owners and escalate unanswered tickets.

[Watch the video walkthrough on Loom](https://www.loom.com/share/5b1923986a5e4d68a2065c2151952ec0)

**Tools** · n8n · OpenAI · Gmail · Google Sheets · Slack · JavaScript

[Explore the screenshots and test results](docs/demo.md)

## Example ticket

| Test request | Priority | Assigned to | First-response SLA |
| --- | --- | --- | --- |
| Security camera offline for two days | P1 | Tech lead | 15 minutes |

[See the full ticket log screenshot in the SmartNest gallery](docs/demo.md#ticket-log-and-first-response)

## Workflow overview

```mermaid
flowchart TD
  A[Gmail] --> B[AI classification] --> C[Priority and routing rules]
  C --> D[Ticket log in Google Sheets]
  D --> E{Open and overdue?}
  E -->|Yes| F[Three escalation levels in Slack]
  D --> G[Response watcher] --> H[Update ticket status]
  D --> I[Support analytics]
```

## How it works

1. **Triage.** The classifier treats the email body as data and returns structured JSON. Workflow rules map each category to an owner. Safety issues always go to technical support at P1. VIP and personal-data requests receive P2 or higher.
2. **Watch deadlines.** Only open tickets are monitored. Three escalation timers start at the SLA breach. The response watcher tracks the transition from open to responded to closed.
3. **Monitor operations.** A separate error handler covers workflow failures. An analytics agent and two supporting workflows summarize support activity.

## Results and limitations

Testing covered routing, escalation, response tracking, error handling and analytics. The case assumes 120 inquiries per day. Production SLA compliance, classification accuracy and time savings were not measured.

---

## Try the workflows in n8n

The repository includes seven sanitized n8n JSON exports for ticket routing, SLA escalation, response tracking, error handling, and analytics.

- [Browse workflow exports](workflows/)
- [Import and configuration guide](workflows/SETUP.md)

The workflows start inactive. Connect your own test accounts and configure resource placeholders before enabling triggers.
