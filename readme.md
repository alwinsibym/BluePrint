# BluePrint

AI-assisted software planning. BluePrint turns a project idea into a structured planning package — requirements, architecture, database design, documentation and a starter project skeleton — using language models that run locally through [Ollama](https://ollama.com).

It covers the planning phase of the SDLC rather than generating a finished application. Four specialised agents produce the planning artifacts, and a deterministic generator turns them into files.

---

## What it does

| Stage | Output | How it is produced |
|---|---|---|
| **Requirements elicitation** (optional) | A guided six-phase interview that ends in a requirements document | LLM-driven, stateless chat |
| **Requirements agent** | Objectives, functional / non-functional requirements, user stories, modules, tech stack | LLM + Pydantic validation |
| **Architecture agent** | Components, layers, folder structure, technology recommendations | LLM + Pydantic validation |
| **Database agent** | Entities, relationships, SQL schema, Mermaid ER diagram | LLM + Pydantic validation |
| **Documentation agent** | Project overview, README and installation guide | LLM + Pydantic validation |
| **Scaffold agent** | A React + FastAPI project skeleton rendered from templates | Deterministic, no LLM call |
| **Export** | ZIP of the scaffold, Word (DOCX), PDF, and an IEEE Std 830 SRS | Backend services |

The planning agents are the only parts that call the model. Scaffold generation is plain Python and templates, so the same planning data always produces the same files.

```mermaid
flowchart LR
    I[Idea or elicitation interview] --> R[Requirements agent]
    R --> A[Architecture agent]
    A --> D[Database agent]
    D --> O[Documentation agent]
    O --> S[Scaffold agent<br/>deterministic]
    S --> E[ZIP · DOCX · PDF · SRS]
```

A web dashboard drives the pipeline. Signed-in users can save projects and reopen past results.

## Architecture

```mermaid
flowchart TB
    UI[React frontend<br/>TanStack Start · Tailwind] -->|REST| API[FastAPI routers]
    UI -->|auth · project storage| SB[(Supabase)]
    API --> AG[Agents]
    AG --> SV[Services<br/>prompts · JSON parsing · validation]
    SV --> LLM[Ollama client<br/>httpx]
    LLM --> OL[(Ollama · qwen3:8b)]
    AG --> CTX[ProjectContextManager<br/>shared in-memory context]
    AG --> GEN[Project generator<br/>templates · validator]
```

- **Agents** share a small `BaseAgent` interface and read and write a common `ProjectContext`.
- **Services** load the prompt files in `backend/app/prompts/`, call the model, and validate the JSON they get back with Pydantic models.
- **Project generator** (`builder`, `file_generator`, `renderer`, `validator`) is kept separate from the AI layer on purpose: the models decide *what* to build, and the generator decides *how* the files are written.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TanStack Start and Router, Vite, Tailwind CSS 4, Radix UI / shadcn components, Axios, Mermaid, Recharts, Framer Motion, Zod |
| Backend | Python, FastAPI, Pydantic v2, httpx, ReportLab (PDF and SRS), python-docx |
| AI | Ollama with `qwen3:8b` by default (configurable) |
| Auth and storage | Supabase: email/password and Google sign-in, saved projects |

The template renderer is a small custom implementation, not Jinja2.

## API

All routes are served by the FastAPI app on port 8000 (interactive docs at `/docs`).

| Method | Route | Purpose |
|---|---|---|
| POST | `/elicit/start`, `/elicit/chat` | Guided requirements interview |
| POST | `/agents/requirements` | Generate requirements |
| POST | `/agents/architecture` | Generate architecture |
| POST | `/agents/database` | Generate schema and ER diagram |
| POST | `/agents/documentation` | Generate documentation |
| POST | `/agents/scaffold` | Generate the project skeleton |
| POST | `/agents/scaffold/export-zip` | Download the scaffold as a ZIP |
| POST | `/export/docx`, `/export/pdf`, `/export/srs` | Word, PDF and IEEE 830 SRS exports |
| POST | `/generate`, `/test-llm` | Direct generation and a model connectivity check |

## Getting started

**Prerequisites:** Python 3.10+ (tested on 3.13), a current Node.js LTS (tested on 22), [Ollama](https://ollama.com), and optionally a Supabase project for sign-in and saved projects.

```bash
# 1. Pull the model
ollama pull qwen3:8b

# 2. Backend (http://localhost:8000)
cd backend
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python run.py

# 3. Frontend (in a second terminal)
cd frontend
npm install
cp .env.example .env.local        # add your Supabase URL and anon key
npm run dev
```

Generation can take a few minutes per agent with an 8B model on a laptop, and the client timeouts are set to match.

### Configuration

Backend settings (`backend/.env`):

| Variable | Default | Meaning |
|---|---|---|
| `OLLAMA_HOST` | `http://127.0.0.1:11434` | Ollama server |
| `OLLAMA_MODEL` | `qwen3:8b` | Model name |
| `OLLAMA_TEMPERATURE` | `0.3` | Lower gives steadier JSON |
| `OLLAMA_TIMEOUT` | `600` | Request timeout, seconds |
| `OLLAMA_MAX_TOKENS` | `3000` | Max tokens per response |
| `OLLAMA_THINK` | `false` | Qwen3 extended thinking (much slower) |
| `REQUIREMENTS_AGENT_RETRY_COUNT` | `1` | Parse retries for the requirements agent |

Frontend settings (`frontend/.env.local`): `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, and optionally `VITE_API_URL` (defaults to port 8000 on the current host).

## Tests

```bash
cd backend
pip install pytest pytest-asyncio
python -m pytest app/tests
```

The suite covers the services and endpoints for every agent, scaffold generation, ZIP export and a full pipeline simulation. `test_llm_integration.py` talks to a real Ollama server, so it needs Ollama running.

## Project structure

```
BluePrint/
├── backend/
│   ├── run.py
│   ├── requirements.txt
│   └── app/
│       ├── main.py              FastAPI app and CORS
│       ├── api/                 router and endpoints
│       ├── agents/              requirements, architecture, database, documentation, scaffold
│       ├── services/            prompt loading, LLM calls, parsing, DOCX / PDF / SRS / ZIP
│       ├── llm/                 Ollama client
│       ├── models/              Pydantic schemas
│       ├── prompts/             prompt templates (Markdown)
│       ├── project_generator/   deterministic file generation and validation
│       ├── templates/           scaffold templates
│       ├── context_manager.py   shared ProjectContext
│       └── tests/
├── frontend/
│   └── src/
│       ├── routes/              landing, dashboard, docs, login, signup
│       ├── components/          dashboard panels and UI components
│       ├── services/            API and Supabase clients
│       └── lib/                 auth context, Supabase client
├── project.md                   project description
└── roadmap.md                   phase-by-phase development log
```

## Current limitations

- **The "Architecture Review Board" panel is a prototype.** It returns fixed example feedback after a short delay and does not call a model yet. A real review agent is planned.
- **Single shared context.** `ProjectContextManager` holds one in-memory context, so the backend is designed for one local user at a time.
- **CORS is open** (`*`) for local development and should be restricted before any deployment.
- **The Supabase schema is not in the repo.** `frontend/src/services/projects.ts` expects the tables `projects`, `project_requirements`, `project_architecture`, `project_database_schema`, `project_documentation`, `project_scaffold_files` and `generation_events`.
- **Output quality depends on the local model.** Small models sometimes return malformed JSON, which is why responses are validated and the requirements agent retries.

## Roadmap

- Real AI review agent for architecture and schema critique (agent orchestration with CrewAI is being considered)
- GitHub repository creation and `git init` from the generated scaffold
- Docker and CI/CD templates
- Cost and timeline estimation
- Additional framework targets for the scaffold

## Author

Alwin Siby — MCA (2025–2027), SJCET Palai.
Developed as an MCA mini project. A licence has not been added yet.
