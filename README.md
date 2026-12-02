# Micro-Interaction Language

[![skills.sh](https://skills.sh/b/ananmouaz/micro-interaction-language)](https://skills.sh/ananmouaz/micro-interaction-language)

An agent skill for Claude Code, Codex, GitHub Copilot, Cursor and Gemini CLI that gives your app **one** micro-interaction language: every screen presses, loads, validates, confirms, succeeds and fails the same way.

Polished apps like Revolut, Wise and Monzo don't use more animation than others. They use about ten patterns, each with one fixed timing, curve and haptic, repeated on every page. This skill brings that discipline to your app.

## What it does

1. **Inspects your app**: platform, product category, tone, existing design system and every animation, loader, toast and haptic call.
2. **Asks how you want to decide**:
   - **Suggest one for me**: picks a motion personality from what it found and explains why.
   - **Ask me my preferences**: about 6 quick questions (personality, intensity, haptics, celebrations, platforms, an app you admire).
3. **Writes the language** into your repo:
   - `MOTION_LANGUAGE.md`: principles, tokens, the 10 patterns adapted to your screens, a "when the user does X, use pattern Y" table, governance and a review checklist.
   - Token files for your stack (SwiftUI, Compose, React Native, Flutter, CSS) with reduced-motion support.
   - `MOTION_AUDIT.md`: every place the current code breaks the language, ranked by visibility.
4. **Offers next steps**: shared components, migrating your main flow, a lint rule that blocks one-off durations.

## The four personalities

| Personality | Fits | Feels like |
|---|---|---|
| **Precise** | Fintech, B2B, enterprise, regulated | Revolut, Wise, Monzo, Linear |
| **Calm** | Health, wellbeing, productivity | Headspace, Things, Apple Health |
| **Friendly** | Marketplaces, delivery, travel, social | Airbnb, Shop, Slack |
| **Expressive** | Games, kids, learning, streaks | Duolingo, Snapchat |

Each has a full token set (durations, curves, springs, press scale, stagger, loader and toast timing, error shake, haptic map) plus Subtle / Balanced / Rich intensity modifiers. See [`personalities.md`](skills/micro-interaction-language/references/personalities.md).

## The 10 patterns

Press · Toggle with consequence · Async button · Skeleton then content · Number change · Inline validation · Toast with Undo · Confirm sheet · Success moment · Status tracker. See [`patterns.md`](skills/micro-interaction-language/references/patterns.md).

Open [`examples/precise-fintech-playbook.html`](skills/micro-interaction-language/examples/precise-fintech-playbook.html) in a browser for an interactive playbook of the Precise personality, with live demos of every pattern.

## Install

### Any agent: one command (recommended)

```bash
npx skills add ananmouaz/micro-interaction-language
```

The [skills CLI](https://skills.sh) detects which coding agents you use and installs the skill for each. Add `-g` to install for all your projects instead of the current one, or `-a <agent>` to pick agents (for example `-a codex -a cursor`).

### Claude Code

```
/plugin marketplace add ananmouaz/micro-interaction-language
/plugin install micro-interaction-language@micro-interaction-language
```

Or copy the folder manually:

```bash
git clone https://github.com/ananmouaz/micro-interaction-language.git
cp -r micro-interaction-language/skills/micro-interaction-language ~/.claude/skills/
```

### OpenAI Codex

```bash
npx skills add ananmouaz/micro-interaction-language -a codex
```

Manual: copy `skills/micro-interaction-language` into `.agents/skills/` in your project, or `~/.codex/skills/` for every project.

### GitHub Copilot (agent mode, Copilot CLI)

```bash
npx skills add ananmouaz/micro-interaction-language -a github-copilot
```

Manual: copy `skills/micro-interaction-language` into `.agents/skills/` or `.github/skills/` in your project, or `~/.copilot/skills/` for every project.

### Cursor

```bash
npx skills add ananmouaz/micro-interaction-language -a cursor
```

Manual: copy `skills/micro-interaction-language` into `.agents/skills/` or `.cursor/skills/` in your project, or `~/.cursor/skills/` for every project.

### Gemini CLI

```bash
npx skills add ananmouaz/micro-interaction-language -a gemini-cli
```

Manual: copy `skills/micro-interaction-language` into `.agents/skills/` or `.gemini/skills/` in your project, or `~/.gemini/skills/` for every project.

### Any other AI

The skill is plain Markdown. In a tool without skill support, attach or paste `SKILL.md` and the files in `references/` and say "follow SKILL.md for this app". Chat-only tools (no file access) can still write `MOTION_LANGUAGE.md`, but can't scan your code or write token files.

> Skill folder locations change between tool releases. If a manual path doesn't work, check your tool's docs or use `npx skills add`, which tracks the current paths.

## Use

In your app's repo, ask your coding agent something like:

- "Define a micro-interaction language for this app"
- "Make our animations consistent across all screens"
- "Make the app feel enterprise, like Revolut"
- "Audit our motion and haptics"

## Research

Patterns come from studying iOS screens and flows on [Mobbin](https://mobbin.com) (Revolut, Wise, Monzo, Starling, Cash App, Slack, X, Reddit, Wealthfront, TikTok, Shop, Swiggy, Google). Screens show states, not timings, so token values are a recommended standard aligned with Apple's Human Interface Guidelines and Material 3 motion guidance. App names describe a feel; no brand assets are included. Notes and links: [`research.md`](skills/micro-interaction-language/references/research.md).

## Structure

```
.claude-plugin/            plugin + marketplace manifests
skills/micro-interaction-language/
  SKILL.md                 the workflow Claude follows
  references/              personalities, patterns, research, platform code, audit guide
  templates/               MOTION_LANGUAGE.md template
  examples/                interactive HTML playbook (Precise personality)
```

## Contributing

Issues and pull requests are welcome: new personalities, platform snippets, or research examples from other app categories.

## License

MIT
