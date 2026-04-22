---
name: package
description: "Package the current project for public sharing. Strips secrets, classifies code as universal vs integration-specific, generates a guided CLAUDE.md that walks new users through adapting the tool to their stack, and prepares a clean GitHub-ready repo. Use when the user says 'package this', 'make this shareable', 'open source this', or 'prepare this for others'."
argument-hint: "[--name <repo-name>] [--license mit|apache-2.0|gpl-3.0] [--skill]"
allowed-tools: [Read, Write, Edit, Glob, Grep, Bash, Agent]
---

# Package for Public Sharing

Turn a working project into a clean, publicly shareable repo with a guided onboarding experience. The output is a sibling directory that someone can clone and — using Claude Code — get walked through adapting to their own stack.

---

## Output Structure

The skill produces a clean directory at `../<repo-name>/` containing:

| File | Purpose |
|------|---------|
| `README.md` | For humans on GitHub. What it does, setup, usage. |
| `CLAUDE.md` | Guided setup wizard for Claude Code users adapting the tool. |
| `.env.example` | Sanitized env vars with placeholders and comments. |
| `.gitignore` | Language-appropriate ignores. |
| Source code | Cleaned, INTEGRATION files marked with guidance comments. |

---

## Phase 1: Scan & Classify

Do all of this automatically before presenting anything to the user.

### 1A. Understand the project

Read these in order of priority:
1. `CLAUDE.md` — richest context source. Extract: what the tool does, key rules, architecture, commands, env vars.
2. Directory structure — `ls` top 2 levels to map the project.
3. Package manifests — `requirements.txt`, `pyproject.toml`, `package.json`, `Cargo.toml`, `go.mod` to detect language.
4. `.env` — catalog variable NAMES only (never print values). Note which ones are secrets vs config.
5. Main entry points — the files someone would run first.

If no CLAUDE.md exists: read the top 3 largest source files, any README, and infer purpose from imports and structure. Ask the user for a 1-sentence description.

### 1B. Classify every source file

Scan each source file's imports, API calls, field references, and auth patterns. Assign one of:

**UNIVERSAL** — Pure logic, no vendor dependency. Keep as-is.
- Signals: only stdlib/generic library imports, no hardcoded URLs or vendor field names, algorithmic logic
- Examples: scoring algorithms, fuzzy matching, database models, blocking/indexing, CLI tools, test files

**INTEGRATION** — Vendor-specific API calls, field names, auth patterns. Needs adapting.
- Signals: imports vendor SDK, hits vendor API endpoints, references vendor-specific field names, handles vendor auth
- Examples: API fetchers, merge executors, webhook handlers, vendor-specific data normalization

**CONFIG** — Settings that contain vendor-specific field mappings or thresholds.
- Signals: lists of vendor field names, vendor-specific URL patterns, integration-specific env var references
- Examples: field mapping files, settings with property lists

**MIXED** — Contains both universal and integration-specific code.
- Signals: some functions are pure logic, others call vendor APIs
- For these, note which functions/sections are universal vs integration in the classification table

### 1C. Identify secrets and exclusions

**Always exclude:**
- `.env` (replaced by `.env.example`)
- Database files: `*.db`, `*.sqlite`, `*.sqlite3`
- Caches: `__pycache__/`, `.pytest_cache/`, `node_modules/`, `.next/`, `dist/`, `.venv/`, `venv/`
- OS files: `.DS_Store`, `Thumbs.db`
- Claude Code local config: `.claude/` directory
- Binary files > 1MB
- Any `.git/` directory

**Flag for user review (do not auto-exclude):**
- Directories that look personal: `outreach/`, `notes/`, `branding/`, `internal/`, `drafts/`
- Files with names suggesting internal use: `*personal*`, `*internal*`, `*private*`

### 1D. Detect the project mode

- **Mode A — Clean split**: Project has clear universal logic + swappable integration layer. Most common for tools with an external API. The guided setup walks users through swapping the integration.
- **Mode B — Pure tool**: No external integration at all. Guided setup focuses on configuration and use cases.
- **Mode C — Vendor-native**: The core value IS vendor-specific. Guided setup becomes a "recipe" — here's how to build the equivalent for your platform.

Make your best guess at the mode. Present it to the user for confirmation.

---

## Phase 2: Review & Enrich

Present your analysis to the user and get their input. Show:

### The Classification Table

```
FILE CLASSIFICATION
──────────────────────────────────────────────────
pipeline/scorer.py          UNIVERSAL    Pure scoring algorithms
pipeline/blocker.py         UNIVERSAL    Candidate pair generation
pipeline/fetcher.py         INTEGRATION  [Vendor] API pagination
pipeline/merger.py          INTEGRATION  [Vendor] merge execution
config/settings.py          CONFIG       [Vendor] field mappings
review/slack_digest.py      MIXED        Formatting=universal, posting=integration
db/models.py                UNIVERSAL    SQLAlchemy ORM models
...
```

### Then propose your best answers and ask the user to confirm or edit

Use everything you learned in Phase 1 to draft answers. Present them as a single review block — not a quiz. The user should only need to say "looks good" or make small corrections.

```
PACKAGING SUMMARY — please confirm or edit
──────────────────────────────────────────────────

Classification: [table above — already shown]
  → Any corrections?

Description (vendor-agnostic):
  "[Your 2-3 sentence draft based on CLAUDE.md and code analysis,
   describing what the tool does WITHOUT mentioning the detected vendor.
   e.g., 'Finds and merges duplicate contacts and companies in your CRM.
   Runs incrementally every few hours, auto-merges high-confidence matches,
   and flags uncertain pairs for human review.']"
  → Edit this?

Adaptation axes (what someone would swap for their stack):
  1. [e.g., "CRM provider — currently HubSpot (fetcher.py, merger.py)"]
  2. [e.g., "Notification channel — currently Slack (slack_digest.py)"]
  3. [e.g., "Field mappings — currently HubSpot properties (settings.py)"]
  → Add or remove any?

Project mode: [A/B/C] — [one-sentence explanation]
  → Sound right?

Excluding these directories:
  - [flagged dirs from 1C, e.g., "outreach/ — looks like internal sales notes"]
  - [e.g., "branding/ — newsletter-specific assets"]
  → Keep or change?

Output location: ../<default-repo-name>/
  → Change?
```

The goal is that the user can confirm the whole block in one response. If they say "looks good" or similar, proceed with everything as proposed. If they edit specific items, apply their changes.

---

## Phase 3: Generate Output

### 3A. Create clean directory and copy files

1. Create the output directory.
2. Copy all UNIVERSAL and MIXED files, preserving directory structure.
3. Copy INTEGRATION and CONFIG files with a comment block at the top:

For Python files:
```python
# ============================================================
# INTEGRATION FILE — Adapt this for your platform
# Original: Built for [Vendor]
# What to change: [specific guidance for this file]
# What to preserve: [interfaces/patterns to keep]
# ============================================================
```

For JS/TS files, use `//` comment style. For other languages, use the appropriate comment syntax.

4. Scan all copied files for residual secrets:
   - Regex for common patterns: API keys (`sk-`, `pat-`, `xoxb-`, `Bearer`), tokens, passwords
   - If found, replace with `"YOUR_TOKEN_HERE"` and warn the user
5. Do NOT copy any files from the exclusion list.

### 3B. Generate .env.example

From the real `.env` file (or CLAUDE.md's env var documentation):

```bash
# ============================================================
# Environment Configuration
# Copy this file to .env and fill in your values
# ============================================================

# [Category, e.g., "CRM Integration"]
# Get this from: [where to find it, e.g., "Your HubSpot private app settings"]
VARIABLE_NAME=your-description-here

# [Next category]
NEXT_VARIABLE=your-description-here
```

Group related variables. Add a comment explaining where to get each credential.

### 3C. Generate .gitignore

Detect language and generate appropriate ignores. Always include:
```
.env
*.db
*.sqlite
*.sqlite3
__pycache__/
.pytest_cache/
node_modules/
.DS_Store
.claude/
*.pyc
.venv/
venv/
```

Add language-specific entries:
- Python: `*.egg-info/`, `build/`, `dist/`, `.eggs/`
- Node: `.next/`, `dist/`, `*.log`, `coverage/`
- Rust: `target/`
- Go: vendor/ (if not vendored)

### 3D. Generate Architecture Diagram

Create a Mermaid diagram in the CLAUDE.md that shows the pipeline/data flow. Use the project's structure to build this:

- Identify the main pipeline stages from entry points and module structure
- Show data flow: input source → processing stages → output/actions
- Mark which components are UNIVERSAL vs INTEGRATION with styling

Example for a dedup tool:
```mermaid
flowchart LR
    A["Fetch contacts<br/><em>INTEGRATION</em>"] --> B["Block candidates<br/><em>UNIVERSAL</em>"]
    B --> C["Score pairs<br/><em>UNIVERSAL</em>"]
    C --> D{"Score >= 0.95?"}
    D -->|Yes| E["Auto-merge<br/><em>INTEGRATION</em>"]
    D -->|No| F{"Score >= 0.70?"}
    F -->|Yes| G["Review queue<br/><em>UNIVERSAL</em>"]
    F -->|No| H["Skip"]

    style A fill:#ffe0b2
    style E fill:#ffe0b2
```

Use orange fill (`#ffe0b2`) for INTEGRATION components and no special fill for UNIVERSAL ones.

### 3E. Generate CLAUDE.md

This is the core artifact. It serves two purposes:
1. Project memory for Claude Code (standard CLAUDE.md function)
2. Guided setup wizard for new users adapting the tool

Structure:

```markdown
# [Tool Name] — Project Guide

## What This Tool Does
[Vendor-agnostic description from Phase 2]

[Original implementation note: Built for [Vendor]. If you're using [Vendor], skip to "Configuration" below.]

## Architecture

[Mermaid diagram from 3D]

[Brief prose description of how the pipeline works, referencing the diagram]

## Guided Setup

Follow these steps to get this tool running with your setup.

### Step 1: Identify Your Stack

> What [category] are you using?
>
> This tool was originally built for [Vendor], but the core logic — [what's universal: e.g., "scoring algorithms, blocking strategies, audit logging"] — works with any [category] that has [key data requirements: e.g., "contacts and companies with fields like email, phone, name"].
>
> If you're on [Vendor], skip to Step 4.

[For Mode A projects, include a table of known alternatives and what changes:]

| If you're on... | What changes |
|---|---|
| [Vendor] (original) | Nothing — use as-is |
| [Alternative 1] | Replace `[fetcher]` with [their API], update field mappings |
| [Alternative 2] | Replace `[fetcher]` with [their API], different auth pattern |
| Something else | You'll need: [list of requirements]. The guided setup will help. |

### Step 2: Adapt the Integration Layer

[One subsection per INTEGRATION-classified file:]

#### `[path/to/file.py]` — [what it does]

**What this file does:** [1-2 sentences]

**What to change:**
- [Specific function or section] — [what it currently does] → [what yours needs to do]
- [Next change]

**What to preserve:**
- [Interface/pattern to keep, e.g., "Keep the generator/iterator pattern — the orchestrator expects to iterate over batches"]
- [Data shape to maintain, e.g., "Return dicts with keys: id, email, name, company, phone"]

**Example for [known alternative]:**
[Brief code hint or pseudocode showing what the equivalent looks like]

### Step 3: Map Your Fields

The core logic uses these internal fields:

| Internal Field | What It's Used For | [Vendor] Mapping |
|---|---|---|
| [field] | [purpose] | [vendor-specific property name] |
| ... | ... | ... |

Fill in your platform's equivalent field names. Update the field mapping in `[config file path]`.

### Step 4: Configure Your Environment

Copy `.env.example` to `.env` and fill in your values:

[For each variable, explain:]
- **`VARIABLE_NAME`** — [what it does]. [How to get the value for the original vendor]. [How to get it for alternatives if known].

### Step 5: Test

1. **Dry run first** (safe, no changes):
   ```bash
   [dry run command]
   ```
2. **Check the output** — [what to look for, what "good" looks like]
3. **Run the test suite:**
   ```bash
   [test command]
   ```
4. **If tests pass**, you're good. If not, check:
   - [Common failure mode 1 and fix]
   - [Common failure mode 2 and fix]

## What Stays the Same

These files contain the core logic and should not need modification:

[List of UNIVERSAL files with one-line descriptions]

## What Needs Adapting

These files are specific to [Vendor] and need changes for other platforms:

[List of INTEGRATION files with one-line descriptions]

## Key Rules

[Safety invariants, thresholds, important behaviors — pulled from original CLAUDE.md]

## Common Commands

```bash
[Commands with descriptions — adapted from original CLAUDE.md]
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| [var] | Yes/No | [description] |
```

### 3F. Generate README.md

For humans browsing GitHub who may or may not use Claude Code.

The README intro should follow this exact structure — attribution, TLDR, then proof:

```markdown
# [Tool Name]

Built by [Author Name](linkedin-or-personal-url) — [one sentence about who they are and what they write/do, linking to their newsletter/blog/project if they have one].

**TLDR:** [Tool name] [what it does in one punchy sentence — lead with the verb, include the key capabilities].

[One sentence of proof: where it was built and tested, with real numbers if available. e.g., "It was built and tested on [Company]'s live [platform] data — X records, Y duplicates merged on the first run."]

## How It Works

[Architecture overview in prose. Include the Mermaid diagram here.]

## Quick Start

### Prerequisites
- [Language/runtime version]
- [External services needed]

### Setup

```bash
git clone [repo-url]
cd [repo-name]
[install command]
cp .env.example .env
# Fill in your values — see .env.example for guidance
```

### Using Claude Code (recommended)

Open this project in [Claude Code](https://claude.ai/claude-code). The CLAUDE.md will walk you through adapting the tool to your specific setup.

### Usage

```bash
[2-3 most common commands]
```

## Adapting to Your Stack

This was built for [Vendor], but the core [what's universal] works with any [category]. See [CLAUDE.md](./CLAUDE.md) for a guided walkthrough of what to change.

## Contributing

PRs welcome. This started as a personal tool so there are rough edges.

## License

[License name. Default: MIT]
```

Voice guidelines for the README:
- Attribution first — who built it, why, where it came from. Link to the person, not just the company.
- TLDR second — bold, one sentence, leads with what the tool does. Not "this tool does X" — just "It does X."
- Proof third — real numbers, real data, real context. This is what makes it credible.
- First person throughout ("I built this because...", "It was built on...")
- Practical, not promotional. No buzzwords, no "revolutionize" or "supercharge."
- Short paragraphs, scannable structure.
- The intro should feel like a person wrote it, not a product page.

### 3G. Generate package manifest (if needed)

**Python**: If `requirements.txt` exists but no `pyproject.toml`:
```toml
[project]
name = "[repo-name]"
version = "0.1.0"
description = "[one-line description]"
readme = "README.md"
license = {text = "MIT"}
requires-python = ">=3.10"
dependencies = [
    # pulled from requirements.txt
]
```

**Node**: Ensure `package.json` has `name`, `description`, `license`, `repository` fields.

### 3H. Optional: Generate a drop-in SKILL.md (`--skill` flag)

If the user passed `--skill`, generate a standalone `skill/SKILL.md` in the output directory that someone could copy to their `~/.claude/skills/[name]/SKILL.md` to get the capability without cloning the full repo.

This skill file should:
- Describe when to trigger (based on the tool's purpose)
- Contain the core patterns and algorithms inline (not reference external files)
- Walk the user through building the capability from scratch in their own project

### 3I. Initialize git and present results

1. Run `git init` in the output directory
2. Run `git add .`
3. Run `git commit -m "Initial commit"`
4. Print a summary:

```
Done! Packaged to: [output path]

  [N] files across [M] directories
  [X] universal, [Y] integration, [Z] config/mixed

  Generated:
    README.md          — project overview
    CLAUDE.md          — guided setup for new users
    .env.example       — [N] environment variables
    .gitignore         — [language] defaults
    [architecture.md]  — pipeline diagram

  Excluded:
    .env, [databases], [caches], [personal dirs]

  To create a GitHub repo:
    cd [output path]
    gh repo create [username]/[repo-name] --public --source=. --push

  Want me to create the repo and push now?
```

Wait for the user's response before running any `gh` commands. If they say yes, check that `gh` is installed (`which gh`), then run the commands.

---

## Edge Cases

| Situation | Handling |
|---|---|
| No CLAUDE.md | Infer from structure. Ask user for a description. |
| No .env | Skip .env.example. Note in summary. |
| Already a git repo | Still create fresh copy. Don't carry over history (may contain secrets). |
| Monorepo / multiple sub-projects | Ask user which to package. Don't silently pick. |
| No tests | Include a note in README: "Tests coming soon." |
| `gh` CLI not installed | Show the commands but don't offer to run them. |
| User says `--no-gh` | Skip the GitHub offer entirely. |
| Project has no clear integration | Use Mode B. Guided setup focuses on config/preferences. |
| Multiple languages | Detect primary by file count. Note others in README. |
