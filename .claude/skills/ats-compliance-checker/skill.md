---
name: ats-compliance-checker
description: Validate resume for Applicant Tracking System (ATS) compliance before submission. Use when checking resume quality, before submitting applications, or when user mentions ATS, resume check, or job submission. Returns detailed compliance score and actionable fixes.
---

# ATS Compliance Checker

## Purpose

Validate that generated resumes are optimized for Applicant Tracking Systems by:
- Checking formatting compatibility
- Verifying keyword presence and density
- Ensuring standard section headers
- Validating file format and structure

## When to Use

- After `resume-tailoring` generates resume.tex
- Before `draft-application-manager` creates draft
- When user asks "Is my resume ATS-friendly?"
- As part of `job-application-workflow` pipeline

## ATS Background

### What is ATS?
Applicant Tracking Systems are software used by 99% of Fortune 500 companies to:
- Parse and store resumes in databases
- Filter candidates by keyword matching
- Rank applicants by criteria match

### Why It Matters
- 75% of resumes are rejected by ATS before human review
- Formatting issues cause parsing failures
- Missing keywords lead to automatic rejection

## 13-Point Compliance Audit

### Critical Issues (50 points total)

#### 1. Contact Info Location (10 pts)
**Check**: Contact info NOT in headers/footers

**Pass**: Name, email, phone in main document body
**Fail**: Information in LaTeX header/footer macros

**Why**: ATS often can't read header/footer content

#### 2. File Format (10 pts)
**Check**: PDF or DOCX format

**Pass**: Clean PDF from LaTeX compilation
**Fail**: Image-based PDF, unusual formats

**Why**: Some ATS can't parse certain file types

#### 3. No Tables or Columns (10 pts)
**Check**: Single-column layout, no complex tables

**Pass**: Standard vertical layout
**Fail**: Two-column design, tables for layout

**Why**: ATS reads left-to-right, tables confuse parsing

#### 4. No Images or Graphics (10 pts)
**Check**: No photos, logos, icons, or graphics

**Pass**: Text-only content
**Fail**: Profile photo, company logos, skill bars

**Why**: ATS cannot parse image content

#### 5. Standard Section Headers (10 pts)
**Check**: Using recognized section names

**Pass**: Experience, Education, Skills, Summary
**Fail**: "My Journey", "What I Know", custom names

**Why**: ATS looks for standard section keywords

### High Priority Issues (30 points total)

#### 6. Keyword Density (10 pts)
**Check**: Job keywords appear 2-3 times each

**Pass**: Natural keyword repetition
**Fail**: Keywords missing or stuffed

**Why**: ATS scores based on keyword frequency

#### 7. Job Title Match (5 pts)
**Check**: Resume headline matches target role

**Pass**: "Product Manager" when applying for PM
**Fail**: Generic title or mismatch

**Why**: Title is heavily weighted in ATS matching

#### 8. Date Format (5 pts)
**Check**: Full month-year format

**Pass**: "January 2022 - Present"
**Fail**: "1/22 - now", "2022-01"

**Why**: ATS may misparse abbreviated dates

#### 9. ATS-Safe Fonts (10 pts)
**Check**: Standard readable fonts

**Pass**: Arial, Calibri, Helvetica, Times New Roman, Georgia
**Fail**: Decorative fonts, custom fonts

**Why**: Unusual fonts may not render or parse correctly

### Medium Priority Issues (20 points total)

#### 10. Abbreviation Handling (5 pts)
**Check**: Spell out first use, abbreviate after

**Pass**: "Project Management Professional (PMP)"
**Fail**: Only "PMP" without expansion

**Why**: ATS may not match abbreviations to full terms

#### 11. Quantified Achievements (5 pts)
**Check**: 80%+ of bullets include metrics

**Pass**: "Increased revenue by 45%"
**Fail**: "Responsible for increasing revenue"

**Why**: Numbers stand out in ATS ranking

#### 12. Action Verbs (5 pts)
**Check**: Strong action verbs start bullets

**Pass**: "Led", "Launched", "Drove", "Increased"
**Fail**: "Responsible for", "Helped with", "Worked on"

**Why**: Action verbs indicate impact, improve ranking

#### 13. Length Compliance (5 pts)
**Check**: 1-2 pages appropriate for experience

**Pass**: 1 page (<5 yrs), 2 pages (5+ yrs)
**Fail**: 3+ pages, or 2 pages for entry-level

**Why**: ATS may truncate long resumes

## Scoring System

### Point Calculation
```
Total = 100 points
- Critical issues: -10 per failure
- High priority: -5 to -10 per failure
- Medium priority: -5 per failure
```

### Score Interpretation
| Score | Rating | Action |
|-------|--------|--------|
| 90-100 | EXCELLENT | Ready to submit |
| 80-89 | GOOD | Minor improvements suggested |
| 70-79 | FAIR | Several fixes needed |
| 60-69 | NEEDS WORK | Significant issues |
| <60 | POOR | Major revision required |

## Output Format

```json
{
  "job_id": "company-role-123",
  "file_checked": "./jobs/Stripe - PM/resume.tex",
  "overall_score": 88,
  "rating": "GOOD",
  "passed": 11,
  "failed": 2,
  "checks": {
    "critical": {
      "contact_location": {"status": "pass", "notes": "In main body"},
      "file_format": {"status": "pass", "notes": "PDF from LaTeX"},
      "no_tables": {"status": "pass"},
      "no_images": {"status": "pass"},
      "standard_headers": {"status": "pass"}
    },
    "high": {
      "keyword_density": {"status": "pass", "found": 18, "target": 15},
      "job_title_match": {"status": "pass"},
      "date_format": {"status": "fail", "issue": "Using 'Jan 2022'"},
      "safe_fonts": {"status": "pass"}
    },
    "medium": {
      "abbreviations": {"status": "pass"},
      "quantified": {"status": "pass", "percentage": 85},
      "action_verbs": {"status": "fail", "issue": "2 bullets start with 'Responsible'"},
      "length": {"status": "pass", "pages": 1}
    }
  },
  "recommendations": [
    {
      "priority": "high",
      "issue": "Date format uses abbreviations",
      "fix": "Change 'Jan 2022' to 'January 2022'"
    },
    {
      "priority": "medium",
      "issue": "2 bullets start with 'Responsible for'",
      "fix": "Rephrase to 'Led...' or 'Managed...'"
    }
  ],
  "keyword_analysis": {
    "found": ["product roadmap", "agile", "stakeholder management"],
    "missing": ["SQL"],
    "density": "3.2%"
  }
}
```

## Integration with Other Skills

### Inputs From
- `resume-tailoring` - Resume.tex to check
- `keyword-optimizer` - Expected keywords

### Outputs To
- `draft-application-manager` - Score for review
- `application-tracker` - ATS score logged

## Example Usage

### Check Resume
**User:** "Check if my resume is ATS-friendly"

**Output:**
```
ATS Compliance Check: Stripe - PM Resume

Overall Score: 88/100 - GOOD

PASSED (11/13):
- Contact info in main body
- PDF format (LaTeX compiled)
- Single-column layout
- No images or graphics
- Standard section headers
- Keywords: 18 found (target: 15)
- Job title matches role
- Safe fonts (Helvetica)
- Abbreviations expanded
- 85% bullets have metrics
- Length: 1 page

FAILED (2/13):
1. Date Format (High Priority)
   Issue: Using "Jan 2022" instead of "January 2022"
   Fix: Spell out full month names

2. Action Verbs (Medium Priority)
   Issue: 2 bullets start with "Responsible for"
   Fix: Rephrase to "Led..." or "Managed..."

Keyword Analysis:
- Found: product roadmap, agile, stakeholder (18 total)
- Missing: SQL (mentioned in job posting)
- Density: 3.2% (optimal: 3-5%)

Recommendation: Fix date format, update 2 bullets,
then ready to submit.
```

### Quick Score
**User:** "What's my ATS score?"

**Output:**
```
ATS Score: 88/100 (GOOD)

Ready to submit with minor fixes.
Run /ats-compliance-checker for full report.
```
