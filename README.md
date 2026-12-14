# AI-Native Insurance Brokerage Platform: Case Study

> A self-hosted management system for Brazilian insurance brokerages, built around an AI layer that reads client emails, insurer PDFs and WhatsApp conversations and turns them into verified, cited data the broker can trust.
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

**Status:** in development. Full demo running on a fictitious brokerage; not yet in production.

## The problem

Small and mid-sized insurance brokerages run on email threads, insurer PDFs, spreadsheets and WhatsApp. Staff retype policy data by hand, chase clients for documents they already sent, track commissions and renewals in spreadsheets, and answer corporate HR teams one message at a time. Generic CRMs don't understand policies, commissions, group health plans or claims. And "AI that fills in the form" is risky when nobody can tell where a value came from.

## The approach: AI that shows its work

The AI in this system never acts on its own and never states a fact without proof. Every value it extracts carries a quote from the source document, and a deterministic checker confirms that the quote is real before the value counts. Anything uncertain, conflicting or unverifiable goes to a person. The AI drafts; the broker decides.

## How AI is applied, solution by solution

Six AI-assisted screens share one AI layer. For each one: the manual work it replaces, what the AI does, and the rule that keeps it safe.

### 1. AI inbox: from client email to a complete request

- **Manual work today:** a broker reads each client email, opens every attachment, retypes the data and writes back asking for what is missing, often asking again for things the client already sent.
- **What the AI does:** reads the email together with its PDF and CSV attachments and builds a per-client request in three columns:
  - **What we already have:** each value with a clickable citation that highlights the exact source passage.
  - **What is still missing.**
  - **Needs a human check.**

  It detects conflicts between sources (the email says one thing, the attachment another), recognizes data the client has already sent, and drafts a reply that asks only for what is missing.
- **Safety rule:** the draft is copied, never sent. A value whose citation fails the checker is never treated as known.

### 2. Document AI: reading, comparing and checking insurer PDFs

- **Manual work today:** brokers read long insurer PDFs line by line, build comparison spreadsheets by hand and check each issued policy against what the client accepted.
- **What the AI does:** three tools on insurer documents:
  - **Policy reader:** extracts insurer, line of business, policy number, term, coverages with limits and deductibles, premium and installments.
  - **Proposal comparer:** puts 2 to 4 proposals side by side, flags missing coverages and finds the cheapest option for a chosen coverage package.
  - **Issued-policy check:** compares the policy the insurer issued against the accepted proposal and drafts the endorsement request when they differ.
- **Safety rule:** nothing is saved until a person accepts each field and clicks Save.

### 3. Claims triage: from first notice to a complete claim file

- **Manual work today:** a claim arrives as a WhatsApp message or email with photos. The broker has to work out the claim type, extract the details, remember which documents that insurer requires, and chase the client for each one.
- **What the AI does:**
  - classifies the claim type;
  - extracts date, location, license plate, third parties and amounts;
  - lists the documents the insurer will require for that claim type, each requirement with its source;
  - marks which documents have actually been received;
  - drafts a message asking only for what is still missing.
- **Safety rule:** the matching policy is found by the system, searching the brokerage's portfolio, never by the AI.

### 4. WhatsApp copilot: faster answers without unsafe promises

- **Manual work today:** staff scroll through long conversations to understand what the client wants, then type each answer by hand.
- **What the AI does:**
  - summarizes the conversation, with every point citing the message it came from;
  - detects intent (quote, claim, duplicate bill, endorsement, cancellation, question) with a confidence level;
  - suggests a reply in the brokerage's tone;
  - points to the right screen for the next step.
- **Safety rules:** deterministic checks run before the AI, and the AI cannot switch them off:
  - **"I changed my number" scams:** the suggested reply becomes "let's confirm through the number we have on file", and never includes a bill, a payment key or personal data.
  - **Audio, stickers and photos:** left for a person.
  - **Health terms:** the message is flagged and kept out of the summary.
  - **Hidden instructions aimed at the AI:** flagged.

  Every suggested reply is also screened for promises of coverage, approval, payout or insurer deadlines. If one is found, a neutral reply takes its place.

### 5. Client meeting brief: one page before every meeting

- **Manual work today:** before a client meeting, a broker digs through renewals, open requests, claims and commissions to decide what to talk about.
- **What the AI does:** produces one printable page per client with three talking points, each tied to a source record (a renewal, an open request, a claim, a commission or a sales opportunity).
- **Safety rule:** every talking point links back to the record it came from, so nothing in the brief is invented.

### 6. "How much did the AI resolve?" dashboard: measuring the AI itself

- **Why it matters:** an AI feature that nobody measures can't be trusted or improved.
- **What it shows:** per screen, per week and overall:
  - the share of fields accepted without review;
  - the share sent to review;
  - the share flagged as conflicts;
  - an estimate of time saved.
- **How it stays honest:** each AI screen reports its events through a small pure function with its own test, so the dashboard number always matches what the screen showed. Three screens report today (inbox, claims triage and WhatsApp). Adding a screen takes one function, one test and one registry entry.

## The AI engine behind every screen

### Model-agnostic by design

- **One interface, any model.** Each screen declares:
  - an output schema (Zod);
  - a deterministic fallback;
  - the AI models it can use.

  A single setting picks the model. If it is unknown, unconfigured or unavailable, the screen falls back to the deterministic mode and always opens.
- **Every output is schema-validated.** Each response passes through the screen's schema before use. If the model errors or returns something off-schema:
  - only that one input falls back to the deterministic mode;
  - the failure is counted;
  - the log never includes the input text or anything that could hold a key.
- **The model can only return data.** It has no tools and takes no actions. It returns JSON that matches the schema, and nothing is written or sent on its own.
- **Not tied to any vendor.** The AI layer is model-agnostic: the model is a configuration choice for each install, so the brokerage can follow the best option on the market without rewriting the product.

### Guardrails

- **Citations are mandatory and verified.** Every extracted field must quote the passage it came from (for spreadsheets, the row count). A deterministic checker confirms three things:
  - the quote really exists in a document from that same input;
  - every number in the value appears in the quote;
  - no negation ("no", "without", "never") was dropped.

  A value that fails goes to a person and never counts as known.
- **Confidence with a reason.**
  - **High:** only for an exact citation or a system calculation.
  - **Medium:** for an inference, or when the model reports low certainty (below 0.7).
  - **Low:** for conflicting sources or a citation that doesn't match.

  The reason is shown on screen.
- **Human review by design.** Three autonomy levels show how much manual work remains at each one:
  - suggest only;
  - fill and ask for confirmation;
  - auto-fill high-confidence values only.

  Conflicts and failed citations always stay with a person.
- **Hardened file readers.** The PDF and CSV readers have:
  - size caps;
  - a decompression budget enforced during inflation, to stop zip-bomb PDFs;
  - a linear-time text scan.

  Each protection has regression tests.
- **A written go-live checklist.** Real client data stays away from the AI until every item from an audited review is closed:
  - prompt-injection tests, with hidden instructions in emails;
  - stricter citation rules (word order, currency symbols, numbers written as words);
  - minimal inputs sent to the model;
  - paraphrase tests for the no-promise filter.

### Privacy rules

- **Fictitious data only on free-tier models.** Free-tier AI models may use inputs for training, so they only ever see fictitious data. Using real client data requires an explicit decision by the owner. Tooling never reads, prints or logs the API key.
- **HR never sees individual health data.** The employer portal shows the group loss ratio only as a 12-month aggregate, with:
  - a minimum group size;
  - a minimum number of reported months;
  - a quarterly update window, so consecutive readings can't reveal a single month.

  It shows no claim amounts and no month-by-month data.
- **Co-payment imports keep no clinical detail.** The importer accepts a fixed list of fields. There is no diagnosis field, and any unmapped column is dropped before it reaches the database.
- **Health data stays out of AI summaries.** WhatsApp messages that mention health terms are flagged and excluded from the summary. Viewing sensitive health data in the back office is written to the audit log.
- **Minimal external data.** Company lookups keep only each partner's name and role. Partner tax IDs, age ranges and entry dates never leave the client module.

## The platform the AI runs on

- **Policies and insureds:**
  - individual and corporate clients;
  - policies with full history and installments;
  - PDF storage;
  - spreadsheet import with column mapping and preview.
- **Commissions and payouts:**
  - expected vs. paid commission per policy and per month;
  - reversals on cancellation;
  - per-insurer summaries and producer payout reports.

  All money is stored in integer cents.
- **Renewals and sales funnel:**
  - renewal pipeline with scheduled follow-up tasks;
  - configurable funnel stages;
  - birthday campaigns and message templates.
- **Claims:** a strict state machine (open, under review, paid or denied, closed) that records who made every change.
- **Group health and dental:**
  - covered-lives management;
  - market studies comparing plans by age band;
  - versioned proposals;
  - post-sale loss-ratio tracking.
- **Employer HR portal:** a separate login for each client company's HR team, isolated from the broker's back office. HR can see:
  - contracts and covered lives;
  - cost and documents;
  - renewals and co-payment reports.
- **Co-payment billing:**
  - imports the health insurer's co-payment statement;
  - matches each line to a covered life;
  - splits the cost per primary member;
  - lets HR review or contest it.
- **Supporting automations (rule-based, no AI):**
  - company profile and risk questionnaire prefilled from Brazil's public company registry;
  - prospecting by business activity and city;
  - a "what if?" premium simulator with a downloadable branded PDF.
- **Operations:**
  - four fixed roles, with permissions checked on the server;
  - an append-only audit log;
  - branded PDF generation and data export;
  - signed license keys and a one-command Docker installer.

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
        X[AI model registry]
        S[Deterministic fallback]
        L[AI model: any provider]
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

- **Feature-sliced modules with a pure domain core.** Each feature keeps its business rules in pure functions, with no database or framework: commission math, renewal dates, claim states, health pricing and the co-payment split. Most unit tests live there.
- **Two authentication systems that never cross.** The HR portal runs on a second Better Auth instance, with its own tables and cookie. The company is always taken from the session, never from the request, and the database enforces that an HR account can only belong to a corporate client.
- **Permissions on the server, not in the UI.** One permission table drives every action and route. The UI uses the same function only to hide what doesn't apply. Sensitive actions are written to an append-only audit log.
- **Installed on the customer's server, one brokerage per install.** A shell installer:
  - generates secrets;
  - brings up four containers (app, PostgreSQL, Caddy and backup);
  - shows a one-time first-access code for the owner;
  - takes daily backups and keeps the latest 14;
  - rolls back automatically if an update fails.

  Updates are gated by Ed25519-signed license keys.

## Scale

Counted on the main branch at the time of writing:

- **6** AI-assisted screens sharing one AI layer, **3** of them already reporting to the measurement dashboard
- **599** TypeScript files in the application, about **70,500** lines of non-test code
- **34** feature modules, **71** pages (13 of them in the HR portal), **14** API routes
- **61** PostgreSQL tables across **25** migrations
- **110** unit test files with **1,443** test cases (Vitest)
- **39** end-to-end spec files with **108** test cases (Playwright)

## My role

I built it on my own:

- **AI design first:**
  - the model-agnostic AI layer;
  - citation checking and the confidence model;
  - guardrails and privacy rules;
  - the measurement dashboard.
- **Product:** definition and specs, with written acceptance criteria.
- **Engineering:** architecture and full-stack implementation (Next.js, PostgreSQL, authentication, PDF generation and background jobs).
- **QA and security:**
  - recurring QA reports with stable finding IDs and retests;
  - full-code security sweeps, with secret and dependency scanning before any public demo.
- **Deployment:** Docker installer, backups and licensing.

I used AI coding agents to write much of the code, under my specs, reviews and decisions.

---
Built by **Victor Sestrem** · [LinkedIn](https://www.linkedin.com/in/victor-sestrem/) · victor-sestrem@hotmail.com
