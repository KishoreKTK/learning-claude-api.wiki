# Learning the Claude API

This repo holds everything I built while learning Anthropic's Claude API, from a first chatbot
to tool-using agents, model-graded evals and extended thinking. All the code is Python.

This wiki is the **reader's guide** to the repo. Each topic page explains:

- **What it is**, in plain words
- **What the code does**, with links to the files
- **Pros**: why you'd use it
- **Real-life scenarios** where it fits
- **Practice projects** to build next

For the full reference (every example, common mistakes, cheat sheets), read the `README.md`
inside each module folder.

---

## Learning path

```mermaid
flowchart LR
    A[01 Fundamentals] --> B[02 SDK Basics]
    B --> C[03 Prompt Evaluation]
    C --> D[04 Tool Use]
    D --> E[05 Structured Data]
    E --> F[06 Extended Thinking]
    F --> G[07 Text Editor Tool]
    G --> H[Capstone Projects]
```

| # | Topic | In one line | Code |
| --- | --- | --- | --- |
| 01 | [Fundamentals](01-Fundamentals) | How a request to Claude works: tokens, models, responses | Notes |
| 02 | [SDK Basics](02-SDK-Basics) | First API call, chatbot with memory, streaming | ✅ |
| 03 | [Prompt Evaluation](03-Prompt-Evaluation) | Write better prompts and **prove** they're better with tests | ✅ |
| 04 | [Tool Use](04-Tool-Use) | Let Claude call your Python functions: the base of every agent | ✅ |
| 05 | [Structured Data](05-Structured-Data) | Get reliable, schema-valid JSON back | ✅ |
| 06 | [Extended Thinking](06-Extended-Thinking) | Make Claude reason before it answers | ✅ |
| 07 | [Text Editor Tool](07-Text-Editor-Tool) | Let Claude view and edit files safely | 📓 Notebook |
| ★ | [Capstone Projects](Capstone-Projects) | Bigger projects that combine several topics | Ideas |

---

## Quick start

```bash
git clone https://github.com/KishoreKTK/learning-claude-api.git
cd learning-claude-api
pip install anthropic python-dotenv pydantic
```

Create a `.env` file in the project root (it's git-ignored, so it's never committed):

```text
ANTHROPIC_API_KEY=sk-ant-...
```

Then run any module:

```bash
cd 02_sdk_basics && python chatbot.py
cd 04_tool_use && python scheduling_agent.py agent
cd 06_extended_thinking && python flow.py
```

---

## "I want to…" lookup

| I want to… | Go to |
| --- | --- |
| Send one message and get an answer | [02 SDK Basics](02-SDK-Basics) |
| Build a chatbot that remembers the conversation | [02 SDK Basics](02-SDK-Basics) |
| Show the answer word by word as it's generated | [02 SDK Basics](02-SDK-Basics) |
| Know whether my prompt is actually good | [03 Prompt Evaluation](03-Prompt-Evaluation) |
| Let Claude check the time, query a DB or set reminders | [04 Tool Use](04-Tool-Use) |
| Get JSON I can put straight into a database | [05 Structured Data](05-Structured-Data) |
| Get better answers on hard logic, maths or planning | [06 Extended Thinking](06-Extended-Thinking) |
| Build a mini coding assistant | [07 Text Editor Tool](07-Text-Editor-Tool) |

---

## Tech used

- **Language:** Python 3
- **SDK:** `anthropic` 1.x, plus `python-dotenv` and `pydantic`
- **Models:** `claude-haiku-4-5` (cheap and fast, used for most exercises) and
  `claude-opus-5` (streaming and thinking)

## What's next

Topics I plan to add: prompt caching, vision and PDFs, the Message Batches API, server tools
(web search, code execution), RAG, MCP, and production agents.
