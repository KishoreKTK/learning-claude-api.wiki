# 06 · Extended Thinking

> **Folder:** [`06_extended_thinking/`](https://github.com/KishoreKTK/learning-claude-api/tree/main/06_extended_thinking) ·
> **Previous:** [05 Structured Data](05-Structured-Data) · **Next:** [07 Text Editor Tool](07-Text-Editor-Tool)

## What it is

Normally Claude starts writing its answer immediately. With **extended thinking**, it first
reasons through the problem: it works step by step, checks itself and considers alternatives.
Only then does it write the final answer.

```text
Without thinking:  question ─────────────────────► answer
With thinking:     question ──► [ reasoning … ] ──► better answer
```

You control **how hard** it thinks with an `effort` setting (`low` → `max`). You can read a
**summary** of the reasoning, or hide it.

## What the code does

| File | What it does |
| --- | --- |
| [thinking_chat.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/06_extended_thinking/thinking_chat.py) | `chat()` with thinking on, the right thinking settings for each model, helpers that preserve thinking blocks, and token usage printing |
| [flow.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/06_extended_thinking/flow.py) | Three demos: a logic puzzle with a follow-up (`python flow.py`), the same with thinking stripped (`stripped`), and encrypted "redacted" thinking (`redacted`) |

**The demo puzzle:** *"Three boxes are labelled APPLES, ORANGES and MIXED. Every label is
wrong. You may draw one fruit from one box. Which box do you draw from?"*

## Key code

```python
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},  # Claude decides how much to think
    output_config={"effort": "medium"},                       # the depth dial
    messages=[{"role": "user", "content": PUZZLE}],
)

for block in response.content:
    if block.type == "thinking":
        print("THINKING:", block.thinking)
    elif block.type == "text":
        print("ANSWER:", block.text)
```

**The key rule:** in multi-turn chats, pass Claude's reply back **unchanged**, thinking
blocks included. If you drop them, the reasoning is lost and paid for again, and some models
return an error.

| Effort | Use for |
| --- | --- |
| `low` | Simple, high-volume tasks: classification, short rewrites |
| `medium` | Everyday reasoning (this module's default) |
| `high` | Code review, analysis, planning |
| `xhigh` | Coding and long agent tasks |
| `max` | When correctness matters more than cost: hard maths, tricky logic |

## Pros

- **Better answers on hard problems:** fewer logic and arithmetic mistakes.
- **Transparent:** the reasoning summary shows *how* Claude reached its answer, which helps debugging and building trust.
- **Adjustable:** you can trade cost and speed against quality per task with `effort`.
- **Works with tools:** Claude can plan which tool to call and check the results.
- **More consistent grading:** graders that think first give steadier scores.

**Trade-off:** thinking uses more output tokens (billed even when hidden) and is slower. Don't use high effort for simple chat.

## Real-life scenarios

| Scenario | Why thinking helps |
| --- | --- |
| Debugging and refactoring code | Plans before editing and catches edge cases |
| Finance, pricing and tax calculations | Step-by-step reasoning reduces errors |
| Contract and legal document review | Weighs clauses against each other before concluding |
| Multi-step agents | Decides the next tool and checks the results |
| Trip, project or schedule planning | Considers all the constraints together |
| Hard data extraction from messy documents | Resolves ambiguity before filling the schema |

## Practice projects

1. **Effort experiment:** run the puzzle at `low`, `medium` and `max`, and record answer quality, tokens and time in a table.
2. **Maths tutor:** a chatbot that solves word problems, streams its reasoning summary live, then gives the answer.
3. **Trip planner:** "Plan 3 cities in 7 days on €1500". Compare the plan with and without thinking.
4. **Thinking + tools:** give the thinking chat the Module 04 scheduling tools and ask it to plan a busy day.
5. **Smarter grader:** turn on thinking in the Module 03 model grader and check whether scores become more consistent across repeated runs.

➡️ Continue with [07 Text Editor Tool](07-Text-Editor-Tool).
