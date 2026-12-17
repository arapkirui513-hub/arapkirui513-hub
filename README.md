# Kevin Kirui

**Healthcare AI Product Systems Specialist.** I build backend systems, data pipelines and AI workflows for biomedical equipment and clinical workflow data.

## Start here

- **Backend and APIs:** [Maintenance Triage](https://github.com/arapkirui513-hub/maintenance-triage) and [Healthcare Report Job Queue](https://github.com/arapkirui513-hub/healthcare-report-job-queue)
- **Health data and analytics:** [Kenya Health Facilities Dashboard](https://kenya-health-dashboard.vercel.app/) and [Clinical Workflow Signal Audit](https://github.com/arapkirui513-hub/clinical-workflow-signal-audit)
- **Applied AI and evaluation:** [AI Image Understanding & Content Matching](https://github.com/arapkirui513-hub/flyrank-capstone-image-relevance) and [Maintenance Triage](https://github.com/arapkirui513-hub/maintenance-triage)
- **How I work:** the [Engineering Handbook](https://github.com/arapkirui513-hub/kevin-kirui/blob/main/docs/README.md) behind my portfolio site

Each system below lists what I measured, where it runs and what it cannot do.

**How to read the labels**

| Label | Meaning |
|---|---|
| Live demo | Publicly deployed and reachable now |
| Locally verified | Tests or evaluation run on my machine, with dates in the repo |
| Runs locally | Runs on my machine, without automated tests yet |
| Synthetic data | Generated or placeholder records, no real patients or hospital data |
| Public data | Published open datasets |

None of these systems is used in a hospital, and none makes clinical decisions.

If a number below doesn't hold up when you check it against the repository, please open an issue on that repository.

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

- **Measured:** mobile PageSpeed rose from 56 to 95 after code splitting cut the dashboard bundle from about 435 kB to 48 kB. Serving aggregates from a static snapshot removed the 30 to 60 second backend wake-up from every page except facility search. 12 backend tests pass (10 Dec 2026), and they run in CI with a frontend lint and build on every push and pull request (passing, 17 Dec 2026).
- **Limits:** the indices use documented, hand-chosen weights and have not been checked against health outcomes. The data is a fixed snapshot, and the free-tier API still cold-starts for search and export.
- **Human review:** the indices rank counties for a planner to examine. They do not decide where services go.
- [Live dashboard](https://kenya-health-dashboard.vercel.app/) · [Repository](https://github.com/arapkirui513-hub/kenya-health-dashboard) · [Case study](https://kevinkirui.engineer/work/kenya-health-dashboard)

### 2. AI Image Understanding & Content Matching

`Locally verified` `Public data`

Matches equipment images to healthcare content using vision metadata, embeddings and cosine retrieval, then runs a separate mismatch guard before suggesting an image. Built during my FlyRank internship.

- **Measured:** across 12 posts and 120 candidates, retrieval reached 60% Precision@10 and the guard raised accepted-suggestion precision to 66.67%. 89 of 89 tests passed (22 Sep 2026).
- **Limits:** patient monitors scored only 20% Precision@10 and 28.57% guarded precision. The corpus is 43 images in four categories, and recall is not measured.
- **Human review:** accepted suggestions are recommendations that a person approves or rejects through review endpoints. This is content matching, not clinical AI.
- [Repository](https://github.com/arapkirui513-hub/flyrank-capstone-image-relevance) · [Case study](https://kevinkirui.engineer/work/ai-image-content-matching)

### 3. Maintenance Triage

`Locally verified` `Synthetic data`

A bounded LLM endpoint that routes messy biomedical equipment maintenance reports into a fixed schema, with input and output validation, one repair attempt, timeouts, a workflow deadline and a kill switch.

- **Measured:** 8 of 8 evaluation cases routed to the correct team in a single run (27 Aug 2026). 15 of 15 retry and cancellation tests pass (10 Dec 2026), and they run in CI on every push and pull request (passing, 17 Dec 2026). A [companion evaluation](https://github.com/arapkirui513-hub/biomedical-maintenance-triage) records three diagnosed runs of an agent on 14 synthetic reports.
- **Limits:** eight cases show the routing contract works and do not estimate real-world accuracy. The free model router can vary between runs.
- **Human review:** urgency covers equipment and workflow impact only. Below 0.5 confidence the report goes to biomedical engineering for a person to assess.
- [Repository](https://github.com/arapkirui513-hub/maintenance-triage) · [Case study](https://kevinkirui.engineer/work/maintenance-triage)

### More systems

The full measurements, limits and human-review notes for these are in each repository and case study.

| # | System | Evidence | Measured | Main limit | Links |
|---|---|---|---|---|---|
| 4 | **Clinical Workflow Signal Audit**<br>Measures how long ICU warning signals take to reach someone who acts on them, using FHIR R4 resources. | `Locally verified` `Synthetic data` | Median signal-to-action time of 36.0 minutes across 500 simulated events. 51 tests pass (10 Dec 2026). | Synthetic data only. It says nothing about real ICU performance. | [Repository](https://github.com/arapkirui513-hub/clinical-workflow-signal-audit) · [Case study](https://kevinkirui.engineer/work/clinical-workflow-signal-audit) |
| 5 | **Healthcare Report Job Queue**<br>Runs biomedical maintenance PDF reports as durable background jobs with FastAPI and Inngest. | `Locally verified` `Synthetic data` | `POST /reports` returned 202 Accepted in about 2 seconds while the PDF built in the background. A duplicate event did not start a second build. 33 unit tests run in CI on every push and pull request (passing, 17 Dec 2026). | Report state lives in memory, so a restart clears it. | [Repository](https://github.com/arapkirui513-hub/healthcare-report-job-queue) · [Case study](https://kevinkirui.engineer/work/maintenance-reporting-pipeline) |
| 6 | **Remote HealthAI Role Matcher**<br>Collects remote jobs from six public job boards, scores them with keyword rules for healthcare AI and clinical workflow fit, and exports a ranked shortlist to CSV and Google Sheets. | `Locally verified` `Public data` | A captured run of the earlier three-source version processed 393 listings from 112 organisations. 59 unit tests run in CI on every push and pull request (passing, 17 Dec 2026). | Keyword rules, not machine learning. Ranking accuracy is not measured. | [Repository](https://github.com/arapkirui513-hub/remote-healthai-role-matcher) · [Case study](https://kevinkirui.engineer/work/remote-healthai-role-matcher) |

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
- **Portfolio:** [kevinkirui.engineer](https://kevinkirui.engineer)
