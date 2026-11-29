# ResumeNova — AI Resume Analyzer

ResumeNova is a full-stack resume analysis and career-support application. It parses resumes, evaluates ATS-oriented formatting and content, extracts skills, compares resumes with job descriptions, and provides a retrieval-augmented (RAG) career assistant grounded in indexed documents.

## Features
- Parse PDF, DOCX, TXT, and Markdown resumes.
- Generate ATS-readiness feedback, formatting checks, and actionable improvement suggestions.
- Extract skills and highlight keyword or qualification gaps.
- Compare resume content with a job description.
- Retrieve relevant resume and career-reference passages for grounded assistant responses.
- Display source references, including document and page information when available.
- Generate recruiter introductions and application-preparation content.
- Keep user document collections logically isolated.
- Use local Ollama inference when configured, with a deterministic fallback path where implemented.

## Architecture
    React frontend
         |
         v
    Flask REST API
      |-- Resume parsing and ATS analysis
      |-- RAG chat and job matching
         |
         v
    Document extraction and normalization
         |
         v
    Chunking -> Sentence Transformers embeddings
         |
         v
    ChromaDB vector collections
         |
         v
    Optional local Ollama model
         |
         v
    Grounded answer with retrieved source references

## Technology
| Layer | Technologies |
| --- | --- |
| Frontend | React, Axios, CSS |
| Backend | Python, Flask, Flask-CORS |
| Document parsing | pdfplumber, python-docx |
| Embeddings | Sentence-Transformers, all-MiniLM-L6-v2 |
| Vector storage | ChromaDB |
| Local inference | Ollama (configurable) |
| Tests | pytest and frontend test scripts |

## Requirements
- Python 3.10+ (Python 3.12 recommended by project configuration)
- Node.js 18+ and npm
- Ollama only for local LLM-generated responses

## Run locally

Backend, in PowerShell:
    cd backend
    python -m venv venv
    .\venv\Scripts\Activate.ps1
    pip install -r requirements.txt
    Copy-Item .env.example .env
    python app.py

The API is expected at http://127.0.0.1:5000.

Frontend, in a second terminal:
    cd frontend
    npm install
    npm run build
    npm start

The development frontend is expected at http://localhost:3000.

Optional local model:
    ollama serve
    ollama pull qwen3:8b

The model name is configurable. Check the local environment and backend configuration before changing it. If Ollama is unavailable, the application can use its built-in grounded fallback where implemented.

## Configuration
The backend reads configuration from backend/.env. Common RAG settings include OLLAMA_BASE_URL, RAG_LLM_MODEL, RAG_EMBEDDING_MODEL, RAG_EMBEDDING_DEVICE, RAG_ENABLED, RAG_TOP_K, RAG_CHUNK_SIZE, RAG_CHUNK_OVERLAP, and RAG_VECTOR_DB_PATH. Use .env.example as the source of truth for supported variables. Never commit API keys, uploaded resumes, local databases, or environment files.

## Tests
Backend:
    $env:PYTHONPATH="backend"
    python -m pytest backend/tests -v

Frontend:
    npm --prefix frontend test -- --watchAll=false
    npm --prefix frontend run build

## Privacy and responsible use
- Resume files contain personal information. Process only documents you are authorized to use.
- Keep uploaded documents, local vector-store data, and secrets out of version control.
- ATS scores are guidance, not a hiring decision or guarantee.
- Review generated resume edits and application materials before submitting them.
- Verify important claims against the original documents; RAG quality depends on retrieved source content.

## Documentation
- RAG Architecture: docs/RAG_ARCHITECTURE.md
- RAG API Reference: docs/RAG_API.md

## Author and license
Developed by [Chethan N.](https://github.com/ChethanNGowda). See the repository license file for applicable terms.
