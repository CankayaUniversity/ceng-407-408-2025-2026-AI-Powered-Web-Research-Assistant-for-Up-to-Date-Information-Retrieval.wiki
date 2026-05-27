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
---
Feature Status Module(s)
Natural-language chat UI ✅ Built static/*
Three swappable Ollama
models
✅ Built config.py, agent.py
Live web search (Tavily +
DuckDuckGo)
✅ Built tools.py
Deep-page read on a single
URL
✅ Built tools.py
Source-tier classification ✅ Built source_quality.py
Prediction-tier filtering ✅ Built tools.py (drop-on-format)
Continuous trust signals ✅ Built fact_extraction.py
Per-answer trust-signal
breakdown modal
✅ Built static/app.js
Trust-signal explainer modal ✅ Built static/app.js
Chat history with sidebar,
search, rename, delete
✅ Built chat_store.py, api.py,
static/app.js
Conversation memory (last N
turns)
✅ Built api.py (_build_history)
24-hour result cache with
normalised keys
✅ Built cache_store.py
Settings panel (cache TTL,
history limit, clear cache)
✅ Built settings_store.py, api.py,
static/app.js
Live SSE trace of tool
calls/results
✅ Built api.py, static/app.js
Feature Status Module(s)
Real cancellation on Stop
button click or browser
disconnect
✅ Built api.py (thread + Event + httpx
close)
Regenerate-last-turn with a
different model
✅ Built api.py, chat_store.py,
static/app.js
Light / dark theme ✅ Built static/styles.css ([datatheme="light"])
Defensive Pydantic coercion
for Llama 3.1 tool-call quirks
✅ Built tools.py
(_sanitize_string_arg)
Pre-LLM content cleanup (JS,
language menus, etc.)
✅ Built tools.py (_clean_content)
Verification pass (LLMdriven fact-check)
❌ Removed in v10 (was verification.py)
LLM-driven claim extraction ❌ Removed in v10 (was in fact_extraction.py)
Wikipedia tool with datewindowed excerpts
❌ Removed in v10 (was in tools.py)
Date substitution for
“yesterday”/“today”
❌ Removed in v10 (was in tools.py)
Token-by-token streaming ❌ Removed in v11 (was
stream_mode=["updates",
"messages"])
The features marked Removed are not absent because they did not work they all worked and are
documented in the iteration log. They were removed because they did not pull their weight in the
speed/accuracy/complexity trade-off, and the final architecture is leaner for their absence.

# Module-by-Module Walkthrough
---
5.4.1 main.py
A one-liner:
from api import app
It exists so uvicorn main:app --reload works without needing to type api:app. Convention only.

5.4.2 config.py
Holds:
1. MODEL_NAME, QWEN_MODEL_NAME, LLAMA32_MODEL_NAME, DEFAULT_MODEL_KEY Ollama tag
references.
2. MODEL_REGISTRY {key: {id, label, size}} used by the UI’s model selector and by the
agent factory.
3. Tuning constants: MODEL_TEMPERATURE=0, TAVILY_MAX_RESULTS=3,
DUCKDUCKGO_MAX_RESULTS=5, DEEP_READER_MAX_CHARS=5000,
DEEP_READER_TIMEOUT_SECONDS=15, CACHE_TTL_SECONDS=24*3600, HISTORY_TURN_LIMIT=5.
4. SYSTEM_MESSAGE the agent prompt. After the v10 simplification pass it is a focused 14-line
set of numbered rules covering: checklist for multi-part questions, shallow-search policy,
mandatory two-tool order (Tavily → DuckDuckGo), multi-source verification preference,
output format, citation discipline and conversation-context handling.
5. load_environment() calls dotenv.load_dotenv() so TAVILY_API_KEY is available in
process env.
5.4.3 agent.py
def build_agent(model_id: str = MODEL_NAME):
 llm = ChatOllama(model=model_id, temperature=MODEL_TEMPERATURE)
 tools = build_tools()
 return create_react_agent(llm, tools, prompt=SYSTEM_MESSAGE)
Three lines plus imports. The three agents (one per model) are constructed eagerly at FastAPI
startup in api.py and stored in the AGENTS dict. They are not rebuilt per request, so the prompt and
tool wiring are paid for once.

5.4.4 tools.py
The most substantial single module besides api.py. Sections (in order in the file):
1. Defensive input coercion. _SCHEMA_LEAK_VALUES, _sanitize_string_arg,
SearchToolInput, DeepReaderInput. The Pydantic input schemas attached to each tool
include a mode='before' validator that converts known Llama 3.1 hallucination shapes
({"type": "string"}, {"object": "<nil>"}, JSON-schema fragments) into clean strings
before the tool body sees the argument. Without this, Llama 3.1 frequently returns unrunnable tool calls.
2. Client caches. _get_tavily(), _get_duckduckgo() lazily construct the underlying search
clients and cache them in module-level globals behind a threading.Lock. Lazy because
importing langchain-tavily and ddgs is non-trivial and they are not needed if the user only
uses the cached endpoints.
3. Content cleanup. A list of compiled regex patterns (_JUNK_PATTERNS) that strip common
scrape artefacts: imgalt, Image 1 placeholders, advertisement strings, JS rendering failures
(undefined undefined), JS-closure leakage (") artefacts), fixture-table form strings (WWWLL),
doubled Latin words from CSS leaks (norsknorsk), doubled two-word phrases and doubled
non-ASCII glyph runs (CJK / Thai / Arabic).
1. _is_mostly_junk() fires when text has too many image references or low
alphabetic ratio.
2. _clean_content() applies the patterns, collapses whitespace, drops the content if
cleanup leaves too little real text (returns empty string, signalling to the LLM that
the title is the data).
These patterns were derived empirically during the v6-v8 iteration on the BournemouthManchester-City test case where heavy-frontend sites like 365scores were producing
unreadable scraped content. The patterns are documented inline in the module.
4. Result formatting. _annotate_tavily_items(), _parse_ddg_segments(),
_format_results_for_llm() converts both Tavily JSON output and DuckDuckGo textual
output into a uniform line-based block format:
RESULT 1 TIER: HIGH wikipedia.org
TITLE: Headline
URL: https://...
CONTENT: Body snippet, or "(empty the TITLE above IS the answer)"
RESULT 2 TIER: MEDIUM ...
Prediction-tier results are dropped entirely before they reach the LLM. When all results are
prediction-tier, the formatter returns an explicit “no usable results” message asking the
agent to retry with a different query.
5. The three tools.
1. tavily_search_results_json coerces query, invokes Tavily, parses JSON,
annotates with tier, formats and returns.
2. duckduckgo_results_json coerces query, invokes ddgs, parses textual output,
normalises to Tavily shape, formats and returns.
3. deep_site_reader fetches a URL, strips scripts/styles/nav/footer/header via
BeautifulSoup, returns truncated body text.
6. build_tools(). Returns [tavily, duckduckgo, deep_site_reader] in a fixed order. The
system prompt instructs the agent to call Tavily then DuckDuckGo for any factual question.

5.4.5 source_quality.py
Two curated domain sets:
1. HIGH_TIER_DOMAINS Wikipedia, official body sites for sports / standards / governance /
health / energy, major newswires (Reuters, AP, AFP), major newspapers (BBC, NYT,
Guardian, FT, Economist, WSJ, Washington Post), public broadcasters (NPR, PBS), peerreviewed journals (Nature, Lancet, NEJM, Science), reference docs (MDN,
docs.python.org).
2. MEDIUM_TIER_DOMAINS mainstream news (CNN, NBC, CBS, Bloomberg, Axios, Politico,
Al Jazeera, DW, France 24), sports news (ESPN, Sky Sports, Goal, Marca, AS, L’Équipe,
Sporting News, The Athletic, Four Four Two, talkSPORT), tech publications (TechCrunch,
Wired, The Verge, Ars Technica, ZDNet, Engadget), business (Forbes, Business Insider,
CNBC, MarketWatch), code/Q&A (Stack Overflow, Stack Exchange, GitHub, GitLab).
Plus two pattern groups:
1. PREDICTION_DOMAIN_PATTERNS substring matches against the domain (odds, betting,
betfair, draftkings, bet365, fanduel, oddschecker, tipster, wager, parlay).
2. PREDICTION_TITLE_PATTERNS regex patterns over title and snippet (\bpredictions?\b,
\bodds\b, \bbetting\b, \bpreview\b, \bwho will win\b, \bcould win\b, \bmight win\b,
\bfavou?rite[s]? to win\b, \bcontender[s]?\b, \btips?\s+(?:for|to)\b, \bpicks?\b,
\bfantasy\s+(?:football|premier|nba)\b, \bupcoming\b, \bahead of\b, \bset to
(?:win|face|play|meet)\b, \bexpected to win\b, \blikely to win\b, \bwill be held\b,
\bwill take place\b).
The classifier:
1. If the URL matches any prediction pattern, returns "prediction".
2. If the domain (or its root, with multi-part TLD handling for .co.uk etc.) is in
HIGH_TIER_DOMAINS, returns "high".
3. If the domain or root is in MEDIUM_TIER_DOMAINS, returns "medium".
4. Government / academic TLDs (.gov, .edu, .mil, .gov.uk, .ac.uk, etc.) → "high".
5. Otherwise → "low".
tier_weight() maps tier → numeric: high 1.0, medium 0.65, low 0.35, prediction 0.02. The 0.02
(not zero) means a prediction source counts toward distinct_domain_count but contributes almost
nothing to the source-quality average.
sort_results() is used by the search tools to re-rank results so that higher-tier sources come first
preserving the original Tavily relevance as a secondary tiebreaker.

5.4.6 fact_extraction.py
Pure-Python heuristic, no LLM call. The pipeline is described in §4.2. The trust signals shape is
described in §4.5. A worked example:
Given an answer like:
Python is a programming language created in 1991. It is widely used.
And two retrieved sources (Wikipedia HIGH, python.org MEDIUM), extraction:
1. Splits the answer on terminal punctuation → 2 sentences.
2. Tokenises each sentence and each source (title + snippet).
3. Scores each (sentence, source) pair using token overlap + date bonus + Tavily-score bonus
+ tier bonus.
4. For sentence 1 (“Python is a programming language created in 1991”), the Wikipedia
source has high overlap (python, programming, language, 1991), high tier bonus and a year
match → top score. python.org has medium overlap and medium tier bonus → second.
5. For sentence 2 (“It is widely used”), only widely and used are >=4 chars; the python.org
snippet contains “widely used” top match. Wikipedia does not contain that phrase lower
match.
6. Each fact gets the top-3 sources above threshold 0.08; flags computed; trust signals
aggregated.
This delivered, in the smoke test in §6:
facts=2 sources=2
source_quality_score=0.825 # (1.0 + 0.65) / 2
citation_strength=1.0 # both claims best-supported by HIGH or MEDIUM
tier_breakdown: high=1 medium=1 low=0 prediction=0

5.4.7 cache_store.py
Cache entries are keyed by f"{model_key}::{normalise(question)}". The normalise() function
lowercases and strips punctuation so trivial variations ("What is Python?" vs "what is python")
hit the same entry. Each entry stores {answer, facts, sources, trust_signals, model_key,
original_question, cached_at, cached_ts}. On every get() miss, expired entries (older than the
configured TTL) are pruned opportunistically, so the cache file never grows without bound. All
file IO is guarded by a threading.Lock and writes are atomic (write to .tmp then rename).

5.4.8 chat_store.py
Chat IDs are 12-character UUID prefixes. Titles default to the first 80 characters of the initial
question; users can rename them via PATCH. append_turn() appends; replace_last_turn() pops
the last turn and appends a new one (used by the regenerate flow so a regenerated answer overwrites
rather than duplicates). Title is intentionally not updated on regenerate so the chat’s identity is
stable. Search is a linear case-insensitive substring scan over title, question and answer.
5.4.9 settings_store.py
Two settings cache_ttl_seconds, history_turn_limit. The update() function type-checks values
against the DEFAULTS dict before persisting; integer fields are clamped to >= 0. settings.json is
created lazily on the first PATCH; until then, _read() returns the defaults directly.

5.4.10 api.py
Sections:
1. Top of file. Imports, logging setup, environment load, eager construction of all three agents
into AGENTS, CORS middleware, no-cache middleware for /static/* and /, static file
mounting.
2. Static endpoint / returns index.html.
3. REST endpoints /api/health, /api/models, /api/chats (list with optional ?q= for search),
/api/chats/{id} (get / patch title / delete), /api/cache/clear, /api/settings (get / patch
/ reset).
4. Helpers. _sse(event, payload) formats SSE events; _resolve_model_key() defaults to
Llama 3.1 if the requested model key is missing; _build_history() walks the active chat’s
turns, applies the history-turn-limit cap, optionally excludes the last turn (for regenerate),
and returns a list of HumanMessage/AIMessage pairs; _today_context_message() returns a
one-line SystemMessage with today’s ISO date.
5. /ask_agent_stream the streaming endpoint described in §4.3.
6. /ask_agent a legacy non-streaming JSON endpoint kept for Swagger / command-line
testing.

# The UI in Detail
---
The SPA is intentionally minimal and self-contained.
index.html Sidebar (brand, new-chat button, search input, chat list, status pill) + Main (header
with sidebar toggle / version badge / theme toggle / settings / delete chat; conversation area with
empty-state hero; composer with model selector and send button). Two CDN scripts (marked,
app.js). One inline script at the top that reads the saved theme from localStorage and applies it
before paint, preventing dark→light flash on load. The header’s version-badge element is a build
counter the team bumps on every code change as a visual sanity check that browser caching has
been bypassed.
styles.css Two themes via CSS custom properties on :root (dark default) and [datatheme="light"]. Sidebar with collapsible mobile behaviour. Modal system (modal-backdrop +
modal + body.modal-open to lock scroll). Trust-signal cards with animated bar fills. Source cards
with favicons via https://www.google.com/s2/favicons?domain=.... Per-tier badge colours
(success / accent / warning / danger). Auto-hide scrollbars on the conversation and chat-list panels.
app.js Module-level globals: isAsking, activeSource (the EventSource), activeChatId,
cachedChats, selectedModel, activeTraceSpinner, activeTraceLabel, the three modal references,
currentTheme. Helper utilities (el, txt, faviconUrl, domainOf, relativeTime, escapeHtml,
truncate, tierWeight). Sections:
1. Submit / stop button, with a single click handler that routes to startResearch() or
stopResearch() based on isAsking state. Escape key shortcut routes to “close topmost
modal” then “stop search” then no-op.
2. Theme toggle toggles data-theme="light" on <html> and saves to localStorage.
3. Model toggle three buttons; saves selection to localStorage.
4. Sidebar open/close on mobile; chat list rendered from cachedChats with title, turn-count,
relative-time meta and an inline delete button.
5. Search 180 ms debounced GET to /api/chats?q=....
6. Regenerate a pill below each completed answer; calls startResearch(question,
{regenerate: true}) which sets the regenerate=true query parameter.
7. Trust-signals explainer modal opened from the “How is this scored?” pill; explains the
four tiers (with hand-curated examples), how tiers are assigned, and each of the four metrics
with formulas.
8. Per-answer breakdown modal opened from the “Show the math” pill on each completed
answer; renders four sections (source quality, citation strength, citation coverage, multisource claims) each with the actual numeric computation for that specific answer,
e.g. (1.00 + 0.65) ÷ 2 = 0.825, with the per-source / per-claim rows sorted by tier.
9. Settings modal cache TTL, history limit, clear cache, reset to defaults. Changes save
automatically via PATCH; success/failure shown in a toast.
10. Source grid clickable cards with favicon, domain, tier badge, title, snippet and which tool(s)
surfaced the URL.
11. Facts list claim text with multi-source / cited / weak-evidence / needs-review flags and
clickable evidence links.
12. Trust grid four cards with the numeric value, a progress bar visual and the tier breakdown
chips below.
13. SSE streaming startResearch() opens an EventSource to /ask_agent_stream?... and
registers per-event-type listeners (start, cached, tool_call, tool_result, answer,
extracting, final, done, error). Each handler updates a specific DOM region; done closes
the stream, releases the active source reference, restores the send button, refreshes the chat
list and attaches a regenerate pill.

# Running the System
---
A user with the project cloned and Python 3.10+ installed does:
# one-time setup
python -m venv venv
venv/Scripts/Activate.ps1 # or `source venv/bin/activate` on macOS/Li
nux
pip install -r requirements.txt
cp .env.example .env # then edit .env to add the Tavily key
ollama pull llama3.1
ollama pull qwen2.5:7b
ollama pull llama3.2:3b
# every run, in two terminals
ollama serve
uvicorn main:app --reload
The UI is then available at http://127.0.0.1:8000/. Swagger docs are at /docs.
5.7 Configuration & Tunables
The user-facing tunables are in the Settings panel:
1. Cache TTL (hours, 0–720, default 24) set to 0 to disable the cache entirely.
2. History limit (turns, 0–20, default 5) number of previous (question, answer) pairs
prepended to the agent input as conversational context.
Developer-facing tunables in config.py:
1. MODEL_TEMPERATURE = 0 deterministic outputs from the same prompt.
2. TAVILY_MAX_RESULTS = 3 how many results Tavily returns.
3. DUCKDUCKGO_MAX_RESULTS = 5 how many results DuckDuckGo returns.
4. DEEP_READER_MAX_CHARS = 5000 body-text truncation cap for the deep reader.
5. DEEP_READER_TIMEOUT_SECONDS = 15 fetch timeout for the deep reader.

# Versioning & Build Counter
---
The team adopted a project-internal version counter, displayed in the header (v11 at time of writing)
and used as a cache-bust query string on styles.css?v=N and app.js?v=N. The counter is bumped
on every code change, frontend or backend. Combined with the no_cache_static middleware that
adds Cache-Control: no-store to /static/* and /, this guarantees that browser caching never
silently serves stale files during development.
This convention was introduced after a particularly frustrating debugging session in which a CSS
fix appeared to have no effect because of aggressive browser caching of a previous build.
Documenting it here so that future maintainers continue the practice.

