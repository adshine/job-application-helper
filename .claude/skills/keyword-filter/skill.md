---
name: keyword-filter
description: Detect and flag fake, irrelevant, or inflated job requirements in job descriptions. Use when analyzing job postings, before resume tailoring, or when user mentions suspicious job requirements. Flags buzzwords (rockstar, ninja), irrelevant tech stacks, inflated experience requirements, and scam indicators.
---

# Keyword Filter

## Purpose

Protect users from wasting time on poorly-written job descriptions that contain:
- Corporate buzzwords without substance
- Technologies irrelevant to the target role
- Inflated or impossible requirements
- Potential scam indicators
- Toxic culture red flags

## When to Use

- Before tailoring any resume
- When analyzing scraped jobs
- When user asks "Is this job posting legitimate?"
- When processing batch job listings
- As part of `job-application-workflow` pipeline

## Analysis Process

### Step 1: Extract Job Description

Accept job description from:
- Direct text input
- URL (use Firecrawl to scrape)
- Scraped data from `jobs_discovered.csv`

### Step 2: Apply Four-Layer Filtering

#### Layer 1: Buzzword Detection
Flag these terms with severity levels:

**Low Severity** (annoying but not disqualifying):
```
rockstar, ninja, guru, wizard, unicorn, jedi, superhero
synergy, leverage, paradigm shift, disrupt, pivot
bandwidth, circle back, low-hanging fruit, move the needle
```

**Medium Severity** (potential red flags):
```
self-starter (often means no training/support)
go-getter, hustler, grinder
wear many hats (often means understaffed)
fast-paced environment (often means chaotic)
work hard play hard (often means overwork)
like a family (boundary issues red flag)
startup mentality (at non-startup = underpaid)
```

#### Layer 2: Role-Relevance Check

Compare required skills against role type:

**For Product Manager roles, RELEVANT:**
- product roadmap, product strategy, product vision
- stakeholder management, cross-functional
- agile, scrum, kanban, sprint planning
- user research, customer discovery
- requirements gathering, PRD, user stories
- jira, confluence, notion, trello, asana
- A/B testing, analytics, data-driven
- KPIs, OKRs, metrics

**For PM roles, FLAG as IRRELEVANT:**
- kubernetes, docker, terraform (unless Technical PM)
- machine learning algorithms (unless AI PM)
- circuit design, FPGA, embedded systems
- penetration testing, security audits
- sales quotas, cold calling

**For UX Designer roles, RELEVANT:**
- figma, sketch, adobe xd, prototyping
- user research, usability testing
- accessibility, WCAG
- design systems, component libraries
- wireframing, user flows, journey mapping

**For UX roles, FLAG as IRRELEVANT:**
- backend development, database administration
- DevOps, CI/CD pipelines
- machine learning, data science

#### Layer 3: Inflation Detection
Flag with severity "high":
```
- "10+ years experience" for Associate/Junior/Entry roles
- "PhD required" for non-research roles
- "Expert in 10+ technologies"
- "5+ years with technology released 3 years ago"
- Salary not disclosed + vague "competitive compensation"
- Senior skills required but junior title/pay
```

#### Layer 4: Scam Indicators
Flag with severity "critical":
```
- No company name or vague description
- Personal email domains (gmail, yahoo) for business
- "Work from anywhere" + "start immediately" + "no interview"
- Requests for payment, bank details, or SSN
- Too-good-to-be-true salary (2x market rate)
- "Guaranteed income" or "unlimited earning potential"
- Poor grammar/spelling throughout
- Pressure tactics ("apply in next 24 hours")
```

### Step 3: Generate Score and Recommendation

**Scoring:**
- Start at 100 points
- Deduct 2 points per "low" severity flag
- Deduct 10 points per "medium" severity flag
- Deduct 25 points per "high" severity flag
- Deduct 50 points per "critical" severity flag

**Recommendations:**
| Score | Recommendation | Action |
|-------|----------------|--------|
| 90-100 | PROCEED | Legitimate posting, apply |
| 70-89 | PROCEED_WITH_CAUTION | Minor issues, worth applying |
| 50-69 | REVIEW_CAREFULLY | Significant concerns, research company |
| 25-49 | NOT_RECOMMENDED | Major red flags |
| 0-24 | LIKELY_SCAM | Do not apply |

## Output Format

```json
{
  "job_id": "company-role-123",
  "company": "Company Name",
  "role": "Job Title",
  "overall_score": 85,
  "recommendation": "PROCEED_WITH_CAUTION",
  "flags": [
    {
      "type": "buzzword",
      "text": "rockstar developer",
      "severity": "low",
      "location": "job description paragraph 2"
    },
    {
      "type": "inflation",
      "text": "10+ years for Associate PM",
      "severity": "high",
      "location": "requirements section"
    }
  ],
  "relevant_keywords": [
    "product roadmap",
    "agile",
    "stakeholder management",
    "user research"
  ],
  "irrelevant_keywords": [
    "kubernetes",
    "terraform"
  ],
  "missing_from_experience": [
    "SQL expertise (basic vs advanced)"
  ],
  "reasoning": "Good PM role at established company. Has inflated experience requirement (10+ years for Associate level) which is common but negotiable. One buzzword detected but overall legitimate posting."
}
```

## Integration with Other Skills

### Called By
- `job-scraper` - Analyze discovered jobs
- `resume-tailoring` - Before generating tailored resume
- `job-application-workflow` - Pipeline step

### Outputs To
- `keyword-optimizer` - Pass `relevant_keywords`
- `draft-application-manager` - Include flags in review notes
- `application-tracker` - Store analysis results

## Example Usage

### Legitimate PM Role
**Input:** "We're looking for a Product Manager to own our payments roadmap..."

**Output:**
```
Score: 95 - PROCEED

Relevant Keywords Found:
- product roadmap
- cross-functional
- stakeholder management
- agile development

No significant red flags.
Ready for resume tailoring.
```

### Buzzword-Heavy Posting
**Input:** "Looking for a rockstar ninja to disrupt the paradigm..."

**Output:**
```
Score: 72 - PROCEED_WITH_CAUTION

Flags:
- "rockstar" (low) - corporate buzzword
- "ninja" (low) - corporate buzzword
- "disrupt the paradigm" (low) - meaningless
- "fast-paced environment" (medium) - potential chaos
- "wear many hats" (medium) - understaffed

Recommendation: Job may be legitimate but company
culture could be concerning. Research on Glassdoor.
```

### Inflated Requirements
**Input:** "Associate PM: 10+ years experience, PhD preferred..."

**Output:**
```
Score: 45 - NOT_RECOMMENDED

Flags:
- "10+ years for Associate" (high) - impossible requirement
- "PhD preferred" (high) - inflation for entry role
- No salary range (medium) - compensation red flag

Recommendation: Requirements are unrealistic for
Associate-level role. Skip or apply with caution.
```

### Potential Scam
**Input:** "Work from home, $200K guaranteed, start today, send SSN..."

**Output:**
```
Score: 5 - LIKELY_SCAM

Critical Flags:
- "guaranteed income" (critical) - scam indicator
- "send SSN" (critical) - identity theft risk
- "start today no interview" (critical) - scam pattern
- Personal email domain (high) - unprofessional

DO NOT APPLY. This posting has multiple scam indicators.
```

## Files in This Skill

- `skill.md` - This file
- `blacklists.yaml` - Buzzword and scam indicator lists
- `role_relevance.yaml` - Role-specific keyword mappings
