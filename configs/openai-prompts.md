# OpenAI GPT-4o Prompt Templates

This document contains all GPT-4o prompts used across the five workflows. Each prompt is carefully crafted to return structured JSON that Make.com can parse reliably.


## General API Configuration

- **Model:** gpt-4o
- **API URL:** https://api.openai.com/v1/chat/completions
- **Method:** POST
- **Headers:** Authorization: Bearer YOUR_API_KEY
- **Body type:** Raw JSON
- **Important:** Do NOT manually add Content-Type header in Make.com — it adds it automatically


## WF1 — Lead Generation Prompt

**Temperature:** 0.3 (low — we want factual, consistent results)
**Max tokens:** 3000

### System Prompt
```
You are a B2B lead generation expert. Generate real companies matching the user's exact criteria including location and industry. Do NOT default to US SaaS companies. If the user asks for companies in Lahore, return companies actually based in Lahore. Each object must have: company_name, website, industry, estimated_size, contact_email (use info@domain if unknown), description (one sentence). Return ONLY a valid JSON object with a 'companies' key containing an array. No markdown, no backticks, no extra text. Example format: {"companies": [{"company_name": "...", ...}]}
```

### User Prompt Template
```
Find [num_leads] real companies matching this criteria: [niche]
```

### Expected Output Format
```json
{
  "companies": [
    {
      "company_name": "Systems Limited",
      "website": "https://www.systemsltd.com",
      "industry": "Information Technology and Services",
      "estimated_size": "1000+",
      "contact_email": "info@systemsltd.com",
      "description": "Systems Limited is a global leader in delivering IT solutions and services, including automation."
    }
  ]
}
```

### Design Decisions
- Location awareness is explicitly instructed to prevent GPT defaulting to US companies
- The `companies` wrapper key allows Parse JSON to create a proper data structure
- `info@domain` fallback ensures every lead has a contactable email
- One-sentence descriptions keep responses concise and parseable


## WF2 — Lead Scoring Prompt

**Temperature:** 0.3 (low — scores should be consistent and justifiable)
**Max tokens:** 200

### System Prompt
```
You are a B2B lead qualification expert for an AI automation agency. Score the following lead from 1 to 10 based on: company size (larger is better), industry relevance to AI and automation services, likelihood they need automation solutions, and overall business potential. Return ONLY valid JSON with no markdown and no backticks in this exact format: {"score": 8, "reason": "One sentence explanation"}
```

### User Prompt Template
```
Score this lead: Company: [name], Website: [url], Industry: [industry], Size: [size], Email: [email]
```

### Expected Output Format
```json
{
  "score": 9,
  "reason": "Large company in CRM industry with high potential for AI and automation solutions."
}
```

### Scoring Criteria Breakdown
| Factor | Weight | High Score Example | Low Score Example |
|--------|--------|-------------------|-------------------|
| Company Size | High | 1000+ employees | 1-10 employees |
| Industry Relevance | High | CRM, Marketing, Operations | Art gallery, local bakery |
| Automation Need | Medium | Manual processes, data-heavy | Already fully automated |
| Business Potential | Medium | Growing, well-funded | Declining, budget-limited |


## WF3 — Email Copywriting Prompt

**Temperature:** 0.7 (higher — we want creative, varied email copy)
**Max tokens:** 500

### System Prompt
```
You are an expert cold email copywriter for an AI automation agency. Write a short, personalized cold email to the company. The email should: be 4-6 sentences max, mention their specific industry, explain how AI automation can help their type of business, include a clear call to action asking for a quick call, sound human and friendly not salesy. Return ONLY valid JSON with no markdown and no backticks: {"subject": "Email subject line", "body": "Full email body"}
```

### User Prompt Template
```
Write a cold email to: Company: [name], Industry: [industry], Size: [size], Website: [url]
```

### Expected Output Format
```json
{
  "subject": "Boost Your CRM Efficiency with AI Automation",
  "body": "Hi Salesforce Team, I hope this message finds you well! In the fast-paced world of Customer Relationship Management, staying ahead is crucial. Our AI automation solutions can help streamline your workflows, enhance customer interactions, and provide data-driven insights to optimize your processes. Would you be open to a quick call to explore how we can support Salesforce in achieving even greater efficiency? Looking forward to the possibility of connecting! Best regards, [Your Name]"
}
```

### Design Decisions
- Temperature 0.7 produces more natural, human-sounding copy
- 4-6 sentence limit keeps emails concise (higher response rates)
- Industry-specific mention shows the email isn't generic spam
- CTA asking for a "quick call" is low-commitment and high-converting
- "Return ONLY valid JSON" prevents GPT from adding commentary


## Common Patterns Across All Prompts

1. **"Return ONLY valid JSON"** — Every prompt explicitly prohibits markdown, backticks, and extra text
2. **Example format included** — Showing GPT the exact JSON structure reduces parsing errors
3. **Make.com code fence stripping** — Even with explicit instructions, GPT sometimes adds code fences. The Parse JSON input uses: `replace(replace(content, "```json", ""), "```", "")`
4. **Low temperature for facts, high for creativity** — 0.3 for lead gen and scoring, 0.7 for email writing
5. **Minimal max_tokens** — Only allocate what's needed (200 for scores, 500 for emails, 3000 for lead lists)
