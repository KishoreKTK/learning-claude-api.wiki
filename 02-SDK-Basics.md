# 02 · SDK Basics: Calls, Conversations, Streaming

> **Folder:** [`02_sdk_basics/`](https://github.com/KishoreKTK/learning-claude-api/tree/main/02_sdk_basics) ·
> **Previous:** [01 Fundamentals](01-Fundamentals) · **Next:** [03 Prompt Evaluation](03-Prompt-Evaluation)

## What it is

The Anthropic Python SDK is the library you use to talk to Claude from code. This module
covers the four building blocks of every Claude app:

1. **A single call:** one question in, one answer out.
2. **A multi-turn conversation:** Claude "remembers" because you resend the whole history each time.
3. **A system prompt:** sets the role, tone and rules for the whole conversation.
4. **Streaming:** shows the answer word by word as it's generated, instead of after a long wait.

## What the code does

| File | What it does | Run |
| --- | --- | --- |
| [hello.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/02_sdk_basics/hello.py) | Asks a question, then a follow-up that only makes sense with history | `python hello.py` |
| [chatbot.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/02_sdk_basics/chatbot.py) | Interactive terminal chatbot with memory (type `quit` to exit) | `python chatbot.py` |
| [streamresponse.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/02_sdk_basics/streamresponse.py) | Prints text live as it's generated, then the token count | `python streamresponse.py` |
| [utils.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/utils.py) | Shared `chat()` and `add_user_message()` / `add_assistant_message()` helpers | imported |

## Key code

**Setup:**

```python
from anthropic import Anthropic
from dotenv import load_dotenv

load_dotenv()        # reads ANTHROPIC_API_KEY from .env
client = Anthropic()
```

**Conversation with memory.** The API doesn't remember anything, so you keep a list and resend it:

```python
messages = []
add_user_message(messages, "Define quantum computing in one sentence.")
answer = chat(messages)
add_assistant_message(messages, answer)       # store Claude's reply

add_user_message(messages, "Write another sentence.")  # "another" needs the history
print(chat(messages))
```

**Streaming:**

```python
with client.messages.stream(model="claude-opus-5", max_tokens=1000, messages=messages) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    final = stream.get_final_message()   # full message with usage
```

## Pros

- **Simple:** a working chatbot takes about 20 lines of Python.
- **You're in control of memory:** you decide what history to keep, trim or summarise.
- **Streaming feels faster:** users see text immediately instead of waiting for the whole answer.
- **System prompts steer behaviour** (role, tone, format, rules) without changing user messages.
- **Built-in reliability:** the SDK retries rate-limit and network errors automatically and raises clear error types.

## Real-life scenarios

| Scenario | Pattern used |
| --- | --- |
| Customer support chat widget | Multi-turn history + system prompt with company policy + streaming |
| "Summarise this email" button | Single call + system prompt |
| Internal Q&A bot in Slack or Teams | One message history per thread |
| Writing assistant for drafts and rewrites | Streaming so text appears as it's written |
| Translation service | Single call with "output only the translation" |
| Coding tutor | System prompt sets the level; multi-turn for follow-up questions |

## Watch out for

- Always store Claude's reply in the history, or the bot forgets its own answers.
- History grows every turn, making each call slower and more expensive. Trim or summarise old turns.
- Never put the API key in code. Use `.env`.

## Practice projects

1. **Persona chatbot:** add a system prompt to `chatbot.py` (a pirate, a strict interviewer, a friendly tutor) and check it stays in character over 10 turns.
2. **Streaming chatbot with a cost meter:** switch `chatbot.py` to streaming and print the running token count and cost after each turn.
3. **Chatbot commands:** add `/reset` (clear history), `/save` (write the history to JSON) and `/load` (continue a saved chat).
4. **Email summariser CLI:** paste an email and get a 3-bullet summary plus a suggested reply.
5. **Memory limit experiment:** keep only the last 10 messages and note what the bot forgets. Then try summarising old turns instead.

➡️ Continue with [03 Prompt Evaluation](03-Prompt-Evaluation).
