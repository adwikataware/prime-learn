# PrimeLearn 🎓
### AI-Powered Adaptive Learning Platform

> Reimagining tech education as a streaming experience — Seasons, Episodes, and a personal Socratic AI Mentor that adapts to how you think, struggle, and grow.

**Submission for AMD Slingshot Hackathon | Theme: AI in Education & Skilling**

---

## The Problem

- 1.5M+ Indian engineering graduates yearly, yet **55% remain unemployable** (NASSCOM)
- Existing platforms offer one-size-fits-all passive video courses — zero personalization
- Tier 2/3 colleges have **1 professor per 60+ students** — no real-time mentorship
- Students binge-watch content, collect certificates, yet can't build anything real
- High-quality alternatives like Scaler cost ₹3-4L — out of reach for most students

---

## The Solution

PrimeLearn adapts to the learner — not the other way around.

- **5 Adaptive Episode Formats** — Visual Stories, Code Labs, Concept X-Ray, Case Studies, Quick Bytes — AI selects the best format based on concept type and learner cognition
- **Socratic AI Mentor** — detects struggle in real-time via behavioral signals, guides through a 4-level progressive hint system, never just gives answers
- **Bridge Sprints** — BFS prerequisite scanning auto-heals knowledge gaps before failure occurs
- **Leitner Spaced Repetition** — 5-box decay scheduling auto-triggers revisions before forgetting
- **Season Finales** — personalized, weakness-targeted assessments that produce real portfolio projects
- **Built for Bharat** — Hinglish support, university syllabus mapping, placement-aligned paths for Tier 2/3 students

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **AI Compute** | AMD Instinct MI300X + ROCm |
| **LLM Inference** | LLaMA 3 8B + 70B via vLLM on ROCm |
| **AI Video Generation** | Wan2.1 on ROCm |
| **Text-to-Speech** | Coqui TTS on ROCm |
| **Language Detection** | fastText (Hinglish) |
| **RAG** | LlamaIndex |
| **Backend** | FastAPI + Python 3.12 |
| **Database** | PostgreSQL |
| **Object Storage** | MinIO |
| **API Layer** | Nginx |
| **Frontend** | React + Next.js + Tailwind CSS |
| **Visualization** | Recharts + D3.js + Mermaid |
| **Monitoring** | Prometheus + Grafana |

---

## Architecture Overview

```
CLIENT SIDE                    AMD AI STACK
─────────────                  ────────────────────────────────────────
React + Next.js                DATA LAYER
Recharts + D3.js         →     PostgreSQL (Knowledge Graph, Learner State)
                               MinIO (Content Cache, KB Documents)
       ↓
     Nginx                     AI & ML SERVICES
   REST API + Auth       →     AMD Instinct MI300X + ROCm (Central Hub)
       ↓                       LLaMA 3 8B via vLLM — Mentor, Content Gen
     FastAPI                   LLaMA 3 70B via vLLM — Code Review, Evaluation
   All Business Logic          Wan2.1 — AI Video Generation
   BKT, ZPD, BFS,              LlamaIndex — RAG
   Leitner, Struggle           Custom Guardrails — Socratic Enforcement

                               VOICE & NLP
                               Coqui TTS — Voice Narration
                               fastText — Hinglish Detection

                               MONITORING
                               Prometheus + Grafana
```

---

## Key Features

**Struggle Threshold Algorithm (ZPD)**
Maintains every learner in the optimal 30–70% productive challenge zone. Too easy → increases difficulty. Too hard → triggers Socratic intervention.

**Prerequisite Auto-Healing**
AI scans the knowledge graph before each episode using BFS. Detects foundational gaps and auto-generates targeted Bridge Sprints before the learner even notices the gap.

**Leitner Spaced Repetition**
5-box scheduling system models per-concept knowledge decay and auto-schedules Quick Byte revisions at exactly the right moment.

**Socratic Escalation Protocol**
4-level progressive hint system. Level 1 → guiding question. Level 2 → narrowing constraint. Level 3 → partial reveal. Level 4 → full explanation. Builds problem-solving ability before revealing answers.

**Season Finale**
AI-generated, weakness-targeted final assessment. Build / Design / Explain format. AI-evaluated project shareable as a LinkedIn portfolio — proof of real skill over passive certificates.

---

## AMD Integration

| AMD Product | Role in PrimeLearn |
|-------------|-------------------|
| AMD Instinct MI300X | Central GPU compute for all AI inference |
| ROCm Platform | Runs PyTorch, vLLM, Wan2.1, Coqui TTS |
| LLaMA 3 8B via vLLM (ROCm) | Mentor, Content Gen, Bridge Sprints (90%) |
| LLaMA 3 70B via vLLM (ROCm) | Code Review, Season Finale Evaluation (10%) |
| Wan2.1 on ROCm | AI Video Generation for Visual Story episodes |
| Coqui TTS on ROCm | Voice narration for Visual Story episodes |
| AMD EPYC CPUs | FastAPI, PostgreSQL, MinIO, Nginx |
| PyTorch on ROCm | Unified deep learning runtime across the stack |

---

## Team

**Team Name:** Fumble
**Hackathon:** AMD Slingshot 2026
**Theme:** AI in Education & Skilling

---

## Status

> 🚧 This repository is under active development. Code will be updated as the project progresses through hackathon stages.
