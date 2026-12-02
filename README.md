# Veriqo Bank — A Digital Onboarding Portal

A full-stack banking onboarding platform. Customers register, build a verified KYC profile,
apply for banking products and upload documents that are **checked automatically** (OCR,
forensics, official-registry lookup). Bank staff review applications with an explainable
risk report, approve or reject with a full audit trail, and answer support tickets with a
**multi-agent + RAG AI assistant**.

Both parts of the WM Joiners assessment are implemented:
**Part 1** — customer portal, KYC verification and admin review ·
**Part 2** — AI support assistant (ticket summarisation, sentiment, suggested replies, next-best actions).

**Contents** — [Highlights](#highlights) · [Architecture](#architecture) · [Pipelines](#pipelines) ·
[Screenshots](#screenshots) · [Tech stack](#tech-stack) · [Getting started](#getting-started) ·
[Configuration](#configuration) · [Project structure](#project-structure)

---

## Highlights

| Area | What you get |
|---|---|
| 🔐 **Secure auth** | ASP.NET Core Identity on MongoDB (PBKDF2, password policy, lockout after 5 failures), email OTP verification, JWT + roles, optional Google sign-in, separate staff portal |
| 🧾 **6 products** | Savings, Current Account, Credit Card, Personal Loan, Home Loan, Fixed Deposit — each with its own dynamic form and required-document list |
| 🔎 **Explainable KYC** | Per-document pass / warn / fail checklist: file safety, duplicates, metadata, ML tamper detection, OCR, name / DOB / ID match, expiry, recency, income, employer, official registry |
| 🧑‍⚖️ **Human in the loop** | The system scores and flags; staff verify documents and decide. Every action lands in an append-only audit log |
| 🤖 **AI support assistant** | Triage (intent, entities, sentiment, urgency) → policy retrieval → grounded draft reply → next-best actions, with the policy sources shown. PII is masked before any LLM call |
| ✉️ **Notifications** | In-app notifications on every status change; transactional emails for OTP and approvals (Gmail SMTP) |

---

## Architecture

```mermaid
flowchart TB
    CP["🖥️ Customer portal<br/>React 19 SPA · :5173"]
    AP["🛡️ Admin console<br/>React 19 SPA · :5173"]
    CTRL["⚙️ ASP.NET Core 10 Web API · :5105<br/>Auth · Profile · Products · Applications · Documents<br/>Tickets · Notifications · Admin controllers"]
    SVC["Services<br/>DocumentAnalyzer · ApplicationService · AiAssistant · KnowledgeRetriever<br/>IdentityVerifier · EmailService · NotificationService · AuditService"]

    DB[("MongoDB<br/>users · profiles · applications<br/>documents · tickets · knowledge<br/>registry · audit_logs")]
    FILES[("Private file store<br/>Storage/uploads")]
    OCR["Tesseract 5<br/>OCR"]
    ML["🧪 Forensics service<br/>FastAPI · ELA · CNN<br/>:8000 · optional"]
    REG["ID registry<br/>mock / DigiLocker"]
    LLM["🤖 LLM · Groq<br/>optional"]
    SMTP["✉️ SMTP<br/>Gmail"]

    CP -- "REST + JWT" --> CTRL
    AP -- "REST + JWT" --> CTRL
    CTRL --> SVC
    SVC --> DB & FILES & OCR & ML & REG & LLM & SMTP

    classDef app fill:#F6E3DA,stroke:#C0613D,color:#3B1B0E;
    classDef ext fill:#DCEAF5,stroke:#3A6EA5,color:#13293D;
    classDef store fill:#ECECEC,stroke:#555,color:#1a1a1a;
    class CP,AP,CTRL,SVC app;
    class OCR,ML,REG,LLM,SMTP ext;
    class DB,FILES store;
```

Optional dependencies **degrade gracefully**: if the forensics service is down that check is
skipped; if no LLM key is set (or the provider fails) a deterministic mock assistant takes over;
if SMTP isn't configured the OTP is shown on screen in development.

---

## Pipelines

### 1 · Onboarding & authentication

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant UI as React SPA
    participant API as Auth API
    participant DB as MongoDB
    participant M as Gmail SMTP

    C->>UI: Register (email + strong password)
    UI->>API: POST /api/auth/register
    API->>DB: Create user (PBKDF2 hash) + 6-digit OTP (10 min)
    API->>M: Send OTP email
    C->>UI: Enter code
    UI->>API: POST /api/auth/verify-otp
    API-->>UI: JWT (role = Customer)
    C->>UI: Complete KYC profile (name, DOB, ID number, address, employment, income)
    UI->>API: PUT /api/profile
    Note over UI,API: Applications unlock once the profile is complete
```

### 2 · Application lifecycle

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Submitted: Customer applies
    Submitted --> UnderReview: Every required document uploaded (automatic)
    UnderReview --> ActionRequired: Staff request info (note required)
    ActionRequired --> UnderReview: Customer responds · staff mark reviewing
    UnderReview --> Approved: Staff approve
    UnderReview --> Rejected: Staff reject (note required)
    Approved --> [*]: In-app notification + approval email
    Rejected --> [*]: In-app notification with reason
```

Every status change sends the customer an **in-app notification**; every staff action
(document verify/reject, decision, ticket reply, AI analysis) is written to the **audit log**.

### 3 · Automated KYC document verification

```mermaid
flowchart TD
    U["📤 Upload<br/>JPG · PNG · PDF ≤ 5 MB"] --> V["🛡️ File integrity<br/>magic bytes · size · SHA-256 duplicates<br/>editor metadata (Photoshop, Canva…)"]
    V --> F["🧪 ML forensics (optional)<br/>ELA · copy-move · CNN"]
    F --> O["🔤 OCR & identity<br/>Tesseract text + confidence<br/>document-type markers · name match"]
    O --> S{"Type-specific rules"}
    S -->|Government ID| G["ID number · DOB · expiry<br/>+ official registry lookup"]
    S -->|Address proof| A["Issued within 3 months"]
    S -->|Salary slip| P["Monthly pay × 12 vs. declared income"]
    S -->|Bank statement| B["Transactions detected"]
    S -->|Employment letter| E["Employer matches profile"]
    G & A & P & B & E --> R["Risk score 0–100<br/>Low · Medium · High + verdict<br/>itemised pass / warn / fail"]
    R --> Q["Application risk recomputed<br/>→ admin review queue"]

    classDef ml fill:#DCEAF5,stroke:#3A6EA5,color:#13293D;
    classDef out fill:#DAF0DD,stroke:#2E7D4F,color:#15371F;
    class F,G ml;
    class R,Q out;
```

The **official-registry check is the authoritative genuine-vs-fraud signal**; the ML model is a
supporting, warn-only signal so a model miss never flips a genuine document to fraud.
Deep dive with scoring tables: [docs/DOCUMENT_VERIFICATION.md](docs/DOCUMENT_VERIFICATION.md).

### 4 · AI support assistant (multi-agent + RAG)

```mermaid
flowchart TD
    T["🎫 Ticket thread + linked application<br/>status · risk flags · missing documents"] --> M["PII masking<br/>ID numbers and long digit runs redacted"]
    M --> A1["1 · Triage agent (NLP)<br/>intent · entities · sentiment · urgency · search query"]
    A1 --> R["2 · Retrieval (RAG)<br/>TF-IDF over the bank policy knowledge base<br/>top 3 within 60% of the best match"]
    A1 & R --> A2["3 · Drafting agent<br/>summary + reply grounded only in policy & context<br/>unknowns deferred to the team · no placeholders"]
    A1 & R --> A3["4 · Next-best-action agent<br/>2–4 concrete steps for the support agent"]
    A2 & A3 --> P["Admin panel<br/>summary · sentiment · reply · actions · sources"]
    P --> H["👩‍💼 Agent edits · sends<br/>sets Awaiting customer / Resolved"]

    classDef agent fill:#E7DBF0,stroke:#6B4C8A,color:#2E1A42;
    classDef rag fill:#DAF0DD,stroke:#2E7D4F,color:#15371F;
    class A1,A2,A3 agent;
    class R rag;
```

The assistant only **suggests** — a human always reviews and sends. Rate-limited LLM calls are
retried once; any failure falls back to the offline mock. Deep dive:
[docs/AI_ASSISTANT.md](docs/AI_ASSISTANT.md).

### 5 · Support ticket lifecycle

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Open: Customer raises a ticket (optionally linked to an application)
    Open --> PendingCustomer: Agent replies
    PendingCustomer --> Open: Customer replies
    Open --> Resolved: Agent resolves
    PendingCustomer --> Resolved: Agent resolves
    Resolved --> Closed
    Open --> Closed
```

---

## Screenshots

> Personal identifiers (Aadhaar number, phone, street address) are masked.

### Customer onboarding

| | |
|:---:|:---:|
| <img src="docs/screenshots/02-login-filled.png" alt="Sign in" /> | <img src="docs/screenshots/03-dashboard-1.png" alt="Dashboard" /> |
| Sign in | Customer dashboard |
| <img src="docs/screenshots/05-profile-edit-1.png" alt="KYC profile" /> | <img src="docs/screenshots/07-products-1.png" alt="Products" /> |
| KYC profile (ID & contact details masked) | Product catalogue |
| <img src="docs/screenshots/08-apply-personal-loan-2.png" alt="Apply" /> | <img src="docs/screenshots/09-application-created-1.png" alt="Application created" /> |
| Dynamic Personal Loan form | Application created — 5 documents required |

### Automated document verification

| | |
|:---:|:---:|
| <img src="docs/screenshots/11-all-documents-uploaded-3.png" alt="Documents uploaded" /> | <img src="docs/screenshots/15-notifications.png" alt="Notifications" /> |
| All documents in → auto-moved to *Under review* | In-app notifications |
| <img src="docs/screenshots/12-aadhaar-verification-details.png" alt="Aadhaar report" /> | <img src="docs/screenshots/13-salary-slip-verification-details.png" alt="Salary slip report" /> |
| Aadhaar: ID / DOB match, registry & expiry warnings | Salary slip: income consistent with the profile |

### Admin review

| | |
|:---:|:---:|
| <img src="docs/screenshots/20-admin-login.png" alt="Staff portal" /> | <img src="docs/screenshots/21-admin-review-queue.png" alt="Review queue" /> |
| Separate staff portal | Review queue with live stats, status & risk filters |

### Support tickets & AI assistant

| | |
|:---:|:---:|
| <img src="docs/screenshots/17-raise-ticket-form.png" alt="Raise ticket" /> | <img src="docs/screenshots/18-ticket-submitted.png" alt="Ticket submitted" /> |
| Customer raises a ticket linked to the loan | Ticket listed as *Open* |
| <img src="docs/screenshots/19-customer-ticket-view.png" alt="Customer ticket view" /> | <img src="docs/screenshots/23-admin-ticket-before-ai.png" alt="Agent view" /> |
| Customer's conversation view | Agent's view — one click to *Analyze with AI* |
| <img src="docs/screenshots/24-ai-analysis-1-summary-sentiment.png" alt="AI summary" /> | <img src="docs/screenshots/24-ai-analysis-2-suggested-reply.png" alt="AI reply" /> |
| Pipeline · sentiment · urgency · intent · entities · summary | Policy-grounded suggested reply |
| <img src="docs/screenshots/24-ai-analysis-3-next-best-actions.png" alt="Next-best actions" /> | <img src="docs/screenshots/25-reply-in-editor.png" alt="Reply in editor" /> |
| Next-best actions + RAG sources | Agent reviews the reply and sets the status |
| <img src="docs/screenshots/26-admin-replied-awaiting-customer.png" alt="Agent replied" /> | <img src="docs/screenshots/27-customer-ticket-awaiting-reply.png" alt="Awaiting customer" /> |
| Reply sent — *Awaiting customer* | Customer sees the update |
| <img src="docs/screenshots/29-customer-follow-up.png" alt="Customer follow-up" /> | <img src="docs/screenshots/47-approval-email.png" alt="Approval email" /> |
| Customer follows up in the thread | ✉️ Approval email with the reviewer's note |

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19 + Vite, React Router, Axios |
| Backend | ASP.NET Core 10 Web API (C#) |
| Database | MongoDB (official .NET driver) |
| Auth | ASP.NET Core Identity on MongoDB, JWT, roles, email OTP, optional Google sign-in |
| OCR | Tesseract 5 (CLI) + `pdftoppm` for PDFs |
| Forensics | Python · FastAPI · PyTorch CNN · ELA + copy-move |
| AI | Groq (OpenAI-compatible) LLM · TF-IDF RAG over a policy knowledge base · offline mock |
| Email | SMTP (Gmail app password) via MailKit |
| Storage | Local private file store (swappable for S3 / Azure Blob) |

---

## Getting started

**Prerequisites:** .NET 10 SDK · Node.js 20+ · MongoDB on `localhost:27017` · Tesseract
(`brew install tesseract`) · Python 3.11+ (only for the forensics service).

```bash
# 1. Backend  → http://localhost:5105   (seeds 6 products, the admin, registry & knowledge base)
cd backend && dotnet run --launch-profile http

# 2. Frontend → http://localhost:5173
cd frontend && npm install && npm run dev

# 3. Forensics service (optional) → http://localhost:8000
cd ml-service && python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/uvicorn app:app --port 8000      # model.pt is trained once with train.py
```

| Role | Where | Credentials |
|---|---|---|
| Admin | `/admin/login` | the `Admin` values in `appsettings.Development.json` |
| Customer | `/login` | register your own (email OTP) |

**Testing uploads:** for a fully green Government ID check, use an ID number present in the
seeded registry (`DbSeeder`). [`sample-documents/generate.py`](sample-documents/generate.py)
produces a matching set of realistic specimen documents (ID, bill, payslip, bank statement,
employment letter) for the seeded test identity.

---

## Configuration

Secrets live in `backend/appsettings.Development.json` (gitignored); keep `appsettings.json` blank.

| Setting | Purpose | Without it |
|---|---|---|
| `Admin: { Email, Password }` | The single staff account, seeded on startup (can't self-register or use Google) | No admin is created |
| `Smtp: { Host, Port, User, Password, FromEmail }` | OTP and approval emails (Gmail → *App passwords*) | OTP is shown on screen in dev |
| `Ai: { Provider, BaseUrl, ApiKey, Model }` | LLM for the support assistant (e.g. Groq `openai/gpt-oss-120b`) | Deterministic offline mock |
| `Registry: { Provider, BaseUrl, ApiKey, ApiSecret }` | Real ID registry (DigiLocker / KYC aggregator such as Setu, Signzy) | Seeded local `mock` registry |
| `Google: { ClientId }` | "Continue with Google" | Button hidden |
| `Ocr: { TesseractPath, PdfToPpmPath }` | OCR binaries | — |

---

## Project structure

```
backend/
  Controllers/   Auth · Profile · Products · Applications · Documents · Tickets · Notifications · Admin
  Services/      DocumentAnalyzer · OcrEngine · ForensicsClient · IdentityVerifier · FileValidator ·
                 FileStorage · ApplicationService · AiAssistant · KnowledgeRetriever ·
                 EmailService · NotificationService · TokenService
  Models/ Data/  Mongo models · MongoDbContext · DbSeeder (products, admin, registry, knowledge base)
frontend/src/
  pages/         Login · Register · Dashboard · Profile · Products · Apply · Applications ·
                 ApplicationDetail · Tickets · TicketDetail · Notifications · admin/*
  components/    Layout · OtpVerify · GoogleButton · ui
ml-service/      FastAPI forensics service · CNN training scripts
docs/            DOCUMENT_VERIFICATION.md · AI_ASSISTANT.md · screenshots/
```

## Production notes

- Storage, OCR, registry, email and the LLM all sit behind interfaces — swap in S3 / Azure Blob,
  Textract / Azure Document Intelligence, a licensed KYC provider, SES, or another model
  without touching the controllers.
- Move secrets (JWT key, SMTP, API keys) to a secret store; keep the human-in-the-loop review
  and audit log as compliance controls.

