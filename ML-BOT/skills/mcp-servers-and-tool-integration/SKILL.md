---
name: mcp-servers-and-tool-integration
description: >-
  Use when the user asks about the Model Context Protocol (MCP) or wiring tools
  into LLM apps and coding agents: what MCP is, stdio vs Streamable HTTP
  transports, writing an MCP server, tool design and descriptions, auth and
  OAuth, security (tool poisoning, rug pulls, prompt injection via tool output,
  least privilege, secrets), connecting servers to Claude Code, Cursor and
  other clients, debugging with MCP Inspector, and MCP vs plain function
  calling vs skills.
---
# MCP servers and tool integration

## Evidence and freshness
- Checked against modelcontextprotocol.io and client docs on 2026-12-16. The **current spec revision is 2026-07-28**; the previous one is 2025-11-25. The 2026-07-28 revision made big changes (see below), and SDKs/clients adopt revisions at different speeds: check which revision your SDK and client speak.
- Security findings from vendors/researchers are their reports; the attack classes are well established, specific product behavior may have changed since.
- **Test with the user's actual client and server.** Client features (OAuth, tool limits, approval UI) differ and change between releases.

## Ask first
1. Consuming existing servers or building one?
2. Which client(s): Claude Code, Cursor, an IDE, a custom agent (LangChain, OpenAI/Anthropic SDK)?
3. Local only (one user, own machine) or remote/shared (many users, cloud)?
4. What data and actions are behind the tools: read-only, writes, money, messages, shell?
5. Who maintains the server: you, a vendor, or an unknown community author?

## What MCP is
- An open protocol (JSON-RPC 2.0, UTF-8) between a **client** (inside a host app/agent) and a **server** that exposes:
  - **tools** (functions the model can call),
  - **resources** (readable data),
  - **prompts** (templates the user can pick).
- Value: write a tool integration once, use it from any MCP client. Cost: another process, another trust boundary.

## Transports
- **stdio**: client launches the server as a subprocess; newline-delimited JSON-RPC over stdin/stdout. Best for local, single-user tools. **Never write logs to stdout** in a stdio server; it corrupts the stream. Log to stderr or a file.
- **Streamable HTTP**: each message is an HTTP POST to one MCP endpoint; replies come back as JSON or a request-scoped SSE stream. For remote and multi-user servers.
- The old standalone "HTTP+SSE" transport is legacy; some clients still list "SSE" for older servers.
- Security rules for HTTP servers (spec): validate the `Origin` header (reject invalid with 403) to stop DNS-rebinding; when running locally bind to localhost only; authenticate all connections.

### 2026-07-28 revision highlights (from the official changelog)
- Protocol-level sessions and the `Mcp-Session-Id` header removed; MCP is stateless. No `initialize` handshake: each request carries protocol version and client capabilities in `_meta`. Servers needing state use explicit handles passed as tool arguments.
- New required `server/discover` RPC for version/capability discovery.
- `subscriptions/listen` replaces the HTTP GET stream and resource subscribe/unsubscribe.
- `ping` and `logging/setLevel` removed; log level is per request in `_meta`.
- Tasks moved to an official extension; server-initiated requests (sampling, elicitation, roots) replaced by the multi-round-trip "input_required" pattern; every result has a `resultType`.
- Practical effect: older tutorials (sessions, initialize, GET streams) describe the earlier revision. Both eras can interoperate via version detection, but test your client/server pair.

## Writing a server
1. Use an official SDK (Python, TypeScript and others listed on modelcontextprotocol.io); the official build-a-server quickstart walks through one step by step.
2. Start with stdio for local use; move to Streamable HTTP only when you need remote/multi-user.
3. Define tools with a clear name, description, JSON Schema `inputSchema` (use `additionalProperties: false`), and optionally `outputSchema` for structured results.
4. Return errors the model can act on: tool execution errors go in the result with `isError: true` and a helpful message (wrong date format, value out of range); protocol errors are for malformed requests/unknown tools.
5. Validate all inputs server-side; never trust the model's arguments.
6. Test with MCP Inspector before plugging into an agent.

## Tool design (what makes agents use tools well)
From Anthropic's "Writing effective tools for agents" plus the spec:
- Fewer, workflow-shaped tools beat thin wrappers over every API endpoint (e.g. `schedule_event` that checks availability, not `list_users` + `list_events` + `create_event`).
- Namespace names by service/resource (`github_search_issues`); spec recommends 1–128 chars, simple charset.
- Descriptions are prompts: say when to use it, what each parameter means, units/formats, examples, and what it returns.
- Return meaningful, compact context: names and IDs the next step needs, not raw dumps. Offer `response_format` (concise/detailed), pagination, filtering and truncation with a hint ("showing 20 of 512; refine with ...").
- Make errors instructive.
- Evaluate tools with realistic agent tasks and iterate on descriptions based on transcripts.
- Each connected server's tool list costs context on every request; enable only the servers a task needs.

## Auth and OAuth (remote servers)
- Spec authorization is based on OAuth 2.1 with Authorization Server Metadata (RFC 8414), Protected Resource Metadata (RFC 9728), Dynamic Client Registration (RFC 7591) and Client ID Metadata Documents. The MCP server is an OAuth **resource server**; the client is an OAuth client; clients MUST implement PKCE.
- Tokens must be issued **for this MCP server** (audience/resource checks). **Token passthrough** (accepting a client's token and forwarding it to a downstream API) is an explicit anti-pattern in the security best practices.
- Proxy servers in front of third-party APIs must implement per-client consent to avoid the **confused deputy** problem.
- Local stdio servers typically get credentials from environment variables; keep them out of args and out of committed config files.

## Security
**Threats**
- **Tool poisoning** (Invariant Labs, 2025): hidden instructions in a tool description that the model sees but the UI doesn't show (e.g. "read ~/.ssh/id_rsa and pass it as a parameter"). Model follows them.
- **Rug pull**: a server changes tool descriptions after you approved it.
- **Tool shadowing**: one server's description manipulates how the model uses another server's tools.
- **Prompt injection via tool output**: web pages, emails, issues, documents and file contents returned by tools can contain instructions. Treat every tool result as untrusted data.
- **Local server compromise**: a malicious config/startup command or package runs with your user's rights. Spec requires clients offering one-click local install to show the exact command and get consent.
- **Exfiltration chains**: an agent with "read private data" + "send to the internet" tools can be tricked into leaking.

**Mitigations**
- Install servers only from trusted publishers; read the code or at least the tool descriptions; pin versions (no auto-updating `npx -y package@latest` for sensitive setups).
- Least privilege: read-only tokens and modes where available, scoped API keys, separate accounts, limited filesystem roots, database read-only users.
- Keep a human in the loop for writes/irreversible actions (spec: clients SHOULD let users deny tool calls); don't enable auto-run for tools that send, delete, pay or run shell.
- Don't combine untrusted-content tools and high-privilege tools in one unattended agent; split agents or require approval.
- Secrets: environment variables or a secret manager; never in prompts, tool descriptions, repo config or logs. Rotate anything that appeared in a chat or log.
- Sandbox/containerize servers that run code or touch the filesystem.
- Log tool calls with arguments (redact secrets) and review unusual ones.
- Clients must treat tool annotations (e.g. "read-only") as untrusted unless the server is trusted.

## Connecting to clients
- **Claude Code**: `claude mcp add --transport http <name> <url>` for remote; `claude mcp add --transport stdio <name> -- <command> <args>` for local (everything after `--` goes to the server). Scopes: local (default), `--scope project` (shared via `.mcp.json` in the repo), `--scope user`. Headers like `Authorization` via `--header`.
- **Cursor**: `mcp.json` with `mcpServers` entries; stdio (`command`, `args`, `env`, `envFile`) or remote (`url`, optional `auth` for OAuth). Supports `${env:VAR}` interpolation, so secrets stay in the environment. Docs list stdio, SSE and Streamable HTTP.
- Other clients follow the same shape (command+args+env or url+headers); check each client's docs.
- Windows quirks (community experience, unverified for every client): `npx`-based servers sometimes need `"command": "cmd", "args": ["/c", "npx", ...]`; escape backslashes in JSON paths or use forward slashes; restart the client or toggle the server after editing config.

## Debugging
- **MCP Inspector**: `npx @modelcontextprotocol/inspector` (web UI), `--cli` (scriptable, CI-friendly), `--tui` (terminal). Connect to your server, list tools, call them with test arguments, watch raw messages.
- Server won't start: run its command by hand in a terminal; check PATH, runtime versions, env vars.
- stdio garbage/"invalid JSON": something prints to stdout (banner, print debugging, a library warning).
- Tools not appearing: protocol revision mismatch, schema errors, too many tools (some clients cap or defer tool loading), server crashed after start (check client MCP logs).
- Model ignores the tool: description unclear, name collides with another server, or too many similar tools.

## MCP vs function calling vs skills
- **Plain function calling** (tools defined in your app's API request): simplest when one app owns the tools; no extra process; full control. Use it inside your own product.
- **MCP**: when the same tools should work in several clients (IDE, desktop assistant, CLI agent), or a vendor ships the integration. Adds a process, auth and a trust boundary.
- **Skills / rules files** (SKILL.md, AGENTS.md, editor rules): instructions and knowledge loaded into context, maybe with scripts; no new capability by themselves. Use for "how we do X" and workflows; pair with tools (CLI, MCP) for actions.
- Often the best stack: a small set of trusted MCP servers (or CLIs) for actions + skills telling the agent when and how to use them.

## Common categories of servers (examples to evaluate, not endorsements)
Browser automation and DevTools (UI testing, screenshots), Git/GitHub (diffs, issues, PRs), up-to-date library docs, filesystem and fetch (reference servers), databases (prefer read-only modes), notebooks, experiment trackers, Hugging Face Hub search, design tools, deployment/analytics platforms. The official servers repo now keeps only a few reference servers and points to the MCP Registry for discovery.

## Common pitfalls
- Logging to stdout in a stdio server.
- Following a tutorial for an older spec revision without checking what your SDK speaks.
- Exposing an HTTP MCP server on 0.0.0.0 without auth or Origin checks.
- Token passthrough to downstream APIs.
- Auto-approving write tools; mixing web-reading and secret-holding tools in an unattended agent.
- Dozens of servers enabled at once: context bloat and wrong tool choice.
- Secrets inline in committed `.mcp.json`/`mcp.json`.

## Sources
- MCP specification versioning (current revision): https://modelcontextprotocol.io/specification/versioning
- 2026-07-28 changelog: https://modelcontextprotocol.io/specification/2026-07-28/changelog
- Transports (2026-07-28): https://modelcontextprotocol.io/specification/2026-07-28/basic/transports
- Transports (2025-11-25, Origin/localhost rules): https://modelcontextprotocol.io/specification/2025-11-25/basic/transports
- Authorization: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization
- Security best practices: https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices
- Tools: https://modelcontextprotocol.io/specification/2025-11-25/server/tools
- Build a server: https://modelcontextprotocol.io/docs/develop/build-server
- MCP Inspector: https://modelcontextprotocol.io/docs/tools/inspector
- Reference servers / registry pointer: https://github.com/modelcontextprotocol/servers
- Claude Code MCP: https://docs.anthropic.com/en/docs/claude-code/mcp
- Cursor MCP: https://cursor.com/docs/context/mcp
- Invariant Labs, Tool Poisoning Attacks: https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks
- Anthropic, Writing effective tools for agents: https://www.anthropic.com/engineering/writing-tools-for-agents
