# SpendLens — Free AI Spend Audit for Startups

> "Find out in 30 seconds if your team is overpaying for AI tools."

SpendLens is a free web app that audits your team's AI tool subscriptions and shows exactly where you're overspending, what to switch, and how much you'll save — instantly, no login required. Built for CTOs, engineering leads, and founders at seed-to-Series B startups who pay for AI tools but have never benchmarked their spend.

---

## 🔗 Live URLs

| | URL |
|---|---|
| **Frontend (Vercel)** | https://tech-vruk-spendlens-assignment.vercel.app |
| **Backend API (Render)** | https://techvruk-spendlens-assignment.onrender.com |
| **Health Check** | https://techvruk-spendlens-assignment.onrender.com/health |

---

## 📸 Screenshots

**1. Landing page — spend input form**
![Landing page with spend input form](https://i.imgur.com/placeholder1.png)

**2. Audit results page — savings hero + per-tool breakdown**
![Audit results showing savings found](https://i.imgur.com/placeholder2.png)

**3. Lead capture modal + TechVruk CTA**
![Lead capture and TechVruk consultation CTA](https://i.imgur.com/placeholder3.png)

> 📹 Screen recording: _Add Loom link here after recording_

---

## ✨ Features

| Feature | Details |
|---|---|
| **Spend Input Form** | 8 AI tools supported — Cursor, GitHub Copilot, Claude, ChatGPT, Anthropic API, OpenAI API, Gemini, Windsurf. Form state persists across page reloads via localStorage |
| **Audit Engine** | 4 rule types: plan fit check, cheaper plan finder, alternative tool suggester, credits opportunity. Pure functions, hardcoded rules — no AI for math |
| **Audit Results Page** | Per-tool breakdown cards, total monthly + annual savings hero, benchmark comparison |
| **AI Summary** | Claude (claude-3-5-haiku) generates a personalized ~100-word summary. Graceful fallback to template if API fails |
| **Lead Capture** | Email gate after value shown (never before). Stored in MongoDB. Transactional email via Brevo. Honeypot + rate limiting for abuse protection |
| **Shareable URL** | Every audit gets a unique public URL. PII stripped from public version. Open Graph + Twitter Card meta tags for clean social previews |

---

## 🚀 Quick Start

### Prerequisites
- Node.js 20+
- MongoDB Atlas account (free tier works)
- Anthropic API key (free credits available)
- Brevo account (free tier — 300 emails/day)

### Install & Run Locally

```bash
# Clone the repo
git clone https://github.com/Shiakh0112/TechVruk-spendlens-Assignment.git
cd TechVruk-spendlens-Assignment/spendlens

# Install all dependencies (root, server, client)
npm run install:all

# Set up environment variables
cp server/.env.example server/.env
# Fill in your keys in server/.env:
# MONGODB_URI, ANTHROPIC_API_KEY, BREVO_API_KEY, CLIENT_URL, IP_SALT
```

**Terminal 1 — Backend:**
```bash
cd server
npm run dev
# Running at http://localhost:5000
```

**Terminal 2 — Frontend:**
```bash
cd client
npm run dev
# Running at http://localhost:5173
```

### Run Tests

```bash
cd server
npm test
```

Expected: 18 tests passing across 4 audit engine rule types.

---

## 🌐 Deploy

### Backend → Render

1. New Web Service on [render.com](https://render.com)
2. Root directory: `server`
3. Build command: `npm install`
4. Start command: `node src/index.js`
5. Environment variables to set:

| Key | Value |
|---|---|
| `MONGODB_URI` | Your MongoDB Atlas connection string |
| `ANTHROPIC_API_KEY` | Your Anthropic API key |
| `BREVO_API_KEY` | Your Brevo API key |
| `CLIENT_URL` | Your Vercel frontend URL |
| `IP_SALT` | Random 32-char hex string |

### Frontend → Vercel

1. Import repo on [vercel.com](https://vercel.com)
2. Root directory: `client`
3. Framework preset: Vite
4. Environment variable:

| Key | Value |
|---|---|
| `VITE_API_URL` | `https://your-render-backend.onrender.com/api` |

---

## 🏗️ Project Structure

```
spendlens/
├── client/                  # React + Vite + Tailwind frontend
│   ├── src/
│   │   ├── components/      # SpendForm, AuditResult, SavingsHero, LeadCapture, ShareButton
│   │   ├── pages/           # HomePage, AuditPage, NotFoundPage
│   │   ├── hooks/           # useLocalStorage
│   │   └── lib/             # api.js, constants.js
│   └── vercel.json          # SPA routing fix
├── server/                  # Express + MongoDB backend
│   ├── src/
│   │   ├── routes/          # audit.js, leads.js, summary.js, og.js
│   │   ├── lib/             # auditEngine.js, pricingData.js, anthropic.js
│   │   ├── models/          # Audit.js, Lead.js
│   │   └── __tests__/       # auditEngine.test.js (18 tests)
│   └── .env.example
├── .github/workflows/ci.yml # Lint + test on every push
├── README.md
├── ARCHITECTURE.md
├── DEVLOG.md
└── ... (all required markdown files)
```

---

## ⚖️ Decisions

1. **MERN stack over Next.js** — Clean separation between audit API and frontend makes the audit engine independently testable without a framework. Next.js adds SSR complexity for what is essentially a REST API + SPA. Justified fully in `ARCHITECTURE.md`.

2. **Plain JavaScript over TypeScript** — Chosen to move faster given the 7-day constraint. The audit engine's pure functions are self-documenting. In production with more time, TypeScript would be the right call — the audit engine's input/output shapes would benefit from typed interfaces.

3. **MongoDB over Supabase/Postgres** — MongoDB's flexible JSON schema maps directly to the audit result structure (nested tool arrays, variable result shapes per tool). No migrations needed as the audit schema evolves. Supabase would require rigid schema design and multiple joins to reconstruct an audit result.

4. **Hardcoded audit rules over AI** — The assignment explicitly says "for the audit math itself, hardcoded rules are correct." A finance person needs to agree with the reasoning. LLM-generated savings numbers would be unpredictable and unverifiable. Rules are transparent, auditable, and run in under 5ms.

5. **Honeypot over hCaptcha for abuse protection** — hCaptcha adds friction for real users and requires a third-party JS load (hurts Lighthouse score). A honeypot field is invisible to humans, catches most bots, and has zero UX cost. Rate limiting (5 lead captures/hour/IP) handles the rest.

---

## 🧪 API Reference

Base URL: `https://techvruk-spendlens-assignment.onrender.com`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/api/audit` | Create new audit |
| `GET` | `/api/audit/:id` | Fetch public audit by ID |
| `POST` | `/api/leads` | Capture lead email |
| `POST` | `/api/summary` | Generate AI summary |
| `GET` | `/api/og/:id` | OG preview for social crawlers |

---

## 🔒 Security

- **CORS** — Only allows requests from whitelisted frontend origins
- **CSRF** — Origin header validation on all state-changing routes
- **Rate limiting** — 10 audits/hour, 5 leads/hour per IP
- **Honeypot** — Hidden field catches bots silently
- **PII separation** — Email stored only in `leads` collection, never in public audit document
- **IP hashing** — SHA-256 hash with salt, raw IP never stored
- **Helmet** — Security headers on all responses

---

Built by Shaikh Ashfaq for TechVruk Web Development Intern Assignment — Round 1.
