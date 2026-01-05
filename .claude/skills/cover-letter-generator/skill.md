---
name: cover-letter-generator
description: Generate tailored cover letters from job descriptions. Use when user wants a cover letter, asks to complete an application, or after resume tailoring. Creates professional LaTeX cover letter optimized for the specific role.
---

# Cover Letter Generator

## Purpose

Generate a professional, tailored cover letter by:
1. Loading applicant data from `applicant_info.yaml`
2. Extracting company and role context
3. Highlighting 2-3 most relevant achievements
4. Creating compelling, personalized content
5. Outputting ATS-friendly LaTeX document

## When to Use

- After `resume-tailoring` completes
- User says "Write a cover letter for [company]"
- User says "Complete my application"
- As part of `job-application-workflow` pipeline

## Critical Rules

### NEVER Fabricate
- Claims about interest you don't have data for
- Achievements not in `applicant_info.yaml`
- Company knowledge you haven't verified
- Fake enthusiasm or connections

### ALWAYS Maintain
- Professional, sincere tone
- Authentic voice (not generic AI-sounding)
- Accurate representation of experience
- Proper business letter format

## Cover Letter Structure

### Format (Max 1 Page)

```
[Your Name]
[Your Address]
[City, State ZIP]
[Email] | [Phone]

[Date]

[Hiring Manager Name if known]
[Company Name]
[Company Address if known]

Dear [Hiring Manager/Hiring Team],

[Opening Paragraph - Hook + Why This Company]

[Body Paragraph 1 - Achievement #1 with Impact]

[Body Paragraph 2 - Achievement #2 with Relevance]

[Closing Paragraph - Call to Action]

Sincerely,
[Your Name]
```

### Word Limits
- **Opening**: 2-3 sentences (50-75 words)
- **Body**: 2 paragraphs (150-200 words total)
- **Closing**: 2-3 sentences (40-60 words)
- **Total**: ~300-350 words

## Generation Process

### Step 1: Load Context

From `applicant_info.yaml`:
```yaml
personal:
  full_name: "..."
  email: "..."
  phone: "..."
  location: {...}
experience:
  - bullets: [achievements to reference]
```

From job description:
```yaml
company: "Company Name"
role: "Job Title"
key_requirements: [...]
company_mission: "..."  # If mentioned
```

### Step 2: Craft Opening Paragraph

**Purpose**: Hook + Why this specific company/role

**Template**:
```
I am writing to express my interest in the [Role] position at
[Company]. With [X years] of experience in [relevant field],
I am excited about the opportunity to [specific contribution
aligned with company/role].
```

**Personalization Tips**:
- Reference specific company product/mission if known
- Mention something unique about the role
- Avoid generic "I saw your job posting"

### Step 3: Body Paragraph 1 - Best Achievement

Select the MOST relevant achievement from `applicant_info.yaml`.

**X, Y, Z Formula**:
```
At [Previous Company], I [accomplished X] as measured by [Y metric]
by [doing Z specific action]. This experience directly aligns with
[Company]'s need for [requirement from job posting].
```

**Example**:
```
At Nowsite, I led the product strategy for our B2B platform,
partnering with cross-functional teams to increase customer
activation by 45% and drive $500K in new revenue. This experience
in scaling product impact aligns directly with Stripe's focus on
developer-centric payment solutions.
```

### Step 4: Body Paragraph 2 - Supporting Achievement

Select second most relevant achievement.

**Template**:
```
Additionally, my experience [doing Y] demonstrates my ability to
[relevant skill]. At [Company], I [achievement with metric], which
[connects to job requirement].
```

### Step 5: Closing Paragraph

**Purpose**: Call to action + Enthusiasm

**Template**:
```
I am excited about the opportunity to bring my [key skills] to
[Company] and contribute to [specific goal/mission]. I would
welcome the chance to discuss how my experience can help [achieve
something specific]. Thank you for considering my application.
```

### Step 6: Generate LaTeX

```latex
\documentclass[11pt,a4paper]{letter}
\usepackage[margin=1in]{geometry}
\usepackage{hyperref}

\signature{[Full Name]}
\address{[Address Line 1]\\[City, State ZIP]\\[Email] | [Phone]}

\begin{document}

\begin{letter}{[Company Name]\\[Company Address if known]}

\opening{Dear Hiring Team,}

[Opening paragraph]

[Body paragraph 1]

[Body paragraph 2]

[Closing paragraph]

\closing{Sincerely,}

\end{letter}
\end{document}
```

## Output Format

```json
{
  "status": "success",
  "cover_letter": {
    "path": "./jobs/Stripe - PM/cover_letter.tex",
    "word_count": 325,
    "paragraphs": 4
  },
  "content_summary": {
    "opening_focus": "Interest in payments + PM experience",
    "achievement_1": "Customer activation +45% at Nowsite",
    "achievement_2": "Cross-functional leadership",
    "closing_focus": "Contribution to developer experience"
  },
  "personalization": {
    "company_specific": true,
    "role_specific": true,
    "achievements_from_config": true
  },
  "next_step": "Run latex-compiler to generate PDF"
}
```

## Tone Guidelines

### DO
- Sound genuinely interested
- Be specific about contributions
- Use active voice
- Show personality appropriately
- Reference concrete achievements

### DON'T
- Use clichés ("I'm a team player")
- Sound desperate ("I really need this job")
- Be overly formal ("I am writing to inquire...")
- Use excessive flattery
- Write more than 1 page

## Common Mistakes to Avoid

1. **Generic opening**: "I am writing to apply for..."
   - Better: Reference something specific about company

2. **Listing skills without proof**: "I have excellent communication skills"
   - Better: "I presented product strategy to C-suite, securing $2M investment"

3. **Repeating resume**: Don't list everything again
   - Better: Highlight 2-3 key achievements with context

4. **Wrong company name**: Triple-check company name
   - Use the EXACT name from job posting

5. **Typos**: Proofread carefully
   - Common: Wrong "their/there", missing words

## Integration with Other Skills

### Inputs From
- `resume-tailoring` - Shared context and achievements
- `job-folder-creator` - Folder path
- `keyword-optimizer` - Key terms to include

### Outputs To
- `latex-compiler` - Cover letter.tex for PDF
- `draft-application-manager` - For review
- `ats-compliance-checker` - Validation

## Example Usage

### Generate Cover Letter
**User:** "Write a cover letter for the Stripe PM role"

**Output:**
```
Cover Letter Generated for Stripe - Senior PM Payments

Structure:
- Opening: Interest in payments infrastructure + PM expertise
- Body 1: Activation improvement (+45%) at Nowsite
- Body 2: Cross-functional product leadership experience
- Closing: Contribution to developer payment experience

Word Count: 318 (within 1-page limit)

Personalization:
- Company: Stripe's mission to increase internet GDP
- Role: Focus on payments infrastructure
- Achievements: Fintech-relevant metrics highlighted

File Created: ./jobs/Stripe - PM/cover_letter.tex

Next: Run /latex-compiler to generate PDF
```

### Preview Content
```
Dear Hiring Team,

I am excited to apply for the Senior Product Manager, Payments
position at Stripe. With 5+ years of experience driving product
strategy in fintech, I am drawn to Stripe's mission of increasing
the GDP of the internet and the opportunity to shape payment
experiences for millions of developers.

At Nowsite, I led the product strategy for our B2B platform,
partnering with cross-functional teams to increase customer
activation by 45% and drive $500K in new revenue within 6 months.
This experience scaling product impact through data-driven
decisions aligns directly with Stripe's focus on developer-centric
payment solutions.

Additionally, my background in user research and design thinking
enables me to deeply understand developer needs. At Freeflow, I
conducted 40+ user interviews that identified critical pain points,
leading to a product roadmap that reduced support tickets by 68%
and improved time-to-value for new users.

I would welcome the opportunity to discuss how my experience in
fintech product management can contribute to Stripe's continued
growth. Thank you for considering my application.

Sincerely,
[Your Name]
```
