# WF5 — Daily Report

## Overview

Every morning at 9 AM, this workflow counts the previous day's leads found, emails sent, and replies received, then posts a summary to the #lead-reports Slack channel. Uses Numeric Aggregators to collapse multiple bundles into single counts.

## Module Chain

```
Module 1 (Schedule - Daily at 9 AM)
    |
    v
Module 2 (Google Sheets - Search Leads by date)
    |
    v
Module 3 (Numeric Aggregator - Count leads)
    |
    v
Module 4 (Google Sheets - Search Emails sent by date)
    |
    v
Module 5 (Numeric Aggregator - Count emails)
    |
    v
Module 6 (Slack - Post daily report to #lead-reports)
```

## Module Details

### Module 1 — Schedule

- **Type:** Schedule (Basic trigger)
- **Frequency:** Every day at 9:00 AM
- **Purpose:** Triggers the report automatically each morning

### Module 2 — Google Sheets: Search Rows (Leads)

- **Type:** Google Sheets > Search Rows
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Leads
- **Filter:** Date Found contains yesterday's date
- **Maximum returned rows:** 100

**Date Filter:**
```
formatDate(addDays(now, -1), "YYYY-MM-DD")
```
This generates yesterday's date in YYYY-MM-DD format and matches it against the Date Found column.

### Module 3 — Numeric Aggregator (Lead Count)

- **Type:** Tools > Numeric Aggregator
- **Source module:** Module 2 (Google Sheets Search)
- **Aggregate function:** COUNT
- **Purpose:** Collapses all lead bundles into a single count number

**Why an Aggregator?** Without it, every module after the search runs once per bundle. If 10 leads were found, Slack would post 10 messages. The Aggregator combines them into one bundle with the total count.

### Module 4 — Google Sheets: Search Rows (Emails)

- **Type:** Google Sheets > Search Rows
- **Spreadsheet:** AI Lead Generation Tracker
- **Sheet:** Emails
- **Filter:** Sent At contains yesterday's date
- **Maximum returned rows:** 100

### Module 5 — Numeric Aggregator (Email Count)

- **Type:** Tools > Numeric Aggregator
- **Source module:** Module 4
- **Aggregate function:** COUNT

### Module 6 — Slack: Create a Message

- **Type:** Slack > Create a Message
- **Channel:** #lead-reports

**Message Template:**
```
Daily Lead Generation Report
Date: [yesterday's date]

Leads Found Yesterday: [lead_count]
Emails Sent Yesterday: [email_count]

Status: System running normally
```

**Value Mapping:**
- Lead count: From Module 3 aggregator result
- Email count: From Module 5 aggregator result
- Date: `formatDate(addDays(now, -1), "YYYY-MM-DD")`

## Sample Slack Output

```
Daily Lead Generation Report
Date: 2026-03-30

Leads Found Yesterday: 10
Emails Sent Yesterday: 3

Status: System running normally
```

## Lessons Learned

- Google Sheets Search Rows returns multiple bundles — Numeric Aggregator is essential to prevent Slack from posting once per bundle
- Make.com limits one Numeric Aggregator per source module — that's why we need separate aggregators for leads and emails
- Date format in Google Sheets must be compatible with the filter format — use "contains" operator with YYYY-MM-DD for flexible matching
- The `addDays(now, -1)` function reliably gets yesterday's date regardless of timezone
