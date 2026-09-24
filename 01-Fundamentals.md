# 01 · Fundamentals

> **Folder:** [`01_fundamentals/`](https://github.com/KishoreKTK/learning-claude-api/tree/main/01_fundamentals) ·
> **Next:** [02 SDK Basics](02-SDK-Basics)

## What it is

Before writing code, it helps to know what happens when you "ask Claude something".
Claude is a large language model that you reach over HTTPS. Your code sends a request to the
Anthropic API (`POST /v1/messages`) and gets a response back. Everything else in this repo
(chat, streaming, tools, JSON output, thinking) is a different way of calling that same endpoint.

**The request flow:**

```mermaid
flowchart LR
    U[User / UI] -->|1| S[Your server]
    S -->|2| API[Anthropic API]
    API -->|3| M[Model]
    M --> API
    API -->|4| S
    S -->|5| U
```

The API key lives on **your server**, never in browser or mobile code.

**Inside the model:** text is split into **tokens** (word pieces), turned into numbers that
encode meaning, adjusted by context, and then the answer is generated **one token at a time**.

## What's in the folder

| File | What it is |
| --- | --- |
| [README.md](https://github.com/KishoreKTK/learning-claude-api/blob/main/01_fundamentals/README.md) | Full notes: request/response anatomy, stop reasons, model choice, cost maths |
| [claude_intro_notes.txt](https://github.com/KishoreKTK/learning-claude-api/blob/main/01_fundamentals/claude_intro_notes.txt) | My original course notes |
| [claude_models.png](https://github.com/KishoreKTK/learning-claude-api/blob/main/01_fundamentals/claude_models.png) | Model family chart |

## Key ideas in code

A request needs three things (plus the API key, which the SDK reads from the environment):

```python
client.messages.create(
    model="claude-haiku-4-5",   # which model
    max_tokens=1000,            # cap on OUTPUT tokens
    messages=[{"role": "user", "content": "What is a token?"}],
)
```

The response is **not** a plain string:

```json
{
  "content": [{"type": "text", "text": "A token is a chunk of text..."}],
  "stop_reason": "end_turn",
  "usage": {"input_tokens": 18, "output_tokens": 42}
}
```

| `stop_reason` | Meaning |
| --- | --- |
| `end_turn` | Finished normally |
| `max_tokens` | Cut off: raise `max_tokens` |
| `tool_use` | Claude wants you to run a tool (see [04 Tool Use](04-Tool-Use)) |
| `refusal` | Declined for safety reasons |

## Pros of knowing this well

- **You can control cost.** You pay per token, in and out, so reading `usage` tells you exactly what a call cost.
- **You can debug faster.** `stop_reason` explains cut-off answers and unexpected behaviour.
- **You can pick the right model.** Smarter models cost more and are slower, so match the model to the task.
- **Your app stays secure.** Knowing the request flow means you won't leak your API key in front-end code.

## Choosing a model

| Model | Price per 1M tokens (in / out) | Good for |
| --- | --- | --- |
| Haiku 4.5 | $1 / $5 | Fast, cheap: classification, extraction, simple chat |
| Sonnet 5 | $2 / $10 | High-volume production work |
| Opus 5 | $5 / $25 | Complex coding, planning, analysis |
| Fable 5.1 | $10 / $50 | The hardest reasoning and long agent tasks |

**Example:** a support bot with 10,000 chats a day costs about **$30/day on Haiku** and
**$150/day on Opus**. Choosing the model per task matters.

## Real-life scenarios

| Situation | The fundamental behind it |
| --- | --- |
| The bot's answers stop mid-sentence | `max_tokens` too low; check `stop_reason` |
| The bot forgets what the user just said | The API is stateless, so you must resend the history |
| The monthly bill is higher than expected | Tokens × price; log `usage` and try a cheaper model |
| Adding Claude to a mobile app | Route calls through your server so the key isn't exposed |
| A long PDF fails to process | It's over the model's context window limit |

## Practice projects

1. **Cost calculator:** a script that makes a call, reads `usage`, and prints the cost in dollars for each model.
2. **Stop-reason explorer:** send the same prompt with `max_tokens=10`, `100` and `1000`, and log `stop_reason` and output length for each.
3. **Model comparison table:** ask Haiku, Sonnet and Opus the same 5 questions and record answer quality, response time and cost in a CSV.

➡️ Continue with [02 SDK Basics](02-SDK-Basics).
