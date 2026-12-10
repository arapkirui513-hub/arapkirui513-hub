# Kevin Kirui

**Healthcare AI Product Systems Specialist building workflow-first AI, analytics, and data systems for clinical operations.**

I build backend systems, data pipelines and AI workflows for healthcare operations, mostly around biomedical equipment and clinical workflow data. Each system below lists what I measured, where it runs, what it cannot do, and where a person stays in charge of the decision.

**How to read the labels**

| Label | Meaning |
|---|---|
| Live demo | Publicly deployed and reachable now |
| Locally verified | Tests or evaluation run on my machine, with dates in the repo |
| Runs locally | Runs on my machine, without automated tests yet |
| Synthetic data | Generated or placeholder records, no real patients or hospital data |
| Public data | Published open datasets |

None of these systems is used in a hospital, and none makes clinical decisions.

---

## Systems, ranked by strength of evidence

### 1. Kenya Health Facilities Dashboard

`Live demo` `Public data`

A county-level planning dashboard that combines Kenyan health facility records, 2019 census population and KDHS 2022 indicators into access, need and gap indices.

![Kenya Health Facilities Dashboard overview](https://raw.githubusercontent.com/arapkirui513-hub/kenya-health-dashboard/main/screenshots/dashboard-overview.png)

```mermaid
flowchart LR
    D[Public data files] --> L[pandas loader and indices]
    L --> S[Static JSON snapshot]
    S --> UI[React dashboard on Vercel]
    L --> API[FastAPI on Render]
    API -->|facility search, CSV export| UI
```

- **Measured:** mobile PageSpeed rose from 56 to 95 after code splitting cut the dashboard bundle from about 435 kB to 48 kB. Serving aggregates from a static snapshot removed the 30 to 60 second backend wake-up from every page except facility search. 12 backend tests pass (10 Dec 2026).
- **Limits:** the indices use documented, hand-chosen weights and have not been checked against health outcomes. The data is a fixed snapshot, and the free-tier API still cold-starts for search and export.
- **Human review:** the indices rank counties for a planner to examine. They do not decide where services go.
- [Live dashboard](https://kenya-health-dashboard.vercel.app/) · [Repository](https://github.com/arapkirui513-hub/kenya-health-dashboard) · [Case study](https://kevin-kirui.vercel.app/work/kenya-health-dashboard)

### 2. AI Image Understanding & Content Matching

`Locally verified` `Public data`

Matches equipment images to healthcare content using vision metadata, embeddings and cosine retrieval, then runs a separate mismatch guard before suggesting an image. Built during my FlyRank internship.

- **Measured:** across 12 posts and 120 candidates, retrieval reached 60% Precision@10 and the guard raised accepted-suggestion precision to 66.67%. 89 of 89 tests passed (22 Sep 2026).
- **Limits:** patient monitors scored only 20% Precision@10 and 28.57% guarded precision. The corpus is 43 images in four categories, and recall is not measured.
- **Human review:** accepted suggestions are recommendations that a person approves or rejects through review endpoints. This is content matching, not clinical AI.
- [Repository](https://github.com/arapkirui513-hub/flyrank-capstone-image-relevance) · [Case study](https://kevin-kirui.vercel.app/work/ai-image-content-matching)

### 3. Maintenance Triage

`Locally verified` `Synthetic data`

A bounded LLM endpoint that routes messy biomedical equipment maintenance reports into a fixed schema, with input and output validation, one repair attempt, timeouts, a workflow deadline and a kill switch.

- **Measured:** 8 of 8 evaluation cases routed to the correct team in a single run (27 Aug 2026). 15 of 15 retry and cancellation tests pass (10 Dec 2026). A [companion evaluation](https://github.com/arapkirui513-hub/biomedical-maintenance-triage) records three diagnosed runs of an agent on 14 synthetic reports.
- **Limits:** eight cases show the routing contract works and do not estimate real-world accuracy. The free model router can vary between runs.
- **Human review:** urgency covers equipment and workflow impact only. Below 0.5 confidence the report goes to biomedical engineering for a person to assess.
- [Repository](https://github.com/arapkirui513-hub/maintenance-triage) · [Case study](https://kevin-kirui.vercel.app/work/maintenance-triage)

### 4. Clinical Workflow Signal Audit

`Locally verified` `Synthetic data`

Measures how long ICU warning signals take to reach someone who acts on them, checks escalation targets, flags data quality gaps, and represents events as FHIR R4 resources.

- **Measured:** across 500 simulated events, median signal-to-action time was 36.0 minutes. Of 282 events with a response target, 101 met it (35.8%). 51 tests pass (10 Dec 2026), and every number regenerates from the repository.
- **Limits:** all data is synthetic and the system has never run in a hospital. The results show the measurement works and say nothing about real ICU performance.
- **Human review:** the output is an audit view for clinical and operations staff. It does not diagnose or trigger clinical action.
- [Repository](https://github.com/arapkirui513-hub/clinical-workflow-signal-audit) · [Case study](https://kevin-kirui.vercel.app/work/clinical-workflow-signal-audit)

### 5. Healthcare Report Job Queue

`Locally verified` `Synthetic data`

Runs biomedical maintenance PDF report generation as durable background jobs with FastAPI and Inngest, adding retries, failure handling, idempotency and a concurrency limit to my earlier [synchronous report generator](https://github.com/arapkirui513-hub/biomedical-report-generator).

- **Measured:** `POST /reports` returned 202 Accepted in about 2 seconds while the PDF finished in the background. Five concurrent requests were all accepted, and a duplicate event did not start a second build. Verified with the Inngest Dev Server.
- **Limits:** report state lives in memory, so a restart clears it. The renderer needs Google Chrome installed, and the data is 200 synthetic records.
- **Human review:** reports summarise equipment maintenance for engineers to read. The system takes no action on the equipment.
- [Repository](https://github.com/arapkirui513-hub/healthcare-report-job-queue) · [Case study](https://kevin-kirui.vercel.app/work/maintenance-reporting-pipeline)

### 6. NairobiSignal

`Runs locally` `Public data`

Pulls Kenyan tech and business news from RSS feeds, scores each article with keyword weights for capital, policy and strategy signals, and shows the results in a Next.js dashboard over a FastAPI API.

- **Measured:** 128 articles scored by 2 March 2026, reported from the project database.
- **Limits:** no public deployment and no automated tests yet. Keyword scoring is brittle, and its precision has not been measured.
- **Human review:** scores rank headlines for a person to read. They do not judge accuracy or importance.
- [Repository](https://github.com/arapkirui513-hub/nairobi-signal)

---

## Internship

### FlyRank AI

**Backend AI Engineering · July 1 to September 20, 2026**

**AI Fluency · July 1 to September 21, 2026**

Built and evaluated backend AI systems using computer vision, structured LLM output, background jobs and APIs. The image matching engine (system 2) was my capstone.

---

## Engineering Handbook

The handbook behind my portfolio site records architecture decisions, engineering principles, release history and a working journal, so changes rest on written evidence.

[Explore the Engineering Handbook →](https://github.com/arapkirui513-hub/kevin-kirui/blob/main/docs/README.md)

---

## Technology

**Backend & APIs:** Python · Node.js · FastAPI · Express · PostgreSQL · SQLite

**AI & Data:** LLM workflows · Computer vision · Embeddings · Pandas · NumPy · Scikit-learn · PyTorch · FHIR R4

**Frontend & Deployment:** Next.js · React · TypeScript · Tailwind CSS · Vercel · Render

**Workflow & Infrastructure:** Inngest · Docker · Supabase · Playwright · GitHub

---

## Contact

- **Email:** [arapkirui513@gmail.com](mailto:arapkirui513@gmail.com)
- **LinkedIn:** [Kevin Kirui](https://www.linkedin.com/in/kevin-kirui-ba9593275/)
- **Portfolio:** [kevin-kirui.vercel.app](https://kevin-kirui.vercel.app)
