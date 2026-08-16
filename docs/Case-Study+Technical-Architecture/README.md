# AI Lead Intelligence Platform — Case Study & Technical Architecture

Two companion documents built with plain semantic HTML and CSS (no frameworks, no JavaScript), following the same pattern used across this portfolio's projects. This is the first case study folder created for this repository — previously there was no `docs/` folder at all.

## Folder contents

```
Case-Study+Technical-Architecture/
├── case-study.html                                          # Business-facing narrative: problem → solution → evidence
├── case-study.md                                             # Markdown version (GitHub rendering, ATS-style text)
├── AI-Lead-Intelligence-Platform-Case-Study.pdf               # Print-exported PDF
├── technical-architecture.html                                # Engineering-facing reference: pipeline, scenarios, gaps
├── technical-architecture.md                                   # Markdown version
├── AI-Lead-Intelligence-Platform-Technical-Architecture.pdf     # Print-exported PDF
├── styles.css                                                  # Shared styling (screen + print/A4 rules), both documents
├── assets/                                                     # Screenshots referenced by both documents (renamed from the
│                                                                 repo root's spaced/ampersand filenames for clean HTML refs)
└── README.md
```

## What each document is for

- **Case Study** — the story: the problem (manual lead research doesn't scale), the solution (an n8n pipeline that classifies, researches, enriches, and notifies), and the evidence it works — five recorded scenarios with Postman/Airtable/n8n-canvas screenshots. A **Resources** section at the bottom links to the GitHub repo, README, technical walkthrough video, and the workflow JSON itself.
- **Technical Architecture** — the engineering reference: the exact branching logic for all five lead scenarios, per-capability build status, error handling, and an honest testing-approach section that states plainly there is no automated test suite — because this is an n8n workflow export, not a coded application.

## Two things worth knowing before reading either document

1. **This project's "codebase" is an n8n workflow JSON file**, not an application. Both documents are written to reflect that — validation is described as scenario-based (Postman + n8n execution canvas + Airtable state), never as an automated test suite, because none exists.
2. **"Yellow House Systems"** appears in the screenshots (visible in the system prompt shown in the Postman screenshot) as the sales-agent persona's company. It's a fictional name used to give the AI prompts and Airtable base a realistic identity to test against, not a real client — both documents disclose this explicitly near the top, the same way the other case studies in this portfolio disclose their own fictional test personas ("Horizon Capital Partners" for Finance Intelligence Platform).

## How to edit

Content lives directly in `case-study.html` / `technical-architecture.html` as semantic `<section>` blocks; the `.md` files are the plain-text equivalents kept in sync by hand. Shared visual language lives in `styles.css` (identical design system to the other case studies in this portfolio) — edit content in the HTML files, not the CSS, for normal changes.

## Exporting to PDF

Both PDFs were generated headlessly via the Chrome DevTools Protocol (`Page.printToPDF` with `displayHeaderFooter: false`) rather than the plain `chrome --headless --print-to-pdf` CLI flag, which on this machine always injected a browser-default header/footer regardless of flags passed. To regenerate after edits, open either HTML file in a Chromium-based browser and use **Print → Save as PDF** (the stylesheet sets A4 size and margins via `@page`, headers/footers off), or drive `Page.printToPDF` over the DevTools Protocol.

## Design notes

Same visual system as this portfolio's other case studies: dark-navy headings and table headers, a blue accent for section numbers/links, tinted stage/card backgrounds to distinguish pipeline steps, and green/amber/red status pills for implementation status. Resources/verification links are isolated at the bottom of each document, not woven into the narrative.
