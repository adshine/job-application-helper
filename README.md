# Job Application Helper

Get tailored resumes and cover letters for every job you apply to.

---

## Getting Started

### 1. Open this folder in Claude Code

```bash
cd job-application-template
claude
```

### 2. Run setup

Type:
```
/setup
```

That's it. Claude will:
- Check if everything is installed
- Walk you through adding your work experience
- Test that it works

---

## After Setup

Just paste any job and Claude creates a tailored resume:

```
Apply for this job:

[paste job description or URL here]
```

---

## What You Get

For each job, you get:
- `resume.pdf` - Tailored to the job
- `cover_letter.pdf` - Personalized cover letter
- `application_notes.md` - Tips for this application

---

## Other Commands

| Command | What It Does |
|---------|--------------|
| `/setup` | First-time setup wizard |
| `Show my applications` | See all your applications |
| `Apply for this job: [URL or description]` | Create tailored materials |
| `Check ATS score for [company]` | Verify resume compatibility |

---

## Troubleshooting

**"pdflatex not found"**
- Run `/setup` again - it will help you install it

**Something broke**
- Check your config at [yamllint.com](https://www.yamllint.com)
- Or run `/setup` to reconfigure

**Need job board search?**
- See `FIRECRAWL_SETUP.md` for auto-searching LinkedIn, Indeed, etc.

---

## Files

```
job-application-template/
├── applicant_info.yaml    <- Your info (created during setup)
├── jobs/                  <- Generated applications
├── templates/             <- Resume templates
└── data/                  <- Application tracking
```
