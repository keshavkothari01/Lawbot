# Lawbot

Lawbot is a legal document assistant built with Retrieval-Augmented Generation (RAG). It lets you upload a PDF, search for relevant passages, ask follow-up questions, and generate a downloadable conversation report.

## Features

- Upload and analyze legal PDFs
- Retrieve relevant sections with a FAISS vector store
- Answer questions with Groq and Llama 3.1
- Summarize legal documents
- Generate a PDF report of the conversation

## Tech Stack

- Streamlit for the user interface
- LangChain for prompt and chain orchestration
- FAISS for vector search
- PDFPlumber for PDF extraction
- Groq for LLM inference
- ReportLab for PDF report generation

## Project Structure

```text
frontend.py         Streamlit UI for Lawbot
rag_pipeline.py     Retrieval and generation logic
vector_database.py  PDF loading, chunking, and FAISS indexing
main.py             Alternate Streamlit entry point
requirements.txt    Python dependencies
README.md           Project documentation
```

## Installation

```bash
git clone <your-github-repo-url>
cd Lawbot
python -m venv venv
source venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
```

On Windows, activate the virtual environment with:

```bash
venv\Scripts\activate
```

## Environment Setup

Set your Groq API key before running the app:

```bash
export GROQ_API_KEY=your_api_key_here
```

On Windows:

```bash
set GROQ_API_KEY=your_api_key_here
```

## Run the App

```bash
streamlit run frontend.py
```

## How It Works

1. Upload a legal PDF.
2. The document is split into chunks and indexed in FAISS.
3. Questions are matched against the most relevant chunks.
4. Groq generates a grounded answer from the retrieved context.
5. You can download a PDF report of the conversation.

## Deployment

If you deploy Lawbot on Streamlit Community Cloud, make sure the repository is pushed to GitHub first and `GROQ_API_KEY` is added in the app secrets.

## Future Improvements

- Support more file types such as DOCX and TXT
- Improve retrieval quality for longer documents
- Add a cleaner report layout and export options

## Live Demo

If you publish the app, replace this section with your Streamlit URL.
