# Pinecone Setup & Configuration

## Index Configuration

| Setting | Value |
|---------|-------|
| Index Name | lead-memory |
| Dimensions | 1536 |
| Metric | Cosine |
| Cloud | AWS |
| Tier | Free (Starter) |

## Purpose

Pinecone serves as the deduplication layer in WF1. Before logging a new lead to Google Sheets, the system queries Pinecone to check if that company has been contacted before. This prevents the same company from appearing in multiple lead generation runs.

## API Configuration in Make.com

### Endpoint
```
https://lead-memory-[your-id].svc.aped-[your-region].pinecone.io
```

### Headers
| Key | Value |
|-----|-------|
| Api-Key | Your Pinecone API key |

**Critical notes:**
- Header key must be `Api-Key` (not `Authorization` or `api-key`)
- No trailing spaces in the API key value — this causes authentication failures
- Do NOT manually add Content-Type header — Make.com handles it

### Query Request (Dedup Check)

**URL:** `https://[host]/query`
**Method:** POST

```json
{
  "vector": [0, 0, 0, ... (1536 zeroes)],
  "topK": 1,
  "includeMetadata": true,
  "filter": {
    "company_name": {"$eq": "CompanyName"}
  }
}
```

**How it works:**
- The zero vector is a placeholder — we're not doing semantic similarity search
- The metadata filter checks for an exact company name match
- `topK: 1` limits results to one match (all we need for a yes/no dedup check)
- If `matches` array is empty (length = 0), the company is new
- If `matches` array has items, the company was already contacted

### Upsert Request (Store New Lead)

**URL:** `https://[host]/vectors/upsert`
**Method:** POST

```json
{
  "vectors": [
    {
      "id": "company-name-date",
      "values": [embedding array from OpenAI],
      "metadata": {
        "company_name": "CompanyName",
        "industry": "Industry",
        "date_added": "2026-03-30"
      }
    }
  ]
}
```

## Filter Logic in Make.com

After the Pinecone query, a Make.com filter checks the results:

```
Condition: length(pinecone.data.matches) Equal to 0
```

- If 0 matches → lead is NEW → passes through to Google Sheets
- If 1+ matches → lead EXISTS → filtered out (skipped)

## Lessons Learned

- Make.com's built-in Pinecone module cannot handle OpenAI embedding arrays — always use HTTP "Make a request" with Pinecone's REST API directly
- The vector array must be exactly 1536 dimensions — any other length causes a dimension mismatch error
- Metadata filters work independently of vector similarity, making zero vectors viable for exact-match lookups
- Format embedding arrays with: `[{{join(MODULE.body.data[1].embedding; ",")}}]` when using real embeddings
