---
name: application-tracker
description: Track job application status and progress across all applications. Use when user asks about application status, progress, or wants to see dashboard of applications. Maintains CSV records and generates progress reports.
---

# Application Tracker

## Purpose

Track and analyze job application progress:
- Record all applications and their status
- Generate progress reports and analytics
- Identify follow-up opportunities
- Provide conversion metrics

## When to Use

- User asks "How many applications have I submitted?"
- User asks "What's the status of my applications?"
- User asks "Show my application dashboard"
- After submitting an application (update status)
- As part of `job-application-workflow` pipeline

## Data Storage

### Tracking File: `data/application_tracker.csv`

```csv
id,company,role,location,status,ats_score,created_date,submitted_date,last_updated,source,apply_url,notes
1,Stripe,Senior PM Payments,Remote,submitted,88,2025-01-15,2025-01-15,2025-01-15,linkedin,https://...,Applied via Lever
2,Google,APM,Mountain View,interview_scheduled,92,2025-01-14,2025-01-14,2025-01-16,direct,https://...,Phone screen Jan 20
3,Shopify,Product Manager,Toronto,draft_pending,85,2025-01-15,,2025-01-15,indeed,https://...,Awaiting review
```

## Status Pipeline

```
discovered → analyzed → draft_pending → submitted →
  → under_review → interview_scheduled → interview_completed →
    → offer_received
    → rejected
  → no_response
  → withdrawn
```

### Status Definitions

| Status | Description |
|--------|-------------|
| `discovered` | Job found, not yet processed |
| `analyzed` | Keyword filter/analysis complete |
| `draft_pending` | Resume/cover letter generated, awaiting review |
| `submitted` | Application submitted |
| `under_review` | Confirmed receipt by company |
| `interview_scheduled` | Interview date set |
| `interview_completed` | Interview done, awaiting decision |
| `offer_received` | Received job offer |
| `rejected` | Rejected at any stage |
| `no_response` | No response after reasonable time |
| `withdrawn` | Applicant withdrew application |

## Commands

### Add Application
```yaml
action: add
data:
  company: "Stripe"
  role: "Senior PM"
  location: "Remote"
  status: "draft_pending"
  ats_score: 88
  source: "linkedin"
  apply_url: "https://..."
```

### Update Status
```yaml
action: update
id: 1
status: "submitted"
notes: "Submitted via Lever portal"
```

### List Applications
```yaml
action: list
filters:
  status: "submitted"  # Optional
  company: "Stripe"    # Optional
  date_range: "7d"     # Optional
```

### Get Analytics
```yaml
action: analytics
period: "30d"  # Or "7d", "all"
```

## Analytics Generated

### Summary Metrics
```yaml
total_applications: 25
status_breakdown:
  draft_pending: 3
  submitted: 15
  under_review: 4
  interview_scheduled: 2
  rejected: 1
conversion_rates:
  submission_rate: 88%      # draft → submitted
  response_rate: 40%        # submitted → response
  interview_rate: 20%       # submitted → interview
  offer_rate: 5%            # submitted → offer
average_response_time: 7 days
```

### Source Performance
```yaml
sources:
  linkedin:
    applications: 12
    response_rate: 45%
    interview_rate: 25%
  direct:
    applications: 8
    response_rate: 50%
    interview_rate: 30%
  indeed:
    applications: 5
    response_rate: 20%
    interview_rate: 10%
```

### ATS Score Correlation
```yaml
ats_score_analysis:
  applications_90_plus:
    count: 8
    response_rate: 60%
  applications_80_89:
    count: 12
    response_rate: 35%
  applications_below_80:
    count: 5
    response_rate: 15%
insight: "Higher ATS scores correlate with better response rates"
```

## Output Format

### Dashboard View
```
Application Tracker Dashboard
=============================
Period: Last 30 Days

SUMMARY
-------
Total Applications: 25
Submitted: 15
Responses: 6 (40%)
Interviews: 3 (20%)
Offers: 0

PIPELINE STATUS
---------------
draft_pending     ███░░ 3
submitted         ████████████░░░ 15
under_review      ████░░░░░░░░░░░ 4
interview         ██░░░░░░░░░░░░░ 2
rejected          █░░░░░░░░░░░░░░ 1

TOP OPPORTUNITIES
-----------------
1. Google APM - Interview Jan 20 ⭐
2. Stripe PM - Under Review
3. Shopify PM - Under Review

NEEDS ATTENTION
---------------
- 3 applications pending review
- 2 applications with no response (14+ days)

SOURCE PERFORMANCE
------------------
Direct:    50% response rate (best)
LinkedIn:  45% response rate
Indeed:    20% response rate
```

### CSV Export
```
action: export
format: csv
output: data/application_report_2025-01.csv
```

## Follow-Up Reminders

### Auto-flag for follow-up:
- No response after 7 days → Flag for follow-up
- No response after 14 days → Flag as "no_response"
- Interview completed + 5 days → Suggest thank-you/check-in

### Follow-up Suggestions
```yaml
follow_ups_needed:
  - company: "Meta"
    role: "Product Designer"
    days_since_submission: 10
    suggestion: "Send follow-up email"
  - company: "Amazon"
    role: "PM"
    last_action: "interview_completed"
    days_since: 5
    suggestion: "Send thank-you note"
```

## Integration with Other Skills

### Updates From
- `job-folder-creator` - New application created
- `draft-application-manager` - Draft status
- Human updates - Submission, interview status

### Provides Data To
- Dashboard views
- Analytics reports
- Follow-up reminders

## Example Usage

### View Dashboard
**User:** "Show my application tracker"

**Output:**
```
Application Dashboard
====================

📊 OVERALL STATS (Last 30 Days)
------------------------------
Total: 25 applications
Submitted: 15
Response Rate: 40%
Interview Rate: 20%

📈 PIPELINE
-----------
Draft Pending:     ███ 3
Submitted:         ████████████ 15
Under Review:      ████ 4
Interview:         ██ 2
Rejected:          █ 1

⭐ ACTIVE OPPORTUNITIES
-----------------------
1. Google APM
   Status: Interview Scheduled (Jan 20)
   ATS: 92/100

2. Stripe PM
   Status: Under Review
   Submitted: 3 days ago

3. Shopify PM
   Status: Under Review
   Submitted: 5 days ago

⚠️ NEEDS ATTENTION
-------------------
• 3 drafts awaiting review
• 2 apps need follow-up (14+ days)

Run /application-tracker analytics for detailed report
```

### Update Status
**User:** "I submitted the Stripe application"

**Output:**
```
Status Updated!

Company: Stripe
Role: Senior PM Payments
Status: draft_pending → submitted
Updated: 2025-01-15

Tracking:
- Submission logged
- Will flag for follow-up in 7 days if no response

Current Stats:
- Submitted this week: 5
- Total active applications: 18
```

### Get Analytics
**User:** "Show my application analytics"

**Output:**
```
Application Analytics (Last 30 Days)
===================================

CONVERSION FUNNEL
-----------------
Discovered:        45 jobs
Analyzed:          40 (89%)
Drafted:           28 (70%)
Submitted:         25 (89%)
Got Response:      10 (40%)
Got Interview:      5 (20%)
Got Offer:          0 (0%)

INSIGHTS
--------
• Your response rate (40%) is above average (30%)
• ATS scores 90+ have 2x better response rate
• Direct applications perform best (50% response)
• LinkedIn has high volume but moderate success

RECOMMENDATIONS
---------------
1. Focus more on direct applications
2. Aim for ATS scores 90+ before submitting
3. Follow up on 3 pending applications

TIME TO RESPONSE
----------------
Average: 7 days
Fastest: 2 days (Google)
Slowest: 14 days (Amazon)
```
