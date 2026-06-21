# n8n AI-Powered HR Recruitment Pipeline

Fully automated multi-agent recruitment pipeline built with n8n. Screens CVs with GPT-4o, routes candidates, sends personalised emails, books interviews, and logs every decision — end-to-end in under 30 seconds.

---

## Pipeline Overview

| Stage | Node | Type |
|-------|------|------|
| 1 | Webhook Trigger | Webhook (POST) |
| 2 | Validate & Extract Data | Set node |
| 3 | Check Required Fields | IF node |
| 4 | Load Job Description | Code node |
| 5 | CV Screening Agent | OpenAI GPT-4o |
| 6 | Parse Screening Result | Code node |
| 7 | Route by Score | Switch node |
| 8 | Shortlisted / Under Review / Rejected Email Agent | OpenAI GPT-4o (×3) |
| 9 | Send Email | Gmail (×3 paths) |
| 10 | Book Interview (shortlisted only) | Google Calendar |
| 11 | Log to Google Sheets | Google Sheets |
| 12 | Create Notion Card | Notion |
| 11b | Daily Schedule Trigger → Slack Digest | Schedule + Slack |
| 12b | Error Handling | Error Trigger + Code |

---

## Setup Instructions

### Step 1 — Import the workflow

1. Open your n8n instance
2. Click **Workflows → Import from File**
3. Select `workflow.json` from this repo
4. The workflow imports with 24 nodes

### Step 2 — Configure credentials

In n8n **Settings → Credentials**, create one credential for each service:

| Service | Credential Type | Where to get key |
|---------|----------------|-----------------|
| OpenAI | OpenAI API | platform.openai.com/api-keys |
| Gmail | Gmail OAuth2 | Google Cloud Console |
| Google Calendar | Google Calendar OAuth2 | Google Cloud Console (same app) |
| Google Sheets | Google Sheets OAuth2 | Google Cloud Console (same app) |
| Notion | Notion API | notion.so/my-integrations |
| Slack | Slack API | api.slack.com/apps |

After creating each credential, open each relevant node in the workflow and select the credential from the dropdown.

### Step 3 — Set up Google Sheets

Create a new Google Sheet with a tab named **Candidates**. Add these headers in row 1 (exact spelling matters for auto-mapping):

```
timestamp | applicant_name | email | role | overall_score | skills_match | experience_match | culture_fit | decision | rationale | email_sent | interview_time | red_flags | strengths
```

Copy the Spreadsheet ID from the URL:
`https://docs.google.com/spreadsheets/d/`**`YOUR_SPREADSHEET_ID`**`/edit`

Replace `YOUR_SPREADSHEET_ID` in nodes **Log to Google Sheets** and **Get All Candidates**.

### Step 4 — Set up Notion

Create a Notion database called **Candidates DB** with these properties:

| Property Name | Type |
|--------------|------|
| Name | Title |
| Email | Email |
| Role | Text |
| Score | Number |
| Decision | Select (options: Shortlisted, Under Review, Rejected) |
| Application Date | Date |
| CV Summary | Text |

Share the database with your Notion integration. Copy the Database ID from the URL and replace `YOUR_NOTION_DATABASE_ID` in the **Create Notion Card** node.

### Step 5 — Set up Slack

Create a Slack app or use an existing bot. Copy the channel ID (right-click channel → View channel details → copy the ID at the bottom). Replace `YOUR_SLACK_CHANNEL_ID` in the **Send Slack Digest** node.

### Step 6 — Activate the workflow

Toggle the workflow to **Active** in the top-right of the canvas.

---

## Testing

Use the payloads in `test_payloads/` to test each scenario. Send them as POST requests to your webhook URL.

**Webhook URL format:**
```
https://YOUR-N8N-INSTANCE/webhook/hr-pipeline
```

**Using curl:**
```bash
curl -X POST https://YOUR-N8N-INSTANCE/webhook/hr-pipeline \
  -H "Content-Type: application/json" \
  -d @test_payloads/test1_shortlisted.json
```

**Using Postman:** POST to the webhook URL, set body to JSON, paste the content of any test payload file.

| Test File | Expected Outcome |
|-----------|-----------------|
| `test1_shortlisted.json` | Score ≥ 75, shortlist email sent, calendar event created |
| `test2_under_review.json` | Score 50–74, holding email with 5-day timeline |
| `test3_rejected.json` | Score < 50, warm rejection email sent |
| `test4_error.json` | Empty cv_text + invalid email → Validation Error Log fires |

---

## Scoring Logic

```
overall_score = (skills_match × 0.40) + (experience_match × 0.35) + (culture_fit × 0.25)

≥ 75  → Shortlisted  → interview booked + warm outreach email
50–74 → Under Review → holding email with 5-day review timeline
< 50  → Rejected     → warm, encouraging rejection email
```

Boundary values: exactly 75 = Shortlisted; exactly 50 = Under Review.

---

## Supported Roles

Job descriptions are built-in for: `software_engineer`, `data_scientist`, `product_manager`, `marketing_manager`. Any other role value falls back to a generic description.

---

## Repository Structure

```
n8n_hr_pipeline/
├── workflow.json              ← Import this into n8n
├── test_payloads/
│   ├── test1_shortlisted.json
│   ├── test2_under_review.json
│   ├── test3_rejected.json
│   └── test4_error.json
├── docs/
│   └── documentation.md      ← Assignment 1-page doc
└── README.md
```
