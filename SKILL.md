---
name: trend-signal-scout
description: >-
  Scan and report emerging cultural, linguistic, and product trends ("signals")
  for a target audience or market, sourced primarily from first-party channels
  (Reddit, TikTok, Product Hunt, Google Trends, X) and cross-checked with trend
  media. Produces a structured per-issue signal report that, for each signal,
  explains what it is, why it's spreading, who drives it and where, with a
  lifecycle status and quoted community reactions — plus actionable product /
  go-to-market takeaways and cross-issue evolution tracking. Use whenever the
  user wants to track what's trending or going viral, do trend scouting /
  cultural radar scans, monitor slang/memes/subcultures, find product or market
  opportunities from emerging behavior, build a recurring trend digest, or
  understand a demographic's taste — even if they don't say the word "trend."
  Triggers on phrases like "scan what's popular with...", "trend report", "what
  are young people into", "cultural insights for market X", "going viral",
  "emerging slang/memes".
---

# Trend Signal Scout

Turn raw cultural noise into a disciplined, repeatable **signal report**: a curated set of emerging trends for a target audience, each one explained from scratch (assume the reader knows nothing about that culture), graded by lifecycle stage, backed by real community quotes and clickable first-party links, and framed into concrete product / go-to-market judgment.

This skill is source-tool-agnostic. It tells you *what to produce and how to reason*; it does not assume any particular search engine, browser, or document platform. Use whatever retrieval and output tools you have.

## When this applies

Use it for any "what's trending / catching on" request scoped to a population or market — a generation (Gen Z, Gen Alpha), a country/region, a fandom, a profession, a product category. Typical asks: a one-off trend scan, a recurring digest/newsletter, competitive culture radar for a market you're entering, or opportunity-spotting from emerging behavior.

## Configure the scope first

Before scanning, pin down (ask the user only if unclear — otherwise infer sensible defaults):

- **Audience / market** — who and where (e.g. "US young people", "Japanese Gen Z", "indie game devs").
- **Categories to cover** — default to four: (1) language/slang & memes, (2) behavior & lifestyle, (3) IP / people / consumer products, (4) software / apps / young startups. Adjust to the domain.
- **Issue size** — default **15 signals per issue**. Fewer-but-accurate beats padding (see Self-check).
- **Recurring vs one-off** — if recurring, you'll compare against prior issues and track evolution (see Evolution tracking).
- **Output language & destination** — match the user's language. Output is plain Markdown by default; adapt to whatever document tool the user names.

## Sourcing discipline

**First-party first.** The value of trend scouting is catching *weak* signals early, inside niche communities — not reporting a trend after three mainstream outlets already covered it (by then it's the peak, not the start).

- **Primary sources** (lead with these): Reddit (general: r/GenZ, r/teenagers, r/OutOfTheLoop; plus category-specific subreddits), TikTok trending, Product Hunt, Google Trends, X/Twitter.
- **Secondary / cross-check only**: trend-watch media and business newsletters (e.g. YPulse, The Hustle, Morning Brew) and mainstream-press explainers. Use these to *confirm and date* a signal, not to discover it.
- Treat search snippets as leads, not evidence — open the actual page/thread before quoting it.
- Run exploratory queries in parallel where possible (different categories / subreddits at once) rather than one at a time.

If a primary search tool returns SEO spam or nothing useful after a few tries, pivot tools rather than grinding — the goal is real community artifacts (threads, comments, posts), not ranked link lists.

## Lifecycle status — the core analytical lens

Every signal gets exactly one status marker. This is what turns a list of fads into a judgment tool: the question is always "where is this in its life, and where does it go next?"

| Marker | Meaning |
|-|-|
| 🌱 Sprouting | Just appeared in a small circle, not yet spreading |
| 🔥 Fermenting | Spreading fast, heat rising |
| 📦 Productized | Brands / products / monetization have moved in |
| 🌐 Generalized | Broken out to the mainstream or spawned new meanings |
| 💀 Dying | Heat gone, basically dormant |

Related framing to apply in the writeups:
- **Micro- vs macro-trend.** A micro-trend is a specific meme / item / app with a short life; a macro-trend is the underlying emotion or value shift with a long life. A micro-trend is the surface signal of a macro-trend — always name which one you're looking at and, ideally, what macro-trend it points to.
- **A trend hitting three mainstream outlets is at its peak, not its origin.** Flag over-covered signals as cautionary, not as fresh opportunities.

## Output structure

Produce each issue in this order. Use Markdown headings; do **not** cram signals into a table — each signal is its own subsection so it has room to breathe.

### 1. Top 3 product directions (lead with this)

Open with the 3 strongest, most actionable opportunities drawn from *this issue's* signals. Each one ties a concrete product / go-to-market / overseas-expansion judgment to the signals that support it. This is the "so what" — put it first because it's what a builder or investor actually acts on.

### 2. Issue signal distribution (one line)

A quick count by category (e.g. "language/meme 6 · behavior 4 · IP 2 · app 3") so the reader sees the shape of the issue at a glance.

### 3. The signals, grouped by category

Group under category headings (h3). Each signal is its own subsection (h4 title = the signal name + a plain-language gloss). For every signal, cover all of:

- **What it is** — origin, literal meaning, and how it's actually used. Assume zero prior knowledge of the culture.
- **Micro / macro** — which kind of trend, and the macro-trend behind it if any.
- **Why it's spreading** — the underlying emotion / value driver, not just "it's funny."
- **Age range** — who's actually doing it.
- **Where (platforms)** — the carriers it lives on.
- **Case / scene** — a concrete scene, breakout moment, or signature image that made it visible.
- **Community reactions** — at least one genuinely high-upvoted comment (quoted verbatim in the original language **with a translation into the output language**, with the upvote count noted when available) **plus** one interesting exchange or opposing view. These must be real quotes you actually retrieved, not invented.
- **Status** — one lifecycle marker from the table above.
- **Source** — clickable first-party link(s).

### 4. Issue verdict (sharpen judgment)

Close with one **main throughline** for the issue (the single biggest pattern across signals) plus a few **judgment prompts** — e.g. which signals are traps to avoid, which lifecycle transitions to watch, what the cross-category pattern implies. The point of the whole exercise is building taste and judgment, so make this section earn its place.

See `references/example-issue.md` for a fully worked example signal and verdict in this exact format.

## Evolution tracking (recurring issues)

For a recurring digest, the highest-value move is **tracking the same signals over time**, not piling on new words every issue. Judgment comes from watching a signal move through its lifecycle, not from volume.

- Before writing a new issue, read the prior issue(s).
- For old signals with new developments, prioritize a follow-up: note the status change explicitly (e.g. 🔥→💀) and what drove it.
- A new signal that mirrors or inverts an old one? Link them ("this is the antidote to last issue's X", "same value-driver as Y").
- When placing issues in a running document, newest issue on top (reverse-chronological), under a dated section heading (e.g. "2026-06-21 (Issue N)").

## Self-check before delivering (non-negotiable quality gate)

Run every candidate signal through these three checks. **If any fails, drop the signal** — fewer-but-solid beats more-but-shaky.

1. **Link works & is first-party** — the source link is clickable and points to a real primary artifact.
2. **Quote is a real verbatim community quote** — actual original wording, with upvote count when available; not paraphrased or fabricated.
3. **Not a repeat** — the signal (or this exact angle on it) didn't already appear in a recent issue; if it did, it must be an *evolution* update, not a re-listing.

Hitting the target count (e.g. 15) is good, but accuracy wins: if only 11 survive the gate, ship 11 and say so honestly.

## Anti-patterns

- Don't lead with a fad that's already at peak mainstream coverage as if it's a fresh opportunity — flag it as late instead.
- Don't fabricate quotes, upvote counts, or links. A plausible-sounding invented comment is worse than no comment.
- Don't flatten signals into a single big table — each one needs its own subsection to carry the nuance.
- Don't pad to hit the number. The self-check gate exists precisely to stop this.
- Don't bury the product takeaways at the end — they lead the issue.
