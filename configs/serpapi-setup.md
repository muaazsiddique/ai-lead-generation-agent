# SerpAPI Setup & Configuration

## Purpose

SerpAPI provides live Google search results to validate that each GPT-4o generated company actually exists. This prevents hallucinated companies from entering the lead pipeline.

## API Configuration in Make.com

### Module Type
HTTP > Make a request

### Request Details
| Setting | Value |
|---------|-------|
| URL | `https://serpapi.com/search.json` |
| Method | GET |
| Authentication | Via query parameter |

### Query Parameters
| Parameter | Value | Description |
|-----------|-------|-------------|
| q | `[company_name] [industry]` | Search query combining company name and industry |
| api_key | YOUR_SERPAPI_KEY | Authentication key |
| num | 3 | Number of results to return (keep low to save credits) |

### Example Request
```
GET https://serpapi.com/search.json?q=Systems+Limited+Information+Technology&api_key=xxx&num=3
```

## Why GET Not POST?

SerpAPI is a search API — you're requesting (GET) search results, not sending (POST) data for processing. Search parameters go in the URL query string, which is the standard pattern for GET requests.

## Response Structure

```json
{
  "search_metadata": {
    "status": "Success",
    "total_time_taken": 1.26
  },
  "organic_results": [
    {
      "position": 1,
      "title": "Systems Limited - Global Technology Company",
      "link": "https://www.systemsltd.com/",
      "snippet": "Systems Limited is a premier technology company..."
    }
  ]
}
```

## Credit Usage

- Each search query uses 1 SerpAPI credit
- Free tier: 100 searches/month
- With `num=3`, each search returns 3 results (still 1 credit)
- For a 10-lead run: 10 credits used

## Lessons Learned

- GET requests pass parameters as query strings, not in the body
- Keep `num` low (3) — enough to validate existence without wasting credits
- Combining company name + industry gives more relevant results than name alone
- SerpAPI returns Google results including LinkedIn profiles, company pages, and news articles
