# StudyDesk: AI Study Assistant

An AI-powered study assistant for students. Upload your notes, ask questions in plain English, and get answers **with the page they came from**. It also writes summaries, generates quizzes, and tracks which topics you keep getting wrong.

> **Live demo:** _add your link here_  |  **Built by:** _your name, B.Tech IT_

## Features

- **Ask your notes.** Answers come only from your uploaded material, with source passages and page numbers, so you can verify them.
- **Summaries.** Summarise everything or a single topic.
- **Quiz generator.** Multiple-choice questions with instant grading and explanations.
- **Revision tracker.** Every quiz answer is saved per topic, and your weakest topics are listed first.
- **Library.** Upload PDF, TXT or MD files and organise them by subject.
- **Accounts.** Register and log in with JWT sessions and PBKDF2-hashed passwords. Sign-up can be limited to a college email domain.
- **Works offline too.** If no AI model is reachable, it falls back to matching passages, an extractive summary and fill-in-the-blank quizzes instead of failing.

## How it works

```mermaid


This is a Retrieval-Augmented Generation (RAG) pipeline. The model is told to answer only from the retrieved notes, which reduces made-up answers.

 ##Tech stack

| Layer | Tools |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Database | SQLite |
| Retrieval | BM25 keyword ranking (pure Python) |
| PDF parsing | pypdf |
| Auth | PyJWT, PBKDF2-HMAC-SHA256 |
| LLM | Any OpenAI-compatible API: Ollama, Groq, Gemini, OpenRouter |
| Frontend | HTML, CSS and vanilla JavaScript (no build step) |

## Getting started

```bash
git clone <your-repo-url>
cd ai-study-assistant
python -m venv venv
pip install -r requirements.txt   # Windows: .\venv\Scripts\python.exe -m pip install -r requirements.txt
cp .env.example .env              # Windows: copy .env.example .env
python main.py                    # Windows: .\venv\Scripts\python.exe main.py
```

Open <http://127.0.0.1:8000>, create an account and upload your notes. Interactive API docs are at <http://127.0.0.1:8000/docs>.

**Windows tip:** if PowerShell refuses to run `activate`, call the venv's Python directly as shown above.

## Configuration (`.env`)

| Variable | Purpose |
|---|---|
| `LLM_BASE_URL` | OpenAI-compatible endpoint, e.g. `http://localhost:11434/v1` for Ollama. Leave empty for offline mode. |
| `LLM_MODEL` | Model name, e.g. `llama3.2` for Ollama. |
| `LLM_API_KEY` | API key for hosted providers (not needed for Ollama). |
| `ALLOWED_EMAIL_DOMAIN` | Optional. Restrict sign-up to one domain, e.g. `mycollege.edu.in`. |
| `SECRET_KEY` | Optional. Fixed JWT secret. Otherwise one is generated in `data/secret.key`. |
| `DATA_DIR` | Optional. Where the SQLite database is stored. |

## API overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/register`, `/api/login` | Create an account / log in |
| GET, POST | `/api/documents` | List / upload notes |
| DELETE | `/api/documents/{id}` | Delete a document |
| POST | `/api/ask` | Question answering with sources |
| POST | `/api/summary` | Summarise notes or a topic |
| POST | `/api/quiz` | Generate a quiz |
| POST | `/api/quiz/submit` | Save quiz results |
| GET | `/api/weak-topics` | Topics ranked weakest first |

## Project structure

```
main.py             FastAPI app: auth, documents, ask, summary, quiz, revision
rag.py              Parsing, chunking, BM25 retrieval, LLM client, offline fallbacks
static/index.html   Complete frontend
data/               SQLite database and secret key (created on first run)
```

## Limitations

- Scanned PDFs without a text layer can't be read (OCR is not included).
- Retrieval is keyword-based (BM25), so questions that use very different words from the notes may miss.
- Each user sees only their own uploaded notes.

## Roadmap

- [ ] Embedding-based retrieval (sentence-transformers + ChromaDB)
- [ ] Teacher-shared notes visible to a whole class
- [ ] Past-paper analyzer for repeated topics
- [ ] Exam-date revision planner
- [ ] Accuracy evaluation on a set of test questions
- [ ] Postgres support for hosted deployment

## License

Add a license of your choice (MIT is common for student projects).
