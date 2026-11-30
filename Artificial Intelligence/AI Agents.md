<h1 align='center'>AI Agents</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

An AI coding agent is a model wrapped in a harness and placed in an environment, so it can work through multi-step tasks such as reading, editing and running code.

## Agent Components

- **Model** - The thinking engine (e.g., Claude Opus, GPT-5, GLM, Llama). Models process inputs and generate outputs—either on remote servers via APIs or locally on your hardware. They are inherently stateless: they receive a context window, return a response, and retain no memory between calls on their own (see [Large Language Models](./Large%20Language%20Models.md)).
- **Harness** - The runtime orchestration layer that wraps the model and connects it to the environment (e.g., Claude Code, Pi, or the backend orchestration engines inside ChatGPT and Copilot). The harness drives the execution loop, manages memory/state across calls, determines which tools are available, enforces permissions and guardrails, and handles how the model interacts with the outside world.
- **Environment** - The outside world the agent interacts with and acts upon: your local filesystem, a sandboxed container, terminal/shell, external APIs, the open web, databases, or enterprise workspaces (like Microsoft 365).
- **Agent** - A harnessed model operating in an environment. An agent isn't a standalone entity, but the active combination of a model + harness + environment working together to complete multi-step tasks:
	- (i) Claude Opus + Claude Code (harness) + your local filesystem (environment).
	- (ii) GLM + Pi (harness) + your local filesystem (environment).
	- (iii) GPT + ChatGPT's runtime (harness) + a sandboxed code container & web search (environment).
	- (iv) Claude/GPT + GitHub Copilot Agent Mode (harness) + your IDE & terminal (environment).
- **Product** / **Interface** (ChatGPT, Copilot, etc.) - The complete, user-facing application that bundles the UI + Harness + Model(s) + Hosted Environment into one cohesive package. While developer tools like Claude Code or Pi focus purely on being a harness you bring your own API keys and local environment to, consumer and enterprise products like ChatGPT and Microsoft Copilot abstract away the plumbing so everything works out of the box.

People go crazy for the model. Everyone wants to swap in the latest and greatest model and expects everything to become amazing. But the model is just one aspect in a larger ecosystem. It's just the engine of the car.

If you want your agent to perform better, you can do more than just swap out the model. You can think about:
- Improving the harness;
- Improving the environment in which the harness and model operate.

Training a new model is unbelievably expensive and out of reach for most people and companies. So your work is going to be in improving the harness and improving the environment that the agent works in.

## Execution Flow

### Turns and Model Provider Requests

- **Model Provider Request** - One round trip to the model (request + response).
- **Tool Call** - The model's instruction to use a tool (not the execution).
- **Tool Result** - The output of executing that tool.
- **Turn** - The entire cycle from user message to agent response, including all tool calls and results.

A single turn can last hours and contain hundreds of model provider requests.

### Sessions and Context

All of the text produced by request logs, the instructions on how to use Git, the parameters, the scope, all of these different tool calls, these are what we call the agent's context. It's the available information that the agent has access to.

When we build up the context over multiple turns, this is called a session.

Managing the text that's in your context is really, really important. Every time you send a request to a model provider, you are going to get billed for that text.

There's a maximum amount of context that any model can receive. This is called a [context window](./Large%20Language%20Models.md#context-window), and it's a somewhat arbitrary number. It's picked by the developers based on how much context they think their model and infrastructure can handle.

In long chats, context compaction can replace older turns with a summary.

### Statelessness

- The model is totally stateless across requests, carries no information forward.
- The harness is stateful through the duration of a session. As soon as a new session is created, it starts from scratch.
- The environment can be used to preserve state across sessions.

## Subagents

Lots of harnesses employ a really smart solution: they delegate it to another agent. The main agent spawns another agent, and that agent can spend lots of tokens really in-depth exploring the code base, then summarize that information back to the main agent. This is kind of like a senior developer going to a junior developer and saying: "Just research something for me and then report your findings."

The main agent (the orchestrator) can also spawn multiple subagents at the same time in parallel to do different tasks. Maybe it needs to research two things at the same time while those two junior developers can go and work in parallel and report their findings.

A subagent can have its own system prompt, model, and effort level.
