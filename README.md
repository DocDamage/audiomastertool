# Project Development Workflow (LLM-Safe)

This repository uses a **strict, automation-first workflow** designed for:
- Local LLMs (Ollama-class)
- Junior developers
- Deterministic execution

If you are expecting a traditional free-form dev process, stop here.

---

## How This Repo Works

- Features are defined in `roadmap_tasks.json`
- Each task becomes a GitHub Issue
- Each Issue contains:
  - File scope
  - Checklist
  - Commit message
  - LLM prompt

Nothing else is allowed.

---

## How to Contribute

### Step 1 — Pick an Issue
Only work on open Issues with a Task ID.

### Step 2 — Follow the Issue Exactly
Do not:
- Add extra files
- Refactor existing code
- Rename anything

### Step 3 — Commit Correctly
Use the commit message provided in the Issue.

### Step 4 — Open a PR
Title format:
```
[P0-02] Add shared AppState types
```

CI will block violations automatically.

---

## Using LLMs

Each Issue contains a ready-to-use prompt.
Copy it verbatim.

If the LLM wants to:
- Refactor
- Rename
- “Improve architecture”

Stop. That is a failure.

---

## Enforcement

This repo uses:
- Pre-commit hooks (local)
- CI checks (remote)

They are not suggestions.

---

## Why This Exists

Because:
- LLMs are powerful but unsafe
- Humans miss edge cases
- Process beats heroics

---

## TL;DR

> Do exactly what the Issue says. Nothing more. Nothing less.
