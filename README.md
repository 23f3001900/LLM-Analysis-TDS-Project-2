---
title: LLM Analysis Quiz Solver
emoji: 🧠
colorFrom: blue
colorTo: purple
sdk: docker
pinned: false
app_port: 7860
---

# 🚀 Autonomous LLM-Based Quiz Solver

A fully automated agent built using **FastAPI**, **LangChain**, **LangGraph**, and **Playwright**.  
It solves multi-step interactive quizzes involving:

- Web scraping
- Data extraction
- File processing
- Data analysis
- Code execution
- API interaction

The agent reads quiz pages → understands instructions → uses tools → submits answers → follows new URLs → repeats until no more tasks remain.

---

## 🔍 Overview

This application is designed for multi-step quiz challenges such as the **TDS LLM Analysis** project.  
It:

- Loads quiz URLs
- Renders JavaScript-heavy pages
- Extracts instructions reliably
- Runs Python code for computations
- Downloads + analyzes datasets
- Submits answers according to instructions
- Continues solving until completion

The agent is exposed through a REST API and runs fully autonomously in the background.

---

## 🏗️ Architecture

┌─────────────┐ POST /solve
│ FastAPI │ ◄──────────────────── User
└──────┬──────┘
▼
┌─────────────┐
│ LangGraph │ → LLM-plan + tool routing
└──────┬──────┘
│
├──────────► Playwright Renderer
├──────────► File Downloader
├──────────► Python Code Executor
├──────────► POST Request Tool
└──────────► Dependency Installer

yaml
Copy code

### Core Files

| File             | Purpose                                  |
| ---------------- | ---------------------------------------- |
| `main.py`        | FastAPI server                           |
| `agent.py`       | LangGraph agent logic                    |
| `tools/`         | All scraping, file, code, and POST tools |
| `Dockerfile`     | HuggingFace deployment                   |
| `.env`           | Secrets                                  |
| `pyproject.toml` | Dependencies                             |

---

## ✨ Features

- 🧠 Autonomous decision-making using the Gemini LLM
- 🚀 Solves multi-page quiz chains automatically
- 🌐 Playwright-powered HTML rendering
- 📄 PDF / CSV / dataset handling
- ⚡ Python code execution inside a sandbox
- 🔗 Safe POST submission to quiz servers
- 📦 Automatic dependency installation through `uv add`
- 🐳 Fully containerized with Docker

> **Note:**  
> This project uses **Google Gemini** only.  
> No fallback LLMs (Claude, AI Pipe, etc.) are included.

---

## 📁 Project Structure

LLM-Analysis-Agent/
├── agent.py
├── main.py
├── Dockerfile
├── pyproject.toml
├── tools/
│ ├── get_rendered_html.py
│ ├── download_file.py
│ ├── run_code.py
│ ├── post_request.py
│ ├── add_dependencies.py
│ └── init.py
└── README.md

yaml
Copy code

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone <your-repo-url>
cd <your-project-folder>
2️⃣ Install Dependencies (using uv)
bash
Copy code
uv sync
uv run playwright install chromium
3️⃣ Add your .env
ini
Copy code
EMAIL=your_email@example.com
SECRET=your_secret_here
GOOGLE_API_KEY=your_gemini_api_key
You may include other keys, but they will not be used by this agent.

▶️ Running Locally
Start the server:

bash
Copy code
uv run main.py
🧪 Testing with PowerShell (Windows)
powershell
Copy code
$body = @"
{
  "email": "your_email@example.com",
  "secret": "your_secret_here",
  "url": "https://tds-llm-analysis.s-anand.net/demo"
}
"@

curl -Method POST "http://localhost:7860/solve" `
     -Headers @{ "Content-Type" = "application/json" } `
     -Body $body
Expected output:

json
Copy code
{"status": "ok"}
The agent will now run in the background and solve the entire chain.

🌐 API Endpoints
POST /solve
Starts the autonomous agent.

Request:

json
Copy code
{
  "email": "example@example.com",
  "secret": "secret123",
  "url": "https://example.com/quiz1"
}
GET /healthz
Health check.

🐳 Deploying on HuggingFace (Docker)
Create a new Space → choose Docker

Push your entire repo

Add secrets under Settings → Variables:

EMAIL

SECRET

GOOGLE_API_KEY

Deployment will automatically build and expose /solve

🧠 How the Agent Works (Internal Loop)
Fetch quiz page

Read instructions

Decide which tool to call

Execute scraping / code / download

Submit the answer

Check server response

Repeat if new URL provided

Stop only when no new URL exists

Fully autonomous.

📝 License
This project is released under the MIT License.
```
