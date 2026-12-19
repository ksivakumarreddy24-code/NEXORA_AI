# NEXORA AI — Personal AI Operating System (Starter)

NEXORA is a modular, voice-enabled AI assistant starter project. It includes a React dashboard,
FastAPI backend, Gemini-compatible model adapter, optional Ollama adapter, agent modules,
market research tools, export research helpers, persistent memory, and human approval gates.

**Important:** This is a working foundation, not a guaranteed-profit trading system or a fully
autonomous JARVIS. Market data coverage depends on configured providers. Trading is research /
paper-trading only; no live order placement is implemented.

## Requirements
- Python 3.11+
- Node.js 20+
- PostgreSQL 15+ (or SQLite for local development)
- Optional: Gemini API key OR a local Ollama installation/model

## Quick start (Git Bash on Windows)

From the project folder, start the backend with:

```bash
./START_BACKEND.sh
```

The script creates/activates the correct virtual environment for Windows Git Bash or Linux/WSL, installs backend dependencies, and creates `Backend/.env` only if it does not already exist. In `Backend/.env`, keep `AI_PROVIDER=ollama` and set `OLLAMA_MODEL=llama3.2:3b` if that is the model installed on your machine.

In a second Git Bash terminal, run:

```bash
./START_FRONTEND.sh
```

Then open http://localhost:5173. API docs are at http://127.0.0.1:8000/docs.

`NEWSAPI_KEY` is optional. If it is blank, the backend attempts Google News RSS for headline searches (internet connection required).

## Quick start (Windows PowerShell)
1. Extract the ZIP.
2. Open PowerShell in `NEXORA_AI`.
3. Create backend environment:

```powershell
cd Backend
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

4. Edit `Backend/.env`:
   - Set `AI_PROVIDER=gemini` and `GEMINI_API_KEY=...`, OR
   - Set `AI_PROVIDER=ollama` and `OLLAMA_MODEL=llama3.2` after installing Ollama, OR
   - Leave `AI_PROVIDER=demo` to test the application without a model key.
   - `DATABASE_URL=sqlite:///./nexora.db` works without PostgreSQL.
   - `NEWSAPI_KEY` is optional. Without it, chat news searches use Google News RSS (internet required).
5. Start API:

```powershell
uvicorn app.main:app --reload
```

6. In a second terminal:

```powershell
cd Frontend
npm install
npm run dev
```

7. Open the Vite URL shown in terminal (normally http://localhost:5173).

API docs: http://127.0.0.1:8000/docs

## Voice
The dashboard uses the browser's Web Speech API:
- Speech-to-text depends on browser/platform support and may require internet.
- Text-to-speech uses the browser's available voices.
- Chrome/Edge generally provide the best compatibility.
- If microphone permission is denied, text chat still works.

## Included capabilities
- Central assistant with agent routing and deterministic, allow-listed chat tool execution
- Research, trading, export, personal and automation agents
- Gemini API adapter, Ollama adapter and demo fallback
- Conversation persistence
- Tasks and notes
- Market data adapter using Yahoo Finance chart endpoint (best-effort, not an exchange feed)
- Technical indicators (SMA, RSI), with retrieved market data passed into chat context
- News search through NewsAPI when configured, with a Google News RSS fallback that requires internet but no API key
- Export margin calculator callable from chat when labelled cost inputs are supplied
- Paper-trade ledger
- Approval queue and audit log
- CORS and basic request validation

## Chat tool behaviour

The chat endpoint currently detects a small set of read-only requests and runs only these allow-listed tools: market analysis, news search, and export margin calculations. The response includes a `tool_results` array so the frontend can show which tools actually ran. Other requests are answered by the selected AI provider without pretending that external research occurred. The tool router does not execute live trades, send messages, spend money, or control the computer.

Market data uses an unofficial Yahoo Finance chart endpoint and may be delayed, incomplete, unavailable, or subject to provider terms. Google News RSS provides headline links and publisher names; it is not a guarantee of complete news coverage.

## Not included / limitations
- No broker login or live order execution.
- No guarantee of real-time, complete or licensed market data.
- No automatic email sending or uncontrolled computer access.
- No autonomous self-training. The skills module stores user-approved workflow instructions.
- Production use needs authentication, rate limiting, HTTPS, backups, stronger secrets management,
  provider licensing review and security testing.

## API endpoints
- `GET /api/health`
- `POST /api/chat`
- `GET /api/conversations`
- `GET /api/conversations/{id}`
- `GET /api/tasks`
- `POST /api/tasks`
- `PATCH /api/tasks/{id}`
- `GET /api/notes`
- `POST /api/notes`
- `GET /api/market/quote/{symbol}`
- `GET /api/market/analysis/{symbol}`
- `GET /api/news/search?q=...`
- `POST /api/export/margin`
- `POST /api/paper-trades`
- `GET /api/paper-trades`
- `GET /api/approvals`
- `POST /api/approvals/{id}/decision`
- `GET /api/audit`

## Project map
See `PROJECT_MAP.md` for architecture and `docs/ROADMAP.md` for the staged plan.
# NEXORA_AI
