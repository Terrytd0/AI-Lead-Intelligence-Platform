# AI Lead Intelligence Platform — Technical Architecture

An n8n-based sales automation workflow: lead intake, AI company research, guardrailed CRM enrichment, and audit-logged notifications.

| | |
|---|---|
| **Project Type** | Self-directed portfolio project. An exported n8n workflow is the application itself — there is no separate application codebase to build or deploy. |
| **Test Persona** | "Yellow House Systems" (seen in the Case Study's screenshots) is a fictional company name used in prompts and the Airtable base for realistic testing — not a real client. |
| **Document** | Technical Architecture Reference |
| **Primary Source** | `sprint2_workflow_v3.2.json` |
| **Prepared** | 2026 |
| **Validation** | 5 recorded end-to-end scenarios (no automated test suite) |

`n8n` `OpenAI API` `Airtable` `Cloudflare Tunnel` `Google Apps Script`

> **How to read this document:** this repository's own engineering notes describe it as "not a conventional application codebase" — the workflow JSON is the source of truth, and everything else (screenshots, a test script, a walkthrough link) is supporting evidence for the write-up below. This document is written accordingly: no capability is presented as backed by automated tests, because none exist.

## Contents

1. [System Architecture](#section-1--system-architecture)
2. [Component Responsibilities](#section-2--component-responsibilities)
3. [Data Flow — The Five Scenarios](#section-3--data-flow--the-five-scenarios)
4. [Technology Choices](#section-4--technology-choices)
5. [Error Handling](#section-5--error-handling)
6. [Testing & Validation Approach](#section-6--testing--validation-approach)
7. [Known Gaps & Roadmap](#section-7--known-gaps--roadmap)
8. [Resources](#resources)

## Section 1 · System Architecture

A Google Form submission triggers a Google Apps Script, which POSTs to an n8n webhook exposed publicly through a Cloudflare Tunnel. From there, n8n owns the entire pipeline: lead classification, conditional AI research, CRM enrichment, guardrail branching, notifications, and audit logging — all inside one visual workflow.

**Pipeline Overview (v3.2)**

```
Intake                (Webhook)                    — Google Forms → Apps Script → Cloudflare Tunnel → n8n POST /sprint2-lead-ingest
        ↓
Lead Classification    (Airtable lookups + IF nodes) — search by email → new vs. existing;
                                                          existing: same company (short-circuit) vs. different company (re-enrich);
                                                          new: bind to existing company intel, or proceed as genuinely new
        ↓
AI Research            (OpenAI, JSON mode)            — company research, cold email, LinkedIn intro; only when genuinely needed
        ↓
Guardrail Branch        (IF: found company?)            — sentinel check on company_research; COMPANY_NOT_FOUND diverts to failure path
        ↓
Found → Success Path: Airtable CRM write → Email + Slack → SYSTEM LOG (success)
Not Found → Failure Path: Update record on fail → SYSTEM LOG (fail) — no client/Slack message sent
```

**Workflow Canvas**

![Final n8n workflow canvas](assets/sprint2-n8n-canvas-updated.png)
*Fig. 1 — The final production n8n canvas (`sprint2_workflow_v3.2.json`).*

## Section 2 · Component Responsibilities

`DONE` exercised in a recorded scenario · `PARTIAL` implemented but not independently tested · `NOT BUILT` not present

| Capability | Owns | Status |
|---|---|---|
| Webhook intake | n8n `Webhook` node, behind Cloudflare Tunnel | DONE |
| Duplicate contact detection | Airtable "Search records by lead email" + IF | DONE |
| Returning-company logic | Airtable "Search records by company" + IF branches | DONE |
| AI company research | "Message a model" node — OpenAI, JSON mode | DONE |
| Personalized outreach generation | Same OpenAI call — cold email + LinkedIn intro fields | DONE |
| Guardrail against fabricated research | `COMPANY_NOT_FOUND` sentinel + "Did the Agent find the Company?" IF | DONE |
| CRM enrichment | Airtable "Company Leads" create/update | DONE |
| Email + Slack notifications | Gmail SMTP + Slack nodes, success path only | DONE |
| Audit logging | Airtable "System Logs" — every path, success or fail | DONE |
| Retry / conditional fallback on AI failure | Retry logic + fallback branch to placeholder state | DONE |
| Automated regression tests | None — validation is scenario-based (Postman + n8n execution history) | NOT BUILT |
| Multi-tenant / multi-org support | Single Airtable base ("Person Leads", "Company Leads", "System Logs") | NOT BUILT |
| Per-tenant secrets hygiene | Repo notes flag a captured-token-shaped string in the day-1 test script | PARTIAL |

> **No automated test suite exists.** This is an n8n workflow export, not an application codebase — there's no pytest/CI equivalent behind it. Every claim of "working" in this document traces to one of the five recorded scenarios (Postman request/response, the n8n execution canvas, and the resulting Airtable/System Logs row), not a regression-tested assertion. Re-validating a change means re-running the relevant scenario by hand.

## Section 3 · Data Flow — The Five Scenarios

The workflow's branching logic is fully described by how it handles five concrete cases:

1. **Duplicate contact, same company** — matched on lead email and company; AI research is skipped entirely, but the attempt is still logged.
2. **Existing contact, different company** — matched on lead email, company differs from what's on file; the lead's company link is updated and fresh AI enrichment runs for the new company, with the sales team alerted to the change.
3. **New contact, existing company** — no email match, but the company is already known; the new contact binds to existing company intelligence, and duplicate AI research is skipped.
4. **New contact, new company** — the full pipeline runs: AI research → CRM write → email draft → Slack notification → `SUCCESS` audit log.
5. **Fake/invalid company (guardrail)** — a gibberish company name causes the zero-temperature prompt to return `COMPANY_NOT_FOUND`; the IF branch diverts to the failure path, writes a `FAIL` audit log, and sends no client-facing or Slack message.

**Request/Response Shape**

```
Google Form → Apps Script → Cloudflare Tunnel → n8n Webhook → Airtable Lookups → OpenAI (JSON mode) → Guardrail IF → Airtable Write + Email/Slack → System Logs
```

## Section 4 · Technology Choices

| Component | Technology | Why |
|---|---|---|
| Workflow engine | n8n | Visual, reviewable conditional branching without writing a custom backend for a five-scenario decision tree |
| AI research | OpenAI API, JSON mode | Structured, parseable output required to safely feed CRM fields and drive the guardrail branch |
| CRM | Airtable | Fast to stand up a multi-table (leads / companies / logs) structure without a database migration story |
| Public ingress | Cloudflare Tunnel | Exposes a locally-run n8n webhook to Google Apps Script without opening inbound firewall ports |
| Notifications | Gmail SMTP + Slack | Reaches both the client-facing channel and the internal sales channel from the same success path |

**Why a sentinel value instead of a confidence score** — Rather than asking the model for a numeric confidence score on whether it found the company, the prompt asks for a specific literal string, `COMPANY_NOT_FOUND`, in the `company_research` field when it can't find sufficient information. A downstream IF node checks for that exact string. This is a deliberately simple, unambiguous guardrail — a numeric threshold would need tuning and could silently drift; a sentinel string is either present or not.

## Section 5 · Error Handling

**AI Service Failures** — External AI calls can time out or fail outright. Retry logic is layered with conditional fallback branches that route a failed request into a predefined placeholder state for later review, rather than letting the workflow execution die mid-run.

**Guardrail Failures Are Not Errors — They're a Designed Path** — A `COMPANY_NOT_FOUND` result is not treated as an exception. It's a first-class branch: the record is updated to reflect the failed lookup, a `FAIL` row is written to System Logs, and — deliberately — no email or Slack message is sent, so a bad or gibberish input never reaches a client or the sales channel.

**Nested Response Parsing** — OpenAI's response arrives with nested content structures that need normalizing before the CRM write can safely consume specific fields. Dynamic response fields are mapped directly from the API payload rather than assumed to be at a fixed path, so a shape change in the response doesn't silently write garbage into Airtable.

> **Design principle:** the guardrail's failure path and the AI-service failure path are handled separately and deliberately — a fake company is a correct guardrail trigger, not an infrastructure error, and the audit log records them differently.

## Section 6 · Testing & Validation Approach

There is no automated test suite — this is an n8n workflow export, not a codebase with a package manager or CI pipeline. Validation is scenario-based: each of the five cases in Section 3 was exercised against the live workflow, with three independent forms of evidence per run.

| Evidence type | What it confirms |
|---|---|
| Postman request/response | API authentication succeeds and the OpenAI response matches the expected structured JSON shape |
| n8n execution canvas | The workflow actually took the branch the scenario is meant to exercise |
| Airtable / System Logs row | The resulting CRM state and audit-log entry match what the scenario should produce |

A standalone cURL script (`sprint2_day1_test_script.sh`) validates OpenAI API authentication independent of n8n. Its repository notes flag that it contains a placeholder bearer token alongside what looks like a captured Cloudflare cookie value from a real request — treated as potentially sensitive and not something to propagate into new files or commits.

## Section 7 · Known Gaps & Roadmap

| Gap | Why it matters |
|---|---|
| No automated regression tests | A workflow edit's correctness relies on manually re-running the relevant scenario, not a CI-enforced check |
| Single Airtable base, no multi-tenant design | All leads/companies/logs live in one base — a real multi-org deployment would need per-tenant data isolation |
| Guardrail is single-layer (one sentinel check) | Relies entirely on the model correctly returning the sentinel string; no independent, non-LLM verification of "did we actually find this company" |
| Secrets hygiene in committed scripts | A credential-shaped string in an early test script is a documented reminder, not yet backed by a scanning/pre-commit check |

## Resources

Want to verify or explore this further? Here you go.

| | |
|---|---|
| **GitHub repository** — full source, screenshots, exported workflow JSON | [github.com/Terrytd0/AI-Lead-Intelligence-Platform](https://github.com/Terrytd0/AI-Lead-Intelligence-Platform) |
| **README** — business problem, architecture, all 5 scenarios in detail | [README.md](https://github.com/Terrytd0/AI-Lead-Intelligence-Platform/blob/main/README.md) |
| **Technical walkthrough** — video demonstrating all 5 scenarios live | [Watch on Google Drive](https://drive.google.com/file/d/1JLtAqrSMD8gH1mG1UlfxLyz1tNmFRw7g/view?usp=drive_link) |
| **n8n workflow file** — the final, importable production workflow | [sprint2_workflow_v3.2.json](https://github.com/Terrytd0/AI-Lead-Intelligence-Platform/blob/main/sprint2_workflow_v3.2.json) |
| **Case Study** — the companion document to this architecture reference | [case-study.md](case-study.md) |

---
*AI Lead Intelligence Platform · Technical Architecture · Self-directed portfolio project*
