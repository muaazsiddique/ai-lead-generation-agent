# WF1 — Lead Discovery

## Overview

The Lead Discovery workflow is the entry point of the entire system. It receives a search request via webhook, uses GPT-4o to generate real companies matching the criteria, validates them through live Google search, checks for duplicates in Pinecone, and logs new leads to Google Sheets.

## Module Chain

```
Module 1 (Webhook)
    |
    v
Module 5 (OpenAI HTTP - GPT-4o)
    |
    v
Module 10 (Parse JSON)
    |
    v
Module 23 (Iterator)
    |
    |--- Filter: Skip Empty Leads
    |
    v
Module 20 (SerpAPI - Google Search Validation)
    |
    v
Module 21 (Pinecone - Deduplication Check)
    |
    |--- Filter: Only New Leads
    |
    v
Google Sheets (Add Row to Leads tab)
```

## Module Details

### Module 1 — Custom Webhook

- **Type:** Webhooks > Custom Webhook
- **Purpose:** Receives the search request with niche and number of leads
- **Webhook URL:** Unique Make.com webhook endpoint

**Sample payload:**
```json
{
  "niche": "Automation companies and offices in Lahore, Pakistan",
  "num_leads": 10
}
```

**Testing via PowerShell:**
```powershell
Invoke-WebRequest -Uri "YOUR_WEBHOOK_URL" -Method POST -ContentType "application/json" -Body '{"niche": "SaaS companies in the US", "num_leads": 10}'
```

### Module 5 — OpenAI HTTP (GPT-4o Lead Generation)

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
      "content": "You are a B2B lead generation expert. Generate real companies matching the user's exact criteria including location and industry. Do NOT default to US SaaS companies. If the user asks for companies in Lahore, return companies actually based in Lahore. Each object must have: company_name, website, industry, estimated_size, contact_email (use info@domain if unknown), description (one sentence). Return ONLY a valid JSON object with a 'companies' key containing an array. No markdown, no backticks, no extra text."
    },
    {
      "role": "user",
      "content": "Find [num_leads] real companies matching this criteria: [niche]"
    }
  ],
  "max_tokens": 3000,
  "temperature": 0.3
}
```

**Key configuration notes:**
- URL must include `/v1` prefix
- Do NOT manually add Content-Type header — Make.com adds it automatically
- Body type: Raw, Content type: JSON
- Temperature 0.3 keeps results consistent and factual

### Module 10 — Parse JSON

- **Type:** JSON > Parse JSON
- **Data Structure:** "Company List" with companies array wrapper
- **JSON String:** Maps to GPT-4o response with code fence stripping

```
{{replace(replace(5.data.choices[].message.content; "```json"; ""); "```"; "")}}
```

This handles cases where GPT wraps the response in markdown code fences.

### Module 23 — Iterator

- **Type:** Flow Control > Iterator
- **Array:** Maps to the companies array from Parse JSON output
- **Purpose:** Splits the array of companies into individual bundles so each company is processed separately through the remaining modules

### Filter: Skip Empty Leads

- **Position:** Between Iterator and SerpAPI module
- **Condition:** company_name Exists
- **Purpose:** Prevents empty bundles from being processed if GPT returns fewer companies than requested

### Module 20 — SerpAPI (Google Search Validation)

- **Type:** HTTP > Make a request
- **URL:** `https://serpapi.com/search.json`
- **Method:** GET
- **Query Parameters:**
  - q: `[company_name] [industry]`
  - api_key: YOUR_SERPAPI_KEY
  - num: 3

**Purpose:** Validates that each company actually exists by searching Google. Returns top 3 search results. This ensures GPT-4o didn't hallucinate a company.

### Module 21 — Pinecone (Deduplication Check)

- **Type:** HTTP > Make a request
- **URL:** `https://[your-pinecone-host]/query`
- **Method:** POST
- **Headers:** Api-Key: YOUR_PINECONE_KEY

**Request Body:**
```json
{
  "vector": [1536 zeroes],
  "topK": 1,
  "includeMetadata": true,
  "filter": {
    "company_name": {"$eq": "[company_name]"}
  }
}
```

**Key configuration notes:**
- Vector must be exactly 1536 dimensions (matching the index configuration)
- Uses metadata filter to check by company name, not semantic similarity
- The zero vector is a placeholder — we only care about the metadata filter
- Header must be `Api-Key` (not `Authorization`) with no trailing spaces

### Filter: Only New Leads

- **Position:** Between Pinecone and Google Sheets
- **Condition:** `length(pinecone.data.matches)` Equal to 0
- **Purpose:** If Pinecone returns matches, the lead already exists — skip it

### Google Sheets — Add a Row

- **Type:** Google Sheets > Add a Row
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Leads

**Column Mapping:**
| Column | Value |
|--------|-------|
| Lead ID | `[company_name]-[YYYYMMDD]` |
| Company Name | From Iterator |
| Website | From Iterator |
| Industry | From Iterator |
| Company Size | From Iterator |
| Contact Email | From Iterator |
| Score | Empty (WF2 fills this) |
| Score Reason | Empty (WF2 fills this) |
| Status | "New" |
| Date Found | Current timestamp |

## Sample Output

After running with `"niche": "Automation companies in Lahore, Pakistan"`:

| Lead ID | Company | Industry | Size |
|---------|---------|----------|------|
| Systems Limited-20260330 | Systems Limited | IT Services | 1000+ |
| NetSol Technologies-20260330 | NetSol Technologies | IT Services | 1000+ |
| Techlogix-20260330 | Techlogix | Automation | 500-1000 |
| Avanza Solutions-20260330 | Avanza Solutions | Automation | 500-1000 |
| 10Pearls-20260330 | 10Pearls | IT Services | 500-1000 |
| Contour Software-20260330 | Contour Software | Automation | 200-500 |

## Lessons Learned

- Make.com's Parse JSON module with a `companies` array wrapper requires an Iterator to split bundles
- GPT-4o needs explicit instructions to respect location criteria — without it, defaults to US companies
- SerpAPI GET requests pass parameters as query strings, not in the body
- Pinecone metadata filters work independently of vector similarity — zero vectors are fine for exact-match lookups
- Always strip markdown code fences from GPT responses before parsing JSON
