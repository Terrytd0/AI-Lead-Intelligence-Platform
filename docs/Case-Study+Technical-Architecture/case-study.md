# AI Lead Intelligence Platform — Case Study

An n8n automation that researches every new lead's company, drafts personalized outreach, enriches the CRM, and tells the sales team — without a rep ever opening a browser tab to look the company up.

> **Self-directed portfolio project.** Not built for a real sales team. "Yellow House Systems," visible in the screenshots below as the sales-agent persona's company, is a fictional name used to give the AI prompts and Airtable base a realistic identity to test against — not an actual client or company. This is an n8n-workflow deliverable, not a coded application — there's no pytest suite behind it. What's below is validated the way this kind of project actually gets validated: five recorded end-to-end scenarios exercised through Postman and the live n8n canvas, with Airtable and system-log screenshots as evidence. See [Resources](#resources).

`n8n` `OpenAI API` `Airtable` `Cloudflare Tunnel` `5 Scenarios Validated`

## 1 · The Problem

Sales teams spend significant time researching new leads before reaching out. A typical workflow involves looking up the company manually, understanding the business, writing personalized outreach, updating the CRM, and informing the sales team — repetitive work that slows down response times and limits scalability.

- Researching an unfamiliar company well enough to write a credible first message
- Telling apart a genuine duplicate, a contact who switched companies, and a brand-new lead
- Writing personalized cold emails and LinkedIn intros instead of a generic template
- Keeping the CRM current without a rep manually copying research into it
- Not sending anything — to a client or the sales channel — when the AI can't actually find the company

## 2 · Objectives

- **Automatic company research** — triggered the moment a lead comes in, no manual lookup
- **Personalized outreach** — a cold email and a LinkedIn intro grounded in that research
- **Correct lead classification** — duplicate, returning-company, or genuinely new
- **CRM enrichment** — Airtable updated with AI-generated insights, not just raw contact fields
- **A guardrail against fabrication** — a fake or gibberish company must never produce invented research

| | | | |
|---|---|---|---|
| **5** production scenarios recorded and verified | **3** Airtable tables: Person Leads, Company Leads, System Logs | **2** notification channels: Gmail + Slack | **1** guardrail sentinel: `COMPANY_NOT_FOUND` |

## 3 · Solution

A Google Form submission reaches n8n through a Cloudflare Tunnel webhook, which classifies the lead (duplicate / returning company / new), runs AI research only when it's actually needed, enriches the CRM, and notifies the team — with every path, including failures, written to an audit log.

```
Intake (Forms → Apps Script → Tunnel) → Classify Lead (dup / returning / new) → AI Research (OpenAI, JSON mode) → CRM + Notify (Airtable, Email, Slack) → Audit Log (every path)
```

Duplicate and already-known-company leads skip redundant AI research entirely — the system only pays for a new OpenAI call when there's genuinely new company intelligence to gather.

## 4 · Technologies Used

- **n8n** — workflow orchestration & conditional branching
- **OpenAI API** — JSON-mode company research + outreach drafting
- **Airtable** — multi-table CRM: leads, companies, system logs
- **Google Forms + Apps Script** — lead intake
- **Cloudflare Tunnel** — exposes the local n8n webhook publicly
- **Slack / Gmail SMTP** — team notifications
- **Postman** — API auth verification, structured-output checks
- **Git / GitHub** — version control across workflow iterations

## 5 · Challenges Solved

**Nested AI response structures** — OpenAI responses arrived with nested content structures that needed extra parsing before downstream automation could continue. Solved by mapping dynamic response fields directly from the API payload and normalizing the structured JSON output before it ever reaches CRM insertion.

**External AI calls occasionally fail** — Timeouts and failures from the AI service are inevitable at any real volume. Retry logic plus conditional fallback branches route failed requests into a predefined placeholder state for later review, instead of the workflow simply dying mid-execution.

**Three kinds of "the same lead," not one** — A submission can be a duplicate contact, an existing contact at a new company, or a genuinely new lead — and each needs different handling. Solved with a multi-stage validation workflow using Airtable lookups and conditional routing that classifies every submission before enrichment ever runs.

**Never let the AI invent a company** — A zero-temperature, structured system prompt forces the model to return a literal `COMPANY_NOT_FOUND` sentinel — never invented research — when given a fake or gibberish company name. A downstream IF node branches on that exact value, diverting execution to an error-handling path with no client-facing or Slack message sent.

## 6 · Architecture

The workflow is the deliverable — `sprint2_workflow_v3.2.json` is the current, importable export, and the canvas is the actual production graph: intake, duplicate/company validation, AI research, CRM enrichment, guardrail branching, notifications, and audit logging, all in one visual pipeline a non-engineer could review.

![Final n8n workflow canvas](assets/sprint2-n8n-canvas-updated.png)
*The final production n8n canvas — duplicate detection, company validation, AI guardrails, Slack/Gmail notifications, and system-log audit trail.*

## 7 · AI Workflow

```
Message a Model (OpenAI, JSON mode) → Parse Response (normalize nested fields) → Found Company? (sentinel check) → CRM Write (if found)
```

**Guardrail:** the system prompt forces strict JSON output and instructs the model to return `COMPANY_NOT_FOUND` (with other fields blank) when given insufficient information — never a fabricated research summary. The downstream branch on that exact sentinel is what keeps a bad input from ever reaching a client or the sales channel.

## 8 · Testing & Validation

This is an n8n workflow deliverable, not a codebase — there's no automated test suite to run. Validation instead means exercising the live workflow against five real scenarios, with Postman confirming API auth and structured output, the n8n execution canvas showing the actual branch taken, and Airtable/System Logs showing the resulting record.

| Scenario | What it proves |
|---|---|
| Duplicate contact, same company | Detects the duplicate and matching account, bypassing redundant AI calls while still logging the attempt |
| Existing contact, different company | Updates the lead's company link, triggers fresh AI enrichment, alerts sales to the change |
| New contact, existing company | Binds to existing company intelligence, skips duplicate AI research |
| New contact, new company | Full pipeline: AI research → CRM write → email draft → Slack notification → SUCCESS audit log |
| Bonus: fake/invalid company | Guardrail forces `COMPANY_NOT_FOUND`; execution diverts to error handling with no client/sales message sent |

## 9 · Results

| | | | |
|---|---|---|---|
| **5/5** recorded scenarios pass, including the guardrail case — VERIFIED | **2** production workflow iterations (v3 → v3.2) — VERIFIED | **100%** of executions written to System Logs — VERIFIED | **0** automated regression tests — validation is manual/scenario-based — OPEN GAP |

*This is a portfolio automation, not a live sales pipeline — there's no real lead volume to report. The lack of an automated test suite is a real, stated limitation of an n8n-workflow deliverable, not an oversight glossed over.*

## 10 · Screenshots

- **API auth check** — Postman, HTTP 200 from OpenAI
- **Structured research output** — AI-generated company research, cold email, LinkedIn intro
- **CRM enrichment** — Airtable record with AI-generated insights
- **End-to-end canvas** — lead ingestion through notification

Full-resolution originals are in [`assets/`](assets/).

## 11 · Key Takeaways

1. A structured-output sentinel value, checked by a downstream branch, is a cheap and effective guardrail against AI fabrication in a no-code workflow.
2. Classifying "is this really a new lead" first avoids paying for AI research the workflow doesn't actually need.
3. Logging every execution path — including guardrail failures — is what makes a visual workflow auditable, not just functional.
4. Recorded scenario walkthroughs are a legitimate validation method for a no-code automation, distinct from and not a substitute for an automated test suite.
5. Retry logic plus a conditional fallback branch keeps one flaky AI call from taking down the whole pipeline.
6. Treating credential-shaped strings in committed scripts as sensitive by default, even placeholders, is a habit worth keeping from day one.

## Resources

Want to verify or explore this further? Here you go.

| | |
|---|---|
| **GitHub repository** — full source, screenshots, exported workflow JSON | [github.com/Terrytd0/AI-Lead-Intelligence-Platform](https://github.com/Terrytd0/AI-Lead-Intelligence-Platform) |
| **README** — business problem, architecture, all 5 scenarios in detail | [README.md](https://github.com/Terrytd0/AI-Lead-Intelligence-Platform/blob/main/README.md) |
| **Technical walkthrough** — video demonstrating all 5 scenarios live | [Watch on Google Drive](https://drive.google.com/file/d/1JLtAqrSMD8gH1mG1UlfxLyz1tNmFRw7g/view?usp=drive_link) |
| **n8n workflow file** — the final, importable production workflow | [sprint2_workflow_v3.2.json](https://github.com/Terrytd0/AI-Lead-Intelligence-Platform/blob/main/sprint2_workflow_v3.2.json) |
| **Technical Architecture** — the companion document to this case study | [technical-architecture.md](technical-architecture.md) |

---
*AI Lead Intelligence Platform · Case Study · Self-directed portfolio project*
