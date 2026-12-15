# n8n workflow setup

## What you need

- n8n, either self-hosted or n8n Cloud
- A Google account with Google Drive
- A Pinecone account with an index of dimension 3072, which is what `gemini-embedding-001` produces
- A Google Gemini API key

## Steps

1. In n8n, go to **Workflows → Import from File** and choose `resume-filter-workflow.json`.
2. Create the credentials in n8n and select them on these nodes:
   - **Google Drive OAuth2**: the "Search files and folders" and "Download file" nodes
   - **Google Gemini (PaLM) API**: the Gemini chat model and embeddings nodes
   - **Pinecone API**: both Pinecone Vector Store nodes
3. In both Pinecone nodes, replace `YOUR_PINECONE_INDEX` with your index name.
4. In Google Drive, add one PDF job description per role. Name each file after the role: `Backend Developer`, `Frontend Developer`, `Sqa Engineer`, `Data Scientist`. The workflow searches Drive by the role chosen in the form.
5. Activate the workflow. Open the form URL, pick a role and upload a resume.
6. Ask questions about the stored resumes in the chat trigger.

## Notes

- The workflow stores resume content in your Pinecone index. Delete old entries when you no longer need them, and tell applicants how their data is used.
- Never commit or share an exported workflow that includes credentials.
