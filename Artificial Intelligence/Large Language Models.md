<h1 align='center'>Large Language Models</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

A **Large Language Model (LLM)** is a neural network (see [Machine Learning](./Machine%20Learning.md)) trained on huge amounts of text to predict the next token in a sequence. Most modern LLMs use the **Transformer** architecture, whose _attention_ mechanism lets the model weigh how relevant each earlier token in its input is to the current one.

## How LLMs Are Built

- **Pre-training**: the model learns language, facts and reasoning patterns by predicting the next token over a huge corpus of text and code. This is by far the most expensive step, and it's where the model's _parametric knowledge_ comes from: knowledge stored in its weights (billions of numbers).
- **Post-training**: the model is fine-tuned to follow instructions and to be helpful and safe, using curated examples and techniques such as Reinforcement Learning from Human Feedback (RLHF).
- **Inference**: the trained model generates a response one token at a time. Its weights are frozen, so it learns nothing from the requests it serves. This is why models are stateless, and why their knowledge stops at a _training cutoff_ date.

## Context Window

The context window is the maximum number of tokens a model can process in a single request, counting both input and output. A **token** is a chunk of text, roughly 3-4 characters of English on average.

### Tokens

- **Input tokens** - Everything sent to the model in a request: the system prompt, tool definitions, instruction files, the conversation so far, and any file contents or tool results. Because the model is stateless, all of this is sent again on every request, so input grows as a session goes on.
- **Cached input tokens** - The unchanged beginning (_prefix_) of the input that the provider already processed in a previous request, such as the system prompt and earlier messages. They are served from a prompt cache, which is faster and billed at a fraction of the normal input price. Any change early in the context invalidates the cache from that point on, so keep the prefix stable.
- **Output tokens** - Everything the model generates: replies, reasoning tokens, tool calls and code. They cost several times more than input tokens (often 4-8x) and are generated one at a time, so they make up most of the response time.

### Attention Relationships

A single token has nothing to relate to. With two tokens, such as "the" and "frog", the model has to track the relationship between them. These attention relationships are how the model connects different parts of the text.

The number of relationships grows much faster than the number of tokens. The more there are to track, the harder it is for the model to focus on the ones that matter, so quality drops as cost goes up.

### Smart Zone Vs Dumb Zone

- **Smart zone** - Early in the context window, the model handles complex work well, such as planning, building complex software and making strategic decisions.
- **Dumb zone** - As the context fills up, the model starts to struggle even with simple tasks, such as writing a file or a basic spec.

The decline is gradual, not a cliff, and where the dumb zone starts depends on the model. At the time of writing, a common estimate for state-of-the-art models is around 150,000 tokens. It moves further out as models improve.

## Model Behavior

### Non-determinism

Models predict a probability for every possible next token and then _sample_ one. **Temperature** controls how random that choice is. Lowering it to zero makes the model always pick the most likely token, but this usually makes responses worse (more repetitive and generic), not better.

Even at temperature zero, responses still vary: models run massively in parallel on GPUs, and small differences in the order of computations change the results. In practice, you can't remove non-determinism from hosted models, so there's always a small chance that an agent does something unexpected, even a very capable one. This is why permissions and guardrails matter.

### Hallucination

- **Factuality hallucination** - Made-up or wrong facts, such as a function that doesn't exist, a wrong API signature or a citation to an article that doesn't exist. It happens when the model lacks the parametric knowledge but still produces a plausible answer.
- **Faithfulness hallucination** - The model ignores, drifts away from or misuses information that is in its context. It gets much worse in the dumb zone: with too many attention relationships to track, the model can't tell which information matters. Giving the model all the right information is not enough if the context is overloaded.

## Model Selection

### Choosing a Model

The model accounts for roughly half of an agent's results; the harness and environment account for the rest (see [AI Agents](./AI%20Agents.md)). When comparing models, look at the **cost per task**, not just the price per token: a cheaper model that needs more attempts can cost more overall. Once you find a model and effort level that work for you, stick with them and learn their strengths.

### Effort

Reasoning models can "think" before they answer, generating reasoning tokens. The **effort** level controls how much they think.

| Factor         | Low Effort                     | Medium Effort | High Effort             | Max Effort        |
| -------------- | ------------------------------ | ------------- | ----------------------- | ----------------- |
| Cost           | Cheapest                       | Moderate      | Higher                  | Most expensive    |
| Speed          | Fastest                        | Fast          | Slower                  | Slowest           |
| Quality        | Basic                          | Good          | Better                  | Marginally better |
| Dumb zone risk | Lowest                         | Low           | Higher                  | Highest           |
| Best for       | Mechanical edits, simple tasks | Everyday work | Genuinely hard problems | Benchmarking only |

Medium effort is the sweet spot for most work. Higher effort fills the context faster, which is why it increases the risk of reaching the dumb zone.

Benchmarks such as [DeepSWE](https://deepswe.datacurve.ai/) compare models at different effort levels. They can lag behind new releases, so check when they were last updated. Avoid constant tuning: a stable, predictable setup is worth more than small gains.
