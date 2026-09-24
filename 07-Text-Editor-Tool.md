# 07 · Text Editor Tool (Anthropic-Defined Tools)

> **Folder:** [`07_text_editor_tool/`](https://github.com/KishoreKTK/learning-claude-api/tree/main/07_text_editor_tool) ·
> **Previous:** [06 Extended Thinking](06-Extended-Thinking) · **Next:** [Capstone Projects](Capstone-Projects)

## What it is

In [Module 04](04-Tool-Use) I wrote every tool myself: its name, description and schema. The
**text editor tool** is different. **Anthropic defines it, and Claude is trained on it**, so
you declare it in one line and Claude already knows how to use it very well. With it, Claude
can **view, create and edit files**, which is the core of AI coding assistants such as Claude Code.

```python
tools = [{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}]
# no input_schema needed: it's built into the model
```

Your code still does the actual file work. Claude sends commands, and your code carries them out.

| | Custom tool (Module 04) | Anthropic-defined tool (this module) |
| --- | --- | --- |
| Schema | You write it | Built in |
| How Claude learns it | From your description | Trained on it, so very reliable |
| Who runs it | Your code | Still your code |

## What the code does

| File | What it does |
| --- | --- |
| [text_editor_tool.ipynb](https://github.com/KishoreKTK/learning-claude-api/blob/main/07_text_editor_tool/notebooks/text_editor_tool.ipynb) | A `TextEditorTool` class that runs the commands, a dispatcher, and the agentic loop |

**Status:** notebook only. Turning it into scripts is the next practice step.

## The commands Claude sends

| Command | What your code does |
| --- | --- |
| `view` | Returns the file with line numbers, or lists a directory |
| `create` | Writes a new file |
| `str_replace` | Replaces **exactly one** match of `old_str` with `new_str`, and returns an error if there are 0 or several matches |
| `insert` | Inserts text after line N |

A typical run for *"Fix the bug in calculator.py"*:

```text
Claude: view calculator.py             → you return the numbered lines
Claude: str_replace "a - b" → "a + b"  → you edit and return "Successfully replaced"
Claude: view calculator.py             → confirms the change
Claude: "Fixed: add() was subtracting."
```

## Key code: keep Claude inside one folder

Claude chooses the file path, so treat it as **untrusted input**:

```python
from pathlib import Path

def _validate_path(self, file_path):
    root = Path(self.base_dir).resolve()
    target = (root / file_path).resolve()          # resolves "..", symlinks
    if not target.is_relative_to(root):
        raise ValueError(f"Access denied: {file_path} is outside {root}")
    return target
```

## Pros

- **Very reliable:** Claude is trained on this exact tool, so it gets the commands right.
- **No schema to write:** you declare it in one line.
- **Precise, safe edits:** the one-match rule for `str_replace` means edits never land in the wrong place.
- **Efficient:** Claude edits small parts of a file instead of rewriting the whole thing.
- **The base of real coding agents:** it's the same idea behind Claude Code.

## Real-life scenarios

| Scenario | How the tool is used |
| --- | --- |
| AI coding assistant | view → str_replace to fix bugs and add features |
| Automated refactoring | Rename functions or update imports across files |
| Config management | Change YAML, JSON or INI values precisely |
| Documentation upkeep | Update READMEs and docstrings when code changes |
| Test generation | Read the source, then create `test_*.py` |
| Code review bot | Propose fixes on a branch and open a PR |

## Safety checklist

- Give Claude a **dedicated workspace folder**, never your whole disk.
- Keep **backups** or use **git**, so every change can be reverted.
- Refuse to touch `.env`, keys and `.git/`.
- Ask a human to approve writes in sensitive projects.

## Practice projects

1. **Script it:** turn the notebook into `text_editor.py` (the class) and `editor_agent.py` (the loop), fixing the notebook's known bugs listed in the module README.
2. **Bug-fixing agent:** put a buggy `calculator.py` in `workspace/` and ask Claude to find and fix the bug.
3. **Escape test:** ask the agent to view `../.env`. Your path check must refuse.
4. **Edit and test agent:** add a restricted tool that only runs `pytest workspace/`, so Claude can run the tests after each edit and keep fixing until they pass.
5. **Docstring bot:** point it at a folder and ask it to add docstrings and type hints to every function.

➡️ Put it all together in [Capstone Projects](Capstone-Projects).
