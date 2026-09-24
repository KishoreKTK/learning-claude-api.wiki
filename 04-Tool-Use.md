# 04 · Tool Use: Function Calling & the Agentic Loop

> **Folder:** [`04_tool_use/`](https://github.com/KishoreKTK/learning-claude-api/tree/main/04_tool_use) ·
> **Previous:** [03 Prompt Evaluation](03-Prompt-Evaluation) · **Next:** [05 Structured Data](05-Structured-Data)

## What it is

On its own, Claude can only produce text. It can't check the time, query your database or send
an email. **Tool use** lets Claude *ask your code* to do those things:

1. You describe your tools: name, what each one does, and what inputs it takes.
2. Claude replies: "please call `get_current_datetime` with these arguments."
3. **Your code** runs the function.
4. You send the result back.
5. Claude continues. It either answers or asks for another tool.

That loop (**ask → run → return → repeat**) is the **agentic loop**, and it's the basis of
every AI agent. Claude never runs code itself. You stay in control of what executes.

```mermaid
sequenceDiagram
    participant You as Your code
    participant C as Claude
    You->>C: user message + tool schemas
    C-->>You: tool_use (name, input)
    You->>You: run the function
    You->>C: tool_result
    C-->>You: final answer (end_turn)
```

## What the code does

**Scenario:** a corporate scheduling assistant. You describe your day and it sets all your reminders.

| File | What it does |
| --- | --- |
| [tools.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/04_tool_use/tools.py) | The tools (`get_current_datetime`, `add_duration_to_datetime`, `set_reminder`) and their JSON schemas |
| [tool_runner.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/04_tool_use/tool_runner.py) | Runs a tool by name, builds `tool_result` blocks, and fans out a `batch_tool` call |
| [conversation.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/04_tool_use/conversation.py) | Chat helpers that keep **every** block of Claude's reply in the history |
| [scheduling_agent.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/04_tool_use/scheduling_agent.py) | The agentic loop plus demos (`python scheduling_agent.py agent`) |

## Key code

**1. A tool = a function + a schema.** The description is what Claude reads to decide when to use the tool:

```python
get_current_datetime_schema = {
    "name": "get_current_datetime",
    "description": "Returns the current date and time. Use this when you need to know the current date and time...",
    "input_schema": {
        "type": "object",
        "properties": {"date_format": {"type": "string", "description": "strftime format, e.g. '%Y-%m-%d'"}},
        "required": [],
    },
}
```

**2. The agentic loop:**

```python
def run_conversation(messages):
    while True:
        response = chat(messages, tools=ALL_SCHEMAS)
        add_assistant_message(messages, response)       # keep ALL blocks
        if response.stop_reason != "tool_use":
            break                                       # Claude is done
        add_user_message(messages, run_tools(response)) # send results back
```

**3. The batch tool.** "Remind me before my standup, the budget deadline and the dentist"
becomes **one** tool call carrying three `set_reminder` invocations instead of three round trips.

## Pros

- **Claude can take action:** it can read live data and change things, not just talk.
- **You stay in control:** only your code runs, so you decide what's allowed.
- **Errors can fix themselves:** return an error with `is_error: True` and Claude usually corrects its call.
- **Composable:** small tools chain into complex workflows (get time → add 2 hours → set reminder).
- **Fewer round trips:** batching and parallel tool calls make agents faster and cheaper.

## Real-life scenarios

| Scenario | Tools you'd give Claude |
| --- | --- |
| Scheduling assistant (this module) | `get_current_datetime`, `add_duration_to_datetime`, `set_reminder` |
| Customer support agent | `get_order_status`, `create_refund`, `escalate_to_human` |
| Data assistant | `run_sql` (read-only), `plot_chart` |
| DevOps helper | `get_logs`, `get_metrics`, `restart_service` (with human confirmation) |
| Travel booking | `search_flights`, `search_hotels`, `book` |
| E-commerce assistant | `search_products`, `check_stock`, `add_to_cart` |
| Personal finance bot | `get_transactions`, `categorize`, `calculate` |

## Watch out for

- Store Claude's **whole** reply (including `tool_use` blocks), or the API rejects your `tool_result`.
- Put all tool results in **one** user message.
- Add a `max_turns` limit so the loop can't run forever.
- Validate inputs and ask a human to confirm risky actions (sending emails, deleting data, payments).

## Practice projects

1. **Safer agent:** add a `max_turns` guard and a `list_reminders` tool to the scheduling agent.
2. **Weather + converter agent:** tools `get_weather(city)` (use a fake data dictionary) and `c_to_f`. Ask "What's the weather in Chennai in °F?" and watch the tools chain.
3. **Order support bot:** a fake orders database with `get_order_status`, `cancel_order` (asks for confirmation) and `escalate_to_human`.
4. **Expense tracker agent:** tools to add an expense, list expenses and total by category, stored in a JSON file. Chat: "I spent ₹450 on lunch and ₹1200 on a cab".
5. **Calculator tool:** a safe arithmetic tool (never `eval()`). Compare Claude's maths with and without it.

➡️ Continue with [05 Structured Data](05-Structured-Data).
