# AI Hospital Triage System (`Hospital-agent`)

An AI-powered patient intake and triage agent that classifies incoming patients into the appropriate hospital ward and matches them with an available doctor in real time — combining a **LangGraph + Groq** router with **hard safety-net overrides** so urgent cases are never missed.

<p>
  <a href="https://hospital-agent-rosy.vercel.app">
    <img src="https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/LangGraph-Agent-1C3C3C?style=flat-square" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Groq-Llama%203.3%2070B-F55036?style=flat-square" alt="Groq" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

**Live Site:** [hospital-agent-rosy.vercel.app](https://hospital-agent-rosy.vercel.app)

---

## Overview

Traditional walk-in triage relies on manual assessment, which can be slow and inconsistent under high patient load. This system automates the first step: a patient describes their symptoms in natural language, and the agent:

1. Classifies them into **Emergency**, **Mental Health**, or **General** wards.
2. Runs **hard-coded safety-net keyword checks** *before* the LLM call for emergency/crisis language (e.g., chest pain, suicidal ideation), ensuring a model misclassification can never delay urgent care.
3. Checks real-time doctor availability and assigns the next free specialist in that ward.
4. Surfaces the patient on a live-updating **Doctor Portal** dashboard for the assigned doctor to accept.

---

## Architecture

```text
Patient Intake → Safety-Net Keyword Check → LangGraph Router (Groq Llama 3.3 70B)
                                                     │
                                                     ▼
Doctor Portal (React) ◄── Real-Time Availability ◄── Ward Assignment Node
```

- **Agent Workflow:** Built with [LangGraph](https://github.com/langchain-ai/langgraph) as a state graph (`hospital_agent.py`).
- **LLM:** [Groq](https://groq.com/) (`llama-3.3-70b-versatile`) for symptom classification.
- **Guardrails:** Keyword-based hard overrides applied *prior* to LLM inference.
- **Frontend:** React 19, Vite 8, React Router 7, Recharts, Axios, Lucide icons (`src/`).
- **Persistence:** SQLite (`hospital.db`), doctor roster (`doctors.csv`), and PostgreSQL support for production.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Agent Orchestration | LangGraph |
| LLM Inference | Groq (`llama-3.3-70b-versatile`) |
| Frontend | React 19, Vite 8, React Router 7, Recharts, Axios |
| Data & Persistence | Pandas, CSV (`doctors.csv`), SQLite (`hospital.db`), Postgres |
| Auth | Session / JWT-based login (`jwt-decode`) |
| Deployment | Vercel (`vercel.json`) |

---

## Getting Started

### Prerequisites
- Python 3.9+
- [Node.js](https://nodejs.org/) v18+ (for the web frontend)
- A [Groq API key](https://console.groq.com/)

### 1. Environment Variables

Create a `.env` file (or export in your shell) before running the agent:

```env
GROQ_API_KEY=your_groq_api_key_here
```

### 2. Run the Triage Agent (CLI / Python Backend)

```bash
git clone https://github.com/KuroiAkuma19/Hospital-agent.git
cd Hospital-agent

pip install -r requirements.txt
python hospital_agent.py
```

On startup, the intake prompt asks for patient name, age, and symptoms, then routes them through the triage graph and prints the assigned ward and doctor.

### 3. Run the Web Frontend

```bash
npm install
npm run dev
```

---

## Doctor Portal Demo Accounts

| Ward | Username | Password |
| :--- | :--- | :--- |
| Emergency | `doctor` | `password` |
| ICU | `icu_doc` | `password` |
| General Medicine | `gen_doc` | `password` |
| Pediatrics | `ped_doc` | `password` |

---

## Roadmap

- [ ] Expand ward taxonomy beyond three categories
- [ ] Add patient history and follow-up tracking
- [ ] Analytics dashboard for triage accuracy and wait times
- [ ] HIPAA-aligned data handling review

---

## Team & License

Built by **AlgoNauts** · Licensed under the [MIT License](LICENSE).
