# Hi there 👋

I'm **Gurpreet Singh**, a **Full-Stack Engineer** at **smartData Enterprises Inc**. I build production healthcare SaaS platforms with AI in the loop: voice agents that take real calls, LLM-drafted clinical assessments that a person signs off, and billing engines that must get every dollar right.

My current work is **Continuity Care**, a multi-tenant **NDIS & Aged Care (Support at Home) platform for Australian care providers**. It covers the whole client journey: AI call intake, budgets, service agreements, clinical assessments, care plans, rostering, claims, invoicing and payroll.

---

### 🤖 AI Features I Work On

* **AI Voice Agent (inbound calls):** an AI agent on Telnyx answers inbound calls and works out why the person is calling. It hands the call to specialised sub-agents (intent detection → lead creation → shift and provider actions) and creates the lead from the conversation.
  * Each call ends in one of **12 classified outcomes**. Leads are auto-assigned to the right intake officer, and escalated calls open callback tasks.
  * Workers can cancel shifts by voice, with a reason and an SMS confirmation.
* **MCP Server for the Voice Agent:** a Model Context Protocol server exposing **28 tools** over the platform's existing APIs, with per-call binding and token-secured tool endpoints.
* **Live Call Dashboard & Human Takeover:** live call status and transcripts over Socket.IO. An admin can take over an AI call from the browser over WebRTC. The full three-way transcript (AI, caller and admin) is saved line by line.
* **AI-Prefilled Clinical Assessments:** an LLM reads a client's records (earlier assessments, uploaded documents, shift notes and progress notes) and drafts answers across **28 standard assessment tools**.
  * Every answer comes with a source quote and its reasoning.
  * When sources disagree, the newest wins; same-day disagreements are flagged as conflicts.
  * The AI runs in the background with live progress and notifications.
* **Human-in-the-Loop Safety Gate:** AI answers stay in **"AI Draft"** until a person accepts or edits each one. Unconfirmed AI answers can never feed the clinical risk engine. An **AI acceptance report** measures how often staff accept the AI's answers for each assessment tool.
* **Rules-Based Risk → Needs → Care Plan:** assessment answers and ICD diagnosis codes trigger risks from a master library. The risks link to a needs and goals master list (SNOMED / FHIR / ICF coded) that drives the care plan. A Registered Nurse approves each clinical item.
* **AI Prescription Safety Checks:** LLM checks on prescriptions before signing. If the medication list changes, the earlier check is invalidated, and the server blocks signing until the check has been redone.
* **Document AI:** AWS Textract reads uploaded documents and prefills the Add Lead and Add Staff forms. AWS Transcribe and Comprehend handle call transcription and text analysis.
* **Agentic Development Workflow:** I build day to day with AI coding agents (Claude Code), backed by a code knowledge graph of the frontend and backend repos. It answers "what depends on what" and "how does this screen connect to that service" before any change.

---

### 🏥 Healthcare & Domain Work

| Area | What I Built |
| :--- | :--- |
| **NDIS Billing** | Claims and invoices routed by management type (NDIA / Plan / Self Managed); agreed-price billing rules; double-invoice protection |
| **Aged Care (Support at Home)** | Quarterly funding budgets, co-contribution rates, total-funds limits, service units, Schedule of Support (HTML / DOCX / PDF) |
| **Service Agreements** | Versioned budgets, online signing, funding-source locks, plan windows, Schedule of Support approval flow |
| **Rostering** | Individual and SIL / facility rosters, support ratios (1:1–1:4), staffing plans, shift pricing estimates |
| **Payroll & Payments** | Xero payroll timesheets (shifts + appointments), Stripe card setup |
| **Clinical & Compliance** | Assessments, care plans with nurse approval, incident management, risk register |

---

### ☁️ AWS, CI/CD & DevOps

* **CI/CD with GitHub Actions:** separate staging and production pipelines for the backend and frontend.
  * **Backend:** each push builds all **7 microservice Docker images** in parallel (matrix build with Docker Buildx) and pushes them to the **GitHub Container Registry**. The deploy step then rolls them out to **AWS EC2**.
  * **Frontend:** type check → Vite production build → **secret-leak scan of the bundle** → upload to S3 → deploy to EC2.
* **Keyless AWS deploys:** GitHub Actions signs in to AWS with **OIDC** and assumes a separate deploy role for each environment, so no long-lived AWS keys are stored in CI. Deploy packages are staged in **S3** and installed on EC2 with **AWS Systems Manager (SSM) Run Command**, so the servers need no SSH access.
* **Automated testing in the pipeline:** **Playwright** smoke and regression suites run against staging after deploy. They wait for health checks, upload the test reports and post results to **Slack**. Unit tests use Jest and Vitest, and **SonarQube** checks code quality.
* **AWS services in the product:**
  * **S3:** client documents, care plan PDFs, photos and expense receipts, served through **short-lived pre-signed URLs**
  * **RDS PostgreSQL** as the main database
  * **Secrets Manager:** runtime configuration and database credentials
  * **SES:** transactional email
  * **Textract:** reading uploaded documents
  * **Transcribe:** call and meeting transcription
  * **Comprehend:** text analysis
  * Hosted in the **Sydney region (ap-southeast-2)**, so Australian client data stays in Australia
* **Containers & runtime:** Docker and Docker Compose, with multi-stage images on Node.js Alpine, and Nginx as a reverse proxy in front of the API gateway. Redis and BullMQ run background jobs, Sentry tracks errors, and each environment has its own `.env` configuration.

---

### 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js, TypeScript, Express microservices, API Gateway |
| **Database & Queues** | PostgreSQL (AWS RDS), Prisma ORM, Redis, BullMQ |
| **Frontend** | React 18, TypeScript, Vite, Redux Toolkit / RTK Query, React Query, Tailwind CSS |
| **AI / ML** | OpenAI LLMs, Model Context Protocol (MCP), AI voice agents, AWS Textract / Transcribe / Comprehend |
| **Real-time & Voice** | Telnyx (Voice, SMS, WebRTC, AI Assistant), Socket.IO |
| **Integrations** | Xero, Stripe, Google Maps |
| **Healthcare Standards** | ICD-10, SNOMED CT, FHIR, NDIS Price Guide, Support at Home classifications |
| **Cloud (AWS)** | EC2, S3 (pre-signed URLs), RDS PostgreSQL, Secrets Manager, SES, SSM, IAM / OIDC, Textract, Transcribe, Comprehend |
| **CI/CD & DevOps** | GitHub Actions, Docker, Docker Compose, GitHub Container Registry, Nginx, Sentry |
| **Testing & Quality** | Jest, Vitest, Playwright (E2E smoke + regression), SonarQube |

---

### 💬 Ask Me About

* Building **AI voice agents** that hand off to people safely
* **Human-in-the-loop AI** for clinical data: evidence, review gates and acceptance metrics
* **MCP servers** that expose existing business APIs to LLM agents
* **Healthcare billing** correctness (NDIS & Aged Care)
* Background job pipelines with **BullMQ** (retries, reconcile queues, sweepers)
* **Keyless AWS deployments** from GitHub Actions (OIDC + S3 + SSM) for Dockerised microservices

---

📫 **Connect with me:** [LinkedIn](https://www.linkedin.com/in/gurpreet-singh-22b955bb) | [Email](mailto:gurpreetsingh@smartdatainc.net)
