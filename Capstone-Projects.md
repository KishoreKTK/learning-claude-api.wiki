# ★ Capstone Projects

Each topic page has small practice projects. The projects below are **bigger**: each one
combines several topics into something close to a real product. They're ordered from
easiest to hardest.

| # | Project | Topics used | Level |
| --- | --- | --- | --- |
| 1 | Smart Email Assistant | 02 · 05 · 03 | 🟢 Beginner |
| 2 | Personal Expense Tracker Bot | 02 · 04 · 05 | 🟢 Beginner |
| 3 | Customer Support Agent | 02 · 03 · 04 · 05 | 🟡 Intermediate |
| 4 | Resume Screener | 03 · 05 · 06 | 🟡 Intermediate |
| 5 | Meeting-to-Tasks Assistant | 04 · 05 · 06 | 🟡 Intermediate |
| 6 | Mini Coding Agent | 04 · 06 · 07 · 03 | 🔴 Advanced |

---

## 1. Smart Email Assistant 🟢

**What it does:** you paste an email and get a summary, a category, an urgency level and a
draft reply.

- **02 SDK Basics:** a streaming reply draft
- **05 Structured Data:** `{summary, category (enum), urgency (low/med/high), needs_reply (bool)}`
- **03 Evals:** 15 sample emails; grade the category accuracy and the reply's tone

**Stretch goal:** process a whole folder of `.txt` emails and write the results to a CSV.

---

## 2. Personal Expense Tracker Bot 🟢

**What it does:** you chat in plain language, for example *"Spent ₹450 on lunch and ₹1200 on
an Uber"*, and it records the expenses and answers questions like *"How much did I spend on
food this week?"*

- **04 Tool Use:** `add_expense`, `list_expenses`, `total_by_category`, stored in a JSON file
- **05 Structured Data:** extract `{amount, currency, category (enum), date}` from each message
- **02 SDK Basics:** a multi-turn chat loop

**Stretch goal:** a monthly budget tool that warns you when a category goes over its limit.

---

## 3. Customer Support Agent 🟡

**What it does:** a support bot for a fake online shop that checks orders, processes
refunds and hands off to a human when needed.

- **02 SDK Basics:** a system prompt with the store's policy, plus streaming chat
- **04 Tool Use:** `get_order_status`, `create_refund` (needs confirmation) and `escalate_to_human`
- **05 Structured Data:** log each conversation as `{issue_type, resolved, sentiment}`
- **03 Evals:** 20 scripted customer scenarios; grade whether the right tool was called and whether the policy was followed

**Stretch goal:** a `max_turns` guard and a daily report built from the conversation logs.

---

## 4. Resume Screener 🟡

**What it does:** give it a job description and a folder of resumes, and it ranks the
candidates with a written justification for each.

- **05 Structured Data:** parse each resume into `{name, skills[], years_experience, education}`
- **06 Extended Thinking:** reason through each candidate's fit against the requirements before scoring
- **03 Evals:** hand-label 10 resumes, then check the screener's scores agree with your labels

**Stretch goal:** an HTML report with a ranked table and expandable reasoning for each candidate.

---

## 5. Meeting-to-Tasks Assistant 🟡

**What it does:** paste a meeting transcript and get decisions, action items with owners and
due dates, and reminders set automatically.

- **05 Structured Data:** `{decisions[], action_items[] {owner, task, due_date}}`
- **06 Extended Thinking:** resolve unclear phrases such as "by end of next week" or "whoever owns billing"
- **04 Tool Use:** reuse the scheduling agent's `set_reminder` and batch tool

**Stretch goal:** export the action items as a Markdown checklist, ready to paste into Jira or Notion.

---

## 6. Mini Coding Agent 🔴

**What it does:** a small Claude Code-style agent. You describe a bug or a feature, and it
reads the code, edits it, runs the tests and repeats until they pass.

- **07 Text Editor Tool:** view, create, `str_replace` and insert, confined to `workspace/`
- **04 Tool Use:** a restricted `run_tests` tool that only runs `pytest workspace/`, plus a `max_turns` guard
- **06 Extended Thinking:** plan changes that span several files before editing
- **03 Evals:** 5 buggy mini-projects; the score is the share of test suites passing after the agent's run

**Stretch goals:** show a diff and ask for approval before each write, and make a git commit after each successful fix.

---

## Tips for any project

- **Start small:** get one happy path working, then add features.
- **Use Haiku while developing**, then measure whether you need a bigger model.
- **Write the eval early.** It tells you when a change actually helps.
- **Keep secrets in `.env`**, and keep agents in a sandbox folder.
- **Commit each project as its own folder**, e.g. `projects/01_email_assistant/`.

⬅️ Back to [Home](Home)
