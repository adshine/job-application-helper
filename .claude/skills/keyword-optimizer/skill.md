---
name: keyword-optimizer
description: Extract and optimize keywords from job descriptions for resume tailoring. Use when analyzing job postings, optimizing resume keywords, or matching skills to requirements. Works with keyword-filter to ensure only relevant keywords are used.
---

# Keyword Optimizer

## Purpose

Extract, categorize, and optimize keywords from job descriptions to:
- Identify must-have vs nice-to-have skills
- Map keywords to resume sections
- Calculate optimal keyword density
- Generate placement recommendations

## When to Use

- After `keyword-filter` validates a job posting
- Before `resume-tailoring` generates resume
- When user asks "What keywords should I include?"
- As part of `job-application-workflow` pipeline

## Extraction Process

### Step 1: Parse Job Description

Divide job description into sections:
```yaml
sections:
  title: "Job title line"
  summary: "Role overview paragraph"
  responsibilities: "What you'll do section"
  requirements: "Required qualifications"
  preferred: "Nice-to-have qualifications"
  benefits: "What we offer"
  company: "About us section"
```

### Step 2: Categorize Keywords

Extract and categorize into:

**Hard Skills** (Technical abilities)
```yaml
examples:
  - product roadmap
  - agile methodology
  - SQL
  - A/B testing
  - Figma
```

**Soft Skills** (Interpersonal abilities)
```yaml
examples:
  - stakeholder management
  - cross-functional collaboration
  - communication
  - leadership
  - problem-solving
```

**Domain Knowledge** (Industry expertise)
```yaml
examples:
  - fintech
  - e-commerce
  - B2B SaaS
  - healthcare
  - payments
```

**Tools & Technologies**
```yaml
examples:
  - Jira
  - Confluence
  - Google Analytics
  - Mixpanel
  - Tableau
```

**Action Verbs** (For bullet points)
```yaml
examples:
  - led
  - launched
  - drove
  - increased
  - optimized
```

**Metrics Keywords** (Quantifiable results)
```yaml
examples:
  - revenue
  - conversion
  - retention
  - efficiency
  - engagement
```

### Step 3: Weight by Importance

Assign weights based on placement:

| Location | Weight |
|----------|--------|
| Job title | 3.0 |
| Requirements section | 2.5 |
| Repeated 3+ times | 2.0 |
| Responsibilities | 1.5 |
| Preferred/Nice-to-have | 1.0 |
| Benefits/Company | 0.5 |

### Step 4: Filter Through keyword-filter

Cross-reference with `keyword-filter` results:
- Keep only `relevant_keywords`
- Exclude `irrelevant_keywords`
- Note `missing_from_experience`

### Step 5: Generate Placement Map

Create recommendations for each resume section:

```yaml
placement_map:
  professional_summary:
    must_include:
      - "product management"
      - "agile"
      - "stakeholder management"
    density: "2-3 keywords per sentence"

  skills_section:
    technical:
      - "SQL"
      - "Jira"
      - "A/B testing"
    soft:
      - "cross-functional collaboration"
      - "communication"
    priority: "Match exact job listing order"

  experience_bullets:
    action_verbs:
      - "led"
      - "launched"
      - "drove"
    metrics_to_highlight:
      - "revenue"
      - "retention"
      - "efficiency"
    context_keywords:
      - "agile"
      - "cross-functional"
```

## Output Format

```json
{
  "job_id": "company-role-123",
  "total_keywords": 45,
  "unique_keywords": 28,
  "categories": {
    "hard_skills": [
      {"keyword": "product roadmap", "weight": 2.5, "count": 3},
      {"keyword": "A/B testing", "weight": 2.0, "count": 2}
    ],
    "soft_skills": [
      {"keyword": "stakeholder management", "weight": 2.5, "count": 2}
    ],
    "tools": [
      {"keyword": "Jira", "weight": 1.5, "count": 1}
    ],
    "domain": [
      {"keyword": "B2B SaaS", "weight": 1.5, "count": 2}
    ],
    "action_verbs": [
      {"keyword": "led", "weight": 2.0, "count": 4},
      {"keyword": "launched", "weight": 1.5, "count": 2}
    ]
  },
  "placement_map": {
    "professional_summary": {
      "must_include": ["product management", "B2B SaaS", "stakeholder management"],
      "suggested_phrasing": "Results-driven Product Manager with expertise in B2B SaaS..."
    },
    "skills_section": {
      "order": ["Product Roadmapping", "A/B Testing", "Jira", "SQL"],
      "group_by": "job_listing_order"
    },
    "experience_bullets": {
      "verbs_to_use": ["Led", "Launched", "Drove", "Increased"],
      "metrics_focus": ["revenue", "retention", "conversion"],
      "context": ["agile", "cross-functional", "data-driven"]
    }
  },
  "density_guidelines": {
    "target_percentage": "3-5%",
    "unique_terms": "15-25",
    "repetition": "Each key term 2-3 times max"
  },
  "gaps_identified": [
    {
      "keyword": "SQL",
      "importance": "high",
      "suggestion": "Consider highlighting data analysis experience"
    }
  ]
}
```

## Keyword Density Guidelines

### Optimal Density
- **Overall**: 3-5% of resume text
- **Unique terms**: 15-25 distinct keywords
- **Repetition**: Each important term 2-3 times (not more)

### Section Guidelines

**Professional Summary (3-4 sentences)**
- 3-5 high-weight keywords
- Include role title exactly as listed
- Industry/domain keyword

**Skills Section**
- Mirror exact terminology from job posting
- Group similar to job listing order
- 8-12 skills maximum

**Experience Bullets**
- 1-2 keywords per bullet naturally
- Start with action verb from job posting
- Include metric where possible

## Integration with Other Skills

### Inputs From
- `keyword-filter` - Filtered relevant keywords
- `job-scraper` - Raw job descriptions

### Outputs To
- `resume-tailoring` - Keyword placement map
- `ats-compliance-checker` - Keywords for density check
- `cover-letter-generator` - Key terms to emphasize

## Example Usage

### Analyze Job Keywords
**User:** "What keywords should I include for this job?"

**Input:** Product Manager job description

**Output:**
```
Keyword Analysis Complete!

Top Keywords by Importance:
1. product roadmap (weight: 2.5) - IN TITLE
2. stakeholder management (weight: 2.5) - 3x mentioned
3. agile/scrum (weight: 2.0) - in requirements
4. A/B testing (weight: 2.0) - in requirements
5. B2B SaaS (weight: 1.5) - domain context

Placement Recommendations:

PROFESSIONAL SUMMARY:
Include: "product roadmap", "B2B SaaS", "stakeholder management"
Sample: "Product Manager with 5+ years in B2B SaaS, expert in
stakeholder management and data-driven product roadmapping..."

SKILLS SECTION (in this order):
- Product Roadmapping
- Stakeholder Management
- Agile/Scrum
- A/B Testing
- SQL
- Jira

EXPERIENCE BULLETS:
- Start with: Led, Launched, Drove, Increased
- Include metrics: revenue, retention, conversion
- Context: cross-functional, agile, data-driven

Gap Alert:
- "SQL" appears in requirements but may not be in your experience
- Suggestion: Highlight any data analysis work you've done

Target Density: 3-5% (aim for 15-20 unique terms)
```

### Compare Multiple Jobs
**User:** "Compare keywords across these 3 job postings"

**Output:**
```
Keyword Comparison: 3 PM Roles

Common Keywords (appear in all 3):
- product roadmap
- stakeholder management
- agile
- cross-functional
- data-driven

Unique to Job 1 (Stripe):
- payments
- API
- developer experience

Unique to Job 2 (Shopify):
- e-commerce
- merchant
- platform

Unique to Job 3 (Google):
- scale
- technical PM
- ML/AI

Recommendation:
- Create base resume with common keywords
- Customize for each with unique terms
```
