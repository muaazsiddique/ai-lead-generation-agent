# WF4 — Gmail Send & Follow-ups

## Overview

This workflow listens for approval messages in Slack. When you type "APPROVE HubSpot", it finds the email draft, retrieves the contact email, sends the email via Gmail, marks it as sent, and schedules automatic follow-ups on Day 3 and Day 7.

## Module Chain

```
Module 1 (Slack - Watch Public Channel Messages)
    |
    |--- Filter: Only Approvals (Text contains "APPROVE")
    |
    v
Module 2 (Google Sheets - Search Emails tab)
    |
    v
Module 3 (Google Sheets - Search Leads tab for contact email)
    |
    v
Module 4 (Gmail - Send an Email)
    |
    v
Module 5 (Google Sheets - Update Row in Emails tab)
```

## Module Details

### Module 1 — Slack: Watch Public Channel Messages

- **Type:** Slack > Watch Public Channel Messages
- **Channel:** #lead-approvals
- **Purpose:** Continuously listens for new messages in the approval channel

**Important:** Click "Run Once" in Make.com BEFORE sending the Slack message — the module must be actively listening.

### Filter: Only Approvals

- **Position:** Between Slack and Google Sheets
- **Condition:** Text Contains "APPROVE"
- **Purpose:** Ignores REJECT messages and any other chat — only processes approvals

### Module 2 — Google Sheets: Search Rows (Emails tab)

- **Type:** Google Sheets > Search Rows
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Emails
- **Filter:** Company Name equals the extracted company name
- **Maximum returned rows:** 1

**Company Name Extraction:**
```
replace(slack_message_text, "APPROVE ", "")
```
This strips "APPROVE " from "APPROVE HubSpot" leaving just "HubSpot".

**Case Sensitivity Note:** The company name in Slack must match the exact casing in Google Sheets. "APPROVE HubSpot" works, but "APPROVE hubspot" won't match "HubSpot" in the sheet.

### Module 3 — Google Sheets: Search Rows (Leads tab)

- **Type:** Google Sheets > Search Rows
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Leads
- **Filter:** Company Name equals the company name from Module 2
- **Maximum returned rows:** 1
- **Purpose:** Retrieves the contact email address which is stored in the Leads tab, not the Emails tab

### Module 4 — Gmail: Send an Email

- **Type:** Gmail > Send an Email
- **To:** Contact email from Module 3 (Leads tab)
- **Subject:** Subject line from Module 2 (Emails tab)
- **Content type:** Raw HTML
- **Body:** Email body from Module 2 (Emails tab)

**Gmail Configuration Notes:**
- Use "Raw HTML" body type, not "Collection of contents"
- Email bodies may contain hidden `\r\n` and HTML from GPT — Raw HTML handles this cleanly

### Module 5 — Google Sheets: Update a Row

- **Type:** Google Sheets > Update a Row
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Emails
- **Row number:** From Module 2's row number output

**Column Mapping:**
| Column | Value |
|--------|-------|
| Approval Status | "Sent" |
| Sent At | Current timestamp `now` |
| Follow-up Day 3 | `addDays(now, 3)` |
| Follow-up Day 7 | `addDays(now, 7)` |
| All other columns | Left empty (preserves existing data) |

## Follow-up Logic

The follow-up dates are calculated automatically:
- **Day 3 follow-up:** 3 days after the initial send
- **Day 7 follow-up:** 7 days after the initial send

These dates are stored in Google Sheets. A separate scheduled scenario (or manual check) can use these dates to trigger follow-up emails if no reply has been received.

## Sample Flow

1. Slack message: `APPROVE Salesforce`
2. System extracts: "Salesforce"
3. Finds email draft in Emails tab: Subject "Boost Your CRM with AI Automation"
4. Finds contact email in Leads tab: info@salesforce.com
5. Sends email via Gmail
6. Updates Emails tab: Status = "Sent", Sent At = timestamp, Follow-ups scheduled

## Lessons Learned

- Slack Watch Messages must be in "Run Once" / listening mode BEFORE the message is sent
- Company name case sensitivity matters — "HubSpot" != "hubspot" in Google Sheets search
- Limit both Google Sheets Search modules to 1 result to prevent duplicate sends
- Gmail Raw HTML body type handles GPT-generated email content cleanly
- The `addDays()` function in Make.com automatically calculates follow-up dates
