# Ask My Notes

Ask My Notes is a full-stack Retrieval-Augmented Generation (RAG) application
that answers questions from PDF notes. It retrieves relevant passages from a
local ChromaDB vector database, then uses Groq's AI API to generate an answer
based only on those passages.

## Features

- Ask natural-language questions about uploaded PDF notes
- Retrieve the four most relevant text passages for each question
- Display the PDF and page number used for each answer
- Upload PDFs from the browser
- Store extracted note passages in a persistent local ChromaDB database
- Ingest existing PDFs from the backend's `docs` directory

## Architecture

- **Frontend:** React 19 and Vite
- **Backend:** FastAPI
- **Vector database and retrieval layer:** ChromaDB
- **PDF processing:** PyPDF
- **AI responses:** Groq API

The frontend sends questions to the FastAPI backend. The backend uses ChromaDB
to retrieve the most relevant note passages, sends those passages and the
question to Groq, and returns the generated answer with source metadata. This
retrieval-and-generation flow is the RAG pipeline.

## Project Structure

```text
ask-my-notes/
├── backend/
│   ├── docs/         # PDFs to ingest
│   ├── ingest.py     # PDF extraction and ChromaDB indexing
│   ├── main.py       # FastAPI application and API routes
│   └── requirements.txt
├── frontend/
│   ├── src/          # React application
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## Prerequisites

- Python 3.10 or newer
- Node.js and npm
- A [Groq API key](https://console.groq.com/)

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/ABHILASHR0Y/ask-my-notes.git
cd ask-my-notes
```

### 2. Configure the backend

Create a Python virtual environment and install the backend dependencies:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r backend/requirements.txt
```

On Windows, activate the environment with:

```powershell
venv\Scripts\activate
```

Create `backend/.env` and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

### 3. Add and ingest notes

Place PDF files in `backend/docs`, then run the ingestion script from the
backend directory:

```bash
cd backend
python ingest.py
```

This creates a persistent `backend/notes_db` database containing the extracted
text passages. You can skip this step if you plan to upload PDFs through the
browser.

### 4. Start the backend

From the `backend` directory, run:

```bash
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`.

### 5. Start the frontend

In another terminal, install and run the frontend:

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Check backend status and indexed passage count |
| `POST` | `/ask` | Ask a question using JSON `{"question": "..."}` |
| `POST` | `/upload` | Upload a PDF using multipart form data |

## Notes

- The frontend currently expects the backend at `http://localhost:8000`.
- Answers are restricted to retrieved note passages. If an answer is not found,
  the backend responds with "Not found in your notes."
- `backend/notes_db`, `.env`, `venv`, and `node_modules` are excluded from
  Git by the project ignore files.
