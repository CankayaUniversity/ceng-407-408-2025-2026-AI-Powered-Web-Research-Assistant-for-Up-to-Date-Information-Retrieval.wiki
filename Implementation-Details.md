# Repository Layout
---
D:\408\AI-Project\
├── main.py # uvicorn entrypoint (one-liner: `from api import app`)
├── api.py # FastAPI app, SSE streaming, REST routes
├── agent.py # build_agent(model_id) → LangGraph ReAct agent
├── tools.py # Tavily / DuckDuckGo / deep_site_reader tools
├── source_quality.py # tier classifier (HIGH/MEDIUM/LOW/PREDICTION)
├── fact_extraction.py # heuristic claim extraction + trust signals
├── chat_store.py # JSON-file chat persistence
├── cache_store.py # JSON-file answer cache with TTL
├── settings_store.py # JSON-file runtime settings
├── config.py # model registry, system prompt, constants, .env load
├── requirements.txt # pinned dependencies
├── testquestions.txt # test-question taxonomy
├── README.md # user-facing setup / run guide
├── .env.example # template for the Tavily API key
├── .gitignore # excludes venv/, *.pyc, .env*, *.json
├── static/
│ ├── index.html # SPA markup, light/dark theme toggle, version badge
│ ├── styles.css # ~2150 lines of styling, dark default + light variant
│ └── app.js # ~1100 lines of vanilla DOM + SSE client logic
├── chats.json # runtime created on first turn (gitignored)
├── cache.json # runtime created on first answer (gitignored)
├── settings.json # runtime created on first PATCH (gitignored)
└── venv/ # Python virtual environment (gitignored)
Ten Python source files plus three frontend files. The Python source is approximately 1 800 lines
including comments and docstrings.

# Tech Stack (As-Built)

Layer Technology
Version (from
requirements.txt)
Language Python 3.10+
Layer Technology
Version (from
requirements.txt)
Web framework FastAPI 0.110.0
ASGI server Uvicorn 0.29.0
Validation Pydantic 2.12.5
Async HTTP httpx 0.28.1
Local LLM
runner
Ollama (external, via langchain_ollama) 1.0.1
Agent
framework
LangGraph 1.1.6
LLM wrapper LangChain Core 1.2.26
Tools LangChain Community 0.4.1
Search APIs langchain-tavily 0.2.17, ddgs 9.13.1
HTML parsing BeautifulSoup4 4.12.3
HTTP client requests 2.33.1
Frontend Vanilla HTML + CSS + JS, marked.js via
CDN
Storage JSON files (no DB)

The full pinned dependency list is in requirements.txt. All dependencies install via pip install
-r requirements.txt into a virtualenv; no compiled C extensions need building.
External services required at runtime:
1. Ollama must be running locally (ollama serve) on port 11434.
2. Tavily API key free tier, signed up via tavily.com, placed in .env as
TAVILY_API_KEY=tvly-....

# Feature Matrix



