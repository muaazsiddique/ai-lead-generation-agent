# WF2 — Lead Scoring

## Overview

The Lead Scoring workflow reads all unscored leads from Google Sheets, sends each one to GPT-4o for evaluation, and writes the score (1-10) and reasoning back to the sheet. Leads scoring 7 or higher are marked "Ready for Outreach" for WF3 to pick up.

## Module Chain

```
Module 1 (Google Sheets - Search Rows)
    |
    v
Module 2 (OpenAI HTTP - GPT-4o Scoring)
    |
    v
Module 4 (Parse JSON - Extract Score)
    |
    v
Module 3 (Google Sheets - Update Row)
```

## Module Details

### Module 1 — Google Sheets: Search Rows

- **Type:** Google Sheets > Search Rows
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Leads
- **Filter:** Status column equals "New"
- **Maximum returned rows:** 10 (adjustable)

**Purpose:** Finds all leads that WF1 logged but haven't been scored yet.

### Module 2 — OpenAI HTTP (GPT-4o Lead Scoring)

- **Type:** HTTP > Make a request
- **URL:** `https://api.openai.com/v1/chat/completions`
- **Method:** POST
- **Headers:** Authorization: Bearer YOUR_API_KEY

**Request Body:**
```json
{
  "model": "gpt-4o",
  "messages": [
    {
      "role": "system",
      "content": "You are a B2B lead qualification expert for an AI automation agency. Score the following lead from 1 to 10 based on: company size (larger is better), industry relevance to AI and automation services, likelihood they need automation solutions, and overall business potential. Return ONLY valid JSON with no markdown and no backticks in this exact format: {\"score\": 8, \"reason\": \"One sentence explanation\"}"
    },
    {
      "role": "user",
      "content": "Score this lead: Company: [name], Website: [url], Industry: [industry], Size: [size], Email: [email]"
    }
  ],
  "max_tokens": 200,
  "temperature": 0.3
}
```

**Scoring Criteria:**
- Company size (larger companies = higher score)
- Industry relevance to AI and automation
- Likelihood of needing automation solutions
- Overall business potential and online presence

### Module 4 — Parse JSON

- **Type:** JSON > Parse JSON
- **Data Structure:** "Lead Score" with two fields: score (number) and reason (text)
- **JSON String:** Maps to GPT-4o response content

**Sample Output:**
```json
{
  "score": 9,
  "reason": "Large company in CRM industry with high potential for AI and automation solutions."
}
```

### Module 3 — Google Sheets: Update a Row

- **Type:** Google Sheets > Update a Row
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Leads
- **Row number:** Mapped from Module 1's row number output

**Column Mapping:**
| Column | Value |
|--------|-------|
| Score | From Parse JSON: score |
| Score Reason | From Parse JSON: reason |
| Status | Conditional: "Ready for Outreach" if score >= 7, otherwise "Low Priority" |
| All other columns | Left empty (preserves existing data) |

**Status Logic:**
```
if(score >= 7, "Ready for Outreach", "Low Priority")
```

## Sample Output

| Company | Score | Reason | Status |
|---------|-------|--------|--------|
| Salesforce | 9 | Large company in CRM industry with high potential for AI and automation solutions | Ready for Outreach |
| HubSpot | 9 | Large company in marketing and sales likely needs AI automation solutions | Ready for Outreach |
| Slack | 9 | Large company in collaboration software with high automation potential | Ready for Outreach |
| Asana | 7 | Medium-sized project management company with good automation fit | Ready for Outreach |

## Lessons Learned

- Google Sheets Search Rows returns a "Row number" field — essential for updating the correct row later
- GPT-4o with temperature 0.3 gives consistent, justifiable scores
- The conditional status formula lets WF3 automatically pick up high-scoring leads
- Keep max_tokens low (200) since we only need a number and one sentence — saves API costs
