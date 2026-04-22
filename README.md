# cc-package

Built by [Andy Toizer](https://www.linkedin.com/in/andy-toizer/) — Head of Growth at [Freckle](https://freckle.io) and author of the [AgentOperator newsletter](https://agentoperator.substack.com/), where I write about building real things with Claude Code agents instead of talking about the future tense of "AI at work."

**TLDR:** `/package` is a Claude Code skill that turns a working project into a clean, public-ready GitHub repo — it classifies every file as universal vs. integration, strips secrets, generates a guided `CLAUDE.md` that walks new users through adapting the tool to their own stack, and initializes the repo ready to push.

Built while shipping my own AgentOperator projects as public repos (like [agentoperator-outbound-engine](https://github.com/Andytoizer/agentoperator-outbound-engine)) and getting tired of doing the same rename/strip/README-rewrite dance by hand every time.

## What You Get

Run `/package` in any project and Claude will:

1. **Scan** — read your `CLAUDE.md`, directory tree, `.env`, and manifests to understand what the tool does.
2. **Classify** — label every source file as `UNIVERSAL`, `INTEGRATION`, `CONFIG`, or `MIXED`, then show you the table.
3. **Propose** — a vendor-agnostic description, adaptation axes, exclusions (e.g., personal `outreach/` or `branding/` dirs), and output location — all in one review block you can confirm or edit.
4. **Generate** — a sibling directory with:
   - `README.md` in your voice (attribution → TLDR → proof)
   - `CLAUDE.md` as a guided setup wizard for new users, including a Mermaid architecture diagram
   - `.env.example` with categorized placeholders
   - `.gitignore` tuned to the detected language
   - Source files copied clean, with `INTEGRATION`-tagged files carrying a header comment explaining what to change and what to preserve
5. **Init + offer to push** — `git init`, initial commit, and (with your go-ahead) `gh repo create --public --push`.

The core value: the output `CLAUDE.md` isn't static documentation — it's a wizard. Someone clones your repo, opens it in Claude Code, and gets walked through swapping your CRM/API/vendor for theirs.

## How It Works

```mermaid
flowchart LR
    A["Scan project<br/><em>read CLAUDE.md, tree, .env</em>"] --> B["Classify files<br/><em>universal / integration / config / mixed</em>"]
    B --> C["Propose review block<br/><em>description, axes, exclusions</em>"]
    C --> D{"User confirms?"}
    D -->|Edits| C
    D -->|OK| E["Generate sibling repo<br/><em>README, CLAUDE.md, .env.example, .gitignore</em>"]
    E --> F["Scan for residual secrets<br/><em>sk-, pat-, xoxb-, Bearer</em>"]
    F --> G["git init + commit"]
    G --> H{"gh repo create?"}
    H -->|Yes| I["Public GitHub repo"]
    H -->|No| J["Local only"]
```

## Installation

### As a Claude Code plugin (recommended)

```
/plugin install github.com/Andytoizer/cc-package
```

That registers the `/package` slash command in Claude Code. Restart Claude Code if the command doesn't show up immediately.

### Manual install (no plugin support)

```bash
git clone https://github.com/Andytoizer/cc-package.git
mkdir -p ~/.claude/skills/package
cp cc-package/skills/package/SKILL.md ~/.claude/skills/package/SKILL.md
```

Then `/package` will be available in any Claude Code session.

## Usage

In any project you want to open-source, run:

```
/package
```

Optional arguments:

```
/package --name my-repo-name
/package --license mit|apache-2.0|gpl-3.0
/package --skill   # also emit a drop-in SKILL.md users can copy standalone
```

The skill walks you through the rest. It never pushes anything without your explicit go-ahead.

## Philosophy

- **Classification beats boilerplate.** A good guided setup names exactly which files to change. Generic "fork and adapt" READMEs don't help.
- **The CLAUDE.md is the product.** The README gets someone interested; the CLAUDE.md is what makes them successful at adapting it.
- **Secrets never leave.** `.env` is replaced by `.env.example`. Every copied file is regex-scanned for leaked tokens before commit.
- **Your voice, not a template.** The generated README leads with attribution and proof — not buzzwords.

## Contributing

PRs welcome. The skill itself is a single `SKILL.md` — easy to fork, easy to tune to your own style.

## License

MIT
