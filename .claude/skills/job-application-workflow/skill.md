---
name: job-application-workflow
description: Orchestrate the complete job application pipeline from discovery to draft. Use when user wants to process job applications end-to-end, run the full application pipeline, or automate job search workflow. Coordinates all other skills for parallel processing.
---

# Job Application Workflow Orchestrator

## Purpose

Coordinate the complete job application pipeline:
1. Discover opportunities (job-scraper)
2. Analyze and filter (keyword-filter, keyword-optimizer)
3. Generate materials (resume-tailoring, cover-letter-generator)
4. Ensure quality (ats-compliance-checker, latex-compiler)
5. Create drafts (draft-application-manager)
6. Track progress (application-tracker)

## When to Use

- User says "Process all job opportunities"
- User says "Run full application pipeline"
- User says "Apply for this job" (single job mode)
- User says "Find and apply for PM jobs"
- Batch processing multiple jobs

## Core Principle: HUMAN REVIEW REQUIRED

**This workflow NEVER auto-submits applications.**

Every application ends in a draft state requiring human review and approval.

## Architecture

### 6-Phase Pipeline

```
Phase 1: Discovery
    └── job-scraper → Find new jobs via Firecrawl

Phase 2: Analysis (Parallel per job)
    ├── keyword-filter → Flag irrelevant requirements
    └── keyword-optimizer → Extract keywords

Phase 3: Generation (Sequential per job)
    ├── job-folder-creator → Create folder structure
    ├── resume-tailoring → Generate tailored resume
    └── cover-letter-generator → Generate cover letter

Phase 4: Quality (Parallel per job)
    ├── ats-compliance-checker → Validate ATS compatibility
    └── latex-compiler → Compile PDFs

Phase 5: Draft Management (Sequential)
    └── draft-application-manager → Create review drafts

Phase 6: Tracking
    └── application-tracker → Update status
```

### Parallel Execution Points
- Multiple jobs analyzed simultaneously (Phase 2)
- Keyword filter + optimizer run in parallel
- ATS check + LaTeX compile run in parallel (Phase 4)

### Sequential Dependencies
- Analysis must complete before generation
- Generation must complete before quality check
- Quality check must complete before draft creation

## Workflow Modes

### Mode 1: Full Pipeline (Discovery to Draft)

**Trigger:** "Run full job search pipeline"

**Process:**
1. Scan for jobs matching preferences (Firecrawl)
2. Filter qualified jobs (score >= 70)
3. Process each in parallel batches
4. Report results

```
Input: User preferences from applicant_info.yaml
Output: N drafts ready for review
```

### Mode 2: Single Job Pipeline

**Trigger:** "Apply for [company] [role]" or paste job description

**Process:**
1. Analyze job description
2. Create folder
3. Generate tailored resume
4. Generate cover letter
5. Compile PDFs
6. Create review draft

```
Input: Job description (text or URL)
Output: 1 draft ready for review
```

### Mode 3: Batch Reprocess

**Trigger:** "Reprocess all pending applications"

**Process:**
1. Find all draft_pending applications
2. Regenerate materials
3. Recompile PDFs
4. Update review drafts

```
Input: Existing job folders
Output: Updated drafts
```

## Pipeline Execution

### Phase 1: Discovery

```yaml
skill: job-scraper
input:
  preferences: from applicant_info.yaml
  sources:
    - linkedin
    - indeed
    - greenhouse_boards
output:
  jobs_found: [list]
  qualified_count: N
```

### Phase 2: Analysis (Parallel)

For each discovered job:
```yaml
parallel:
  - skill: keyword-filter
    input: job_description
    output: score, flags, recommendation

  - skill: keyword-optimizer
    input: job_description
    output: keywords, placement_map
```

Decision gate:
- If score < 50: Skip (NOT_RECOMMENDED)
- If score 50-69: Flag for manual review
- If score >= 70: Continue to generation

### Phase 3: Generation (Sequential)

```yaml
sequence:
  1. skill: job-folder-creator
     input: company, role, job_description
     output: folder_path

  2. skill: resume-tailoring
     input: job_description, keywords, folder_path
     output: resume.tex

  3. skill: cover-letter-generator
     input: job_description, folder_path
     output: cover_letter.tex
```

### Phase 4: Quality (Parallel)

```yaml
parallel:
  - skill: ats-compliance-checker
    input: resume.tex
    output: score, issues

  - skill: latex-compiler
    input: folder_path
    output: resume.pdf, cover_letter.pdf
```

### Phase 5: Draft Management

```yaml
skill: draft-application-manager
input:
  folder_path: from Phase 3
  ats_score: from Phase 4
  company: from job
  role: from job
output:
  DRAFT_REVIEW.md created
  Added to pending queue
```

### Phase 6: Tracking

```yaml
skill: application-tracker
input:
  action: add
  company: from job
  role: from job
  status: draft_pending
  ats_score: from Phase 4
output:
  Application logged
  Stats updated
```

## Error Handling

### Skill Failure Recovery

```yaml
on_error:
  keyword_filter_error:
    action: proceed_with_caution
    note: "Skipped filtering, manual review required"

  compilation_error:
    action: log_and_continue
    note: "LaTeX error, fix manually"

  scraper_error:
    action: retry_once
    fallback: skip_source
```

### Partial Success

If some jobs fail:
1. Complete successful jobs
2. Log failures with reasons
3. Report mixed results
4. Offer retry for failed jobs

## Output Format

### Full Pipeline Result

```json
{
  "pipeline": "full",
  "duration_seconds": 300,
  "discovery": {
    "sources_scraped": 3,
    "jobs_found": 25,
    "qualified": 18,
    "filtered_out": 7
  },
  "processing": {
    "successful": 16,
    "failed": 2,
    "skipped": 0
  },
  "drafts_created": [
    {"company": "Stripe", "role": "PM", "ats_score": 92},
    {"company": "Google", "role": "APM", "ats_score": 88}
  ],
  "failed": [
    {"company": "Startup X", "reason": "LaTeX error"}
  ],
  "next_steps": [
    "Review 16 drafts in their folders",
    "Fix 2 failed applications",
    "Submit when ready"
  ]
}
```

### Summary Report

```
Job Application Pipeline Complete
==================================

Duration: 5 minutes
Jobs Discovered: 25
Qualified (Score >= 70): 18
Drafts Created: 16

Top Opportunities:
1. Stripe - PM (ATS: 92) ⭐
2. Google - APM (ATS: 88) ⭐
3. Shopify - PM (ATS: 85)

Failed (2):
- Startup X: LaTeX compilation error

Action Required:
- Review 16 drafts
- Fix 2 errors

Ready to review?
```

## Performance Targets

| Metric | Target |
|--------|--------|
| Single job processing | < 2 minutes |
| Batch of 5 jobs | < 5 minutes |
| Full pipeline (10 jobs) | < 10 minutes |
| Parallel batch size | 5 jobs |

## Integration

### Orchestrates All Skills
- job-scraper
- keyword-filter
- keyword-optimizer
- job-folder-creator
- resume-tailoring
- cover-letter-generator
- ats-compliance-checker
- latex-compiler
- draft-application-manager
- application-tracker

### Data Flow
```
applicant_info.yaml → All generation skills
job_description → Analysis → Generation → Quality → Draft
application_tracker.csv ← All status updates
```

## Example Usage

### Full Pipeline
**User:** "Run the full job search pipeline"

**Output:**
```
Starting Full Pipeline...

Phase 1: Discovery
- Scanning LinkedIn, Indeed...
- Found 25 jobs matching preferences

Phase 2: Analysis
- Filtering 25 jobs...
- Qualified: 18 (score >= 70)
- Skipped: 7 (low relevance or red flags)

Phase 3-4: Generating & Compiling
- Processing 18 jobs in batches of 5...
- Batch 1: 5/5 complete
- Batch 2: 5/5 complete
- Batch 3: 5/5 complete
- Batch 4: 3/3 complete

Phase 5: Creating Drafts
- 18 drafts created

Phase 6: Updating Tracker
- All applications logged

Pipeline Complete!
==================
Duration: 8 minutes
Drafts Ready: 18

Top 5 Opportunities:
1. Stripe - PM Payments (ATS: 94) ⭐
2. Google - APM (ATS: 92) ⭐
3. Shopify - Product Manager (ATS: 89)
4. Meta - Product Designer (ATS: 87)
5. Amazon - PM (ATS: 85)

Next: Review drafts in jobs/ folder
```

### Single Job
**User:** "Apply for this Stripe PM role: [job description]"

**Output:**
```
Processing: Stripe - Senior PM Payments

Analysis:
- Score: 88/100 (PROCEED)
- Key keywords: payments, API, developer experience

Generation:
- Folder: ./jobs/Stripe - Senior PM Payments/
- Resume tailored (1 page)
- Cover letter generated

Quality:
- ATS Score: 88/100 (GOOD)
- PDFs compiled successfully

Draft Ready!
============
Review at: ./jobs/Stripe - Senior PM Payments/
Check: DRAFT_REVIEW.md for checklist
Submit when ready: [apply_url]
```
