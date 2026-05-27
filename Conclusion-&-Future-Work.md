## Summary of Achievements

The CENG 408 phase delivered a complete, working AI-powered web research assistant that
satisfies every functional, usability and reliability goal listed in §1.3 and §3.8:
1. A clean single-page web application with chat history, model selection, light/dark theme,
regenerate, live activity trace, sources, trust signals and a settings panel.
2. A FastAPI backend with REST endpoints, an SSE streaming endpoint, real cancellation,
and persistent storage of chats, cache and settings.
3. A LangGraph ReAct agent wired to three swappable local Ollama models and three
retrieval tools, with defensive input coercion for known model-specific tool-call
hallucinations.
4. A source-quality tier classifier with hand-curated allowlists and regex-based prediction
filtering.
5. A continuous trust-signal pipeline with four numeric metrics and a tier breakdown, plus
a per-answer breakdown modal that exposes the exact computation behind every number.
6. Comprehensive iterative validation documented as a chronological iteration log of every
meaningful design change (Appendix A).
7. A smoke test suite covering every pure-Python module.
8. A measured, defensible scope every removed feature in §5.3 was removed for a
documented reason and the residue is the leaner, more defensible product.
The system runs entirely locally on a typical student laptop. No data leaves the user’s machine.
Total external dependencies at runtime are a free Tavily API key (HTTP) and a locally-running
Ollama server.

## Limitations

The team is explicit about these limits, both as honesty and as a guide to where future work should
focus:
Hardware-bound latency. On integrated-GPU hardware, every LLM call costs 5-30 seconds of
pure inference time. With multi-step ReAct loops over two search tools, a typical query is 15-45 s
end-to-end. This is not a code problem frontier hosted models handle the same task in 2-3 seconds
because they run on data-centre GPUs that are orders of magnitude faster than a laptop.
Small-model synthesis ceiling. The three configured models (3B-8B parameters) are competent
at single-fact lookups and short summarisation. They are visibly less reliable than frontier models
(≥70B params) at multi-source synthesis cross-referencing several search snippets into a coherent
compound answer. Section 6.5 illustrates this with a concrete case study.
Recall ceiling on niche queries. The agent only sees what Tavily and DuckDuckGo surface.
Queries about hyper-recent events, paywalled sources or sources behind sign-in walls will return
thin results.
No automated fact-checking against authoritative structured sources. The current pipeline can
flag a single source as HIGH-tier but cannot, for example, verify a numeric claim against a
structured database (Wikidata, country-level statistics services, sports-results APIs). This is the
largest opportunity area and is the main item in §7.4.
Single-user, single-machine deployment. Multi-user concurrency was not pursued; JSON-file
storage with thread locks suits one user. Scaling to multi-user concurrent deployment would need
at minimum a SQLite migration and a more careful concurrency model.

 ## Lessons Learned

Eight observations the team would underline if rebuilding from scratch:
1. Hardware constraints set the architecture. The team’s instinct was to add accuracy
layers (verification, fact-extraction LLM, anti-fabrication prompt rules, date substitution)
every time a question failed. On integrated-GPU hardware these layers compounded into a
3× latency penalty without proportionally improving accuracy. The v10 cleanup removed
them and the system became both faster and easier to defend.
2. Structural fixes beat prompt tweaks. When small models keep failing on a class of
question, look at the data the model is being given, not at the prompt. The Bournemouth
case study (§6.5) was solved by reformatting the tool output, not by yet more prompt
instructions.
3. Continuous metrics beat discrete flags. A “consensus reached / not reached” binary is far
less informative to a user than a continuous source-quality score with a one-click
breakdown of how it was computed.
4. No-build-step beats elaborate scaffolding for a single-page app. Switching from React
(in the 407 plan) to vanilla SPA cut iteration time meaningfully. For a one-page UI, a
framework is overhead.
5. JSON files are a perfectly serviceable database for a single user. The team spent zero
seconds on database administration during 408.
6. Defensive Pydantic coercion is essential for small models. Llama 3.1’s tendency to emit
{"query": {"type": "string"}} instead of a clean string would have killed the project’s
Llama 3.1 path without _sanitize_string_arg. Allow for model misbehaviour at every
boundary.
7. Iteration log is worth maintaining live. Appendix A is the team’s commit log distilled. It
pays back five times over when an examiner asks “why did you make this choice?”
8. Honest scoping is the most valuable engineering skill on a constrained project. Every
“remove this” decision in §5.3 was harder than the corresponding “add this” decision a few
weeks earlier. Saying no late is more useful than saying yes early

## Possible Extensions

In priority order, with rough effort estimates and the project area each would touch:
1. NewsAPI integration (effort: small). Add a fourth tool wrapping newsapi.org with datewindowed search. Returns structured JSON (title, source, publishedAt, url, description)
directly far easier for small models to parse than scraped article prose. Free tier is 100 requests/day.
Single new file (tools_news.py) plus an entry in build_tools(). Biggest single accuracy unlock
for current-events queries.
2. Structured sports-data tool (effort: small). Wrap a free sports data API (TheSportsDB,
football-data.org). Returns scored matches as plain JSON, eliminating the entire class of
“Manchester City crossed with West Ham” matchup fabrications. Domain-specific but very high
quality on the queries it covers.
3. Auto-generated chat titles (effort: very small). A cheap LLM call after the first turn completes,
summarising the question into a 4-6-word title rather than truncating the raw question.
4. Side-by-side model comparison mode (effort: medium). A toggle that runs the same query
through 2-3 models in parallel and renders the answers in adjacent cards with their trust signals.
Excellent demo for showing the model-quality trade-off.
5. Pre-search query refinement (effort: small). A cheap LLM call (or even a deterministic rule
set) that converts colloquial queries into well-formed search queries e.g. “who’s the prime minister”
→ “current Prime Minister of [country] 2026”.
6. SQLite migration (effort: medium). Replace the three JSON files with SQLite tables, gaining
proper full-text search over chat history and concurrent-write safety. Storage interfaces in
chat_store.py / cache_store.py / settings_store.py are designed to make this a localised
refactor.
7. Question intent classifier (effort: medium). A small heuristic that categorises queries (entity /
event / numeric / opinion / current / historical) and selects tool routing accordingly. Avoids paying
for both Tavily and DuckDuckGo on every question.
8. Overall trust grade (effort: very small). A single A/B/C/D/F derived from the four continuous
metrics, for at-a-glance reading. The continuous metrics stay underneath for users who want detail.
9. Persistent textarea draft (effort: trivial). localStorage save of in-progress questions so a
navigation away doesn’t lose typing.
10. Source publish-date extraction and freshness weighting (effort: medium). Many search
results carry an og:published_time meta tag; extracting it would let the system weight recent
sources higher for temporal queries automatically rather than relying on the LLM to notice dates
in titles.
11. Eval harness for the trust-signal calibration (effort: large). The current tier weights (HIGH
1.0 / MEDIUM 0.65 / LOW 0.35 / PREDICTION 0.02) are reasonable defaults. With a labelled
set of ground-truth questions, the weights could be tuned to maximise correlation between trust
signals and human-assessed answer quality. This is the most research-flavoured item on the list.
12. Friendlier error messages (effort: trivial). Currently a few raw exception strings reach the
UI (e.g. “Value error, Did not find tavily_api_key”). Wrapping them in a friendlier banner with a
remediation hint would be a few lines of work.

## Closing Statement

This project began as a literature review and an architecture sketch. It ends as a working application
that demonstrates, every time the user submits a question, that:
1. A small local language model on commodity hardware,
2. Wired to live web retrieval,
3. With careful source-quality classification,
4. Behind a transparent, citable UI,
is enough to deliver a research assistant that is meaningfully more honest than a stock LLM and
meaningfully faster than manual web research, for the specific class of questions where transparent
sourcing is more important than frontier-grade synthesis. The contribution is not the language
model; the contribution is the framework around it. Section 4 documents the architecture, Section
5 documents the build, Section 6 documents the validation, and Appendix A documents the path.
The system is ready to demonstrate and ready to extend.
