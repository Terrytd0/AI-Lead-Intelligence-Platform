# 🤖 Sprint 2: AI Lead Intelligence & Automated CRM Enrichment Engine

## 📌 Executive Summary

The objective of this project was to eliminate the manual research typically performed by sales teams after receiving a new lead. Instead of simply storing contact information, the workflow automatically researches each company, generates personalized outreach, enriches the CRM, and notifies the sales team with actionable information.

The completed system integrates Google Forms, Cloudflare Tunnel, n8n, Airtable, OpenAI, Slack, and Gmail into an end-to-end AI-powered sales automation platform.

---

# 🎯 Business Problem

Sales teams spend significant time researching new leads before reaching out.

A typical workflow often involves:

- Looking up the company manually
- Understanding the business
- Writing personalized outreach
- Updating the CRM
- Informing the sales team

This repetitive work slows down response times and limits scalability.

---

# ✅ Solution

I designed and implemented an AI-powered lead intelligence engine that automatically:

- Receives new lead submissions
- Detects duplicate contacts
- Identifies returning companies
- Researches each company using OpenAI
- Generates personalized cold emails
- Generates LinkedIn introductions
- Updates Airtable with AI-generated insights
- Sends formatted notifications to the sales team
- Records every workflow execution for auditing

---

# 🏗️ System Architecture

```text
Google Forms
        │
        ▼
Google Apps Script
        │
        ▼
Cloudflare Tunnel
        │
        ▼
      Webhook
        │
        ▼
      n8n
        │
        ▼
Duplicate Validation
        │
        ▼
Company Validation
        │
        ▼
OpenAI API
        │
        ▼
Structured JSON Parsing
        │
        ▼
CRM Enrichment
        │
        ▼
HTML Email Generation
        │
        ▼
Slack Notification
        │
        ▼
System Logs
```

---

# 🚀 Key Features

## AI Company Research

Automatically researches incoming companies using the OpenAI API and generates concise business summaries for sales representatives.

---

## Personalized Outreach Generation

Creates:

- Personalized cold emails
- LinkedIn introductions

based on the researched company profile.

---

## CRM Enrichment

Automatically stores AI-generated insights inside Airtable, transforming raw lead records into enriched CRM profiles.

---

## Duplicate Detection

Prevents duplicate contacts from entering the system while still logging workflow activity.

---

## Returning Company Logic

Recognizes existing contacts from new organizations and updates company intelligence without creating unnecessary duplicate records.

---

## AI Guardrails

Implements structured prompts that prevent fabricated company information by returning standardized fallback responses such as:

```
COMPANY_NOT_FOUND
```

when insufficient information exists.

---

## Automated Notifications

Sends:

- HTML Email Notifications
- Slack Notifications

immediately after successful workflow execution.

---

## Audit Logging

Maintains a dedicated System Logs table recording:

- Workflow status
- Execution timestamps
- Lead details
- Success and failure events

---

# ⚙️ Technical Highlights

- OpenAI API
- REST APIs
- JSON Mode
- Prompt Engineering
- Structured JSON Outputs
- n8n Workflow Automation
- Airtable
- Cloudflare Tunnel
- Slack Integration
- Gmail SMTP
- Conditional Branching
- Error Handling
- Retry Logic
- CRM Enrichment

---

# 🧩 Engineering Challenges

## Challenge 1 — Parsing Nested AI Responses

OpenAI responses contained nested content structures that required additional parsing before downstream automation could continue.

### Solution

Mapped dynamic response fields directly from the API payload and normalized structured JSON outputs before CRM insertion.

---

## Challenge 2 — API Failure Handling

External AI services occasionally fail or timeout.

### Solution

Implemented retry logic together with conditional fallback branches that safely route failed requests into predefined placeholder states for later review.

---

## Challenge 3 — Duplicate & Returning Leads

The workflow needed to distinguish between:

- Duplicate contacts
- Existing contacts with new companies
- Completely new leads

### Solution

Designed a multi-stage validation workflow using Airtable lookups and conditional routing to correctly classify every submission before enrichment.

---

# 📊 Workflow Metrics

Current workflow includes:

- Multiple API integrations
- Multi-base Airtable architecture
- Conditional workflow routing
- Duplicate detection
- AI enrichment
- Slack notifications
- Gmail notifications
- Audit logging
- Automatic retry handling
- Structured fallback logic

---

# 🛠️ Technology Stack

### AI

- OpenAI API

### Workflow Automation

- n8n

### CRM / Database

- Airtable

### Forms

- Google Forms
- Google Apps Script

### Networking

- Cloudflare Tunnel

### Notifications

- Slack
- Gmail SMTP

### API Development

- Postman

### Version Control

- Git
- GitHub

---

# 📚 Lessons Learned

This sprint focused on transforming a traditional automation workflow into an intelligent AI-assisted business system.

Key lessons included:

- Integrating LLM APIs into production workflows
- Designing structured prompts for predictable outputs
- Handling AI failures gracefully
- Building resilient conditional workflows
- Enriching CRM records automatically
- Engineering maintainable AI automations

---

# 🎥 Technical Walkthrough & Live Scenarios
A comprehensive video walkthrough titled Technical Walkthrough.txt demonstrates the system architecture, execution paths, fault-tolerance mechanisms, and real-time CRM updates across five distinct production scenarios:

## 📍 Core Scenarios
1. Scenario 1 — Lead Already Captured, Works at Same Company:

Detects duplicate contact and matching account, bypassing redundant AI calls while logging the workflow attempt.

2. Scenario 2 — Lead Already Captured, Works at Different Company:

Identifies an existing contact switching organizations. Updates the lead’s primary company link, triggers fresh AI account enrichment, and alerts the sales team to the organizational change.

3. Scenario 3 — New Lead, Works at Company Already Captured:

Ingests a net-new contact assigned to an existing organization. Binds the lead to existing company intelligence while skipping duplicate AI research requests.

4. Scenario 4 — New Lead, New Company:

Executes the primary full pipeline: creates lead and company records, executes OpenAI research, enriches CRM profiles, triggers HTML email drafts, posts Slack notifications, and records SUCCESS audit logs.

## 🎁 Bonus Scenario

- Bonus Scenario 1 — Fake/Invalid Company (AI Guardrails in Action):

Tests system resilience using gibberish/fake account inputs. System prompt guardrails and zero-temperature settings force the model to output COMPANY_NOT_FOUND, diverting the execution to error-handling paths without sending invalid messages to clients or sales channels.

---


# 📂 Repository Contents

| File | Description |
|------|-------------|
| `Technical Walkthrough.txt` | Complete video presentation and breakdown demonstrating all 5 lead handling scenarios and system execution paths. |
| `sprint2_day1_test_script.sh` | Standard cURL script executing an authenticated OpenAI Chat Completion request. |
| `sprint2_day1_postman.png` | Proof of a successful HTTP 200 response from the initial OpenAI API authentication test. |
| `Sprint2_days_2_&_3_postman.png` | Postman execution showing structured JSON responses containing AI-generated company research, personalized cold email, and LinkedIn outreach drafts. |
| `Sprint2_days_2_&_3_Lead_Airtable.png` | Airtable verification demonstrating successful CRM enrichment with AI-generated company research and outreach content. |
| `sprint2_n8n_canvas_e2e.png` | End-to-end n8n workflow canvas illustrating lead ingestion, multi-base Airtable routing, OpenAI integration, conditional branching, and automated email delivery. |
| `sprint2_workflow_v3.json` | Exported n8n workflow representing the initial end-to-end AI lead enrichment pipeline. |
| `sprint2_n8n_canvas_updated.png` | Final production workflow incorporating duplicate detection, company validation, AI guardrails, Slack and Gmail notifications, conditional routing, and centralized system audit logging. |
| `sprint2_workflow_v3.2.json` | Final exported production-ready n8n workflow supporting multiple lead scenarios, fault tolerance, AI enrichment, and comprehensive system logging. |