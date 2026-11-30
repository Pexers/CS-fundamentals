<h1 align='center'>Large Language Models</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

A **Large Language Model (LLM)** is a neural network (see [Machine Learning](./Machine%20Learning.md)) trained on massive amounts of text to predict the next token in a sequence. Most modern LLMs are based on the **Transformer** architecture, whose _attention_ mechanism lets the model weigh how relevant every token is to every other token in its input.

## How LLMs Are Built

- **Pre-training**: the model learns language, facts and reasoning patterns by predicting the next token over a huge corpus of text and code. This is by far the most expensive step, and it's where the model's _parametric knowledge_ comes from.
- **Post-training**: the pre-trained model is fine-tuned to follow instructions and behave helpfully and safely, using curated examples and techniques such as Reinforcement Learning from Human Feedback (RLHF).
- **Inference**: the trained model, with its weights frozen, generates a response one token at a time from the input it receives. This is what happens every time we send a request to a model provider.

## Context Window

### Tokens

- **Input tokens** - Everything sent to the model on each request: the system prompt, tool definitions, instruction files, the full conversation history so far, and any file contents, command output or tool results the agent has pulled from the repo and environment. Because the model is stateless, all of this is re-sent on every turn, so input grows as the session goes on.
- **Cached input tokens** - Input tokens the provider has already seen in a previous request. Because the model is stateless, each turn re-sends the whole conversation, but the unchanged prefix (system prompt, tool definitions, earlier messages) can be served from the prompt cache. These are billed at a fraction of the normal input rate and are faster to process. Any change early in the context invalidates the cache from that point onwards, so keep the prefix stable.
- **Output tokens** - Everything the model generates: its replies, reasoning or thinking tokens, tool calls, and the code or file edits it writes. They cost much more per token than input (often 4-5x) and are produced one at a time, so they also make up most of the response time.

### Attention Relationships

When you send a single token, like the word "the", there's no relationship to track. It's just one thing. But add a second token, like "frog," and something changes. Now the model needs to remember both tokens, and track the relationship between them.

These attention relationships are how the model finds connections in text, jumps around it, and understands it. The more relationships it has to track, the worse it performs, while costing more tokens.

### Smart Zone Vs Dumb Zone

**Smart Zone** - Early in the context window, the agent performs complex tasks well:
- Planning;
- Building complex software;
- Strategic decisions.

**Dumb Zone** - As context fills up, the agent struggles:
- Simple file writes;
- Closing issues;
- Writing basic specs.

Where the Dumb Zone starts is heavily debated, and moves per model. At the time of writing this, the consensus for state-of-the-art models is that the dumb zone starts around 150,000 tokens. As models improve, expect the dumb zone to move further back, giving you more smart zone to work with. It's not a cliff, but a slow decline in performance.

## Model Behavior

### Non-determinism

The main thing to understand about models is that they're doing next token prediction. However you try to change it, however you try to manipulate it, it's always non-deterministic.

The opposite of non-determinism is to get the agent to choose the most likely candidate every time. When doing this, you fall into the likelihood trap, and your responses are going to get worse. As you decrease temperature (less randomness) and remove diversity from the output, always making the model choose the same thing, the quality actually drops.

Regardless, even if you do turn temperature to zero, because of the way that models do their work (massively in parallel, with the order of computation mattering), even on the same GPU with the same model, it's going to return different responses each time. This means non-determinism is baked into the pie here. We cannot get rid of it.

Non-determinism echoes down into permissions as well. There's always a non-zero chance that the agent will do something really weird and really bad, even if it's very smart.

### Hallucination

- **Factuality hallucination** - Invented or simply wrong facts about the world, such as a function that doesn't exist, a wrong API signature, a citation to an article that doesn't exist. These happen because of a lack of parametric knowledge.
	- When the model is trained initially, the information in its training is stored in its parameters. Every model's brain, its memory essentially, is stored in these huge arrays of numbers, sometimes billions and billions of numbers. These are sometimes called weights. Parametric knowledge is the knowledge encoded in these parameters, and it's encoded once at the time the model is trained. The reason the model is stateless is that these parameters never change after that. They're literally frozen after the training process.
- **Faithfulness hallucination** - Even if you've passed the information to the LLM in its context, it will ignore it, drift away from it, do something slightly strange with it. This is the thing that the dumb zone makes really, really bad because of attention degradation. Because you have so much information in the context, the model can't find the relevant stuff. There are so many attention relationships to keep track of that it doesn't know which ones are the important ones. This means that you can pass the agent all the relevant information. You can set things up perfectly. But if there's just too much in its context window, then it won't be able to follow instructions as well, and it will hallucinate more.

## Model Selection

### Choosing a Model

Models are just one part of the overall picture. They are an important part but it's about 50-50. When you're choosing models, you're not just choosing input tokens or output tokens versus quality, it's also the cost per task. As you start using a few different models, then you will get a sense for what your favourites are in certain situations. You should probably stick to one model, one effort level and get to know it really, really well.

### Effort

When deciding on an effort level, you need to balance multiple factors:

| Factor         | Low Effort                     | Medium Effort | High Effort             | Max Effort        |
| -------------- | ------------------------------ | ------------- | ----------------------- | ----------------- |
| Cost           | Cheapest                       | Moderate      | Higher                  | Most expensive    |
| Speed          | Fastest                        | Fast          | Slower                  | Slowest           |
| Quality        | Basic                          | Good          | Better                  | Marginally better |
| Dumb zone risk | Lowest                         | Low           | Higher                  | Highest           |
| Best for       | Mechanical edits, simple tasks | Everyday work | Genuinely hard problems | Benchmarking only |

The sweet spot for most work is medium effort. It provides a good balance of cost, speed, and quality without burning through your token budget unnecessarily.

[DeepSWE](https://deepswe.datacurve.ai/) is a reputable benchmark that shows how different models perform at different effort levels. It can lag behind new models, though, so check its "updated" date before you trust the ranking.

However, avoid constant min-maxing - pick a model and effort level that feels right, and stick with it. The time you spend tuning is time you're not shipping. A stable, predictable setup beats endlessly optimized one-offs.
