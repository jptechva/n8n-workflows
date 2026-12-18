# n8n workflows by John Paul Albaytar

Sanitized copies of automations I build and maintain for clients (clinics, e-commerce, coaching).
Client names, IDs and credentials are removed; the logic is the same as what runs in production.

| Workflow | What it does |
|---|---|
| [lead-intake-pipeline](workflows/lead-intake-pipeline.json) | Webhook lead in, dedupe against the CRM, create contact + opportunity, first SMS and email, task for the team |
| [daily-ads-report](workflows/daily-ads-report.json) | Every morning: pull yesterday's Meta ad spend and leads, work out cost per lead per campaign, write the sheet, email the summary |
| [workflow-failure-alert](workflows/workflow-failure-alert.json) | Error workflow: when any workflow fails, post the name, node and error to the team chat so nothing fails silently |

How I build them:

- One job per workflow, named nodes, a sticky note at the top saying what it does and what it needs.
- Nodes that can return nothing (sheet lookups, CRM searches) always output data, so the IF after them never sees an empty run.
- `continueOnFail` on flaky external calls, with the error caught and reported instead of stopping the run.
- Secrets live in n8n credentials, never in the JSON.
- Tested on real-shaped data before going live; every change ships with a note on what changed.

Import: n8n → Workflows → Import from file. Replace the credential placeholders and the sheet / CRM IDs with your own.

More of my work: https://johnpaul.cyou/
