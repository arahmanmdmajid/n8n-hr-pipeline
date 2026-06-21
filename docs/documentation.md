# n8n AI-Powered HR Recruitment Pipeline — Documentation

**Name:** Abdur Rahman Md Majid | **Date:** June 2026 | **Assignment:** n8n Agentic AI — HR Recruitment Pipeline

---

## Problem Statement

HR teams at growing organisations spend 60–70% of their screening time on repetitive, low-value tasks: reading CVs, scoring candidates manually, drafting individual emails, and scheduling interviews one by one. For a typical open role receiving 200–500 applications, this consumes 15–40 hours of recruiter time per cycle, introduces inconsistency between reviewers, and creates 1–3 day delays before candidates receive any response.

This workflow eliminates that waste. It processes a CV submission in under 30 seconds, applies a consistent GPT-4o scoring rubric, sends a personalised response immediately, books an interview automatically for shortlisted candidates, and logs every decision to Google Sheets and Notion — returning an estimated 20+ hours per role back to the HR team while improving candidate experience.

---

## Workflow Architecture

The pipeline runs as two independent trigger flows within a single n8n workflow.

**Flow 1 — Application Processing (Webhook Trigger)**

1. **Webhook Trigger** accepts a POST request containing `applicant_name`, `email`, `role`, `cv_text`, `years_experience`, and `skills[]`.
2. **Validate & Extract Data** (Set node) cleans and normalises all fields — lowercasing email, trimming whitespace, converting skills array to a comma-separated string.
3. **Check Required Fields** (IF node) validates that `cv_text` is non-empty and `email` matches a valid format regex. Failures route to **Validation Error Log** (Code node) which records a structured error and halts.
4. **Load Job Description** (Code node) returns the matching job description for the submitted role from an embedded lookup dictionary.
5. **CV Screening Agent** (GPT-4o via OpenAI node) receives the CV and job description and returns a structured 8-field JSON assessment.
6. **Parse Screening Result** (Code node) extracts and validates the JSON, clamps scores to 0–100, enforces decision boundaries, and merges all fields for downstream use.
7. **Route by Score** (Switch node) applies three routing rules: `overall_score ≥ 75` → Shortlisted (output 0); `≥ 50` → Under Review (output 1); fallback → Rejected (output 2).
8. Each branch runs its dedicated **Email Agent** (GPT-4o), then **Send Email** (Gmail). Shortlisted additionally runs **Book Interview** (Google Calendar).
9. All branches converge at **Prepare Log Data** (Code node), then **Log to Google Sheets** (append row) and **Create Notion Card** (database page).

**Flow 2 — Daily Digest (Schedule Trigger)**

Fires at 09:00 every day. **Get All Candidates** reads the full Sheets log. **Build Slack Digest** (Code node) filters rows where `decision = Shortlisted` and `timestamp date = yesterday`, formats a Slack message, and **Send Slack Digest** posts it to the HR channel.

**Error Handling** — A global **Workflow Error Trigger** catches any unhandled execution failure (API timeouts, quota errors, invalid Calendar responses) and routes to **Handle Workflow Error** (Code node) which logs a structured error object including the failing node name, error message, and execution ID.

---

## Multi-Agent Design

Four separate AI agents are used rather than one because each task requires a fundamentally different instruction set, tone, and output format. A single agent handling all tasks would require complex conditional prompt engineering and would risk the model blending tones or applying screening logic to email drafting.

| Agent | Role | Prompt Strategy |
|-------|------|-----------------|
| **CV Screening Agent** | Objective evaluator | Zero-temperature, strict JSON output, explicit scoring rubric with field definitions and boundary rules |
| **Shortlisted Email Agent** | Warm relationship builder | Temperature 0.7, celebratory tone, instructed to reference specific candidate strengths by name |
| **Under Review Email Agent** | Expectation manager | Temperature 0.7, professional and reassuring tone, explicit instruction to include 5-day timeline |
| **Rejected Email Agent** | Compassionate communicator | Temperature 0.7, kind and encouraging tone, explicitly prohibited from mentioning scores or reasons |

---

## Scoring & Routing Logic

The Switch node evaluates `overall_score` from the Parse Screening Result node using two ordered rules, with a fallback:

- **Rule 1:** `overall_score >= 75` → routes to output 0 (Shortlisted path)
- **Rule 2:** `overall_score >= 50` → routes to output 1 (Under Review path)
- **Fallback:** anything below 50 → routes to output 2 (Rejected path)

Rules are evaluated top-to-bottom, so a score of exactly 75 matches Rule 1 first (Shortlisted), and a score of exactly 50 matches Rule 2 first (Under Review). Boundary values route correctly without overlap.

The Parse Screening Result Code node also enforces boundaries independently before the Switch: it overwrites the model's `decision` string based on `overall_score` to prevent the LLM from producing inconsistent labels (e.g., writing "Shortlisted" in the decision field when the score is 60).

Edge cases (missing score field, malformed JSON from the agent) throw structured errors caught by the Workflow Error Trigger.

---

## Compliance & Auditability

Every application is logged synchronously before the workflow ends. Two systems are used for different purposes:

**Google Sheets** stores a flat row per candidate: `timestamp`, `applicant_name`, `email`, `role`, `overall_score`, `skills_match`, `experience_match`, `culture_fit`, `decision`, `rationale`, `email_sent`, `interview_time`, `red_flags`, `strengths` (14 columns). This gives HR a fast, filterable, exportable audit trail queryable without technical knowledge.

**Notion** creates a full candidate card per applicant with all score breakdown details and the complete CV text. This gives hiring managers a rich, readable record for reference and manual review escalation.

All AI decisions are stored verbatim including the rationale and red_flags — ensuring every outcome can be explained and reviewed for fairness or compliance purposes.
