# Webhook Payloads

## WF1 — Lead Discovery Webhook

### Endpoint
Custom Make.com webhook URL (unique per scenario)

### Method
POST

### Headers
```
Content-Type: application/json
```

### Payload Structure
```json
{
  "niche": "Description of target companies including location and industry",
  "num_leads": 10
}
```

### Parameters

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| niche | string | Yes | Natural language description of target companies. Include industry, location, size preferences, or any specific criteria. |
| num_leads | number | Yes | Number of companies to generate (recommended: 5-10) |

### Example Payloads

**US SaaS Companies:**
```json
{
  "niche": "SaaS companies in the US",
  "num_leads": 10
}
```

**Location-Specific Search:**
```json
{
  "niche": "Automation companies and offices in Lahore, Pakistan",
  "num_leads": 5
}
```

**Industry-Specific Search:**
```json
{
  "niche": "Healthcare technology companies in London with 100+ employees",
  "num_leads": 10
}
```

**Niche Targeting:**
```json
{
  "niche": "E-commerce brands in Germany that sell consumer electronics",
  "num_leads": 8
}
```

### Testing via PowerShell

```powershell
Invoke-WebRequest -Uri "YOUR_WEBHOOK_URL" -Method POST -ContentType "application/json" -Body '{"niche": "SaaS companies in the US", "num_leads": 10}'
```

### Important Notes

- Always click "Run Once" in Make.com BEFORE sending the webhook payload
- If the webhook returns "no scenario listening", the scenario isn't in listening mode
- The webhook returns "Accepted" immediately — processing happens asynchronously
- The `niche` field supports natural language — GPT-4o interprets it to find matching companies
