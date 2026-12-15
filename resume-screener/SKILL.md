---
name: resume-screener
description: Screens a candidate's resume against a job description and returns an evidence-based fit score (0-100), matched and missing requirements, and a shortlist recommendation. Use when the user shares a resume (PDF, DOCX or text) together with a job description or job role and asks whether the candidate fits, how they compare, or who to shortlist. Also covers answering factual questions about a resume ("what are their skills?") and comparing several resumes for one role.
---

# Resume Screener

Compare a resume with a job description and give a fair, evidence-based verdict. Every claim must come from the resume text. Never guess.

## When to use

- The user gives a resume and a job description (or a job role) and asks "is this candidate a fit?", "score this resume", or "should we shortlist?"
- The user gives several resumes for one role and wants them ranked.
- The user asks a factual question about a resume ("skills?", "last job?", "education?").

If the job description is missing, ask for it. If the user only names a role (for example "Backend Developer"), you may use the matching sample in [references/sample-job-descriptions.md](references/sample-job-descriptions.md), but say clearly that you used a generic description.

## Step 1: Get the text

- PDF: extract the text (for example with `pdftotext`, or Python `pypdf`). DOCX: use `python-docx` or `pandoc`.
- If extraction gives empty or garbled text (a scanned PDF), tell the user and ask for a text version. Do not score a resume you could not read.

## Step 2: Break the job description into requirements

List each requirement and tag it:

- **must-have**: words such as "required", "must", "minimum", or a core skill for the role
- **nice-to-have**: "preferred", "plus", "bonus"

Keep the list short: usually 5 to 12 requirements.

## Step 3: Match with evidence

For each requirement, search the resume and mark it:

- **met**: there is a direct statement, with a quote or a short paraphrase plus where it appears (section or job).
- **partial**: related but weaker evidence. For example, the role wants 3 years and the resume shows 1, or it lists a similar tool.
- **missing**: no evidence. Do not assume a skill because of a job title.

Score with the rubric in [references/scoring-rubric.md](references/scoring-rubric.md).

## Step 4: Output

Return this structure (Markdown by default, JSON if the user asks):

```json
{
  "candidate": "name from resume, or 'Candidate 1'",
  "role": "job title",
  "fit_score": 0,
  "recommendation": "shortlist | maybe | reject",
  "must_have": [{"requirement": "", "status": "met|partial|missing", "evidence": ""}],
  "nice_to_have": [{"requirement": "", "status": "met|partial|missing", "evidence": ""}],
  "strengths": [""],
  "gaps": [""],
  "interview_questions": ["2-4 questions that probe the gaps"],
  "confidence": "high | medium | low"
}
```

Then add a 2 to 3 line plain-language summary.

To rank several resumes, score each one separately and then give a table: rank, name, score, recommendation, main gap.

## Answering questions about a resume

When the user asks a factual question rather than for a score:

- Answer only from the resume. If something is not in it, say: "That information is not in the resume."
- If the input is a single word (for example "Skills"), summarise that section.
- Keep it short and neutral, with no "selling" of the candidate. Use bullet points for lists and **bold** dates, job titles and university names. Stay under 150 words.

## Fairness rules (always follow)

- Score only job-related evidence: skills, experience, education and certifications that the job description asks for.
- Ignore and never mention name, gender, age, photo, religion, ethnicity, nationality, marital status, disability or address. Do not let them affect the score.
- Do not penalise career gaps or non-traditional paths unless the job description has a specific, job-related requirement.
- The output is decision support for a human recruiter. Say so if the user seems to treat it as an automatic hire or reject decision.

## Privacy

Resumes contain personal data. Do not save, upload or send resume content anywhere unless the user asks you to. Do not repeat contact details (phone, email, address) in the output unless the user asks.

## Optional: n8n automation

[n8n/resume-filter-workflow.json](n8n/resume-filter-workflow.json) is an n8n workflow that automates the intake side:

1. A web form takes the job role and resume.
2. The workflow fetches the matching job description from Google Drive.
3. It stores the documents in a Pinecone vector index.
4. A chat agent (Google Gemini) answers questions over the stored resumes.

Setup steps are in [n8n/SETUP.md](n8n/SETUP.md). The workflow does not contain any credentials. The user adds their own.
