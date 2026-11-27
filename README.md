# FounderSync — AI-Powered Startup Decision-Alignment Platform

## Product Overview

**FounderSync** is an AI-powered startup decision-alignment platform built for early-stage founders.

Founders frequently consult separate AI tools for engineering, finance, marketing, and product advice—receiving conflicting recommendations without a structured way to reconcile them against real startup constraints. FounderSync solves this by orchestrating **four specialized AI strategists** in parallel, detecting **cross-functional conflicts and genuine agreements**, and synthesizing a **Unified Decision Brief** with a phased action plan. The founder always retains final authority to **Accept**, **Modify**, or **Reject** recommendations, with every session archived in a persistent **Decision Ledger**.

---

## Features

- **Startup Brain (Workspace Management):** Create, edit, select, and delete startup workspaces with hard constraints (budget in INR, team size, timeline in months, stage, target audience, and current goal). Includes an idempotently seeded **EcoCart** demo workspace.
- **Four AI Strategists (Parallel Council):** Independent role-specific evaluations from **CTO**, **CFO**, **CMO**, and **Product Strategist**, validated against a strict Zod JSON schema.
- **Hybrid Conflict Detection:** Combines deterministic constraint rules (budget overruns, CFO cap tensions, timeline overruns, confidence divergence) with AI-assisted strategic contradiction analysis across 7 categories (`BUDGET`, `TIMELINE`, `PRODUCT_SCOPE`, `TECHNICAL_STRATEGY`, `GROWTH_STRATEGY`, `RISK`, `DEPENDENCY`).
- **Agreement Detection:** Evidence-based identification of multi-agent consensus without manufacturing false agreement.
- **Strategic Synthesis Engine:** Reconciles agent outputs, conflicts, and constraints into a **Unified Decision Brief** (executive summary, recommended decision, rationale, conflict resolutions, ranked priorities, trade-offs, major risks, phased action plan, confidence assessment, and copy-to-clipboard).
- **Founder Decision Control:** Accept, Modify & Accept (preserving original AI recommendation separately), or Reject (with required rationale) using two-step confirmation and deliberate revision support.
- **Decision Ledger:** Persistent, startup-isolated historical archive with aggregation stats, search, decision/consultation filters, pagination, and immutable `startupSnapshot` preservation.

---

## Tech Stack

- **Frontend:** React 18, Vite, Tailwind CSS, React Router v6, Axios, Lucide React, Poppins typography
- **Backend:** Node.js, Express, Zod (structured output validation)
- **Database:** MongoDB with Mongoose (plus optional `mongodb-memory-server` development fallback)
- **AI Provider Layer:** Modular `BaseAIProvider` abstraction with `GeminiProvider` (`@google/genai`) and `DemoProvider` automatic fallback

---

## Project Structure

```
FounderSync/
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── layout/         # AppLayout, Header (API/DB health), Sidebar
│   │   │   ├── session/        # AgentResponseCard, ConflictMatrixSection, DecisionBriefSection, FounderDecisionSection
│   │   │   ├── ui/             # StatusBadge, ConfirmModal
│   │   │   └── workspace/      # StartupCard, StartupDetailPanel, StartupFormModal
│   │   ├── context/            # WorkspaceContext (shared active startup state)
│   │   ├── pages/              # DashboardPage, WorkspacePage, DecisionSessionPage, DecisionLedgerPage
│   │   ├── services/           # Centralized Axios client & API modules
│   │   └── utils/              # INR currency & date formatters
│   ├── .env.example
│   └── package.json
├── server/
│   ├── src/
│   │   ├── config/             # MongoDB connection & storageMode tracking
│   │   ├── controllers/        # Startup, Consultation, Decision & Ledger controllers
│   │   ├── middleware/         # Centralized error & 404 handlers
│   │   ├── models/             # Startup & DecisionSession Mongoose schemas
│   │   ├── routes/             # health, startups, decisions, ledger routes
│   │   ├── seeds/              # Idempotent EcoCart demo seed
│   │   └── services/
│   │       ├── ai/             # BaseAIProvider, providerFactory, GeminiProvider, DemoProvider
│   │       ├── agents/         # CTO, CFO, CMO, Product prompts, schema & parallel orchestrator
│   │       ├── conflictDetection/ # Deterministic rules, AI prompt, deduplicator, schema
│   │       └── synthesis/      # Unified Decision Brief prompt, schema & synthesizer
│   ├── tests/                  # Node test suites (Phases 2–5)
│   ├── .env.example
│   └── package.json
├── package.json                # Root helper scripts
└── README.md
```

---

## Prerequisites

- **Node.js:** `v18+` (`v22.20.0` verified)
- **npm:** `v9+` (`11.13.0` verified)
- **MongoDB:** Local MongoDB daemon (`127.0.0.1:27017`) or MongoDB Atlas URI

---

## Installation

### 1. Install Dependencies
From the root directory:
```bash
npm run install:all
```
Or independently:
```bash
npm install --prefix server
npm install --prefix client
```

### 2. Seed EcoCart Demo Startup (Optional — also auto-seeds on server boot)
```bash
npm run seed --prefix server
```

---

## Environment Configuration

### Backend (`server/.env`)
Copy `server/.env.example` to `server/.env`:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/foundersync
ALLOW_MEMORY_DB_FALLBACK=true
CORS_ORIGIN=http://localhost:5173

# AI Provider Configuration (Backend Only — Never expose to frontend)
# Leave GEMINI_API_KEY empty to run in automatic DEMO MODE
AI_PROVIDER=auto
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.5-flash
AI_REQUEST_TIMEOUT_MS=25000
```

### Frontend (`client/.env`)
Copy `client/.env.example` to `client/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

---

## Running Locally

Open two terminals from the repository root:

```bash
# Terminal 1: Start Backend API (http://localhost:5000)
npm run server

# Terminal 2: Start Frontend App (http://localhost:5173)
npm run client
```

To build the frontend production bundle:
```bash
npm run build:client
```

---

## Demo Mode vs. Live AI Configuration

### Demo Mode
When `GEMINI_API_KEY` is empty (or `AI_PROVIDER=demo`), `providerFactory.js` automatically selects `DemoProvider`.
- Generates structured, context-aware analyses, conflict detection, and synthesis for **EcoCart** and general startup profiles.
- Clearly labels all API responses (`isDemoMode: true`, `providerMode: "demo"`) and displays a **DEMO MODE** banner in the UI so demo outputs are never misrepresented as live AI.

### Live AI Configuration (Google Gemini)
1. Obtain a Gemini API key from Google AI Studio.
2. Set `GEMINI_API_KEY=your_key_here` and `AI_PROVIDER=auto` in `server/.env`.
3. Restart the backend server. Keys remain strictly on the backend and are redacted from error logs.

---

## API Documentation

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Server, API, and MongoDB status (`storageMode`: `persistent` \| `ephemeral-memory` \| `none`) |
| `GET` | `/api/startups` | List all startup workspaces |
| `GET` | `/api/startups/:id` | Get single startup workspace |
| `POST` | `/api/startups` | Create a startup workspace |
| `PUT` | `/api/startups/:id` | Update a startup workspace |
| `DELETE` | `/api/startups/:id` | Delete a startup and its sessions |
| `POST` | `/api/startups/seed-demo` | Idempotently ensure EcoCart demo workspace exists |
| `POST` | `/api/startups/:startupId/consult` | Run 4-agent consultation + conflict detection + synthesis and persist `DecisionSession` |
| `POST` | `/api/decisions/:sessionId/decision` | Record initial founder decision (`accepted` \| `modified` \| `rejected`) |
| `PUT` | `/api/decisions/:sessionId/decision` | Deliberately revise an existing founder decision |
| `GET` | `/api/startups/:startupId/ledger` | Paginated, filterable Decision Ledger + aggregate stats |
| `GET` | `/api/ledger/:sessionId` | Full historical `DecisionSession` detail including `startupSnapshot` |

---

## Tests

Run the full backend automated test suite (Node built-in test runner):

```bash
npm test --prefix server
```

Run the frontend production build verification:

```bash
npm run build --prefix client
```

---

## Architecture

1. **Client (`client/`):** React SPA with `WorkspaceContext` for active startup selection, centralized Axios error-handling (`api.js`), and modular feature components.
2. **Backend (`server/`):** Layered Express architecture (`routes -> controllers -> services -> models`).
3. **Consultation Pipeline:**
   - Executes CTO, CFO, CMO, and Product prompts in parallel via `Promise.allSettled`.
   - Persists strategist outputs + `startupSnapshot` immediately so partial results are never lost.
   - Runs hybrid deterministic + AI conflict detection and deduplicates findings.
   - Runs Strategic Synthesis to produce a Zod-validated Unified Decision Brief.
4. **Persistence:** All sessions, decisions, and snapshots are stored in MongoDB (`DecisionSession` and `Startup` collections).

---

## EcoCart Demo Walkthrough

1. Open `http://localhost:5173` and verify the top-right **API** and **DB** indicators are green.
2. Navigate to **Startup Workspace** and confirm **EcoCart** is active (`Idea / Pre-MVP`, `₹2,00,000`, `2 people`, `3 months`).
3. Navigate to **Decision Session**, ensure **EcoCart** is selected, and click **Use EcoCart Demo Question** (or enter your own).
4. Click **Consult AI Council** to generate the 4 strategist analyses, Conflict Matrix, Agreements, Unified Decision Brief, and 3-phase Action Plan.
5. Under **Final Strategic Decision**, test **Accept Recommendation** (or **Modify & Accept** / **Reject Recommendation**), add notes, and confirm.
6. Navigate to **Decision Ledger**, observe updated overview stats, search/filter entries, and click **Inspect Full Session** to verify the preserved `startupSnapshot`, strategist outputs, conflicts, brief, and founder decision.

---

## Deployment Readiness & Known Limitations

- **Deployment:** Frontend builds to static assets (`client/dist`) via `npm run build --prefix client`. Backend runs via `npm start --prefix server` (`node src/index.js`), supports comma-separated `CORS_ORIGIN`, and connects to any MongoDB Atlas `MONGODB_URI`.
- **Known Limitations:**
  - Single-user MVP scope (no authentication or multi-user RBAC).
  - Live Google Gemini network calls require setting `GEMINI_API_KEY` in `server/.env`; without it, the app runs in clearly labeled Demo Mode.
  - Interactive headless-browser UI click-through tests are not included; automated coverage focuses on backend API/service integration tests and frontend Vite production builds.
