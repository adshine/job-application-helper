# Job Application Helper

## First Time? Run `/setup`

This walks you through everything - installing prerequisites, adding your work history, and testing.

---

## Quick Commands

| What You Want | What to Type |
|---------------|--------------|
| First-time setup | `/setup` |
| Apply for a job | `Apply for this job: [paste description or URL]` |
| See applications | `Show my applications` |
| Check a resume | `Check ATS score for [company]` |

---

## How It Works

1. You paste a job description (or URL)
2. AI analyzes it and extracts keywords
3. AI creates a tailored resume using YOUR data from `applicant_info.yaml`
4. AI creates a personalized cover letter
5. Compiles to PDF - ready to submit

---

## Important Rules

### Only Your Real Data
- ONLY uses information from `applicant_info.yaml`
- NEVER makes up experience or skills
- Tells you if something is missing

### Always Review Before Submitting
- Check generated materials before sending
- Look at `application_notes.md` for tips
- AI flags any concerns

---

## Output Structure

```
jobs/
└── Stripe - Product Manager/
    ├── job_description.txt    # Original posting
    ├── resume.pdf             # Ready to submit
    ├── cover_letter.pdf       # Ready to submit
    └── application_notes.md   # Tips and flags
```

---

## Skills Available

Run automatically, or call directly:

| Skill | Purpose |
|-------|---------|
| `/setup` | First-time setup wizard |
| `/resume-tailoring` | Generate tailored resume |
| `/cover-letter-generator` | Generate cover letter |
| `/ats-compliance-checker` | Check ATS compatibility |
| `/latex-compiler` | Compile to PDF |
| `/application-tracker` | Track applications |
| `/keyword-filter` | Analyze job for red flags |

---

## Configuration

Your info is stored in `applicant_info.yaml`.

To update it:
- Edit the file directly, OR
- Run `/setup` again

---

## Optional: Auto Job Search

To automatically search LinkedIn, Indeed, etc., see `FIRECRAWL_SETUP.md`.
