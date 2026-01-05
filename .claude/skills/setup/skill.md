---
name: setup
description: First-time setup wizard for job application helper. Run this when you first open the project. Checks prerequisites, collects your info, and gets you ready to apply for jobs.
user_invocable: true
---

# Setup Wizard

Welcome new users and get them ready to apply for jobs in one conversation.

## Trigger

User runs `/setup` or opens the project for the first time.

## Flow

### Step 1: Welcome

Say:
```
Welcome to Job Application Helper!

I'll help you set up in about 5 minutes. After this, you can just paste any job posting and I'll create a tailored resume and cover letter for you.

Let's check a few things first...
```

### Step 2: Check LaTeX (PDF Generator)

Run this command to check if pdflatex is installed:
```bash
which pdflatex
```

**If found:**
Say: "✓ PDF generator is ready!"

**If NOT found:**
Ask what operating system they're on, then provide the right command:

- **Mac:** `brew install --cask basictex`
  - If they don't have brew: "First install Homebrew from https://brew.sh then run the command"
- **Windows:** "Download and install MiKTeX from https://miktex.org/download"
- **Linux:** `sudo apt install texlive-base texlive-latex-recommended`

Tell them: "Run that command, then type 'done' when it's installed. This might take a few minutes."

Wait for them to confirm, then re-check with `which pdflatex`.

### Step 3: Firecrawl (Optional)

Ask:
```
Do you have a Firecrawl API key for automatic job searching?

1. Yes, I have one
2. No, skip this (you can still paste job descriptions manually)
3. What's Firecrawl?
```

**If "Yes":**
- Ask them to paste the API key
- Update `.mcp.json` to add Firecrawl:
```json
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": ["-y", "firecrawl-mcp"],
      "env": {
        "FIRECRAWL_API_KEY": "[THEIR_KEY]"
      }
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"],
      "env": {
        "MCP_MEMORY_DB_PATH": "./data/memory.db"
      }
    }
  }
}
```
- Say: "✓ Firecrawl configured! You can now search job boards automatically."

**If "No" or "Skip":**
- Say: "No problem! You can paste job descriptions directly. If you want to add Firecrawl later, see FIRECRAWL_SETUP.md"

**If "What's Firecrawl?":**
- Explain: "Firecrawl lets me automatically search LinkedIn, Indeed, and company career pages for jobs. It's optional - you can always just copy/paste job descriptions instead. Want to skip it for now?"

### Step 4: Collect Personal Information

Say:
```
Now let's set up your profile. I'll ask you some questions and save everything to your config file.

This info is stored locally on your computer - I'll use it to create your resumes.
```

Ask these questions one by one. After each answer, confirm what you heard:

1. **Full name:** "What's your full name?"
2. **Email:** "What's your email address?"
3. **Phone:** "What's your phone number? (e.g., +1-416-555-1234)"
4. **Location:** "What city are you in?" → "What state/province?" → "What country?"
5. **LinkedIn URL:** "What's your LinkedIn URL? (or say 'skip')"
6. **Portfolio URL:** "Do you have a portfolio website? (or say 'skip')"

### Step 5: Work Experience

Say:
```
Now for your work experience. I'll ask about your jobs starting with your current/most recent one.

For each job, I'll need:
- Company name
- Your job title
- When you worked there
- 2-4 achievements (with numbers if possible)
```

For each job, ask:
1. "What company?"
2. "What was your title?"
3. "When did you start? (e.g., January 2022)"
4. "When did you leave? (or 'Present' if current)"
5. "Tell me your top achievements there. Use numbers when you can - like 'increased sales by 30%' or 'managed team of 5'. Give me 2-4 bullet points."

After each job: "Got it! Do you have another job to add, or are we done with experience?"

### Step 6: Education

Ask:
1. "What's your highest degree?"
2. "What school?"
3. "What did you study?"
4. "When did you graduate?"

Then: "Any other degrees to add?"

### Step 7: Skills

Say:
```
Almost done! What are your main skills?

List them in categories if you can, like:
- Product skills: roadmapping, requirements gathering...
- Tools: Jira, Figma, Notion...
- Technical: SQL, Python, APIs...
```

### Step 8: Save Everything

Take all collected information and update `applicant_info.yaml` with their real data.

Read the current file, replace the example values with their answers, and write it back.

### Step 9: Test Run

Say:
```
Setup complete! Let's test it with a quick example.

Paste any job description or job posting URL, and I'll create a tailored resume for you.
```

When they paste a job:
1. Run the `/job-application-workflow` skill
2. If successful: "🎉 It works! Your resume is ready at jobs/[Company] - [Role]/resume.pdf"
3. If any errors: Help them troubleshoot

### Step 10: Wrap Up

Say:
```
You're all set! Here's what you can do now:

• Paste any job description → I'll create a tailored resume
• "Show my applications" → See all your applications
• "Apply for this job: [URL]" → Process a job from a link

Happy job hunting! 🎯
```

## Error Handling

**If pdflatex install fails:**
- Offer to continue anyway and fix later
- Note in application_notes.md that PDFs can't be generated

**If YAML gets corrupted:**
- Keep a backup before editing
- Offer to restore from backup

**If they want to quit mid-setup:**
- Save progress so far
- Tell them they can run `/setup` again to continue

## Output

Updates these files:
- `applicant_info.yaml` - Their personal info
- `.mcp.json` - Firecrawl config (if provided)

Creates:
- First job application folder (from test run)
