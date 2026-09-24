# 03 · Prompt Engineering & Prompt Evaluation

> **Folder:** [`03_prompt_evaluation/`](https://github.com/KishoreKTK/learning-claude-api/tree/main/03_prompt_evaluation) ·
> **Previous:** [02 SDK Basics](02-SDK-Basics) · **Next:** [04 Tool Use](04-Tool-Use)

## What it is

**Prompt engineering** means writing prompts that are clear, specific and structured, so
Claude's output is correct and consistent.

**Prompt evaluation (evals)** means *proving* a prompt is good. Instead of reading one answer
and thinking "looks fine", you run the prompt on many test cases and get a **score** you can
compare between prompt versions. It's unit testing for prompts.

```mermaid
flowchart LR
    A[Draft prompt] --> B[Build test dataset]
    B --> C[Run prompt on each case]
    C --> D[Grade outputs]
    D --> E[Average score]
    E -->|change prompt and re-run| A
```

## What the code does

**Version 1: a basic pipeline, built step by step** (`01_basic_pipeline/`)

| File | What it does |
| --- | --- |
| [generating_sample.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/03_prompt_evaluation/01_basic_pipeline/generating_sample.py) | Claude writes the test cases (AWS tasks in regex, JSON and Python) → `dataset.json` |
| [run_evaluation.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/03_prompt_evaluation/01_basic_pipeline/run_evaluation.py) | Runs the prompt on every case, grades each output, prints the average |
| [grade_by_model.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/03_prompt_evaluation/01_basic_pipeline/grade_by_model.py) | **Model grader:** Claude scores an output with strengths, weaknesses and reasoning |
| [validate_syntax.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/03_prompt_evaluation/01_basic_pipeline/validate_syntax.py) | **Code grader:** checks the output is valid Python, JSON or regex |

**Version 2: a reusable evaluator** (`02_prompt_evaluator/`)

| File | What it does |
| --- | --- |
| [prompt_evaluator.py](https://github.com/KishoreKTK/learning-claude-api/blob/main/03_prompt_evaluation/02_prompt_evaluator/prompt_evaluator.py) | A `PromptEvaluator` class: generates varied test cases in parallel, grades against mandatory criteria, and writes an **HTML report** with average score and pass rate |

## Prompt techniques (weakest → strongest)

| Technique | Example |
| --- | --- |
| Be clear and direct | "Generate a one-day meal plan for an athlete that meets their dietary restrictions." |
| Be specific | List guidelines: calories, macros, meal times, portion sizes |
| Structure with XML tags | `<athlete_information> ... </athlete_information>` keeps data apart from instructions |
| Give examples (few-shot) | Show one or two ideal input → output pairs |
| Use a system prompt for the role | "You are a sports nutritionist…" |

## Key code

```python
evaluator = PromptEvaluator(max_concurrent_tasks=3)

evaluator.generate_dataset(
    task_description="Write a compact 1 day meal plan for a single athlete",
    prompt_inputs_spec={"height": "cm", "weight": "kg", "goal": "...", "restrictions": "..."},
    num_cases=5,
)

evaluator.run_evaluation(
    run_prompt_function=run_prompt,     # the prompt you're testing
    dataset_file="dataset.json",
    extra_criteria="Must include daily caloric total and macronutrient breakdown",
)
```

**Three kinds of grader:**

| Grader | Good for | Weakness |
| --- | --- | --- |
| Code (`json.loads`, `ast.parse`, word counts) | Objective checks | Can't judge quality |
| Model (Claude scores the output) | Helpfulness, tone, correctness | Costs tokens; can be inconsistent |
| Human | Ground truth, spot checks | Slow and expensive |

**Last run:** regex 8.0, JSON 7.5, Python 7.5, **average 7.67 / 10**.

## Pros

- **Decisions based on numbers, not gut feel:** you know prompt B beats prompt A.
- **Catches regressions:** fixing one case doesn't silently break five others.
- **Makes it safe to switch models:** prove the cheaper model scores just as well before moving to it.
- **Scales:** Claude generates the test cases and grades them, so you can test hundreds of cases.
- **Reusable:** the `PromptEvaluator` class works for any prompt.

## Real-life scenarios

| Scenario | How evals help |
| --- | --- |
| Before shipping a prompt to production | Find failures on edge cases |
| Moving from Opus to Haiku to cut costs | Confirm quality holds on the cheaper model |
| Editing a prompt that "already works" | Regression testing |
| CI/CD pipeline | Run evals on every prompt change, like unit tests |
| Compliance and safety | Mandatory rules such as "never gives a medical diagnosis" |
| A/B testing two prompt styles | Pick the winner on the same dataset |

## Practice projects

1. **Beat the baseline:** rewrite `run_prompt` using XML tags and an example. Can you beat 7.67 on the same dataset?
2. **Support-reply evaluator:** build a dataset of 20 customer complaints. Grade replies with code (under 150 words, no invented refund amounts) and a model grader (polite, solves the issue).
3. **SQL generator eval:** generate SQL from questions, run each query on a small SQLite database, and score whether the result is correct.
4. **Eval history dashboard:** save every run's score with a timestamp to `history.json` and plot the trend.
5. **Model shoot-out:** run the same eval on Haiku, Sonnet and Opus and report score against cost.

➡️ Continue with [04 Tool Use](04-Tool-Use).
