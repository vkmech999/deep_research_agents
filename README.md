# 🔍 Deep Research Agents

A **multi-agent deep research assistant** built with the [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/). Ask a research question and a team of AI agents will plan searches, run parallel web research, synthesize a detailed report, and deliver it to you — all from a clean Gradio web UI.

---

## ✨ Features

- **Multi-agent orchestration** — specialized agents for planning, searching, writing, and delivery.
- **Parallel web search** — multiple searches run concurrently with `asyncio` for speed.
- **Structured outputs** — Pydantic models keep agent handoffs type-safe and reliable.
- **Comprehensive reports** — long-form markdown reports (1000+ words) with follow-up questions.
- **Delivery built-in** — sends the report by email, with a Pushover push-notification fallback.
- **Live status streaming** — the Gradio UI streams progress updates as the research runs.
- **Traceable** — every run generates an OpenAI trace link for debugging.

---

## 🏗️ Architecture

```
                        ┌──────────────────┐
   User query  ───────▶ │  Research Manager │  (orchestrator)
                        └────────┬─────────┘
                                 │
          ┌──────────────────────┼──────────────────────┐
          ▼                      ▼                      ▼
   ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
   │  Planner    │        │   Search    │        │   Writer    │
   │   Agent     │───────▶│  Agents     │───────▶│   Agent     │
   │             │        │ (parallel)  │        │             │
   └─────────────┘        └─────────────┘        └──────┬──────┘
   plans N searches       web search +                  │ full report
                          summarize                     ▼
                                                 ┌─────────────┐
                                                 │   Email     │
                                                 │   Agent     │
                                                 └─────────────┘
                                                 delivers report
```

| Agent | File | Responsibility |
|-------|------|----------------|
| **Research Manager** | [research_manager.py](research_manager.py) | Orchestrates the full pipeline and streams status updates |
| **Planner Agent** | [planner_agent.py](planner_agent.py) | Turns the query into a set of targeted web searches |
| **Search Agent** | [search_agent.py](search_agent.py) | Searches the web and returns a concise summary |
| **Writer Agent** | [writer_agent.py](writer_agent.py) | Synthesizes all research into a detailed markdown report |
| **Email Agent** | [email_agent.py](email_agent.py) | Formats and delivers the report as an HTML email |
| **Messenger** | [messenger.py](messenger.py) | Low-level email (SMTP) and Pushover delivery helpers |
| **Web UI** | [app.py](app.py) | Gradio front-end that streams live progress |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- An OpenAI API key

### Installation

```bash
# Clone the repo
git clone https://github.com/<your-username>/deep_research_agents.git
cd deep_research_agents

# (Recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate   # on Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Configuration

Create a `.env` file in the project root:

```env
# Required
OPENAI_API_KEY=sk-...

# Model & search settings (optional)
DEFAULT_MODEL_NAME=gpt-5.4-mini
HOW_MANY_SEARCHES=5

# Email delivery (optional — set USE_EMAIL=false to use push notifications instead)
USE_EMAIL=true
EMAIL_ADDRESS=you@example.com
EMAIL_SMTP_SERVER=smtp.gmail.com
EMAIL_APP_PASSWORD=your-app-password

# Pushover fallback (optional)
PUSHOVER_USER=...
PUSHOVER_TOKEN=...
```

> **Tip:** For Gmail, use an [App Password](https://support.google.com/accounts/answer/185833), not your normal password.

### Run

```bash
python app.py
```

Then open the local URL Gradio prints (usually `http://127.0.0.1:7860`) and type a research question.

---

## 🛠️ Tech Stack

- **[OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)** — agent framework & tool calling
- **[Gradio](https://www.gradio.app/)** — web UI with streaming updates
- **[Pydantic](https://docs.pydantic.dev/)** — structured, validated agent outputs
- **asyncio** — concurrent search execution
- **python-dotenv** — environment configuration
- **SMTP / Pushover** — report delivery

---

## 📂 Project Structure

```
deep_research_agents/
├── app.py                # Gradio UI entry point
├── research_manager.py   # Orchestrates the agent pipeline
├── planner_agent.py      # Plans the web searches
├── search_agent.py       # Runs web searches + summarizes
├── writer_agent.py       # Writes the final report
├── email_agent.py        # Sends the report via email
├── messenger.py          # Email (SMTP) + Pushover helpers
├── styles.py             # UI CSS/JS, header, and examples
├── requirements.txt      # Python dependencies
└── README.md
```

---

## 📝 License

This project is provided for educational purposes. Add a license of your choice (e.g. MIT) if you plan to distribute it.

---

## 🙏 Acknowledgements

Built as part of an agentic AI course, demonstrating multi-agent orchestration with the OpenAI Agents SDK.
