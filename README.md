# AI Lead Generation & Outreach Agent

An end-to-end AI-powered lead generation and outreach automation system built with Make.com, GPT-4o, Google Sheets, Gmail, Slack, Pinecone, and SerpAPI.

This system finds real companies matching your ideal customer profile, scores them with AI, writes personalized cold emails, gets human approval via Slack, sends emails through Gmail, and delivers daily performance reports — all fully automated.


## What It Does

You type **"Find automation companies in Lahore"** and the system:

1. Generates real, verified companies using GPT-4o
2. Validates each company through live Google search (SerpAPI)
3. Checks a vector database to avoid contacting the same lead twice (Pinecone)
4. Logs new leads to Google Sheets
5. Scores each lead 1-10 based on fit, size, and industry relevance
6. Writes a personalized cold email per lead using AI
7. Posts drafts to Slack for human approval — nothing sends without your permission
8. Sends approved emails via Gmail
9. Schedules automatic Day 3 and Day 7 follow-ups
10. Posts a daily summary report to Slack every morning


## Architecture

```
Webhook Trigger
       |
       v
  GPT-4o generates real companies
       |
       v
  SerpAPI validates each company on Google
       |
       v
  Pinecone checks for duplicates
       |
       v
  Google Sheets logs new leads
       |
       v
  GPT-4o scores each lead 1-10
       |
       v
  GPT-4o writes personalized cold email
       |
       v
  Slack posts draft for human approval
       |
       v
  Gmail sends approved emails
       |
       v
  Follow-ups scheduled (Day 3, Day 7)
       |
       v
  Daily Slack report with metrics
```


## Five Workflows

### WF1 — Lead Discovery
- Webhook receives search criteria (niche, location, number of leads)
- GPT-4o generates real companies with name, website, industry, size, and contact email
- SerpAPI validates each company exists via live Google search
- Pinecone vector database prevents duplicate outreach
- New leads logged to Google Sheets with status "New"

### WF2 — Lead Scoring
- Reads all unscored leads from Google Sheets
- GPT-4o evaluates each lead on company size, industry fit, automation potential, and business value
- Writes score (1-10) and reasoning back to the sheet
- Leads scoring 7+ marked "Ready for Outreach"
- Low scorers marked "Low Priority" — no email wasted

### WF3 — Email Drafting & Slack Approval
- Finds all leads marked "Ready for Outreach"
- GPT-4o writes a personalized cold email per lead referencing their industry and business
- Saves drafts to Emails tab in Google Sheets
- Posts each draft to Slack #lead-approvals channel
- Human reviews and approves or rejects — full control before anything sends

### WF4 — Gmail Send & Follow-ups
- Listens for "APPROVE [Company]" messages in Slack
- Retrieves the approved email draft from Google Sheets
- Sends via Gmail to the lead's contact email
- Updates status to "Sent" with timestamp
- Schedules automatic Day 3 and Day 7 follow-up reminders

### WF5 — Daily Report
- Runs every morning at 9 AM
- Counts leads found, emails sent, and replies received from the previous day
- Posts a summary to Slack #lead-reports channel
- Gives a clear daily snapshot of pipeline performance


## Tech Stack

| Tool | Purpose |
|------|---------|
| Make.com | Workflow automation platform |
| OpenAI GPT-4o | Lead generation, scoring, and email copywriting |
| Google Sheets | Lead database, email drafts, and tracking |
| SerpAPI | Live Google search to validate companies |
| Pinecone | Vector database for lead deduplication |
| Gmail | Email sending and follow-ups |
| Slack | Human approval workflow and daily reports |


## Google Sheets Structure

### Leads Tab
| Column | Description |
|--------|-------------|
| Lead ID | Unique identifier (CompanyName-Date) |
| Company Name | Company name |
| Website | Company URL |
| Industry | Business sector |
| Company Size | Employee range estimate |
| Contact Email | Primary contact |
| Score | AI-generated score 1-10 |
| Score Reason | Why the AI gave that score |
| Status | New / Ready for Outreach / Low Priority |
| Date Found | Timestamp |

### Emails Tab
| Column | Description |
|--------|-------------|
| Email ID | Unique identifier |
| Lead ID | Links back to Leads tab |
| Company Name | Recipient company |
| Subject Line | AI-generated subject |
| Email Body | AI-personalized email content |
| Approval Status | Pending / Sent |
| Sent At | Send timestamp |
| Follow-up Day 3 | Scheduled follow-up date |
| Follow-up Day 7 | Scheduled follow-up date |
| Reply Received | Yes/No |

### Daily Reports Tab
| Column | Description |
|--------|-------------|
| Date | Report date |
| Leads Found | Count of new leads |
| Emails Sent | Count of sent emails |
| Replies Received | Count of replies |


## Key Features

- **AI-Personalized Emails** — Every email is uniquely written by GPT-4o based on the company's industry, size, and business
- **Human-in-the-Loop** — Slack approval ensures no email sends without review
- **Deduplication** — Pinecone vector database prevents contacting the same company twice
- **Lead Scoring** — AI prioritizes the best-fit leads so sales teams focus on high-value prospects
- **Automated Follow-ups** — Day 3 and Day 7 follow-ups scheduled automatically
- **Daily Reporting** — Morning Slack summary keeps stakeholders informed
- **Fully Customizable** — Change the niche, location, scoring criteria, or email tone for any client


## Business Value

This system is built for agencies and sales teams who want to:

- **Save 15-20 hours per week** on manual lead research and email writing
- **Increase reply rates** with AI-personalized outreach vs generic templates
- **Never miss a follow-up** with automated scheduling
- **Focus on closing** instead of prospecting — the AI handles the top of funnel

Typical build cost for clients: **$1,000 - $3,000**


## Setup Requirements

1. Make.com account (paid plan for multiple scenarios)
2. OpenAI API key (GPT-4o access)
3. SerpAPI account and API key
4. Pinecone account (free tier works)
5. Google account (Sheets + Gmail)
6. Slack workspace with #lead-approvals and #lead-reports channels


## Author

Built by Muaaz Siddique — AI Automation Specialist

GitHub: [github.com/muaazsiddique](https://github.com/muaazsiddique)
