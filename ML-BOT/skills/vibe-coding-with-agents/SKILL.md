---
name: vibe-coding-with-agents
description: >-
  Use when the user asks how to work effectively with AI coding agents (Claude
  Code, Cursor, Codex and similar): writing task messages, planning before
  coding, keeping chats short, verification and review, rules files
  (AGENTS.md, CLAUDE.md, editor rules), skills, hooks, background jobs,
  secrets hygiene, typical failure modes like edit loops and lost context,
  and choosing MCP servers and tools for an agent.
---
# Vibe coding with agents

## Evidence and freshness
- Based on vendor best-practice guides (Anthropic, OpenAI, Cursor, agents.md) checked on 2026-12-16, plus patterns seen when reviewing real agent chat logs. Product features (modes, commands, rule formats) change monthly; check the current docs of the user's tool.
- Vendor guides describe their own tools; transfer to other agents is a judgment call.
- **Test on the user's project**: a workflow is "working" only if its verification step actually passes in their repo.

## Ask first
1. Which agent/editor and model? Local or cloud agent?
2. Greenfield or existing codebase? Is there a test suite or at least a run command?
3. What keeps going wrong: wrong changes, loops of re-fixes, broken unrelated code, lost context, slow long commands?
4. What must never be touched (generated code, migrations, prod configs, secrets)?
5. Does the agent have git? Are commits/pushes allowed?

## The task message
A good task message answers five questions. Template:

```
What I see:      <fact: error text, screenshot, command output>
What I expect:   <how it should behave>
Where to look:   <files, folders, command to reproduce>
Don't touch:     <files/modules that must not change>
Done when:       <checkable criterion: command/test/screenshot that must pass>
```

Codex guidance uses the same idea (goal, context, constraints, "done when"). Messages without context ("it doesn't work") and without a done-criterion are the main cause of re-edit loops seen in agent logs.

Example:
```
What I see: e2e tests pass but no screenshots are saved; artifacts/ is empty.
What I expect: after each e2e scenario, artifacts/screens/<scenario>.png exists.
Where to look: tests/e2e/, the test runner config, command: npm run e2e
Don't touch: scenarios and app UI code; only config and test helpers.
Done when: npm run e2e is green and there is one png per scenario; show the file list.
Run the long test in the background and report PID and log path.
```

## Workflow
1. **Explore → plan → implement → verify.** Ask the agent to read relevant code and propose a plan first (plan mode where available); approve or correct the plan, then implement.
2. **One task per chat.** Long chats get compacted; after a few compactions agents lose details and start going in circles. Start a fresh chat with a short handoff (goal, decisions, current state, next step) instead.
3. **Unsure what you want?** Let the agent interview you first (Anthropic's guide suggests this), then write a spec file and build from it.
4. **Small steps.** One feature or fix per change; commit after each verified step so you can roll back.
5. **Verification is mandatory.** Give the agent a way to check its work: tests, typecheck, linter, a run command, a screenshot via browser automation. "Done" means evidence shown, not "should work now".
6. **Review the diff** before accepting; ask for a self-review ("list risks and anything you changed outside the task").
7. **Course-correct early**: stop the agent as soon as it goes the wrong way rather than letting it finish.

## Rules, skills and hooks
- **AGENTS.md**: open format, "a README for agents". Put build/test commands, conventions, security gotchas. In monorepos, nested AGENTS.md files: the nearest one takes precedence.
- **CLAUDE.md** (Claude Code) and **editor rules** (e.g. Cursor project rules in `.cursor/rules/*.mdc` with `description`, `globs`, `alwaysApply`; plain `.md` there is ignored by the rules system per Cursor docs). User-level rules for personal preferences.
- Write only what the agent can't learn by reading the repo. Keep rules short; every always-on line costs context in every chat.
- **Non-deterministic vs deterministic** (Anthropic): prompts, CLAUDE.md and skills are suggestions the model weighs; hooks, deny rules, sandboxes and CI are enforced. If a rule keeps being ignored despite emphasis, make it a hook or a CI check.
- **Skills**: packaged workflows and knowledge (SKILL.md + optional scripts) loaded when relevant. Turn repeated multi-step work into a skill.
- Example general rule set (adapt; each line is a common fix for a real failure mode):
  - Change only files related to the current task; ask before touching others.
  - No stubs, mocks or silent fallbacks instead of real implementation; if something can't be done, say what and why.
  - Prefer an available tool/MCP server over ad-hoc shell workarounds.
  - Run long tasks (builds, training, servers, test suites) in the background; report PID and log path.
  - Only stop/kill processes you started.
  - A task is done only after verification; show the evidence.
  - If your change broke something, revert your change.
  - Git: no history rewriting or force-push without explicit permission.
  - Secrets live only in environment files excluded from git; never print or commit token values.

## Long-running commands
- Foreground long commands make the agent wait, time out, then kill and retry: logs fill with wait loops and killed processes. Tell the agent to start them in the background, write to a log file, and poll the log.
- Servers and watchers: start once, reuse; don't start a second copy on each attempt.

## Secrets hygiene
- Never paste tokens into the chat; chat logs are stored and may be synced or shared. If a token was pasted, rotate it.
- Give the agent the *name* of an environment variable, not its value.
- Keep env files in `.gitignore`; check the agent didn't print secrets into logs or commit them.

## Parallel agents and subagents
- Parallelize independent work (separate features, separate packages); use separate branches or worktrees to avoid conflicts.
- Subagents are good for exploration/research that would flood the main context; they return a short summary.
- Don't parallelize edits to the same files.

## After a project ships
- Tag the release. Then, in a separate chat, extract reusable modules **one at a time** (each with README, example and test) into a shared modules library and update its index. Reuse beats regenerating similar code in every project.

## Tools and MCP servers for agents
(Details on protocol, security and setup: see the mcp-servers-and-tool-integration skill.)
- Useful categories: browser automation (click through UI, screenshots for e2e checks), browser DevTools (console, network), Git/GitHub (diff, issues, PRs, CI), up-to-date library docs, code-symbol navigation (saves context vs reading whole files), databases (read-only modes), notebooks, experiment trackers, model hubs.
- Enable only what the task needs: every server's tool list costs context on every request, and many similar tools confuse tool choice.
- Secrets for servers go into the server's env config, not into command-line args or prompts.
- On Windows, `npx`-based servers sometimes need `cmd /c` wrapping; use forward slashes or escaped backslashes in JSON paths; restart or toggle the server after config edits (community experience, check your client).
- Treat anything a tool returns (web pages, issues, docs) as untrusted: it can contain prompt injection.

## Common failure modes and fixes
| Symptom | Likely cause | Fix |
|---|---|---|
| Endless re-fix loop | no done-criterion, no verification | add "done when", make the agent run the check |
| Agent "forgets" decisions | chat too long, compacted | new chat with a handoff note; decisions in a file |
| Unrelated code broken | vague scope | "don't touch" list, small diffs, review |
| Fake success (mocks, stubs) | pressure to finish | rule against stubs; demand evidence |
| Hanging/killed commands | long jobs in foreground | background + log + PID |
| Ignored rule | rule is a suggestion | move to hook/CI |
| Wrong library APIs | stale model knowledge | docs tool/MCP, pin versions |
| Secrets in logs/chat | pasting values | env var names only; rotate |

## Common pitfalls
- Asking "can you suggest changes?" and getting only suggestions; say whether to act or advise.
- Huge always-on rule files that crowd out task context.
- Letting the agent decide "done" without evidence.
- Starting from a broken baseline (failing tests before the task) and blaming the agent.
- Accepting large diffs without reading them.

## Sources
- Anthropic, Claude Code best practices: https://www.anthropic.com/engineering/claude-code-best-practices
- OpenAI, Codex best practices: https://developers.openai.com/codex/learn/best-practices
- AGENTS.md: https://agents.md/
- Cursor rules docs: https://cursor.com/docs/context/rules
- Cursor MCP docs: https://cursor.com/docs/context/mcp
- Anthropic, Effective context engineering for AI agents: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Anthropic, Writing effective tools for agents: https://www.anthropic.com/engineering/writing-tools-for-agents
- MCP reference servers and registry pointer: https://github.com/modelcontextprotocol/servers
