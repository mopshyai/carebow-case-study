# CareBow

> AI-powered in-home healthcare coordination platform · GPT-4 · LangChain · Agentic routing

**Built by [Manvendra Kumar](https://manvendrakumar.com) · Founder & Product Lead**

---

## The Problem

2.4 million Americans need in-home care after hospital discharge every year.

The current process: 4–6 phone calls, 2–3 weeks of waiting, and a coordination layer built entirely on spreadsheets and personal relationships. Families in crisis are navigating a system designed for normal times.

**The North Star metric I chose:** Time to Care Action (TCA) — hours from intake form submission to confirmed caregiver placement.

Baseline TCA in the industry: 72–120 hours. Our target: 48 hours.

---

## The Solution

CareBow is an agentic AI platform that owns the coordination layer end-to-end:

1. **Intake** — Patient/family submits needs via structured intake form
2. **Triage** — LangChain agent scores symptom severity, urgency, and care level required
3. **Matching** — GPT-4 matches patient profile to vetted caregiver pool by skill, availability, and proximity
4. **Care Plan Draft** — Agent generates initial care plan proposal
5. **Human Review** — Coordinator reviews AI recommendation, approves or adjusts
6. **Confirmation** — Family receives confirmed caregiver + care plan within 48 hours

---

## Architecture

```
Patient Intake Form
        ↓
[LangChain Sequential Chain]
   Step 1: Symptom Extraction (GPT-4)
        ↓
   Step 2: Severity Scoring (GPT-4 + medical ontology)
        ↓
   Step 3: Care Level Classification (home / urgent / ER)
        ↓
[Caregiver Matching Engine]
   - Vector similarity on skill requirements
   - Availability filter (Supabase)
   - Proximity scoring (geo)
        ↓
[Care Plan Generator] (GPT-4)
        ↓
[HITL Review Queue] — Coordinator approval
        ↓
[Confirmation & Scheduling] → Family notified
```

**Tech stack:**
- LLM: GPT-4 via OpenAI API
- Agent framework: LangChain
- Vector store: Pinecone (caregiver skill embeddings)
- Database: Supabase (caregivers, patients, care plans)
- Frontend: React Native (iOS + Android)
- Backend: Node.js + Express
- Infrastructure: Vercel + Railway

---

## Key Product Decisions

### Decision 1: PR/FAQ Before Wireframes

I wrote the press release and FAQ before a single wireframe was drawn. This forced clarity on:
- Who we're actually serving (the family, not the patient)
- What the one job is (get to confirmed care in 48 hours)
- What "done" looks like from the customer's perspective

### Decision 2: Human-in-the-Loop is Architecture, Not a Safety Net

Every care plan recommendation goes through a human coordinator before confirmation. This wasn't a concession — it was a product decision. The AI handles the volume; the human handles the relationship and edge cases. Families trust the human approval. The AI makes the human fast.

### Decision 3: North Star = Time to Care Action

Every feature was evaluated against one question: does this reduce TCA? Features that didn't move TCA went to the backlog. This kept the team aligned when scope pressure hit.

---

## Metrics

| Metric | Value |
|--------|-------|
| Waitlist at launch | 1,000+ qualified families |
| Median TCA (pilot) | 47 hours |
| Caregiver match accuracy | 82% first-recommendation acceptance |
| Care plans generated | 500+ during pilot |
| HIPAA incidents | 0 |

---

## What I Learned

**On AI product development:**
- Prompt engineering is a product skill, not an engineering one. The PM needs to own the output quality requirements and test against them.
- HITL isn't about distrust of AI. It's about knowing which decisions have irreversible consequences.
- Your North Star metric will tell you which features to kill. Let it.

**On healthcare:**
- HIPAA compliance shapes architecture. Design for it from day one, not as a retrofit.
- Families in crisis don't want to learn a new interface. Every friction point in the intake flow is a family that gives up and calls a placement agency instead.

---

## Status

CareBow is currently in active development with a pilot cohort of families and caregivers in Pittsburgh, PA.

---

*[Manvendra Kumar](https://manvendrakumar.com) — Senior AI Product Manager · Founder*
*Open to Senior PM roles at AI-native companies*
