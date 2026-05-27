### Testing Strategy
The project does not ship with a pytest-style automated regression suite that would be
disproportionate for a single-user research prototype with a non-deterministic LLM at the centre.
Instead, validation is structured in three layers:
1. **Module-level smoke** tests small Python scripts that exercise each pure-Python module
(settings, cache, chat, fact extraction, tool registration, helpers) in isolation. Run after every
meaningful refactor.
2. **End-to-end manual scenarios** a curated catalogue of test questions (testquestions.txt)
covering ten categories from simple-factual to negative-evidence, each run interactively in
the UI.
3. **Iterative regression hunting** observed model behaviour on test questions is treated as the
regression signal; misbehaviour drives the next change. Every change documented in
Appendix A is downstream of a specific test-question observation.

###  Smoke Test Suite (Reproducible)

 A single Python invocation exercises the ten module-level checks below. It is the team’s “is the
 codebase still consistent?” diagnostic and is rerun after every cleanup pass.
 Test 1: imports + agent build all three agents construct cleanly.
 Test 2: tool registration build_tools() returns exactly the three expected tools.
 Test 3: settings_store defaults → update → reset round-trip.
 Test 4: cache_store put → get hit → get miss → get-with-TTL=0 expiry → clear.
 Test 5: chat_store create → append → replace_last_turn → delete.
 Test 6: fact_extraction 2 mock sources → expected facts/sources/trust_signals shape

 tier_breakdown counts match expectations, source_quality_score

 equals the hand-computed (1.0 + 0.65) / 2 = 0.825.
 Test 7: _today_context_message produces a single-line, <60-char SystemMessage with
 the ISO date.
 Test 8: _build_history without exclude_last returns 2*N messages; with exclude_last

 excludes the most recent turn.
 Test 9: _sse format starts with "event: ", contains "data: {" and ends with "\n\n"

 Test 10: SettingsPatch exposes exactly the two surviving fields,
 no leftover verification/extraction toggle fields.
 All ten tests passed at v11. Reproducing them is one shell invocation; the full smoke-test script is
 preserved in the team’s notes

## Test Question Taxonomy

testquestions.txt defines ten categories of questions, each intentionally chosen to stress a
different aspect of the pipeline:
1. Simple factual (single-claim) “When was JFK assassinated?”, “What is the capital of
Canada?”, “Who is the CEO of NVIDIA in 2026?”. Stresses: basic retrieval and one-claim
extraction.
2. Multi-part factual “What is LangGraph, who maintains it, and when was it first
released?”. Stresses: checklist behaviour, multi-claim extraction.
3. Time-sensitive / dynamic web “What are the latest major updates in Ollama this month?”,
“What is the current Bitcoin price and 24h change?”. Stresses: freshness, temporal
anchoring.
4. Conflicting / controversial claims “Did coffee increase lifespan according to recent
studies?”. Stresses: multi-source surfacing, refusal to silently pick a winner.
5. Local event + recency “What happened in Turkey’s economy this week according to major
sources?”. Stresses: country-specific retrieval, recency.
6. Numeric / statistical “What is the global population now?”, “What is Türkiye’s inflation
rate this year?”. Stresses: numeric extraction, source authority weighting.
7. Entity disambiguation “Tell me about Apple’s latest quarterly results” (company, not
fruit). Stresses: contextual disambiguation in search-query construction.
8. Source reliability stress tests “Fact-check: ‘The Earth’s core has stopped spinning.’”.
Stresses: refusal to amplify viral misinformation.
9. Deep-reading required “Summarize key points from this page and cite them: [URL]”.
Stresses: the deep-site-reader tool path.
10. Negative / no-evidence tests “Did Einstein publish a paper in 2020?”, “Did NASA
confirm life on Mars yesterday?”. Stresses: the model’s willingness to say “no, the search
results do not confirm this”.
The Premier League / Bournemouth-Manchester-City case (a category-3 + category-6 hybrid) was
the single most informative test case during 408 and produced the largest cluster of architectural
changes (search-result formatting, content cleanup, system-prompt revisions). See §6.5 for the case
study.

## Manual End-to-End Scenarios

For each test question used during 408, the team observed:
1. Wall-clock latency (split into search time and LLM time when visible).
2. Number of tool calls (visible in the trace pane).
3. Quality of the final answer (does it correctly answer the question, does it cite the right
sources, does it admit uncertainty when warranted).
4. Trust signal values (do they correlate with subjective answer quality).
Selected qualitative observations from this process:
1. Llama 3.1 (8B) is the strongest reasoner of the three models, particularly on multi-part
questions, but is also the slowest on integrated-GPU hardware (10-30 s typical).
2. Qwen 2.5 (7B) has the most reliable tool-calling behaviour; it produces well-formed JSON
arguments more consistently than Llama 3.1, which sometimes requires the input-coercion
validator in tools.py to recover.
3. Llama 3.2 (3B) is 2-4× faster than the larger models but visibly weaker on multi-part
synthesis. It is most useful for short factual questions and demo speed.
4. The “Show the math” per-answer breakdown modal is the single highest-value UI feature
in classroom demos it converts an abstract “trust signal” number into a concrete, defensible
computation

## Known Issues at v11

Documented honestly so an examiner can see they are known and bounded:
1. Latency on integrated GPU. A typical query takes 10-30 seconds on a non-gaming laptop
with no dedicated GPU. This is a hardware-floor issue every LLM call is the dominant cost
regardless of code. The team’s investigation of this is the single largest cluster of iteration
entries in Appendix A.
2. Llama 3.2 (3B) is the weakest reasoner. It produces plausible-but-occasionally-wrong
synthesis on multi-fact questions. This is a model-capability issue, not a bug in the project.
3. DuckDuckGo HTML scraping is sometimes rate-limited. When this happens the tool
returns an error string and the agent reports partial evidence. The system does not currently
retry with back-off; this would be a small future addition.
4. Chat search is linear. Acceptable for a single-user prototype with under a few hundred
chats; would need an index for larger histories.
5. No CI/CD pipeline. The smoke test is run manually after each refactor. For a single-user
prototype with no continuous deployment surface this is acceptable.



