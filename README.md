# AI-Powered Customer Support Ticketing System

![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Apex](https://img.shields.io/badge/Apex-1798C1?style=flat-square)
![Agentforce](https://img.shields.io/badge/Agentforce-AI_Agent-6B4FBB?style=flat-square)

A **Salesforce Service Cloud** project for telecom support teams, built with the standard `Case` object, Apex automation, and an **Agentforce** AI agent that summarizes tickets so agents can resolve issues faster.

## What's included

| Component | Purpose |
|---|---|
| `Case` custom fields | `Service Type`, `SLA Due Date`, `AI Summary`, `Resolution Notes` |
| `CaseTrigger` + `TicketTriggerHandler` | Auto-sets priority and SLA deadline on create/update |
| `TicketSLAService` | SLA rules: High 4h, Medium 24h, Low 72h (`Network Outage` is always High) |
| `TicketEscalationBatch` | Batch job that escalates open tickets past their SLA deadline |
| `TicketSummaryAction` | Invocable Apex used by the Agentforce agent to summarize a ticket |
| Validation rule | Blocks closing a ticket without `Resolution Notes` |
| `Support_Agent` permission set | Field and Apex class access for support agents |
| `TicketTests` | Apex unit tests covering the trigger, SLA, escalation, and summary action |

## Project structure

```text
ai-support-ticketing.zip/
├── data/                # Sample case CSV for Data Import Wizard
├── force-app/           # Salesforce metadata, Apex classes, triggers & tests
└── sfdx-project.json    # SFDX project configuration
```

## Deploy

```bash
sf org login web --alias myorg
sf project deploy start --source-dir force-app --target-org myorg
sf apex run test --class-names TicketTests --target-org myorg --result-format human
```

Load sample data via **Setup → Data Import Wizard → Cases**, using `data/sample_tickets.csv`.

Schedule hourly SLA escalation (**Developer Console → Execute Anonymous**):

```apex
System.schedule('Hourly SLA Escalation', '0 0 * * * ?', new TicketEscalationBatch());
```

## Declarative setup (org UI)

1. **Queues & Assignment Rules:** Create `Network Support`, `Billing Support`, and `Activation Support` queues, and add Case Assignment Rules by Service Type.
2. **Service Console app:** **App Manager → New Lightning App → Service Console**, then add the new fields to the Case page layout.
3. **Email Alerts:** Configure alerts on escalation (optional Email-to-Case).
4. **Reports & Dashboard:** Create *Cases by Priority*, *SLA Breaches (`Escalated = true`)*, and *Open Cases by Owner*, then combine into a **Support Dashboard**.
5. **Sharing:** Set Case OWD to Private and grant access via role hierarchy and queues.

## Agentforce setup

1. **Setup → Agentforce Agents → New Agent** (*Service Agent*).
2. Create a topic **Ticket Support** with instructions such as *"Help agents understand and resolve support tickets."*
3. Add action: **Apex → `Summarize Support Ticket` (`TicketSummaryAction`)**.
4. Test in Agent Builder: *"Summarize case 00001001"*.
5. Activate the agent and assign the `Support_Agent` permission set.

## Demo walkthrough (3–5 min)

Create a **Network Outage** ticket, show priority auto-set to **High** and the computed SLA date, ask the Agentforce agent to summarize it, try closing without notes (validation error), and finish on the Support Dashboard.

---

**Author:** [Vaishnavi Jain](https://github.com/vj6448403-arch) · [LinkedIn](https://www.linkedin.com/in/vaishnavi-jain-27264537b)
