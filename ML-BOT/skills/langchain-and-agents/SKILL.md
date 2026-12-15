---
name: langchain-and-agents
description: >-
  Use when the user asks how to design, build, debug or evaluate an LLM agent:
  LangChain/LangGraph agents, tools, memory, RAG, routing and multi-agent
  patterns, chat-bot (e.g. Telegram) integration, configuration, error handling,
  agent safety, and common agent anti-patterns.
---
# LangChain and agents

## Freshness and evidence rules
- Written December 2026 against LangChain/LangGraph 1.x docs. APIs such as `create_agent`, middleware and checkpointers change between versions; re-check the official docs and the installed package versions before recommending code.
- Framework and model claims about agent quality are the authors' claims; validate on the user's tasks with traces.
- If the agent runs local models, measure latency and VRAM on the user's hardware rather than trusting estimates.

## What to ask first
1. What should the agent do, and what is a checkable definition of success?
2. Which model(s) and endpoint (cloud API or local OpenAI-compatible server)? Does the model support native tool calling?
3. Which tools and data sources? Which actions are irreversible?
4. Channel: CLI, web, messenger bot, scheduled jobs, multi-user?
5. Scale: single user or many; latency and cost limits.
6. Is there tracing/eval, or only manual testing?

## Start simple
- An agent is a model calling tools in a loop until the task is done; the harness is the prompt, tools and middleware around that loop.
- Prefer a deterministic workflow with LLM steps where the flow is known; use an autonomous loop only where the path is open-ended.
- Start with one agent. Add multi-agent structure only if evals show a benefit.

Minimal sanitized example:

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ToolCallLimitMiddleware
from langgraph.checkpoint.sqlite import SqliteSaver  # persistent thread memory

agent = create_agent(
    model="openai:my-model",          # or an initialized ChatOpenAI(base_url=...) for local servers
    tools=[search_docs, read_note],
    system_prompt="You are a helpful assistant. Use tools when needed.",
    middleware=[ToolCallLimitMiddleware(run_limit=10)],
    checkpointer=SqliteSaver.from_conn_string("agent.db"),
)
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Find my notes about pricing"}]},
    {"configurable": {"thread_id": "user-42"}},
)
```

Check exact class names and parameters against the installed version.

## Tools
- Few, well-described tools mapped to real tasks beat many thin API wrappers. Namespace similar tools; use unambiguous parameter names; return meaningful fields.
- Give tools docstrings and typed arguments; the schema is part of the prompt.
- Limit outputs: truncation, pagination, `max_chars`, and hints on how to narrow a query.
- Return errors as readable text the model can act on ("file not found, available files: …") instead of raising and killing the loop.
- Allowlists per pipeline/mode: each mode gets only the tools it needs (search, read, write, web). Fewer tools means fewer mistakes and fewer tokens.
- Side-effecting tools (write, delete, send, shell, code execution): restrict to allowed roots, protect certain folders, snapshot before modifications, run code in a sandbox/container, require confirmation for irreversible actions.
- Path handling: resolve paths and check they stay inside allowed roots (path jail) to block `../` escapes.
- External tool servers (MCP): use trusted servers, pin versions, treat tool descriptions as untrusted input.

## The agent loop: budgets and failure modes
- Step budget: cap tool rounds per task. When the budget is exhausted, do a soft landing: keep tool schemas (preserves prefix cache) but set `tool_choice="none"` and add an instruction to summarize what was done and what remains, instead of crashing on a recursion limit.
- Doom-loop detection: if the same tool is called with identical arguments several times in a row (or two calls alternate), stop calling tools and ask for a summary.
- Built-in middleware covers similar needs: model call limit, tool call limit, model retry, tool retry, model fallback.
- Truncated answers (`finish_reason: length`): continue with "continue from where you stopped, don't repeat", limited to a few continuations.
- Models without reliable native tool calls may print tool calls as text/XML or narrate "let me call the tool" without calling it. Detect these patterns, parse recoverable calls, or send a repair nudge; verify the model's tool-calling support and chat template first.
- Malformed/oversized tool arguments (e.g. huge file contents in JSON) can break parsing; keep tool payloads small, split writes, and handle parse errors with a retry nudge rather than failing the turn.
- Set timeouts and limited retries on model calls; distinguish transient network errors from permanent ones.

## Memory and context
- Short-term memory: checkpointer persists thread state (conversation continuity, interrupts, recovery). In-memory savers lose state on restart; use SQLite/Postgres in production. Keep `thread_id` under 255 chars for Postgres.
- Long-term memory: stores hold cross-thread data (user preferences, facts). Alternatives: per-session history files (e.g. JSONL per session/user/mode) loaded at the start of a turn.
- Separate contexts per user and per mode so histories don't mix.
- Long histories: summarize (SummarizationMiddleware), compress, or clear old tool outputs (ContextEditingMiddleware). Keep recent turns intact and never orphan tool results from their tool calls.
- Keep the stable prefix (system prompt + tool schemas) unchanged within a turn to benefit from prompt/prefix caching; some local servers accept a cache key.
- Dynamic output limit: shrink `max_tokens` as input grows so input + output fit the context window.
- Grounding: prepend a compact snapshot of relevant state (e.g. list of available documents) to the task when it helps routing.

## RAG
- Pipeline: load → split into chunks (with overlap, prefer splitting on headings/paragraphs) → embed → store → retrieve top-k → answer with sources.
- Hybrid retrieval (keyword/BM25 or SQLite FTS5 + embeddings) usually beats vectors alone; add a reranker when precision matters. Small corpora can use brute-force cosine; approximate indexes (FAISS IVF) help at scale.
- Store chunk metadata (path, heading) and show sources in answers; validate that citations match retrieved text.
- Two integration styles: retrieval as a tool the agent calls when needed, or fixed retrieval before generation.
- Index updates: upsert chunks when documents change; remove chunks of deleted documents.
- RAG is exposed to indirect prompt injection; delimiters help only partially, so constrain tool permissions and validate outputs.

## Routing and multi-agent patterns
- Patterns (LangChain docs): subagents (coordinator calls specialists as tools), handoffs (state changes switch agent/tools/prompt), skills (one agent loads specialized instructions on demand), router (classify then dispatch, then synthesize), custom LangGraph workflow mixing deterministic steps and agents.
- Model routing by role: e.g. a stronger "decision/synthesis" model, a faster "tools" model for long tool tours, a vision model for images/scanned PDFs. Keep role → model mapping in config.
- On a single local GPU, serialize phases that need different models (one active model at a time) or use a model-switching proxy; for cloud endpoints just route.
- Delegation: expose a subagent as a tool for heavy search/scrape tours; the main agent decides and writes.
- Planner loop: a planner agent picks one whitelisted action per cycle from a state snapshot, executes it, repeats until idle or a cycle cap.
- Triage: classify task complexity; for complex tasks write a plan (todo list) and ask clarifying questions with inline options before acting.
- Skills: store procedures as markdown files with name/description frontmatter; put only the catalog (names + descriptions) in the system prompt and load full content on demand via a tool. Keep an allowlist per mode; degrade gracefully if a skill is missing.
- Gates: optional verification before delivering results (tests/sandbox pass, plan steps completed, judge/rubric check, link validity).

## Messenger bot integration (e.g. Telegram)
- Flow: update → access check → mode selection/triage → agent loop → tools → formatted reply. Works with any OpenAI-compatible endpoint.
- Access control: allowlist or registration code; store invite codes as hashes in production.
- Long replies: split into chunks under the platform limit; convert markdown to the platform's HTML subset; fall back to plain text if formatting is rejected (e.g. reply target missing).
- Rate limits: serialize outgoing writes with spacing, respect "retry after" flood responses, coalesce frequent status/"thinking" edits to the latest text, schedule fairly across chats. Status edits can be skipped; final answers should wait.
- Progress UI: show steps/tool activity while the agent works; offer "continue" when a turn stops early.
- Media: download voice/images, transcribe or caption them, and batch multi-part user input (several messages) into one task with confirmation buttons.
- Turn recovery: persist in-flight tasks so a restart can resume or report them.
- Per-user isolated workspaces for files the agent creates; deliver files as attachments.
- Usage tracking and quotas per user if the bot is shared.

## Configuration
- Separate secrets/endpoints (`.env`) from behaviour (YAML/JSON: models per role, tools per pipeline, step budgets, feature flags). Commit only `.example` files.
- Precedence: environment variable → config file → neutral code default.
- Any OpenAI-compatible base URL lets you switch between local servers and cloud providers without code changes.
- Health checks: probe model endpoint, search backend and storage at startup and in status commands.

## Reliability and outages
- Distinguish "internet down" from "model endpoint unreachable" by probing a few public hosts; retry in bursts, then go dormant with rare pings for background loops.
- Primary/fallback endpoint with cached probe results.
- Background loops: single-instance lock (PID lock), stop flag, cycle limits.
- Never echo internal exception strings to end users; log details server-side.

## Security
- Treat tool outputs, web pages, documents and retrieved chunks as untrusted data.
- Least privilege tools, sandboxing for code, path jails, protected folders, confirmation for irreversible actions.
- Secrets never in prompts, logs or repos.
- Log tool calls and decisions for audit; trace with LangSmith or your own trace logs.

## Evaluation
- Build a small set of realistic multi-step tasks with checkable outcomes; measure success, number of tool calls, tokens, latency, tool errors, loop/budget hits.
- Read traces, not only scores. Keep a held-out set and re-run after prompt, tool or model changes.
- Test failure paths: tool errors, timeouts, endpoint down, malformed tool calls, long histories.

## Anti-patterns
Observed in multi-step generation pipelines with LLM reviewers; each with a better alternative.
1. **Rigid templates for creative stages.** Forcing every spec/outline into the same fields and structure makes outputs look alike. → Require only the minimum needed downstream, ask for form and structure adapted to the request, and judge content rather than template compliance.
2. **Same small model as generator and judge.** A weak model grades its own style and shares its blind spots; scores are noisy. → Use a stronger or different-family judge, deterministic checks for measurable criteria, pairwise comparison, and calibrate the judge on human-labelled samples.
3. **Ignoring structured judge fields.** Asking the judge for `pass` but deciding only by `score >= threshold` discards its verdict. → Decide explicitly how score and pass combine, and log both.
4. **Heuristic checks that only add comments.** A rule violation (e.g. too few words) appears in the reasons but does not change pass/fail. → Make hard constraints hard gates in code, separate from the LLM score.
5. **Contradictory feedback.** The judge says "too long and complex" while code metrics say "too short"; duplicated messages make it worse. → Give the judge computed metrics and explicit targets, check consistency, deduplicate reasons, and prefer code for countable constraints.
6. **Judging truncated text.** Reviewing only the head and tail of a long output misses problems in the middle (plot holes, repetition). → Review per section/chunk plus a global summary, or use a model with enough context.
7. **Requirements that fight the request.** Default genre, tone or length targets override what the user asked (e.g. a serious request judged by children's-story criteria). → Derive constraints from the request, let user parameters override defaults, and validate the spec against the request before generating.
8. **No review of the spec.** A bad auto-generated task specification propagates through all later stages. → Add a spec check (or user confirmation) before expensive generation.
9. **Continuing from the tail only.** Incremental generation that feeds back only the last N words loses earlier plot, facts and constraints, causing drift and repetition. → Keep an outline, running summary or state (characters, events) and pass it with each continuation.
10. **Revising from the tail only.** Revision that sees only the end of the previous draft cannot fix global issues. → Revise with the full draft when it fits, or section by section with the outline.
11. **Blind retry loops.** Generate → review → revise with fixed attempts, then saving the last draft even if it failed, without saying so. → Keep the best-scoring candidate, report failure status to the user, and change strategy (new plan, different prompt/model) rather than repeating.
12. **Saving every intermediate batch and log into the repository.** Dozens of batch files, drafts and load-test logs clutter the project. → Write intermediates to an ignored working directory, keep only final artifacts and metadata, and clean up.
13. **Over-engineered layering for a simple pipeline.** Heavy architecture vocabulary without benefit adds indirection. → Keep structure proportional to complexity; separate orchestration, model calls and checks simply.
14. **Hard-coded model limits.** A registry of context windows per backend goes stale and silently truncates. → Read limits from model metadata/config and compute budgets dynamically.
15. **Logging full prompts and reasoning to console by default.** Noisy and may expose sensitive input. → Use log levels and redact.
16. **Agent-specific pitfalls:** unbounded loops without step budgets, no doom-loop detection, tool errors that crash the turn, full history without compression, secrets in prompts or repos, broad tool access without allowlists.

## Sources
- LangChain agents: https://docs.langchain.com/oss/python/langchain/agents
- Middleware overview: https://docs.langchain.com/oss/python/langchain/middleware/overview
- Built-in middleware: https://docs.langchain.com/oss/python/langchain/middleware/built-in
- Short-term memory: https://docs.langchain.com/oss/python/langchain/short-term-memory
- LangGraph persistence: https://docs.langchain.com/oss/python/langgraph/persistence
- LangGraph interrupts (human-in-the-loop): https://docs.langchain.com/oss/python/langgraph/interrupts
- Multi-agent patterns: https://docs.langchain.com/oss/python/langchain/multi-agent
- RAG: https://docs.langchain.com/oss/python/langchain/rag
- Telegram Bot API: https://core.telegram.org/bots/api
- MCP specification: https://modelcontextprotocol.io/
- OWASP LLM01 Prompt Injection: https://genai.owasp.org/llmrisk/llm01-prompt-injection/
