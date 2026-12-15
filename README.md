# Smart Resume Filter

AI-powered resume screening for HR teams, built for an automation hackathon.

This system screens resumes for hiring. It is built with n8n, Google Gemini, the Pinecone vector database and Google Drive.

A candidate fills in a form, picks a job role and uploads a resume. The system pulls up the job description for that role and stores both documents in a vector database. An AI agent then answers recruiters' questions about the candidates.

The repository also includes an **agent skill** (`resume-screener-skill/`). It scores a resume against a job description and recommends whether to shortlist the candidate.

## Contents

1. [Features](#1-features)
2. [Tech Stack](#2-tech-stack)
3. [How It Works](#3-how-it-works)
4. [Repository Structure](#4-repository-structure)
5. [Setup](#5-setup)
6. [API Reference](#6-api-reference)
7. [Agent Skill: resume-screener](#7-agent-skill-resume-screener)
8. [Fairness and Privacy](#8-fairness-and-privacy)
9. [Limitations and Future Work](#9-limitations-and-future-work)
10. [Author](#10-author)

## 1. Features

- Resume upload through an n8n form
- Job role selection: Backend Developer, Frontend Developer, SQA Engineer, Data Scientist
- The job description for the chosen role is fetched from Google Drive
- Resumes and job descriptions are stored in Pinecone with Gemini embeddings (`gemini-embedding-001`)
- An AI agent (Google Gemini, built with LangChain nodes in n8n) answers questions using only the stored data
- Chat trigger with conversation memory
- Webhook API so the agent can be used from other apps
- Fit scoring and shortlisting through the agent skill

## 2. Tech Stack

| Part | Tool |
|------|------|
| Automation platform | n8n |
| Language model | Google Gemini |
| Embeddings | Gemini Embeddings (`gemini-embedding-001`) |
| Vector database | Pinecone |
| File storage | Google Drive |
| Agent framework | LangChain nodes in n8n |
| API | n8n Webhook (REST) |

## 3. How It Works

### 3.1 Form submission

The candidate picks a job role and uploads a resume (PDF).

### 3.2 Job description lookup

A **Switch** node sends each role down its own path. That path searches Google Drive for a file with the role's name and downloads it.

### 3.3 Text extraction

`Task (2).json` only: the PDFs are converted to text, which is saved in a `job_description_text` field.

### 3.4 Embedding and storage

The documents are split into chunks, embedded with Gemini and inserted into a Pinecone index.

### 3.5 AI agent

The agent searches Pinecone through a **Vector Store Tool**. It follows strict rules:

- It uses only the retrieved data. If something is missing, it says so instead of guessing.
- Its answers are short and neutral, with bullet points and a limit of 150 words.
- Dates, job titles and university names are shown in **bold**.

### 3.6 Response

Users can ask questions in the n8n chat or call the webhook. Webhook answers come back in the HTTP response.

## 4. Repository Structure

```
├── Hr Automation Sys (1).json    # Workflow with the webhook API, chat agent and memory
├── Task (2).json                 # Workflow that extracts PDF text and has the strict agent prompt
├── Hackathon Video.mp4           # Demo video
└── resume-screener-skill/        # Agent skill package (see below)
    ├── SKILL.md
    ├── references/
    │   ├── scoring-rubric.md
    │   └── sample-job-descriptions.md
    └── n8n/
        ├── resume-filter-workflow.json
        └── SETUP.md
```

Credentials, instance IDs and webhook IDs have been removed from all workflow files.

## 5. Setup

1. Import a workflow into n8n: **Workflows → Import from File**.
2. Create these credentials in n8n and select them on the matching nodes:
   - **Google Drive OAuth2**: the "Search files and folders" and "Download file" nodes
   - **Google Gemini (PaLM) API**: the chat model and embeddings nodes
   - **Pinecone API**: the Pinecone Vector Store nodes
3. Create a Pinecone index with dimension **3072**. In the Pinecone nodes, replace `YOUR_PINECONE_INDEX` with its name.
4. Upload one job description PDF per role to Google Drive. Name each file after its role: `Backend Developer`, `Frontend Developer`, `Sqa Engineer`, `Data Scientist`.
5. Activate the workflow, open the form URL and submit a resume.

`resume-screener-skill/n8n/SETUP.md` has more detail.

## 6. API Reference

`Hr Automation Sys (1).json` exposes the AI agent through a webhook.

### Request

```
POST https://<your-n8n-host>/webhook/LLM
Content-Type: application/json
```

```json
{
  "sessionId": "candidate-review-1",
  "action": "sendMessage",
  "chatInput": "What are the candidate's key skills?"
}
```

| Field | Description |
|-------|-------------|
| `chatInput` | The question for the agent |
| `sessionId` | Identifies the conversation for chat memory |
| `action` | The chat action (`sendMessage`) |

### Example (curl)

```bash
curl -X POST "https://<your-n8n-host>/webhook/LLM" \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"demo","action":"sendMessage","chatInput":"Skills"}'
```

### Response

The answer is returned in the HTTP response body.

While you build the workflow, use `/webhook-test/LLM` instead of `/webhook/LLM`.

## 7. Agent Skill: resume-screener

The `resume-screener-skill/` folder packages this project as an agent skill. Its `SKILL.md` follows the standard skill format: YAML frontmatter, then instructions for the agent.

Given a resume and a job description, the skill returns:

- a **fit score** from 0 to 100
- the **matched and missing requirements**, with evidence taken from the resume
- a recommendation: **shortlist**, **maybe** or **reject**
- **interview questions** that probe the gaps

It also answers factual questions about a resume and ranks several resumes for the same role.

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions |
| `references/scoring-rubric.md` | Scoring formula and recommendation rules |
| `references/sample-job-descriptions.md` | Generic job descriptions for the four roles |
| `n8n/resume-filter-workflow.json` | Workflow without credentials, ready to import |
| `n8n/SETUP.md` | Steps to import the workflow and set up credentials |

To use the skill, add the folder (or a zip with `SKILL.md` at its root) to any agent that supports skills.

## 8. Fairness and Privacy

- Scores use only job-related evidence. Name, gender, age, religion, nationality and similar personal details are ignored.
- The output helps a human recruiter decide. It is not an automatic hiring decision.
- Resumes contain personal data. Tell applicants how their data is used, and delete old entries from your Pinecone index when you no longer need them.

## 9. Limitations and Future Work

- The workflows store resumes and let you ask questions about them, but they do not score them. Scoring is done by the agent skill.
- The form mentions logging results to a sheet and notifying HR and the applicant. These steps are not built yet.
- Job descriptions are found by searching Drive for the role name, so each file name must match its role exactly.
- Planned: run the skill's scoring rubric inside the n8n workflow, log results to Google Sheets and send emails to HR and applicants.

## 10. Author

**Alishba Maqsood**

Demo video: `Hackathon Video.mp4`
