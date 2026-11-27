# TISSUE-AI — Local Setup Guide

Step-by-step instructions to get TISSUE-AI running on your machine.

## Prerequisites

| Requirement | Notes |
|---|---|
| **Python 3.8+** | Tested with Python 3.11. Check with `python --version`. |
| **pip** | Ships with Python. |
| **Git** | To clone the repository. |
| **Groq API key** | Free at [console.groq.com](https://console.groq.com) → *API Keys* → *Create API Key*. |

No database, Node.js, or `.env` file is needed. The Groq API key is entered in the web UI at runtime and saved in your browser's localStorage.

---

## 1. Clone the repository

```bash
git clone <repository-url>
cd TISSUE-AI
```

## 2. Create and activate a virtual environment

**Windows (PowerShell)**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

> If PowerShell blocks the activation script, run this once and try again:
> `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

**Windows (Command Prompt)**
```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

Your prompt should now start with `(.venv)`.

## 3. Install dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

This installs FastAPI, Uvicorn, Jinja2, httpx, Pydantic, and python-multipart.

## 4. Run the server

Either of these works (run from the repo root):

```bash
uvicorn main:app --reload
```

```bash
python main.py
```

`--reload` restarts the server automatically when you edit Python files. `python main.py` binds to `0.0.0.0:8000`, so other devices on your network can reach it too.

To use a different port:

```bash
uvicorn main:app --reload --port 8080
```

## 5. Open the app

Go to **http://localhost:8000** in your browser.

## 6. Generate your first diagram

1. Paste your **Groq API key** into the API key field (it's remembered in your browser for next time).
2. Enter a text description of what you want to visualize.
3. Choose a diagram type: **Flowchart**, **Mind Map**, **ER Diagram**, or **Venn Diagram**.
4. Optionally adjust complexity (Simple → Extensive) and temperature.
5. Optionally open the **Agents** panel to enable, disable, or reorder the multi-agent pipeline (Preliminary → Reasoning → Web Search).
6. Click **Generate**.
7. Use the toolbar to zoom, align, or **Export** the diagram as SVG, PNG, or PDF.

---

## Project layout (quick reference)

```
TISSUE-AI/
├── main.py              # FastAPI app & routes (entry point)
├── llm_service.py       # Groq API calls & multi-agent pipeline
├── agents_config.py     # Default agent definitions
├── schema_validator.py  # JSON schema validation for diagrams
├── requirements.txt     # Python dependencies
├── templates/index.html # Main page
├── static/              # JS, CSS, favicon assets
└── content/             # Project docs (SRS, architecture, abstract PDFs)
```

For deeper documentation, see [README.md](README.md), [AGENTS_QUICKSTART.md](AGENTS_QUICKSTART.md), and [MULTI_AGENT_GUIDE.md](MULTI_AGENT_GUIDE.md).

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `uvicorn: command not found` / not recognized | The virtual environment isn't active. Activate it (step 2) or run `python -m uvicorn main:app --reload`. |
| `ModuleNotFoundError: No module named 'fastapi'` | Dependencies aren't installed in the active environment. Re-run `pip install -r requirements.txt` with `.venv` activated. |
| `Address already in use` / port 8000 busy | Another process is using the port. Use `--port 8080` (or any free port). |
| "Invalid Groq API key" in the UI | Re-copy the key from console.groq.com. Make sure there are no extra spaces. |
| "Request to Groq API timed out" | Check your internet connection, or disable optional agents (Reasoning / Web Search) to reduce latency. |
| Page loads without styles | Start the server from the repo root so the `static/` and `templates/` folders are found. |

## Deactivating

When you're done:

```bash
deactivate
```
