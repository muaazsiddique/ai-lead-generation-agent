# Google Sheets Schema

## Spreadsheet: AI Lead Generation Tracker

This spreadsheet serves as the central database for the entire lead generation system. It contains three tabs that track leads, emails, and daily performance metrics.


## Leads Tab

Stores all discovered companies with their AI-generated scores and current outreach status.

| Column | Field Name | Type | Source | Description |
|--------|-----------|------|--------|-------------|
| A | Lead ID | Text | WF1 | Unique identifier: `CompanyName-YYYYMMDD` |
| B | Company Name | Text | WF1 (GPT-4o) | Full company name |
| C | Website | URL | WF1 (GPT-4o) | Company website |
| D | Industry | Text | WF1 (GPT-4o) | Business sector / industry |
| E | Company Size | Text | WF1 (GPT-4o) | Estimated employee range (e.g., "500-1000", "Large") |
| F | Contact Email | Email | WF1 (GPT-4o) | Primary contact email (often info@domain) |
| G | Score | Number | WF2 (GPT-4o) | AI-generated score 1-10 |
| H | Score Reason | Text | WF2 (GPT-4o) | One-sentence justification for the score |
| I | Status | Text | WF1/WF2 | Current status in the pipeline |
| J | Date Found | DateTime | WF1 | Timestamp when lead was discovered |

### Status Values

| Status | Set By | Meaning |
|--------|--------|---------|
| New | WF1 | Just discovered, not yet scored |
| Ready for Outreach | WF2 | Score >= 7, waiting for email draft |
| Low Priority | WF2 | Score < 7, not worth emailing |


## Emails Tab

Stores every email draft with approval status, send timestamps, and follow-up schedules.

| Column | Field Name | Type | Source | Description |
|--------|-----------|------|--------|-------------|
| A | Email ID | Text | WF3 | Unique identifier: `CompanyName-email-YYYYMMDD` |
| B | Lead ID | Text | WF3 | Links back to Leads tab |
| C | Company Name | Text | WF3 | Recipient company |
| D | Subject Line | Text | WF3 (GPT-4o) | AI-generated email subject |
| E | Email Body | Text | WF3 (GPT-4o) | AI-personalized email content |
| F | Approval Status | Text | WF3/WF4 | Current approval state |
| G | Sent At | DateTime | WF4 | Timestamp when email was sent |
| H | Follow-up Day 3 | DateTime | WF4 | Scheduled 3-day follow-up date |
| I | Follow-up Day 7 | DateTime | WF4 | Scheduled 7-day follow-up date |
| J | Reply Received | Text | Manual | Yes/No — tracked manually or via Gmail watch |

### Approval Status Values

| Status | Set By | Meaning |
|--------|--------|---------|
| Pending | WF3 | Draft created, waiting for Slack approval |
| Sent | WF4 | Approved and sent via Gmail |
| Rejected | Manual | Rejected in Slack (future enhancement) |


## Daily Reports Tab

Archives daily performance metrics for trend analysis.

| Column | Field Name | Type | Source | Description |
|--------|-----------|------|--------|-------------|
| A | Date | Date | WF5 | Report date |
| B | Leads Found | Number | WF5 | Count of new leads discovered |
| C | Emails Sent | Number | WF5 | Count of emails sent |
| D | Replies Received | Number | WF5 | Count of replies received |


## Data Flow Between Tabs

```
Leads Tab (WF1 creates, WF2 updates)
    |
    | Company Name links to
    |
    v
Emails Tab (WF3 creates, WF4 updates)
    |
    | Daily counts feed into
    |
    v
Daily Reports Tab (WF5 creates)
```
