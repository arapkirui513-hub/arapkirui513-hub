# Kevin Kirui

Biomedical Engineering graduate (KMTC, with supervised hospital placements at Kenyatta National Hospital, Tenwek Hospital, and Kisii Teaching & Referral Hospital) and former Backend AI Engineering intern at FlyRank AI. I turn hospital workflow bottlenecks into tested backend systems, data pipelines, and bounded AI workflows.

> None of these systems is used in a hospital, and none makes clinical decisions. Every metric below links back to repo code, tests, or evaluation artifacts. If a number doesn't hold up, please open an issue.

## Start here

- **Backend & async systems:** [Healthcare Report Job Queue](https://github.com/arapkirui513-hub/healthcare-report-job-queue) · [Kenya Health Facilities Dashboard](https://github.com/arapkirui513-hub/kenya-health-dashboard) ([live demo](https://kenya-health-dashboard.vercel.app/))
- **Clinical workflow analytics:** [Clinical Workflow Signal Audit](https://github.com/arapkirui513-hub/clinical-workflow-signal-audit)
- **Applied AI & evaluation:** [AI Image Understanding & Content Matching](https://github.com/arapkirui513-hub/flyrank-capstone-image-relevance) · [Maintenance Triage](https://github.com/arapkirui513-hub/maintenance-triage)
- **How I work:** [Engineering Handbook](https://github.com/arapkirui513-hub/kevin-kirui/blob/main/docs/README.md) · [Portfolio](https://kevinkirui.engineer)

**Evidence labels:** `Live demo` (publicly deployed) · `Locally verified` (tests/evals run with dates in repo) · `Public data` (open datasets) · `Synthetic data` (generated records, no real patients)

---

## Flagship systems (ranked by evidence)

### 1. Kenya Health Facilities Dashboard
`Live demo` `Public data`

County-level planning dashboard combining 10,483 public Kenyan facility records, 2019 census data, and KDHS 2022 indicators into access, need, and gap indices.

![Kenya Health Facilities Dashboard overview](https://raw.githubusercontent.com/arapkirui513-hub/kenya-health-dashboard/main/screenshots/dashboard-overview.png)

```mermaid
flowchart TD
    D[Public datasets] --> L[pandas loader & indices]
    L --> S[Static JSON snapshot]
    L --> API[FastAPI on Render]
    S --> UI[React dashboard on Vercel]
    API -->|search & CSV export| UI
```

- **Measured:** Mobile PageSpeed `56 → 95` after code splitting cut the bundle from ~`435 kB` to `48 kB`; static snapshots removed the 30–60s cold start from every page except facility search. 12 backend tests + frontend lint/build pass in CI (17 Dec 2026).
- **Limits & review:** Hand-chosen weights not validated against health outcomes; free-tier API cold-starts on search/export. Ranks counties for human planners, not automated allocation.
- [Live dashboard](https://kenya-health-dashboard.vercel.app/) · [Repository](https://github.com/arapkirui513-hub/kenya-health-dashboard) · [Case study](https://kevinkirui.engineer/work/kenya-health-dashboard)

### 2. AI Image Understanding & Content Matching
`Locally verified` `Public data`

FlyRank AI capstone matching medical equipment images to healthcare content via vision metadata, embeddings, cosine retrieval, and a separate mismatch guard.

- **Measured:** Across 12 posts and 120 candidates, retrieval reached `60%` Precision@10 and the guard lifted accepted precision to `66.67%`; `89/89` tests passed (22 Sep 2026).
- **Limits & review:** Patient monitors remain weak (`20%` Precision@10, `28.57%` guarded); 43-image corpus, recall unmeasured. Suggestions require human approval via review endpoints. This is content matching, not clinical AI.
- [Repository](https://github.com/arapkirui513-hub/flyrank-capstone-image-relevance) · [Case study](https://kevinkirui.engineer/work/ai-image-content-matching)

### 3. Maintenance Triage
`Locally verified` `Synthetic data`

Bounded LLM endpoint routing unstructured biomedical equipment fault reports into a closed Zod schema with one repair attempt, timeouts, cancellation propagation, and a kill switch.

- **Measured:** `8/8` evaluation cases routed accurately in a single run (27 Aug 2026); `15/15` retry/cancellation tests pass in CI (17 Dec 2026). See [companion evaluation](https://github.com/arapkirui513-hub/biomedical-maintenance-triage) for 3 diagnosed runs across 14 synthetic reports.
- **Limits & review:** 8 cases prove the routing contract, not statistical accuracy; free model router varies between runs. Urgency covers equipment impact only; confidence `< 0.50` routes to biomedical engineering for human review.
- [Repository](https://github.com/arapkirui513-hub/maintenance-triage) · [Case study](https://kevinkirui.engineer/work/maintenance-triage)

### More systems

| System | Evidence & Proof | Links |
|---|---|---|
| **4. Clinical Workflow Signal Audit**<br>FHIR R4 audit of ICU warning-to-action latency and escalation SLAs. | `Locally verified` `Synthetic data`: `36.0 min` median latency across 500 simulated events (`51` tests passing, 10 Dec 2026). *Synthetic data only.* | [Repo](https://github.com/arapkirui513-hub/clinical-workflow-signal-audit) · [Case study](https://kevinkirui.engineer/work/clinical-workflow-signal-audit) |
| **5. Healthcare Report Job Queue**<br>Durable FastAPI + Inngest PDF maintenance report pipeline. | `Locally verified` `Synthetic data`: `202 Accepted` in ~2s with idempotency and concurrency limit 2 (`33` tests in CI, 17 Dec 2026). *In-memory state.* | [Repo](https://github.com/arapkirui513-hub/healthcare-report-job-queue) · [Case study](https://kevinkirui.engineer/work/maintenance-reporting-pipeline) |
| **6. Remote HealthAI Role Matcher**<br>Multi-board scraper scoring remote healthcare AI roles to CSV & Sheets. | `Locally verified` `Public data`: `59` unit tests in CI (17 Dec 2026); earlier 3-source capture processed 393 listings. *Rule-based scoring.* | [Repo](https://github.com/arapkirui513-hub/remote-healthai-role-matcher) · [Case study](https://kevinkirui.engineer/work/remote-healthai-role-matcher) |

---

## Experience & Stack

- **FlyRank AI:** Backend AI Engineering & AI Fluency Intern (Jul to Sep 2026): vision pipelines, structured LLM outputs, durable jobs, and APIs.
- **Clinical Placements (KMTC Biomedical Engineering):** Tenwek Hospital, Kenyatta National Hospital, and Kisii Teaching & Referral Hospital.
- **Stack:** Python · Node.js · FastAPI · PostgreSQL · SQLite · Next.js · React · TypeScript · Tailwind CSS · Inngest · Docker · Supabase · Playwright · FHIR R4 · Pandas

**Contact:** [kevinkirui.engineer](https://kevinkirui.engineer) · [LinkedIn](https://www.linkedin.com/in/kevin-kirui-ba9593275/) · [kiruikevin91@gmail.com](mailto:kiruikevin91@gmail.com)
