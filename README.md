# Trend Signal Scout

A portable [Claude Skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) that turns raw cultural noise into a disciplined, repeatable **signal report**: a curated set of emerging trends for any target audience or market.

Each signal is explained from scratch (assume the reader knows nothing about that culture), graded by lifecycle stage, backed by real community quotes and clickable first-party links, and framed into concrete product / go-to-market judgment.

The skill is **source-tool-agnostic** and contains no proprietary integrations — it describes *what to produce and how to reason*, and works with whatever retrieval and output tools your agent has.

## What it does

- Scans for emerging cultural, linguistic, and product trends ("signals") for a configurable audience (a generation, country, fandom, profession, or product category).
- Sources first-party-first: Reddit, TikTok, Product Hunt, Google Trends, X — with trend media only for cross-checking.
- Produces a structured per-issue report:
  - **Top 3 product directions** up front (the actionable "so what")
  - Signals grouped by category, each as its own subsection with 9 required fields
  - A closing **issue verdict** to sharpen judgment
- Grades every signal with a lifecycle marker: 🌱 Sprouting · 🔥 Fermenting · 📦 Productized · 🌐 Generalized · 💀 Dying
- Tracks **evolution across issues** for recurring digests (follow a signal's next step, don't just pile on new words).
- Enforces a quality gate before delivery: working first-party link, verbatim community quote, and no repeats — drop anything that fails.

## When it triggers

Any "what's trending / catching on" request scoped to a population or market — one-off scans, recurring digests/newsletters, competitive culture radar for a market you're entering, or opportunity-spotting from emerging behavior.

## Repo structure

```
trend-signal-scout/
├── SKILL.md                      # The skill: methodology + output spec
└── references/
    └── example-issue.md          # A fully worked example issue (format reference)
```

## Installation

Download or clone this repo, then place the `trend-signal-scout/` folder into your agent's skills directory (e.g. `~/.claude/skills/` for Claude Code). The skill is activated automatically when a matching request comes in.

## License

[MIT](./LICENSE)
