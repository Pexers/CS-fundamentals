<h1 align='center'>AI Agents</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

An AI agent is a model wrapped in a harness and placed in an environment, so it can work through multi-step tasks on its own, such as reading, editing and running code.

## Agent Components

- **Model** - The engine that does the thinking (e.g., Claude, GPT, Gemini, GLM, Llama). It runs on a provider's servers behind an API, or locally on your hardware. Models are stateless: they receive a context, return a response, and remember nothing between calls (see [Large Language Models](./Large%20Language%20Models.md)).
- **Harness** - The runtime that wraps the model and connects it to the environment (e.g., Claude Code, Codex CLI, Pi, GitHub Copilot). It runs the execution loop, keeps state across calls, decides which tools the model can use, enforces permissions and guardrails, and executes the tool calls.
- **Environment** - What the agent can see and act on: a local filesystem, a sandboxed container, a terminal, external APIs, the web, databases, or workspaces such as Microsoft 365.
- **Agent** - The combination of model + harness + environment working together. For example:
	- Claude + Claude Code (harness) + your local filesystem (environment).
	- GLM + Pi (harness) + your local filesystem (environment).
	- GPT + ChatGPT's runtime (harness) + a sandboxed container and web search (environment).
	- Claude or GPT + GitHub Copilot agent mode (harness) + your IDE and terminal (environment).
- **Product** - The user-facing application that bundles a UI, a harness, one or more models and a hosted environment (e.g., ChatGPT, Microsoft Copilot). Developer tools like Claude Code or Pi are mostly a harness: you bring your own API keys and environment.

The model is only one part of an agent, like the engine of a car. Training a new model is out of reach for most people and companies, so the practical ways to make an agent perform better are to improve the harness (instructions, tools, permissions) and the environment it works in (e.g., clear code, fast tests, good documentation).

## Execution Flow

### Turns and Model Provider Requests

- **Model Provider Request** - One round trip to the model (request + response).
- **Tool Call** - The model's instruction to use a tool. The harness, not the model, executes it.
- **Tool Result** - The output of executing that tool, which is sent back to the model in the next request.
- **Turn** - The whole cycle from a user message to the agent's final response, including all tool calls and results.

A single turn can last hours and contain hundreds of model provider requests.

### Sessions and Context

The **context** is everything the model receives in a request: the system prompt, instructions, tool definitions, the conversation so far, and every tool call and result. A **session** is the sequence of turns that builds up that context.

Context has to be managed carefully:
- Every request is billed by the size of its context.
- Every model has a maximum context size, the [context window](./Large%20Language%20Models.md#context-window), and quality degrades well before reaching it.
- In long sessions, harnesses use **context compaction**: older turns are replaced by a summary to free up space.

### Statelessness

- The **model** is stateless: it carries nothing forward between requests.
- The **harness** keeps state for the duration of a session. A new session starts from scratch.
- The **environment** is where state survives across sessions, for example in files, instruction files or a memory store.

### Instruction Files

An `AGENTS.md` file is a Markdown instruction file that some coding-agent harnesses use to provide repository- or directory-scoped guidance. Because these instructions are included in the agent's context, keep them focused and useful. When writing or reviewing one, ask:

1. **Is this instruction duplicated?** Duplicates undermine a single source of truth.
2. **Is this instruction sediment?** Remove guidance that was once true but no longer is.
3. **Is this line a no-op?** If it does not change behavior, cut it.

Anything that fails these checks costs context without improving the agent's steering.

## Subagents

To avoid filling the main context, many harnesses let the main agent delegate work to **subagents**. A subagent starts with a fresh context, spends as many tokens as it needs (e.g., exploring a codebase), and returns only a short summary to the main agent. It's like a senior developer asking a junior developer to research something and report back.

The main agent (the _orchestrator_) can also run several subagents in parallel on independent tasks. Each subagent can have its own system prompt, model and effort level.
