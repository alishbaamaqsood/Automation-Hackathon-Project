# 🚀 Smart Resume Filter

An intelligent hiring automation system that streamlines resume screening using AI, vector search, and workflow automation.


## 📌 Project Overview

The AI-Powered HR Automation System automates the candidate screening process by analyzing resumes against job descriptions using Artificial Intelligence.

When a candidate submits their resume and selects a job role, the system:

- Automatically downloads the resume
- Retrieves the relevant job description
- Converts documents into embeddings
- Stores and searches data using a vector database
- Uses AI to evaluate resume-job compatibility
- Generates suitability analysis
- Returns structured evaluation results

This eliminates manual resume screening and improves hiring efficiency.


## ✨ Key Features

- 📄 Resume Upload via Form
- 🎯 Job Role Selection (Backend, Frontend, SQA, Data Scientist)
- 📂 Automatic Job Description Retrieval (Google Drive)
- 🤖 AI Resume Analysis using Google Gemini
- 🧠 Vector Search with Pinecone
- 💬 AI Agent with Memory
- 📡 Webhook-based API Endpoint
- 🔍 Smart Resume-Job Matching
- 📊 Structured Evaluation Output


## 🛠 Tech Stack

- **Automation Platform:** n8n
- **AI Model:** Google Gemini
- **Embeddings:** Gemini Embeddings
- **Vector Database:** Pinecone
- **File Storage:** Google Drive
- **Agent Framework:** LangChain (via n8n)
- **API Handling:** Webhooks (REST)


## 🔄 System Workflow

### 1️⃣ Form Submission
Candidate submits:
- Selected Job Role
- Resume (PDF)

### 2️⃣ File Processing
- Resume file is split and extracted
- Switch logic identifies job role
- Corresponding job description is fetched from Google Drive

### 3️⃣ Data Embedding
- Resume content converted into embeddings
- Stored inside Pinecone vector database

### 4️⃣ AI Evaluation
- AI Agent retrieves relevant job data
- Compares resume with job requirements
- Generates structured evaluation

### 5️⃣ Response Handling
- Results returned via webhook
- Ready for logging or notification system

## 📡 API Endpoint

### POST Request


## Agent Skill: resume-screener

The `resume-screener-skill/` folder packages this project as an agent skill. Its `SKILL.md` follows the standard skill format: YAML frontmatter, then instructions for the agent.

Given a resume and a job description, the skill returns:

- a 0-100 fit score
- matched and missing requirements, with evidence quoted from the resume
- a shortlist, maybe or reject recommendation
- interview questions that probe the gaps

It also answers factual questions about a resume and ranks several resumes against one role.

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions |
| `references/scoring-rubric.md` | Scoring formula and recommendation thresholds |
| `references/sample-job-descriptions.md` | Generic job descriptions for the four roles |
| `n8n/resume-filter-workflow.json` | The workflow without credentials, ready to import into n8n |
| `n8n/SETUP.md` | n8n import and credential setup steps |

Score results are decision support for a human recruiter, not an automatic hiring decision.
