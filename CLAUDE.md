# Job Hunt AI Template — Project Rules

## Key Files
- `Experience_Profile.md` — Your detailed experience stories (source of truth)
- `archetypes/` — Resume templates optimized for different role types

## Profile Facts (Customize These)

- **Your name:** [YOUR NAME]
- **Email:** [YOUR EMAIL]
- **Phone:** [YOUR PHONE]
- **Location:** [YOUR CITY, STATE/PROVINCE]
- **LinkedIn:** [YOUR LINKEDIN URL]
- **Years of experience:** [X]+ years ([START YEAR]-present)
- **Target roles:** [e.g., Senior PM, Staff PM, Product Lead]
- **Location preference:** [e.g., Remote preferred, hybrid OK within 30km of City]
- **Education notes:** [Any notes about in-progress degrees, certifications to emphasize/de-emphasize]

## Resume Archetypes

**IMPORTANT: Never generate resumes from scratch.** Always start from the most relevant archetype template and modify as needed for the specific job description.

### Available Templates

Customize this table based on your archetypes:

| File | Archetype Combination | Use For |
|------|----------------------|---------|
| `archetypes/Resume_Template_1.html` | [Archetype A] + [Archetype B] | [Description of target roles] |
| `archetypes/Resume_Template_2.html` | [Archetype C] + [Archetype D] | [Description of target roles] |

### Template Selection Process

1. **Analyze the job description** to identify which archetypes are most relevant
2. **Select the closest matching template** from the table above
3. **Start from that template** and modify:
   - Adjust the summary to match specific role requirements
   - Reorder or swap bullets to emphasize relevant experience
   - Add job-specific keywords for ATS optimization
   - Adjust skills section to match required tools/technologies

### Archetype Definitions (Customize These)

Define your own archetypes based on your experience and target roles:

1. **[Archetype Name]** — [Description of what this emphasizes]
2. **[Archetype Name]** — [Description of what this emphasizes]
3. **[Archetype Name]** — [Description of what this emphasizes]

## Writing Style

- Use concrete metrics and outcomes over vague descriptions
- Avoid jargon — let results speak
- Keep bullets scannable and outcome-focused
- Avoid complex punctuation such as semicolons
- Keep cover letters to 3-4 paragraphs, 300-400 words total
- **Bold the action statement and metrics together** (e.g., "**Grew revenue 37% YoY** by identifying...")
- Use a casual, direct tone. Avoid buzzwords like "synergy," "leverage," "passionate," etc.

## Resume Formatting

- **Resumes must not exceed 2 pages**
- **Avoid page breaks that interrupt a job** — each job should stay together on one page
- **Avoid page breaks a few lines after headings** — prevent orphaned headings
- Use CSS page-break rules in HTML versions to control pagination

## Tools I Have NOT Used (Do Not Include)

List tools you haven't used to prevent the AI from adding them:

- [Tool 1]
- [Tool 2]
- [Tool 3]

## Critical Rules

- **Never invent experience.** When generating a resume and a gap is found, ask a clarifying question.
- **Never assume or fabricate details.** If something is unclear, ask.

## Job Description Processing

### Dual Scoring System

Two separate scores evaluate job fit during resume generation:

**1. Suitability Score (Line 2 of JD file)**
- Evaluates the generated resume from a hiring manager's perspective
- Considers how compelling the candidate story is, relevance of experience, strength of achievements
- Written as: `<!-- suitability: XX -->`
- **Do NOT generate resumes with less than 80% suitability**

**2. ATS Score (Line 3 of JD file)**
- Keyword and phrase alignment against the job description
- Checks for exact terminology matches, required skills coverage, tools mentioned
- Written as: `<!-- ats: XX -->`
- **Do NOT generate resumes with less than 80% ATS match**

### Single Job Description Workflow

1. Provide **preliminary suitability assessment** of fit based on resume and experience profile
2. If proceeding, ask gap questions **one at a time** about missing experience
3. When user fills a gap, **add new information to Experience_Profile.md**
4. Generate resume:
   - **Start from the most relevant archetype template**
   - Perform dual evaluation and write scores to JD file
   - **Both scores must be at least 80%**
5. **Spawn verification agent** to check accuracy against Experience_Profile.md

### Batch Processing Workflow

When evaluating a folder of job descriptions:

1. **Discovery** — Read all JD files and Experience_Profile.md
2. **Assessment** — Preliminary suitability assessment for each, identify best archetype, rank by fit
3. **Gap Questions** — Ask ONE AT A TIME for each selected role, add new info to Experience_Profile.md
4. **Generate Materials** — Create subfolders, generate resume + cover letter + HTML versions
5. **Verification** — Spawn verification agents to check accuracy

### Resume Verification Agent

After generating each resume, spawn an agent to verify:
- Employment dates match Experience_Profile.md
- Job titles match Experience_Profile.md
- Metrics and numbers are accurate
- Claims are supported by documented experience
- No prohibited tools are included

## PDF Generation

- **Do NOT auto-generate PDFs** — wait for user to review HTML files first
- Only generate PDFs when explicitly requested
- Use Chrome headless mode:
```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="output.pdf" "file://input.html"
```
- **Resume PDF naming:** "Your Name - Resume.pdf"
- **Cover Letter PDF naming:** "Your Name - Cover Letter.pdf"

## When Revising Content

- Always read the latest version of files before editing
- Maintain consistency across resume, Experience Profile, and any other documents
- Flag any discrepancies between documents
