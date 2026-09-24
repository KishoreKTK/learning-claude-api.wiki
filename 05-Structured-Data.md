# 05 · Structured Data: Reliable JSON from Claude

> **Folder:** [`05_structured_data/`](https://github.com/KishoreKTK/learning-claude-api/tree/main/05_structured_data)
> (the code lives in [`04_tool_use/structured_data.py`](https://github.com/KishoreKTK/learning-claude-api/blob/main/04_tool_use/structured_data.py)) ·
> **Previous:** [04 Tool Use](04-Tool-Use) · **Next:** [06 Extended Thinking](06-Extended-Thinking)

## What it is

When Claude's output feeds a program (a database insert, an API call, a UI card), you can't
use *"Sure! Here's the article titled 'Quantum Leaps'…"*. You need this:

```json
{"title": "Quantum Leaps", "author": "Dr. Jane Smith", "body": "..."}
```

This module covers three ways to get **machine-readable, schema-valid JSON**, from oldest to most robust:

| # | Technique | Guaranteed valid? |
| --- | --- | --- |
| 1 | Prefill the reply with `` ```json `` + a stop sequence ([Module 03](03-Prompt-Evaluation)) | ❌ Usually valid; older models only |
| 2 | **Forced tool call:** a tool whose input schema *is* your output shape | ✅ Matches the schema (use `strict: true` for a hard guarantee) |
| 3 | **`output_config.format`** / `messages.parse()` with Pydantic | ✅ Guaranteed; the modern default |

## What the code does

| Function | What it does |
| --- | --- |
| `structured_output(prompt, schema)` | Forces Claude to "call" a schema tool and returns its input as a Python dict |
| `write_article()` | Article → `{title, author, body}` |
| `plan_reminders(request, now)` | Messy text like "remind me 2 hours before the 17:00 deadline" → a clean list of reminders with exact ISO timestamps |

Run: `cd 04_tool_use && python scheduling_agent.py structured`

## Key code

**Technique 2: forced tool (what this repo uses)**

```python
def structured_output(prompt, schema):
    messages = []
    add_user_message(messages, prompt)
    response = chat(messages, tools=[schema],
                    tool_choice={"type": "tool", "name": schema["name"]})  # must call THIS tool
    for block in response.content:
        if block.type == "tool_use":
            return block.input        # already a dict
```

The tool is never executed. The "tool call" is only a container for the JSON.

**Technique 3: Pydantic (the modern way)**

```python
class Contact(BaseModel):
    name: str
    email: str
    plan: str
    demo_requested: bool

response = client.messages.parse(
    model="claude-opus-5", max_tokens=16000,
    messages=[{"role": "user", "content": "Extract: Jane Doe (jane@co.com) wants Enterprise and a demo."}],
    output_format=Contact,
)
contact = response.parsed_output   # a typed Contact object
```

**Extract, then act:** the scheduling demo first extracts a validated plan, shows it, and
*then* sets the reminders. That's safer than letting an agent act straight away.

## Pros

- **No fragile parsing:** no regex over prose and no `json.loads` crashes.
- **Type-safe:** enums, required fields and typed Pydantic objects.
- **Plugs straight into code:** output goes directly into databases, APIs or UI components.
- **Consistent at scale:** every record has the same fields, which is ideal for spreadsheets and data warehouses.
- **Safer workflows:** you can review extracted data before acting on it.

## Real-life scenarios

| Scenario | Example schema |
| --- | --- |
| Invoice / receipt processing | `vendor`, `invoice_number`, `line_items[]`, `total` |
| Support ticket triage | `category` (enum), `priority` (low / med / high), `needs_human` (bool) |
| Resume parsing | `name`, `skills[]`, `experience[] {company, role, start, end}` |
| Meeting notes → action items | `decisions[]`, `action_items[] {owner, task, due_date}` |
| Review sentiment analysis | `sentiment` (enum), `confidence`, `aspects[]` |
| Natural language → API call | This repo's reminder plans |
| LLM-as-judge grading | `strengths[]`, `weaknesses[]`, `score` (1–10) |

## Watch out for

- Use `enum` wherever there's a fixed set of values, or you'll get "Meeting", "meeting" and "mtg".
- Put the current date and time in the prompt so relative times like "tomorrow" resolve correctly.
- Valid JSON can still contain wrong values. Check business rules too, such as totals adding up.
- On the newest models (Fable 5.1, Opus 5.5), forced `tool_choice` isn't allowed. Use `output_config.format` there.

## Practice projects

1. **Invoice extractor:** paste invoice text and get a Pydantic `Invoice` with line items. Check that the total equals the sum of the line items.
2. **Ticket triage pipeline:** read 20 support emails from a CSV and write category, priority and summary columns to a new CSV.
3. **Resume → JSON:** parse a resume into structured data and render it as a clean HTML profile card.
4. **Meeting minutes bot:** paste a transcript and get decisions and action items with owners and due dates, exported to Markdown.
5. **Fix Module 03's grader:** rewrite `grade_by_model()` so it returns its score through a schema, so the score can never fail to parse.

➡️ Continue with [06 Extended Thinking](06-Extended-Thinking).
