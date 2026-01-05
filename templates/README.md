# LaTeX Templates

This folder contains the base LaTeX templates for generating resumes and cover letters.

## Files

- `resume_template.tex` - ATS-optimized resume template
- `cover_letter_template.tex` - Professional cover letter template

## Template Placeholders

Templates use `{PLACEHOLDER}` syntax that gets replaced during generation.

### Resume Placeholders

**Header:**
- `{FULL_NAME}` - Your full name
- `{EMAIL}` - Your email address
- `{PHONE}` - Your phone number
- `{CITY}`, `{STATE}` - Your location
- `{LINKEDIN_URL}`, `{PORTFOLIO_URL}`, `{GITHUB_URL}` - Your links

**Summary:**
- `{PROFESSIONAL_SUMMARY}` - Tailored professional summary

**Skills:**
- `{PM_SKILLS}` - Product management skills
- `{TOOLS}` - Tools and platforms
- `{TECHNICAL_SKILLS}` - Technical skills
- `{DESIGN_SKILLS}` - Design skills

**Experience (per job):**
- `{JOB_TITLE_N}` - Job title
- `{COMPANY_N}` - Company name
- `{LOCATION_N}` - Job location
- `{START_DATE_N}`, `{END_DATE_N}` - Employment dates
- `{BULLET_N_M}` - Achievement bullets

**Education:**
- `{DEGREE_N}` - Degree name
- `{FIELD_N}` - Field of study
- `{SCHOOL_N}` - Institution name
- `{GRADUATION_DATE_N}` - Graduation date

### Cover Letter Placeholders

- `{COMPANY_NAME}` - Target company
- `{COMPANY_ADDRESS}` - Company address (if known)
- `{OPENING_PARAGRAPH}` - Hook + why this company
- `{BODY_PARAGRAPH_1}` - Main achievement
- `{BODY_PARAGRAPH_2}` - Supporting achievement
- `{CLOSING_PARAGRAPH}` - Call to action

## Customization

### Changing Colors

Edit the color definition in the preamble:
```latex
\definecolor{primary}{RGB}{0, 51, 102}  % Navy blue
```

Options:
- `{RGB}{0, 51, 102}` - Navy blue (professional)
- `{RGB}{0, 0, 0}` - Black (safest for ATS)
- `{RGB}{193, 0, 32}` - CIBC Red
- `{RGB}{0, 82, 147}` - LinkedIn Blue

### Changing Fonts

Default is Helvetica (ATS-safe). Options:

```latex
% Helvetica (default)
\usepackage{helvet}

% Times New Roman
\usepackage{times}

% Calibri-like
\usepackage{carlito}

% Georgia-like
\usepackage{mathptmx}
```

### Adjusting Margins

```latex
% Default: 0.75 inch margins
\usepackage[margin=0.75in]{geometry}

% Tighter: 0.5 inch
\usepackage[margin=0.5in]{geometry}

% More room: 1 inch
\usepackage[margin=1in]{geometry}
```

## ATS Compatibility Notes

These templates are designed for maximum ATS compatibility:

1. **Single column layout** - No tables or multi-column
2. **Standard fonts** - Helvetica is widely supported
3. **Standard sections** - Professional Summary, Skills, Experience, Education
4. **No graphics** - Text only, no images or icons
5. **Clean formatting** - Simple bullet points, clear hierarchy

## Compiling

Requires pdflatex:

```bash
# macOS
brew install --cask mactex

# Linux
sudo apt install texlive-full

# Compile
pdflatex resume_template.tex
pdflatex cover_letter_template.tex
```

## Troubleshooting

### Special Characters

Escape these in LaTeX:
- `$` → `\$`
- `%` → `\%`
- `&` → `\&`
- `_` → `\_`
- `#` → `\#`

### Missing Packages

If you get "package not found" errors:
```bash
# macOS
sudo tlmgr install package-name

# Linux
sudo apt install texlive-package-name
```

### Font Issues

If fonts don't render:
```bash
# Install font packages
sudo tlmgr install collection-fontsrecommended
```
