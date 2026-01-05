---
name: resume-tailoring
description: Generate tailored resumes from job descriptions. Use when user provides a job posting, asks to apply for a job, mentions resume customization, or wants to tailor application materials. Creates LaTeX source files optimized for the specific role.
---

# Resume Tailoring

## Purpose

Generate a highly tailored resume for a specific job posting by:
1. Loading applicant data from `applicant_info.yaml`
2. Analyzing job requirements
3. Filtering keywords (via keyword-filter)
4. Matching experience to job needs
5. Generating ATS-optimized LaTeX document

## When to Use

- User provides a job description (text or URL)
- User says "Apply for [company/role]"
- User says "Tailor resume for [job posting]"
- After `job-folder-creator` creates folder
- As part of `job-application-workflow` pipeline

## Critical Data Integrity Rules

### NEVER Fabricate
- Experience not in `applicant_info.yaml`
- Skills not actually possessed
- Metrics or achievements not documented
- Company names or job titles
- Dates of employment
- Educational credentials

### ONLY Use Data From
1. `applicant_info.yaml` - Primary source
2. Job description - For keyword matching

### When Requirements Don't Match
- Flag the gap in `application_notes.md`
- Suggest transferable skills that ARE real
- NEVER invent experience
- Recommend whether to apply despite gaps

## Tailoring Process

### Step 1: Load Applicant Data

Read `applicant_info.yaml` to get:
```yaml
personal:
  full_name: "..."
  email: "..."
  # etc.
professional_summary:
  product_manager: "..."  # Role-specific summaries
experience:
  - company: "..."
    bullets: [...]
skills:
  technical: [...]
  # etc.
```

### Step 2: Analyze Job Description

Extract and categorize:
```yaml
company: "Company Name"
role: "Job Title"
location: "City, Country"
role_type: "APM | PM | Senior PM | UX Designer"
experience_level: "Entry | Mid | Senior"
required_skills: [list]
preferred_skills: [list]
responsibilities: [list]
industry: "Fintech | Enterprise | Healthcare"
```

### Step 3: Run Keyword Optimization

Get keyword analysis:
```yaml
must_have_keywords: [...]
nice_to_have_keywords: [...]
action_verbs: [...]
placement_map:
  summary: [keywords for summary]
  skills: [keywords for skills section]
  experience: [keywords for bullets]
```

### Step 4: Match Experience to Requirements

For each job requirement:
1. Search `applicant_info.yaml` experience for match
2. If match found: highlight it
3. If partial match: note as transferable
4. If no match: flag as gap

```yaml
matches:
  - requirement: "Product roadmapping"
    experience: "Managed product roadmap for 3 product lines"
    match_type: "direct"
  - requirement: "SQL expertise"
    experience: "Data analysis using spreadsheets"
    match_type: "transferable"
gaps:
  - requirement: "5 years PM experience"
    status: "Have 3 years, 2 as designer with PM overlap"
```

### Step 5: Select Professional Summary

Choose appropriate summary from `applicant_info.yaml`:
- For PM roles: `professional_summary.product_manager`
- For APM roles: `professional_summary.associate_pm`
- For UX roles: `professional_summary.product_designer`

Customize with:
- Company name reference (optional)
- Role-specific keywords
- Relevant industry mention

### Step 6: Order Experience

Prioritize bullets based on:
1. Direct match to requirements (highest)
2. Relevant metrics and outcomes
3. Similar responsibilities
4. Transferable skills

### Step 7: Generate LaTeX Resume

Apply X, Y, Z formula to bullets:
**Accomplished [X] as measured by [Y] by doing [Z]**

**Before (Activity-based):**
> "Designed dashboard interface"

**After (Impact-based):**
> "Led product strategy for dashboard, increasing customer activation by 45%"

### Step 8: Output Files

Create in job folder:
1. `resume.tex` - Tailored LaTeX source
2. Update `application_notes.md` with tailoring decisions

## LaTeX Resume Structure

```latex
\documentclass[11pt,a4paper]{article}
% Packages and formatting...

\begin{document}

% Header with contact info
\begin{center}
{\LARGE \textbf{[Full Name]}}\\
[email] | [phone] | [location]\\
LinkedIn: [url] | Portfolio: [url]
\end{center}

% Professional Summary
\section*{Professional Summary}
[Tailored summary]

% Skills Section
\section*{Technical Skills}
\textbf{Product Management:} [PM skills]\\
\textbf{Tools:} [Tools list]\\
\textbf{Technical:} [Technical skills]

% Experience Section
\section*{Professional Experience}
\subsection*{[Job Title] | [Company] | [Dates]}
\begin{itemize}
\item [X, Y, Z bullet 1]
\item [X, Y, Z bullet 2]
\item [X, Y, Z bullet 3]
\end{itemize}

% Education
\section*{Education}
\textbf{[Degree]} | [School] | [Date]

\end{document}
```

## Output Format

```json
{
  "status": "success",
  "resume": {
    "path": "./jobs/Stripe - PM/resume.tex",
    "length": "1 page",
    "word_count": 485
  },
  "tailoring": {
    "summary_type": "product_manager",
    "keywords_included": 18,
    "experience_bullets": 12,
    "skills_highlighted": 15
  },
  "matches": {
    "direct": 8,
    "transferable": 4,
    "gaps": 2
  },
  "gaps_flagged": [
    "SQL expertise - suggested highlighting data analysis",
    "5 years PM - noted 3 years direct + 2 years adjacent"
  ],
  "next_step": "Run latex-compiler to generate PDF"
}
```

## Quality Checklist

Before completing, verify:
- [ ] Professional summary matches role type
- [ ] Keywords from job description included naturally
- [ ] All experience is from `applicant_info.yaml`
- [ ] Metrics are accurate from source
- [ ] Bullets follow X, Y, Z formula
- [ ] Skills section prioritized for role type
- [ ] No fabricated information
- [ ] Single page (2 max for senior)
- [ ] LaTeX compiles without errors

## Integration with Other Skills

### Inputs From
- `job-folder-creator` - Folder path
- `keyword-optimizer` - Keywords and placement map
- `keyword-filter` - Relevant vs irrelevant keywords

### Outputs To
- `latex-compiler` - Resume.tex for PDF compilation
- `ats-compliance-checker` - Resume for validation
- `cover-letter-generator` - Shared context

## Example Usage

### Tailor Resume
**User:** "Tailor my resume for this Stripe PM role"

**Process:**
1. Load data from applicant_info.yaml
2. Analyze Stripe job description
3. Extract keywords (payments, API, developer experience)
4. Match experience to requirements
5. Generate tailored resume.tex

**Output:**
```
Resume Tailored for Stripe - Senior PM Payments

Summary: Using "product_manager" summary type
Keywords Included: 18 (matched to job posting)

Experience Highlighted:
1. [Current Company] - 4 bullets (2 direct matches)
2. [Previous Company] - 3 bullets (fintech relevant)
3. [First Company] - 2 bullets (metrics-focused)

Skills Prioritized For PM:
1. Product Roadmapping, Stakeholder Management
2. Agile, Scrum, Sprint Planning
3. A/B Testing, Analytics
4. Technical: API understanding, SQL basics

Gaps Identified:
- "Payments experience" - Highlighted adjacent fintech work
- "5 years PM" - Noted 3 years PM + 2 years UX with PM overlap

File Created: ./jobs/Stripe - PM/resume.tex

Next: Run /latex-compiler to generate PDF
```
