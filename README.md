# git-relay-collab

> **Asynchronous multi-AI collaboration (Local AI ↔ Private GitHub Repo ↔ Cloud AI) with cross-model verification and zero copy-paste.**

[中文说明 (README_zh.md)](./README_zh.md) · [SKILL.md](./SKILL.md) · [Templates](./templates/)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Format-Agent%20SKILL.md-green.svg)](./SKILL.md)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen.svg)](#quick-install)

---

## Why Git Relay?

Many engineers and researchers now work with **multiple AI agents at once**—a local agent with full machine access (GPU, Python, LaTeX, compilers, plotting tools) plus a cloud agent with wide-context reading/auditing capabilities (Codex Web, Claude, ChatGPT, etc.).

Doing this through manual chat copy-paste breaks down fast:
- Long code/text gets truncated or loses context across chat windows.
- Multiple agents overwrite each other's changes or silently undo earlier requirements.
- A single model can hallucinate subtle indexing, rounding, or logic errors that go unnoticed.

**`git-relay-collab`** solves this with **zero extra frameworks or server infrastructure**: it turns a **private GitHub repository** into the shared source of truth and asynchronous message bus, with strict role separation, cross-model verification, and optional blind-review isolation.

---

## Architecture

```mermaid
flowchart LR
    H["Human Dispatcher<br/>(Short commands & decisions)"]
    L["Local AI<br/>(Antigravity / Codex / Claude Code)<br/>Compute · Plots · Final Builds"]
    R[("Private GitHub Repo<br/>Single Source of Truth<br/>Code · Commits · handoff/*.md")]
    C["Cloud AI<br/>(Codex Web / Claude / ChatGPT)<br/>Full Audits · Cross-Checks · Text Edits"]
    B["Blind Reviewer AI<br/>(Isolated · Deliverable Only)<br/>Zero Access to Code/Handoffs"]

    H -->|"pull / push / approve"| L
    H -->|"pull & audit"| C
    L <-->|"git pull / push<br/>(exact files only)"| R
    C <-->|"git pull / push<br/>(text & handoff/*.md)"| R
    L -.->|"clean standalone artifact"| B
    B -.->|"verbatim review -> handoff/*.md"| R
```

---

## How a Round Works

1. **Bootstrap once (private repo)**: Confirm the target GitHub account (matching what the cloud AI can access), write a safe `.gitignore` (see [`templates/gitignore.template`](./templates/gitignore.template)), and push the initial commit to a **private** repo.
2. **Divide by environment strength**:
   - **Local AI** runs compute, generates vector figures, builds zero-defect final outputs (e.g., local compilers / 0-Type3 PDFs), inspects images visually, and merges changes.
   - **Cloud AI** performs full-document/codebase audits, independent numerical checks, prose/code tightening, and pushes either a **read-only audit checklist** (`.md`) or **text-only source edits**.
3. **Relay with short commands**:
   - After local work: `"push"` → stages only explicit task files, commits `Round N`, pushes to `main`.
   - To cloud peer: `"pull and audit"` → reads latest `git diff` + `handoff/*.md`, verifies against raw data, pushes findings or text edits.
   - Back to local AI: `"pull and check"` → pulls with `--ff-only`, **independently cross-verifies every peer claim against raw data/code**, checks hard invariants, and waits for your approval before merging.
4. **Close with blind review (optional)**: Pass *only* the clean standalone deliverable (e.g., compiled PDF or release bundle) to a third AI with no access to internal notes or scripts. Archive the verbatim review into `handoff/` so both local and cloud peers fix every item with full context.

---

## Battle-Tested Example (Anonymized)

This protocol was distilled from **40+ iterative rounds** of local + cloud AI relay + independent blind review on a 45-page computational mechanics research manuscript:

- **Cross-model bug catching**: After one agent drafted a revision, the remote peer independently recomputed every table and caught a subtle mode-index swap, a `0.56%` vs `0.55%` rounding drift, and a missing edge zero—while the local agent then re-checked the peer's suggested text against raw `.npz` arrays and caught that the peak edge-band splitting was `0.046 Hz` rather than `< 0.01 Hz`.
- **Preventing silent regressions**: Archiving verbatim third-party blind-review comments into the repo stopped prose-compression passes from accidentally deleting reviewer-requested clauses.
- **Zero version chaos**: Every round stayed traceable via clean `Round N` commits with zero manual copy-paste and zero broken hardcoded figure/citation references.

---

## Quick Install

`SKILL.md` follows the standard cross-agent skill format and requires **no dependencies**.

### Antigravity (Gemini)
```bash
mkdir -p ~/.gemini/config/skills/git-relay-collab
cp SKILL.md ~/.gemini/config/skills/git-relay-collab/SKILL.md
```

### Codex (OpenAI / GPT)
```bash
mkdir -p ~/.codex/skills/git-relay-collab
cp SKILL.md ~/.codex/skills/git-relay-collab/SKILL.md
```

### Claude Code
```bash
mkdir -p ~/.claude/skills/git-relay-collab
cp SKILL.md ~/.claude/skills/git-relay-collab/SKILL.md
```

### Per-Project (Shared with Cloud Peers)
Copy `SKILL.md` into `.agents/skills/git-relay-collab/SKILL.md` inside any private repo so remote agents reading the repository follow the exact same protocol.

---

## Repository Contents

```text
git-relay-collab/
├── SKILL.md                    # Core cross-agent skill (drop directly into skills/)
├── README.md                   # English documentation
├── README_zh.md                # Chinese documentation
├── templates/
│   ├── gitignore.template      # Safe starter .gitignore for private relay repos
│   └── handoff_note.md         # Minimal peer handoff / audit checklist template
└── LICENSE                     # MIT
```

## License

[MIT](./LICENSE)
