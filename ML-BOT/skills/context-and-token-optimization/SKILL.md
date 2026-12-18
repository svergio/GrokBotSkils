---
name: context-and-token-optimization
description: >-
  Use when the user asks how to cut tokens, traffic, latency or cost of LLM
  calls: provider prompt caching, llama.cpp/vLLM prefix and slot caches,
  cache-friendly prompt ordering, context compaction and summarization, RAG vs
  long context, KV cache size and quantization, trimming tool output, caching
  proxies and gateways, streaming, batching, and measuring tokens and cache hit rate.
---
# Context and token optimization

## Evidence and freshness
- Checked against official docs on 2026-12-16. Provider caching rules (minimum lengths, TTLs, prices, field names) change often: re-open the provider page before quoting a number.
- Discount and speed-up figures ("up to 95% cheaper", "up to 20x compression") are vendor or paper claims, not guarantees for the user's workload.
- **Measure on the user's own traffic and hardware.** Read usage fields and server timings before and after each change. Memory numbers for KV cache are estimates until a model is loaded and watched.

## Ask first
1. Where does the money or time go: input tokens, output tokens, prefill time (time to first token), decode speed, network?
2. API provider(s) or local server (llama.cpp, vLLM, Ollama, LM Studio)? Which models?
3. Traffic shape: one long agent session, many short chats, batch jobs, many users sharing one system prompt?
4. What must stay exact (code, quotes, IDs) and what can be summarized?
5. Is there already a proxy or gateway in the path? Does it rewrite prompts?

## First, measure
- API usage fields: OpenAI `usage.input_tokens_details.cached_tokens` (and `cache_write_tokens` where reported); Anthropic `cache_creation_input_tokens` / `cache_read_input_tokens`; Gemini usage metadata (cached token count).
- Cache hit rate = cached input tokens / total input tokens, per route or per conversation. Track it daily; a silent drop usually means something now changes at the start of the prompt.
- llama-server responses carry `timings` (prompt and generation tokens per second) and `tokens_cached` / `tokens_evaluated`; the log shows how much of a prompt was reused. `/slots` shows per-slot state; `--metrics` exposes Prometheus metrics.
- Split latency: TTFT (prefill + queue) vs decode tokens/s. Caching mostly cuts TTFT and input cost; it does nothing for decode speed.
- Count tokens with the model's own tokenizer (provider token-count endpoint, or llama-server `/tokenize`); character counts mislead, especially for non-English text and code.

## Provider prompt caching (prefix caches)
All major providers cache a **prefix**: a hit needs byte-identical content from the very start of the prompt up to some point.

**OpenAI** (docs checked 2026-12-16)
- On by default for supported models; reused tokens billed at a reduced rate ("discounted up to 95%").
- Minimum cacheable prompt is 1,024 tokens for GPT-5.6 and later; varies for earlier models.
- GPT-5.6+ support explicit breakpoints and `prompt_cache_options` with a TTL (e.g. `"30m"`); cache writes on those models cost 1.25x normal input. `prompt_cache_key` helps route requests that share a prefix to the same cache.
- Reported `cached_tokens` is rounded down to a multiple of 128.

**Anthropic** (docs checked 2026-12-16)
- Opt in with `cache_control`: either one top-level field ("automatic caching", the breakpoint moves forward as the conversation grows) or explicit breakpoints on blocks, up to 4.
- TTL 5 minutes (write = 1.25x base input) or 1 hour (write = 2x base input). Reads are 0.1x on most models, lower on some newer ones per the pricing table.
- 20-block lookback: the system checks at most 20 positions back from a breakpoint for an earlier write. A breakpoint on a block that changes every request (timestamp, user message) never hits; put it on the last *stable* block.
- Minimum cacheable length depends on the model (see the docs table).

**Gemini** (docs checked 2026-12-16)
- Implicit caching reuses matching prefixes with no setup; cached input up to 95% cheaper on Gemini 4, up to 90% on Gemini 3 / 2.5.
- Gemini 4 minimum is 4,096 tokens. Gemini 4 supports implicit caching only; explicit caches exist for older models.
- Announced change: from 2027-01-12, cache writes on Gemini 4 cost 1.25x base input in exchange for a default minimum 5-minute TTL. Re-check after that date.

### Cache-friendly prompt order
1. Tool definitions (stable, rarely change)
2. System prompt / persona / rules (stable)
3. Long reference documents (stable per session)
4. Conversation history (append-only)
5. The new user message and anything volatile (time, request ID, retrieved snippets)

Rules:
- Never put timestamps, random IDs, "current date" or per-user data at the top. Move them to the end.
- Don't reorder or edit earlier messages; append. Editing history, re-sorting tools or changing whitespace breaks the prefix.
- Keep tool lists stable per route; adding or removing a tool in the middle of a session invalidates everything after it. Prefer separate routes with fixed tool sets.
- Same model, same parameters that affect the prompt (images settings, reasoning settings) across requests that should share a cache.
- Above the provider minimum only: short prompts never cache, so padding is not worth it unless the prefix is reused a lot.

## Local servers
**llama.cpp (llama-server)**
- `--cache-prompt` is on by default: each request reuses the KV of the longest common prefix in the chosen slot and only evaluates the new suffix. Docs warn results may be non-deterministic because logits are not guaranteed bit-identical between batch sizes.
- `--cache-reuse N` (default 0 = off): try to reuse chunks of at least N tokens via KV shifting even when the middle changed. Helps some editing patterns; test it.
- `-cram / --cache-ram N`: host-RAM prompt cache (default 8192 MiB in current builds) so idle slots can be restored; `--cache-idle-slots` saves idle slots there.
- `--slot-prompt-similarity` (default 0.10): how similar a request must be to reuse a slot. With several parallel slots (`-np`), requests may land on a slot holding a different conversation and recompute everything; pin with `id_slot` when one client owns a slot.
- `--slot-save-path` + `POST /slots/{id}?action=save|restore` save a slot's KV to disk: useful for a fixed huge system prompt reused across restarts.
- A server that unloads a model on idle (TTL in a model swapper) loses its cache; the next long request pays full prefill again. Note it when diagnosing "random" slow requests.
- **Compression proxies (e.g. Headroom-class):** they shrink *what gets sent* to the LLM but do not change upstream cancel behavior. **DO NOT** set proxy timeout shorter than measured heavy prefill unless clients use streaming and tolerate partial work. **DO NOT** retry the same huge non-streaming body after timeout—the server may still be finishing the first prefill. Align `ttl` on swap with session length so you are not cold-starting models every few minutes.
- `--context-shift` (off by default) drops old tokens when the window fills; it changes what the model sees. Prefer explicit compaction.

**vLLM**: Automatic Prefix Caching hashes KV blocks by their tokens plus the prefix before them and reuses matching blocks across requests; docs describe it as "almost a free lunch" that doesn't change outputs. Same ordering rules apply.

**Ollama**: `OLLAMA_KV_CACHE_TYPE` (global) sets KV quantization; `OLLAMA_FLASH_ATTENTION` toggles flash attention.

## KV cache size and quantization
- KV memory grows linearly with context length times parallel sequences. Large `-c` with many slots reserves memory whether used or not; unified KV (`-kvu`) lets slots share one pool.
- Quantized KV (`-ctk/-ctv q8_0` or `q4_0`) needs flash attention. Ollama FAQ: q8_0 is about half the memory of f16 with very small precision loss; q4_0 about a quarter with small-to-medium loss, more noticeable at long context.
- Bigger context is not free even when it fits: prefill time grows with prompt length, and attention quality degrades with length (see "context rot" below).
- Any statement like "this context fits in N GB" is an **untested estimate** until the model is loaded with that context and a long prompt and memory is watched.

## Shrinking what you send
**Compaction / summarization** (Anthropic context-engineering guide)
- When a session nears the window, summarize and restart with the summary; drop stale tool results first, they are the cheapest win.
- Keep structured notes outside the context (a NOTES/TODO file) and reload only what's needed.
- Sub-agents that return 1–2k-token summaries instead of raw exploration.
- "Just in time" context: keep paths, IDs and links; load content with tools when needed rather than pasting everything up front.
- Every compaction breaks the prefix cache once; compact rarely and in big steps, not every turn.

**Tool output**
- Truncate and paginate in the tool, not in the model: return top-N rows, a count, and a "next page" hint.
- Offer a `response_format` (concise | detailed) parameter; return IDs plus short fields by default.
- Strip HTML to text/markdown, drop base64 blobs, collapse repeated log lines, and cap per-tool response size.

**Prompt compression**
- LLMLingua (Microsoft, 2023) drops low-information tokens with a small model; the paper reports up to 20x compression "with little performance loss" on its benchmarks. Results depend on the task; never compress code, JSON or exact quotes. Measure accuracy on your own eval before shipping.
- Cheaper wins first: remove duplicated instructions, long examples that the model no longer needs, verbose JSON schemas, and repeated boilerplate in history.

## RAG vs long context
- Long context: simplest, good for one big document per session, pairs well with prefix caching (document stays in the prefix).
- RAG: better when the corpus is much larger than the window, changes often, or only small parts are relevant per question. Costs: chunking, embeddings, retrieval misses.
- Chunking basics: split on structure (headings, functions), 200–800 tokens with small overlap as a starting point (unverified rule of thumb; tune on your eval), keep source + position metadata, retrieve more than you show and rerank.
- Put retrieved snippets **after** the stable prefix so they don't break caching.
- Measured long-context quality is usually below the advertised window (RULER benchmark; "Lost in the Middle"). Test the lengths you actually use.

## Output side
- Output tokens are usually priced higher than input. Ask for the format you need (short JSON, diff, bullet list), set `max_tokens` sensibly, and lower reasoning effort where deep thinking is not needed; thinking tokens are billed as output.
- Streaming doesn't cut tokens; it cuts perceived latency (first token sooner). Use it for chat UIs; for batch jobs it adds complexity for nothing.

## Batching and traffic
- Provider batch APIs (where offered) trade latency for lower price; check current discounts on the provider's pricing page.
- Local servers: parallel slots raise total throughput but split memory and can lower per-user speed; benchmark with real concurrency (see the benchmarking skill).
- Compress transport (gzip) for large JSON over slow links; it doesn't change billed tokens.

## Proxies and gateways
- A caching/compressing proxy (semantic cache, response cache, prompt rewriter) sits between client and model. Check:
  - Does it rewrite the prompt prefix? Then it may *destroy* provider/server prefix-cache hits.
  - Exact-match response caches are safe for deterministic calls only (temperature 0, same tools).
  - Semantic caches can return a wrong answer for a similar-looking question; set strict thresholds and exclude personal or time-sensitive requests.
  - Auth passes through correctly and secrets are not logged; request bodies in proxy logs are a data-leak risk.
  - Timeouts and retries: a proxy that retries long prefills can double cost.

## Common pitfalls
- Timestamp or "today is ..." in the system prompt: zero cache hits.
- Tool list built from a set/dict with unstable order.
- Breakpoint placed on the volatile last message (Anthropic) instead of the last stable block.
- Prompt under the provider minimum, so nothing is cached and nobody notices.
- Many parallel local slots: conversations land on the wrong slot and recompute.
- Idle unload (TTL) wiping the cache, then blaming the model for slow prefill.
- Aggressive summarization losing IDs, file paths or user constraints; keep a "must not lose" list in the summary prompt.
- Judging an optimization by one request; compare medians over many.

## Sources
- OpenAI prompt caching: https://platform.openai.com/docs/guides/prompt-caching
- Anthropic prompt caching: https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching
- Gemini context caching: https://ai.google.dev/gemini-api/docs/caching
- llama-server README: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- vLLM Automatic Prefix Caching: https://docs.vllm.ai/en/latest/design/prefix_caching.html
- Ollama FAQ (KV cache type, flash attention): https://docs.ollama.com/faq
- Anthropic, Effective context engineering for AI agents: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Anthropic, Writing effective tools for agents: https://www.anthropic.com/engineering/writing-tools-for-agents
- LLMLingua: https://arxiv.org/abs/2310.05736
- RULER: https://arxiv.org/abs/2404.06654
