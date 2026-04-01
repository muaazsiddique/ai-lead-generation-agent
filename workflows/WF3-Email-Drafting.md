# WF3 — Email Drafting & Slack Approval

## Overview

This workflow finds all leads marked "Ready for Outreach", uses GPT-4o to write a personalized cold email for each one, saves the draft to the Emails tab in Google Sheets, and posts it to Slack for human review. Nothing sends until you approve.

## Module Chain

```
Module 1 (Google Sheets - Search "Ready for Outreach")
    |
    v
Module 2 (OpenAI HTTP - GPT-4o Email Writing)
    |
    v
Module 3 (Parse JSON - Extract Subject + Body)
    |
    v
Module 4 (Google Sheets - Add Row to Emails tab)
    |
    v
Module 5 (Slack - Post to #lead-approvals)
```

## Module Details

### Module 1 — Google Sheets: Search Rows

- **Type:** Google Sheets > Search Rows
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Leads
- **Filter:** Status column equals "Ready for Outreach"
- **Maximum returned rows:** 10

### Module 2 — OpenAI HTTP (GPT-4o Email Copywriting)

- **Type:** HTTP > Make a request
- **URL:** `https://api.openai.com/v1/chat/completions`
- **Method:** POST

**Request Body:**
```json
{
  "model": "gpt-4o",
  "messages": [
    {
      "role": "system",
      "content": "You are an expert cold email copywriter for an AI automation agency. Write a short, personalized cold email to the company. The email should: be 4-6 sentences max, mention their specific industry, explain how AI automation can help their type of business, include a clear call to action asking for a quick call, sound human and friendly not salesy. Return ONLY valid JSON with no markdown and no backticks: {\"subject\": \"Email subject line\", \"body\": \"Full email body\"}"
    },
    {
      "role": "user",
      "content": "Write a cold email to: Company: [name], Industry: [industry], Size: [size], Website: [url]"
    }
  ],
  "max_tokens": 500,
  "temperature": 0.7
}
```

**Why temperature 0.7?** Higher than scoring (0.3) because we want creative, varied email copy — not robotic templates. Each email should feel unique.

### Module 3 — Parse JSON

- **Type:** JSON > Parse JSON
- **Data Structure:** "Email Draft" with subject (text) and body (text)

### Module 4 — Google Sheets: Add a Row

- **Type:** Google Sheets > Add a Row
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Emails

**Column Mapping:**
| Column | Value |
|--------|-------|
| Email ID | `[company_name]-email-[YYYYMMDD]` |
| Lead ID | From Module 1: Lead ID |
| Company Name | From Module 1: Company Name |
| Subject Line | From Parse JSON: subject |
| Email Body | From Parse JSON: body |
| Approval Status | "Pending" |
| Sent At | Empty |
| Follow-up Day 3 | Empty |
| Follow-up Day 7 | Empty |
| Reply Received | Empty |

### Module 5 — Slack: Create a Message

- **Type:** Slack > Create a Message
- **Channel:** #lead-approvals

**Message Template:**
```
New Email Draft for Approval

*Company:* [company_name]
*Industry:* [industry]
*Score:* [score]

*Subject:* [email_subject]

*Email Body:*
[email_body]

Reply APPROVE [company_name] to send
Reply REJECT [company_name] to skip
```

## Sample Slack Output

```
New Email Draft for Approval

Company: Salesforce
Industry: Customer Relationship Management
Score: 9

Subject: Boost Your CRM Efficiency with AI Automation

Email Body:
Hi Salesforce Team, I hope this message finds you well!
In the fast-paced world of Customer Relationship Management,
staying ahead is crucial. Our AI automation solutions can help
streamline your workflows, enhance customer interactions, and
provide data-driven insights to optimize your processes.
Would you be open to a quick call to explore how we can
support Salesforce in achieving even greater efficiency?

Reply APPROVE Salesforce to send
Reply REJECT Salesforce to skip
```

## Lessons Learned

- Temperature 0.7 produces more natural, varied email copy than lower values
- Saving drafts to Google Sheets before Slack posting creates a permanent record
- The "Pending" status in the Emails tab lets WF4 know which emails are approved
- Slack message formatting with asterisks (*bold*) makes approval messages scannable
