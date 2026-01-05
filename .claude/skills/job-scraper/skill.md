---
name: job-scraper
description: Scrape job postings from LinkedIn, Indeed, Greenhouse, and other job boards using Firecrawl MCP. Use when user wants to find jobs, search for opportunities, or discover new job postings matching their preferences.
---

# Job Scraper

## Purpose

Discover and scrape job postings from major job boards and company career pages using Firecrawl MCP tools. Extract structured job data and save to `jobs_discovered.csv` for processing.

## When to Use

- User says "Find jobs for me"
- User says "Search for [role] jobs in [location]"
- User says "Scrape jobs from [company] careers page"
- Daily/scheduled job discovery
- Part of `job-application-workflow` pipeline

## Prerequisites

- Firecrawl API key configured in `applicant_info.yaml`
- Firecrawl MCP server running (configured in `.mcp.json`)

## MCP Tools Available

### Firecrawl Tools
- `mcp__firecrawl__scrape` - Scrape a single URL and extract content
- `mcp__firecrawl__crawl` - Crawl multiple pages from a starting URL
- `mcp__firecrawl__map` - Map all URLs on a website

## Scraping Process

### Step 1: Load User Preferences

Read `applicant_info.yaml` to get:
```yaml
job_preferences:
  target_roles: [list of roles]
  target_locations: [list of locations]
  experience_years: number
  salary_expectations: {min, max, currency}
```

### Step 2: Build Search Queries

Create search URLs for each job board:

**LinkedIn Jobs:**
```
https://www.linkedin.com/jobs/search/?keywords={role}&location={location}
```

**Indeed:**
```
https://www.indeed.com/jobs?q={role}&l={location}
```

**Greenhouse (Company careers):**
```
https://boards.greenhouse.io/{company}
```

**Lever (Company careers):**
```
https://jobs.lever.co/{company}
```

### Step 3: Scrape Job Listings

For each search URL, use Firecrawl to extract job data:

```
mcp__firecrawl__scrape({
  url: "https://linkedin.com/jobs/search/?keywords=product+manager&location=toronto",
  formats: ["markdown", "html"]
})
```

### Step 4: Parse Job Data

Extract structured data from scraped content:

```yaml
job:
  id: unique_identifier
  title: "Product Manager"
  company: "Company Name"
  location: "Toronto, Canada"
  job_type: "Full-time"
  experience_level: "Mid-Senior"
  salary_range: "$100K - $150K"
  posted_date: "2025-01-15"
  apply_url: "https://..."
  description: |
    Full job description text...
  requirements:
    - Requirement 1
    - Requirement 2
  source: "linkedin"
  scraped_at: "2025-01-15T10:00:00Z"
```

### Step 5: Filter by Preferences

Compare each job against user preferences:
- Role title matches target_roles
- Location matches target_locations (or is Remote)
- Experience requirements are reasonable
- Salary (if listed) meets expectations

### Step 6: Save to CSV

Append discovered jobs to `data/jobs_discovered.csv`:

```csv
id,title,company,location,job_type,salary_range,posted_date,apply_url,source,scraped_at,status
```

## Supported Job Boards

### Direct Scraping
| Platform | URL Pattern | Notes |
|----------|-------------|-------|
| LinkedIn | linkedin.com/jobs | May require login for full data |
| Indeed | indeed.com/jobs | Good for keyword search |
| Glassdoor | glassdoor.com/Job | Includes salary estimates |

### Company Career Pages (ATS)
| ATS | URL Pattern | Notes |
|-----|-------------|-------|
| Greenhouse | boards.greenhouse.io/{company} | Clean structured data |
| Lever | jobs.lever.co/{company} | Easy to parse |
| Workday | {company}.wd5.myworkdayjobs.com | Complex structure |
| iCIMS | careers-{company}.icims.com | Varies by company |

### Startup Job Boards
| Platform | URL Pattern | Notes |
|----------|-------------|-------|
| Wellfound | wellfound.com/jobs | Startup-focused |
| Y Combinator | ycombinator.com/jobs | YC companies |
| Weworkremotely | weworkremotely.com | Remote jobs |

## Output Format

### Single Job Result
```json
{
  "status": "success",
  "job": {
    "id": "linkedin-pm-123456",
    "title": "Senior Product Manager",
    "company": "Stripe",
    "location": "Remote (US)",
    "salary_range": "$150K - $200K",
    "apply_url": "https://...",
    "description": "...",
    "match_score": 92,
    "match_reasons": [
      "Role matches: Product Manager",
      "Location matches: Remote",
      "Experience level appropriate"
    ]
  }
}
```

### Batch Discovery Result
```json
{
  "status": "success",
  "summary": {
    "urls_scraped": 10,
    "jobs_found": 45,
    "jobs_matched": 23,
    "jobs_filtered": 22
  },
  "matched_jobs": [
    { "id": "...", "title": "...", "company": "...", "match_score": 95 },
    { "id": "...", "title": "...", "company": "...", "match_score": 88 }
  ],
  "filtered_reasons": {
    "location_mismatch": 12,
    "experience_too_high": 8,
    "role_irrelevant": 2
  }
}
```

## Rate Limiting

Be respectful of job boards:
- **LinkedIn**: Max 5 requests per minute
- **Indeed**: Max 10 requests per minute
- **Company sites**: Max 20 requests per minute

Implement delays between requests:
```python
import time
time.sleep(2)  # 2 second delay between requests
```

## Error Handling

### Common Issues

**403 Forbidden:**
- Job board blocked the request
- Try different user-agent or wait and retry

**CAPTCHA Required:**
- Cannot bypass CAPTCHA
- Flag job for manual discovery
- Suggest user visit directly

**Rate Limited:**
- Wait 60 seconds and retry
- Reduce batch size

**Empty Results:**
- Search terms may be too specific
- Try broader search
- Check if job board structure changed

## Integration with Other Skills

### Outputs To
- `keyword-filter` - Analyze job descriptions for red flags
- `job-application-workflow` - Part of discovery phase

### Stores Data In
- `data/jobs_discovered.csv` - All discovered jobs
- Memory MCP - Cache recent scrapes

## Example Usage

### Find Jobs by Role
**User:** "Find Product Manager jobs in Toronto"

**Process:**
1. Load preferences from applicant_info.yaml
2. Build LinkedIn and Indeed search URLs
3. Scrape job listings
4. Parse and filter by location
5. Save to jobs_discovered.csv
6. Return top matches

**Output:**
```
Job Discovery Complete!

Searched: LinkedIn, Indeed
Jobs Found: 45
Matches: 23 (met your criteria)

Top Opportunities:
1. Senior PM - Shopify (Toronto) - $140K-180K
2. Product Manager - Stripe (Remote) - $150K-200K
3. APM - Google (Toronto) - $120K-150K

23 jobs saved to data/jobs_discovered.csv
Ready to analyze? Use /keyword-filter
```

### Scrape Company Careers
**User:** "Scrape all jobs from Stripe careers page"

**Process:**
1. Navigate to jobs.lever.co/stripe
2. Crawl all job listing pages
3. Extract job details
4. Filter by target roles
5. Save matches

**Output:**
```
Stripe Careers Scraped!

Total Jobs: 87
Matching Your Roles: 12

Product Manager roles found:
- Senior PM, Payments
- PM, Developer Experience
- PM, Atlas
...

12 jobs saved. Ready to process?
```

## Security Notes

- Never store scraped HTML in version control
- Respect robots.txt where applicable
- Don't scrape private or behind-login pages
- Rate limit requests to avoid IP bans
