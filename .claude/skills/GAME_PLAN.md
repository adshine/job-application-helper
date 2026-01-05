# Job Application Template - Architecture & Game Plan

## Overview

This template provides a complete job application automation system using Claude Code skills. Users can copy this folder, configure their information, and start automating their job search workflow.

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    JOB APPLICATION WORKFLOW                      │
│                        (Orchestrator)                            │
└─────────────────────────────────────────────────────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
         ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   DISCOVERY     │  │    ANALYSIS     │  │   GENERATION    │
│   job-scraper   │  │ keyword-filter  │  │resume-tailoring │
│   (Firecrawl)   │  │keyword-optimizer│  │cover-letter-gen │
└─────────────────┘  └─────────────────┘  │job-folder-creator│
                                          └─────────────────┘
                                                   │
                     ┌─────────────────────────────┤
                     │                             │
                     ▼                             ▼
          ┌─────────────────┐           ┌─────────────────┐
          │     QUALITY     │           │   MANAGEMENT    │
          │ats-compliance   │           │draft-application│
          │latex-compiler   │           │application-track│
          └─────────────────┘           └─────────────────┘
```

## Skills Inventory

### Discovery Skills
| Skill | Purpose | MCP Required |
|-------|---------|--------------|
| job-scraper | Scrape job postings from job boards | Firecrawl |

### Analysis Skills
| Skill | Purpose | Data Files |
|-------|---------|------------|
| keyword-filter | Flag fake/irrelevant requirements | blacklists.yaml, role_relevance.yaml |
| keyword-optimizer | Extract keywords for tailoring | - |

### Generation Skills
| Skill | Purpose | Output |
|-------|---------|--------|
| job-folder-creator | Create folder structure | Folder + initial files |
| resume-tailoring | Generate tailored resume | resume.tex |
| cover-letter-generator | Generate cover letter | cover_letter.tex |

### Quality Skills
| Skill | Purpose | Requirement |
|-------|---------|-------------|
| ats-compliance-checker | Validate ATS compatibility | - |
| latex-compiler | Compile LaTeX to PDF | pdflatex |

### Management Skills
| Skill | Purpose | Output |
|-------|---------|--------|
| draft-application-manager | Create review drafts | DRAFT_REVIEW.md |
| application-tracker | Track all applications | CSV database |

### Orchestration Skills
| Skill | Purpose |
|-------|---------|
| job-application-workflow | Coordinate full pipeline |

## Data Flow

```
┌───────────────────┐
│applicant_info.yaml│ ──────────────────────────────────────────┐
└───────────────────┘                                           │
         │                                                      │
         ▼                                                      │
┌───────────────────┐    ┌───────────────────┐                 │
│   Job Sources     │───▶│   job-scraper     │                 │
│ (LinkedIn, etc.)  │    │   (Firecrawl)     │                 │
└───────────────────┘    └───────────────────┘                 │
                                  │                             │
                                  ▼                             │
                         ┌───────────────────┐                 │
                         │jobs_discovered.csv│                 │
                         └───────────────────┘                 │
                                  │                             │
                                  ▼                             │
┌───────────────────────────────────────────────────────┐      │
│                    PER JOB PIPELINE                    │      │
├───────────────────────────────────────────────────────┤      │
│                                                        │      │
│  ┌─────────────┐    ┌─────────────┐                   │      │
│  │keyword-filter│───▶│score/flags  │                   │      │
│  └─────────────┘    └─────────────┘                   │      │
│         │                                              │      │
│  ┌─────────────┐    ┌─────────────┐                   │      │
│  │keyword-optim│───▶│ keywords    │                   │      │
│  └─────────────┘    └─────────────┘                   │      │
│         │                                              │      │
│         ▼                                              │      │
│  ┌─────────────┐    ┌─────────────┐                   │      │
│  │folder-create│───▶│ /jobs/...   │◀─────────────────┼──────┘
│  └─────────────┘    └─────────────┘                   │
│         │                                              │
│         ▼                                              │
│  ┌─────────────┐    ┌─────────────┐                   │
│  │resume-tailor│───▶│ resume.tex  │                   │
│  └─────────────┘    └─────────────┘                   │
│         │                                              │
│  ┌─────────────┐    ┌─────────────┐                   │
│  │cover-letter │───▶│cover_ltr.tex│                   │
│  └─────────────┘    └─────────────┘                   │
│         │                                              │
│         ▼                                              │
│  ┌─────────────┐    ┌─────────────┐                   │
│  │latex-compile│───▶│  *.pdf      │                   │
│  └─────────────┘    └─────────────┘                   │
│         │                                              │
│  ┌─────────────┐    ┌─────────────┐                   │
│  │ats-checker  │───▶│ score: 88   │                   │
│  └─────────────┘    └─────────────┘                   │
│                                                        │
└───────────────────────────────────────────────────────┘
                          │
                          ▼
                 ┌───────────────────┐
                 │draft-app-manager  │
                 │DRAFT_REVIEW.md    │
                 └───────────────────┘
                          │
                          ▼
                 ┌───────────────────┐
                 │application-tracker│
                 │ tracker.csv       │
                 └───────────────────┘
```

## Configuration Files

### User Configuration
- `applicant_info.yaml` - All user data (personal info, experience, skills)

### MCP Configuration
- `.mcp.json` - Firecrawl and Memory server configuration

### Skill Configuration
- `.claude/skills/*/skill.md` - Skill definitions
- `keyword-filter/blacklists.yaml` - Buzzwords and scam indicators
- `keyword-filter/role_relevance.yaml` - Role-specific keywords

## Execution Modes

### Full Pipeline
```
User: "Run full job search pipeline"

1. Discover → Scrape jobs matching preferences
2. Analyze → Filter and extract keywords
3. Generate → Create tailored materials
4. Quality → Check ATS and compile
5. Draft → Create review checklists
6. Track → Log all applications
```

### Single Job
```
User: "Apply for this job: [description]"

1. Analyze → Filter and keywords
2. Generate → Folder, resume, cover letter
3. Quality → ATS check and compile
4. Draft → Create review checklist
5. Track → Log application
```

### Batch Reprocess
```
User: "Reprocess pending applications"

1. Find → All draft_pending applications
2. Regenerate → Updated materials
3. Recompile → Fresh PDFs
4. Update → Review checklists
```

## Safety Rules

### NEVER
- Auto-submit applications
- Fabricate experience or skills
- Bypass human review
- Store sensitive data insecurely

### ALWAYS
- Require human approval before submission
- Use only verified data from applicant_info.yaml
- Flag gaps explicitly
- Maintain audit trail

## Performance Targets

| Operation | Target Time |
|-----------|-------------|
| Single job pipeline | < 2 minutes |
| 5 jobs batch | < 5 minutes |
| 10 jobs batch | < 10 minutes |
| Full discovery + process | < 15 minutes |

## Success Metrics

### User Success
- Time saved per application: 15-20 minutes
- ATS pass rate improvement: 2x
- Response rate improvement: 1.5x

### System Success
- Skill execution success: > 95%
- PDF compilation success: > 99%
- No fabricated content: 100%

## Getting Started

1. Copy this folder to your project
2. Fill in `applicant_info.yaml` with your info
3. Add Firecrawl API key
4. Install pdflatex
5. Run: "Find PM jobs and create applications"

## Troubleshooting

### Firecrawl not working
- Check API key in applicant_info.yaml
- Verify MCP server is running

### LaTeX compilation fails
- Check for special characters
- Verify pdflatex is installed

### Skills not found
- Ensure you're in project directory
- Check .claude/skills/ exists

### Low ATS scores
- Review keyword-filter flags
- Check for formatting issues
- Verify keywords from job posting are included
