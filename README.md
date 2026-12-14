# Insurance Brokerage Platform: Case Study

> A self-hosted management system for Brazilian insurance brokerages, with an AI layer that reads emails, PDFs and WhatsApp conversations and turns them into checked, cited data for the broker.
> **Source code is private.** This repository documents the project; a live walkthrough is available on request.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-0.45-C5F74F?logo=drizzle&logoColor=black)
![Better Auth](https://img.shields.io/badge/Better_Auth-1.7-000000)
![Zod](https://img.shields.io/badge/Zod-4-3E67B1?logo=zod&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-5-6E9F18?logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-E2E-2EAD33?logo=playwright&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-HTTPS-1F88C0?logo=caddy&logoColor=white)

**Status:** in development (full demo with a fictitious brokerage; not in production).

## The problem

Small and mid-sized insurance brokerages run on email threads, insurer PDFs, spreadsheets and WhatsApp. Staff retype policy data by hand, chase clients for documents they already sent, track commissions and renewals in spreadsheets, and answer corporate HR teams one message at a time. Generic CRMs do not understand policies, commissions, group health plans or claims, and "AI that fills in the form" is risky when nobody can tell where a value came from.

## What I built

- **Policies and insureds**: individual and corporate clients, policies with history, installments, PDF storage and spreadsheet import with column mapping and preview.
- **Commissions and payouts**: expected vs. paid commission per policy and month, reversals on cancellation, per-insurer summaries and producer payout reports (all money in integer cents).
- **Renewals and sales funnel**: renewal pipeline with scheduled follow-up tasks, configurable funnel stages, birthday campaigns and message templates.
- **Claims**: a strict state machine (open, under review, paid or denied, closed) with an authored history of every change.
- **Group health and dental**: covered-lives management, market studies comparing plans by age band, versioned proposals and post-sale loss-ratio tracking.
- **Employer HR portal**: a separate login for each client company's HR team to see contracts, lives, cost, documents, renewals and co-payment reports, isolated from the broker's back office.
- **Co-payment billing**: imports the health insurer's co-payment statement, matches lines to covered lives, splits the cost per primary member and lets HR review or contest it.
- **AI workspace**: five AI-assisted screens (detailed below) plus a dashboard that measures how much work the AI actually resolved.
- **Supporting automations (no AI)**: company profile and risk questionnaire prefilled from Brazil's public company registry, prospecting by business activity and city, and a "what if?" premium simulator with downloadable branded PDF.
- **Operations**: four fixed roles with server-side permission checks, an append-only audit log, branded PDF generation, data export, signed license keys and a one-command Docker installer.

## AI features

The AI layer is **provider-agnostic and currently demoed with a scripted provider**. Every screen runs end to end on fictitious data with no network calls; integration with a real LLM provider (Gemini first) is in progress and intentionally the last step. Each screen shows a banner saying the AI is simulated.

### What each AI screen does for the broker

- **AI inbox**: reads client emails plus their PDF and CSV attachments and builds a per-client request: "what we already have" (each value with a clickable citation that highlights the source passage), "what is still missing" and "needs a human check". It detects conflicts between sources (email says one thing, attachment another), recognizes data the client already sent, and drafts a reply that asks only for what is missing. The draft is copied, never sent.
- **Document AI**: three tools on insurer PDFs. A policy reader extracts insurer, line, number, term, coverages with limits and deductibles, premium and installments; a proposal comparer puts 2 to 4 proposals side by side, flags missing coverages and finds the cheapest option for a chosen coverage package; an issued-policy check compares the policy the insurer issued against the accepted proposal and drafts the endorsement request. Nothing is saved until a person accepts each field and clicks save.
- **Claims triage**: from a client's claim notice (email or WhatsApp, with photos and PDFs) it classifies the claim type, extracts date, place, plate, third parties and amounts, lists the documents the insurer will require for that claim type (each requirement with its source), marks which ones were really received, and drafts a message asking only for what is missing. The matching policy is found by the system against the portfolio, never by the AI.
- **WhatsApp copilot**: summarizes a client conversation with every point citing the message it came from, detects intent (quote, claim, duplicate bill, endorsement, cancellation, question) with confidence, suggests a reply in the brokerage's tone and points to the right next screen.
- **Client meeting brief**: one printable page per client with three talking points, each tied to a source record (renewals, open requests, claims, commissions, opportunities).
- **"How much did the AI resolve?" dashboard**: per screen, per week and overall, the share of fields accepted without review, sent to review or flagged as conflicts, plus an estimate of time saved.

### How the provider-agnostic layer works

- **One interface, many providers.** Each screen declares an output schema (Zod), a scripted provider and a map of real provider factories. A single environment setting picks the provider; an unknown, unconfigured or unavailable provider falls back to the scripted one, and the screen always opens.
- **Every output is schema-validated.** Real or scripted, the response goes through the screen's schema before use. If a real provider errors or returns something off-schema, that single input falls back to the scripted provider, the failure is counted, and the log never carries the input text or anything that could hold a key.
- **The model can only return data.** No tools, no actions: it returns JSON in the schema, and nothing is written or sent on its own.

### Guardrails

- **Citations are mandatory and verified.** Every extracted field must quote the passage (or the spreadsheet row count) it came from. A deterministic checker confirms the quote really exists in a document from that same input, that every number in the value appears in the quote, and that no negation ("no", "without", "never") was dropped. A value that fails goes to a person and never counts as known.
- **Confidence with a reason.** High only for an exact citation or a system calculation; medium for an inference or when the model reports low certainty (threshold 0.7); low for conflicting sources or a citation that does not match. The reason is shown on screen.
- **Human review by design.** Three autonomy levels (suggest only, fill and ask for confirmation, auto-fill high confidence only) show how much manual work remains at each level; they are simulated, and conflicts and failed citations always stay with a person.
- **System rules the AI cannot switch off.** In the WhatsApp copilot, alerts are raised by deterministic rules before the AI runs: "changed my number" scams (the reply becomes "let's confirm through the number on file" and never sends a bill, payment key or personal data), audio, stickers and photos (left for a person), health terms and hidden instructions aimed at the AI. Every suggested reply is screened for promises of coverage, approval, payout or insurer deadlines and replaced with a neutral reply if one is found.
- **Measurement built in.** Each AI screen reports its events through a small pure function with its own test, so the dashboard number always matches what the screen shows. Three screens report today (inbox, claims triage, WhatsApp); adding a screen is one function, one test and one registry entry.
- **Hardened file readers.** The PDF and CSV readers have size caps, a decompression budget enforced while inflating (to stop zip-bomb PDFs) and a linear-time text scan, each with regression tests.
- **A written go-live blocklist.** The real provider stays off until a checklist from an audited review is closed: prompt-injection tests with hidden instructions in emails, tighter citation rules (word order, currency symbols, numbers written as words), minimal inputs to the model, and paraphrase tests for the no-promise filter.

### Privacy rules

- **Fictitious data only on free-tier models.** The first real provider will run on a free tier, which may use inputs for training, so it is limited to fictitious data; real client data requires an explicit owner decision. The API key is never read, printed or logged by tooling.
- **HR never sees individual health data.** The employer portal shows the group loss ratio only as a 12-month aggregate, with a minimum group size, a minimum number of reported months and a quarterly window, so consecutive readings cannot reveal a single month. No claim amounts, no month-by-month data.
- **Co-payment import keeps no clinical detail.** The importer knows a fixed list of fields; there is no diagnosis field, and any unmapped column is dropped before it reaches the database.
- **Health data stays out of AI summaries.** WhatsApp messages with health terms are flagged and excluded from the summary; viewing sensitive health data in the back office is written to the audit log.
- **Minimal external data.** Company lookups keep only partner name and role; partner tax IDs, age ranges and entry dates never leave the client module.

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    B[Broker staff browser]
    H[Employer HR browser]
  end
  subgraph Server["Customer server (Docker Compose)"]
    C[Caddy: HTTPS]
    subgraph App["Next.js app"]
      P[Back office pages and server actions]
      R[HR portal: separate auth instance]
      G[Permission guard and audit log]
      subgraph AI["AI layer"]
        X[Provider registry]
        S[Scripted provider]
        L[LLM provider: in progress]
        V[Schema validation]
        K[Citation checker and confidence]
        M[Measurement events]
      end
      J[pg-boss scheduled jobs]
    end
    D[(PostgreSQL 17)]
    F[(File storage)]
    BK[Nightly backup]
  end
  B --> C
  H --> C
  C --> P
  C --> R
  P --> G
  R --> G
  G --> D
  P --> X
  X --> S
  X -.-> L
  S --> V
  L -.-> V
  V --> K
  K --> M
  P --> F
  J --> D
  BK --> D
  BK --> F
```

- **Feature-sliced modules with a pure domain core.** Each feature keeps its business rules (commission math, renewal dates, claim states, health pricing, co-payment split) in pure functions with no database or framework, which is where most unit tests live.
- **Two authentication doors that never cross.** The HR portal runs on a second Better Auth instance with its own tables and cookie; the company is always taken from the session, never from the request, and the database enforces that an HR account can only belong to a corporate client.
- **Permissions on the server, not the UI.** One permission table drives every action and route; the UI uses the same function only to hide what does not apply. Sensitive actions go to an append-only audit log.
- **Installed at the customer, one brokerage per install.** A shell installer generates secrets and brings up four containers (app, PostgreSQL, Caddy, backup), shows a one-time first-access code for the owner, takes daily backups (keeping the latest 14), and rolls back automatically if an update fails. Updates are gated by Ed25519-signed license keys.

## Scale

Counted on the main branch at the time of writing:

- **599** TypeScript files in the application, about **70,500** lines of non-test code
- **34** feature modules, **71** pages (13 of them in the HR portal), **14** API routes
- **61** PostgreSQL tables across **25** migrations
- **110** unit test files with **1,443** test cases (Vitest)
- **39** end-to-end spec files with **108** test cases (Playwright)
- **5** AI-assisted screens sharing one provider layer plus a measurement dashboard; **3** screens already report to it

## My role

Solo build: product definition and specs with written acceptance criteria, architecture, full-stack implementation (Next.js, PostgreSQL, authentication, PDF generation, background jobs), AI design (provider abstraction, citation checking, confidence model, guardrails, measurement), the QA and security process (recurring QA reports with stable finding IDs and retests, full-code security sweeps with secret and dependency scanning before any public demo) and deployment packaging (Docker installer, backups, licensing). Built with AI-assisted development: I used AI coding agents to write much of the code under my specs, reviews and decisions.

---
Built by **Victor Sestrem** · [LinkedIn](https://www.linkedin.com/in/victor-sestrem/) · victor-sestrem@hotmail.com
