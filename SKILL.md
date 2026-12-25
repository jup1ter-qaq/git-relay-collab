---
name: git-relay-collab
description: >-
  Workflow for collaborating asynchronously between a local AI agent and a remote/cloud AI agent using a private GitHub repository as the shared source of truth and handoff bus. Use when bootstrapping a private relay repo, pulling and cross-verifying peer commits, writing handoff/audit notes, merging cross-model edits, or pushing clean rounds (e.g., "pull and check", "push this round", "hand off to cloud", "拉一下", "推吧", "建个私有库").
---

# Git Relay Collaboration (Local AI ↔ Private GitHub Repo ↔ Cloud AI)

Use a private GitHub repository as the **single source of truth** and **asynchronous message bus** between a local AI agent and a remote/cloud AI agent, eliminating chat copy-paste truncation, version drift, and unverified single-model edits.

## Roles & Authority

- **Private GitHub Repo**: Holds all authoritative source files, numbered commits (`Round N: ...`), and written handoff/review notes.
- **Local AI (full environment)**: Owns local compute, figure/asset generation, final zero-defect builds (e.g., local compilers, fonts, GPU/test suites), visual inspection, and merging remote text changes into final deliverables.
- **Cloud AI (sandbox / wide-context peer)**: Owns full-project audits, independent numerical or logic verification, prose/code refactoring, and read-only review checklists or text-only source edits (`.tex`, `.py`, `.md`, etc.). Do not rely on sandbox-built final binary deliverables when local toolchains/fonts differ.
- **Human (dispatcher)**: Controls every handoff and decision. Never `git push`, discard peer work, or resolve scientific/architectural trade-offs without explicit user confirmation.

## Optional Shorthand Commands

Adapt to the user's preferred shorthand (English or Chinese):

- **“pull / check” (`拉一下 / 拉下来看`)**: `git fetch` → `git pull --ff-only`, inspect `git log`, `git diff`, and new handoff notes, independently verify key claims, report concisely, and wait before editing.
- **“push” (`推吧 / 改完推`)**: Verify builds/tests pass, stage **only** explicit task files, commit with a clear `Round N` summary, and `git push`.
- **“discuss first” (`先聊`)**: Analyze options and trade-offs only; do not edit files yet.
- **“plain language” (`说人话`)**: Summarize the core essence clearly without jargon dumps.

## Bootstrap a New Relay Repo (First-Time Setup)

Only when the project has no remote repository yet:

1. **Confirm owner, name, and privacy**: Confirm the target GitHub account (must match the account authorized for the cloud AI) and repo name; always create it as **private**. Check `gh auth status` first—if the active `gh` account differs, switch accounts or let the user create an empty private repo in the GitHub UI and paste its URL.
2. **Write `.gitignore` before the first commit**: Exclude secrets/configs (`.env*`, `auth.json`, `config.toml`, `*.key`), caches (`__pycache__/`, `.venv/`), build aux files (`*.aux`, `*.log`, `*.out`, `*.fls`), large binary artifacts (`.pt`, `.pth`, `.h5`, `.mph`, `.zip`), and local packaging/scratch folders.
3. **Initialize and push on approval**: Run `git init -b main`, stage intended project files explicitly, commit, attach `origin` (or run `gh repo create <owner>/<repo> --private --source=. --remote=origin`), and push `main` after user go-ahead.
4. **Seed an opener handoff note**: Optionally add a brief note (goal, folder map, hard invariants) in `handoff/` so the cloud AI can clone and start Round 1 immediately.

## Pull, Audit & Merge Protocol

1. **Always pull before editing**: Run `git fetch origin` and `git pull --ff-only origin main`. If branches diverge, stop, inspect both diffs, and merge carefully—never `git push --force`.
2. **Read diff + handoff note together**: Inspect both the commit diff and any updated markdown note in the repo's handoff directory (e.g., `handoff/` or `docs/handoff/`).
3. **Cross-verify, never rubber-stamp**: Independently verify peer-reported numbers, indices, formulas, or edge cases against raw data/code before adopting or pushing back. Acknowledge real catches directly and flag any unintended deletions (e.g., refactoring or compression accidentally dropping a reviewer-requested requirement).
4. **Guard project invariants**: Before finalizing a merge, check hard invariants defined by the project (e.g., test suite green, hardcoded figure/citation indices intact, auto-generated artifacts updated via generator scripts rather than hand-edited, zero build warnings/errors).

## Handoff Notes Inside the Repo

- **Push external feedback verbatim**: When an external reviewer or third-party blind-review AI returns feedback, archive the verbatim review in the repo's handoff folder so the cloud peer never edits blind.
- **Separate audit from edits when appropriate**: For broad full-read audits, prefer pushing a read-only checklist `.md` first and applying source edits only after cross-check and user approval.
- **Keep peer notes factual and concise**: Use `YYYYMMDD_roundNN_<sender>_to_<receiver>_<topic>.md` (or append to the active round note), listing verified items, exact file/line/data evidence, and open decisions.

## Commit, Push & Cross-Platform Guardrails

- **Never run `git add -A` or `git add .`**: Always stage exact file paths so local scratch files, untracked notes, or standalone release/submission bundles stay out of Git.
- **Diff artifacts on request only**: Do **not** generate or rebuild heavy visual/marked diff artifacts (such as `latexdiff` PDFs) automatically. Only generate them when the user explicitly asks, and lock them to the exact baseline commit they specify.
- **Windows ↔ Linux hygiene**: Normalize line endings to LF before cross-platform diff/patch tools and use UTF-8 without BOM; respect shell differences (e.g., PowerShell vs bash).
- **Independent blind-review isolation**: When handing a deliverable to a third-party blind reviewer AI, pass only the clean standalone artifact (e.g., a single compiled PDF or release bundle), excluding internal handoff notes and scripts; archive the returned review into the repo afterward.
