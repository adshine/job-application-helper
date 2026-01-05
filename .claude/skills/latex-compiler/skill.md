---
name: latex-compiler
description: Compile LaTeX resume and cover letter files to PDF. Use when user asks to compile, generate PDF, build resume, or after resume-tailoring creates new files. Handles errors gracefully and cleans auxiliary files.
---

# LaTeX Compiler

## Purpose

Compile LaTeX source files (.tex) into production-ready PDF documents:
- Resume.tex → resume.pdf
- Cover_letter.tex → cover_letter.pdf
- Handle compilation errors gracefully
- Clean up auxiliary files
- Validate output

## When to Use

- After `resume-tailoring` creates resume.tex
- After `cover-letter-generator` creates cover_letter.tex
- User says "Compile my resume" or "Generate PDF"
- As part of `job-application-workflow` pipeline

## Prerequisites

### Required Software

**macOS:**
```bash
brew install --cask mactex
# or smaller version:
brew install --cask basictex
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt install texlive-full
# or minimal:
sudo apt install texlive-base texlive-latex-recommended
```

**Windows:**
- Install MiKTeX from https://miktex.org/

### Verify Installation
```bash
which pdflatex
# Should return path like /Library/TeX/texbin/pdflatex

pdflatex --version
# Should show version info
```

## Compilation Process

### Step 1: Locate Source Files

Find .tex files in job folder:
```
./jobs/[Company] - [Role]/
├── resume.tex         # Source file
└── cover_letter.tex   # Source file
```

### Step 2: Run pdflatex

Execute compilation:
```bash
cd "./jobs/[Company] - [Role]/"
pdflatex -interaction=nonstopmode resume.tex
pdflatex -interaction=nonstopmode cover_letter.tex
```

**Flags explained:**
- `-interaction=nonstopmode`: Continue on errors, don't prompt
- Run twice if needed for references/formatting

### Step 3: Check for Errors

Parse the .log file for:
- **Errors**: Compilation failures
- **Warnings**: Non-fatal issues
- **Overfull/Underfull boxes**: Layout issues

### Step 4: Clean Auxiliary Files

Remove generated auxiliary files:
```bash
rm -f *.aux *.log *.out *.fls *.fdb_latexmk *.synctex.gz
```

### Step 5: Validate Output

Check generated PDF:
- File exists
- File size reasonable (>10KB, <5MB)
- Page count correct (1-2 pages)
- Can be opened/parsed

## Error Handling

### Common Errors

#### Missing Package
```
! LaTeX Error: File `package.sty' not found.
```
**Fix**: Install missing package
```bash
# macOS with MacTeX
sudo tlmgr install package-name

# Linux
sudo apt install texlive-package-name
```

#### Undefined Control Sequence
```
! Undefined control sequence.
l.15 \somecommand
```
**Fix**: Check for typos in commands or missing packages

#### Missing $ Inserted
```
! Missing $ inserted.
```
**Fix**: Special characters need escaping: `\$`, `\%`, `\&`, `\_`

#### Font Not Found
```
! Font TU/fontname not found
```
**Fix**: Use standard fonts or install font package

### Special Character Escaping

These characters need backslash in LaTeX:
```
# → \#
$ → \$
% → \%
& → \&
_ → \_
{ → \{
} → \}
~ → \textasciitilde
^ → \textasciicircum
\ → \textbackslash
```

## Output Format

### Success
```json
{
  "status": "success",
  "files_compiled": [
    {
      "source": "resume.tex",
      "output": "resume.pdf",
      "pages": 1,
      "size_kb": 125,
      "warnings": 0
    },
    {
      "source": "cover_letter.tex",
      "output": "cover_letter.pdf",
      "pages": 1,
      "size_kb": 98,
      "warnings": 1
    }
  ],
  "auxiliary_cleaned": true,
  "folder": "./jobs/Stripe - PM/"
}
```

### Error
```json
{
  "status": "error",
  "file": "resume.tex",
  "error_type": "compilation_failed",
  "error_message": "Missing $ inserted",
  "line_number": 45,
  "context": "...experience with $2M revenue...",
  "suggested_fix": "Escape dollar sign: \\$2M",
  "log_excerpt": "[first 500 chars of relevant log]"
}
```

## Parallel Compilation

When compiling multiple files, run in parallel:
```bash
pdflatex resume.tex &
pdflatex cover_letter.tex &
wait
```

## PDF Validation

After compilation, verify:
1. **File exists**: `test -f resume.pdf`
2. **Non-empty**: `test -s resume.pdf`
3. **Readable**: Attempt to parse first page
4. **Page count**: Extract page count from PDF

## Integration with Other Skills

### Inputs From
- `resume-tailoring` - Resume.tex source
- `cover-letter-generator` - Cover_letter.tex source

### Outputs To
- `draft-application-manager` - PDFs for attachment
- `ats-compliance-checker` - PDF validation

## Example Usage

### Compile Resume
**User:** "Compile my resume for Stripe"

**Process:**
1. Navigate to `./jobs/Stripe - PM/`
2. Run `pdflatex resume.tex`
3. Check for errors
4. Clean auxiliary files
5. Validate output

**Output:**
```
LaTeX Compilation Complete!

Resume:
- Source: resume.tex
- Output: resume.pdf
- Pages: 1
- Size: 125 KB
- Status: Success

Cover Letter:
- Source: cover_letter.tex
- Output: cover_letter.pdf
- Pages: 1
- Size: 98 KB
- Status: Success

Auxiliary files cleaned.

Files ready in: ./jobs/Stripe - PM/
Next: Run /ats-compliance-checker to validate
```

### Handle Error
**User:** "Compile resume" (with error)

**Output:**
```
Compilation Error!

File: resume.tex
Error: Missing $ inserted
Line: 45

Problem:
The text "$2M revenue" contains an unescaped dollar sign.

Fix:
Change: $2M revenue
To: \$2M revenue

Would you like me to fix this and recompile?
```

### Batch Compile
**User:** "Compile all pending applications"

**Output:**
```
Batch Compilation: 5 applications

1. Stripe - PM: Success (1 page)
2. Google - APM: Success (1 page)
3. Shopify - PM: Success (1 page)
4. Meta - Designer: Error (line 32)
5. Amazon - PM: Success (2 pages)

4/5 compiled successfully.
1 error needs fixing (Meta - Designer).

View error details?
```
