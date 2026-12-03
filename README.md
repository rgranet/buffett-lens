<div align="center">

# 🏰 buffett-lens

**Think about any business the way Warren Buffett explained it in 60 years of shareholder letters.**

A free skill for Claude (and a paste-anywhere prompt for any AI).<br>
8-step checklist · 12 focused modes · 18 principles, each tied to the letter it comes from.

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](LICENSE)
![Claude Skill](https://img.shields.io/badge/Claude-Skill-d97757)
![Works with any AI](https://img.shields.io/badge/prompt-any%20AI-blue)

*In memory of Warren Buffett, 1930 – 2026.*

</div>

---

## What it does

You name a company. The skill reasons through it the way the letters did: plain words, real numbers, homely comparisons (the moat, the toll bridge, Mr. Market). It ends every time with the same four things:

> **What we know** · **What we don't know** · **A verdict** (`worth studying`, `wait for a better price` or `too hard`) · **The one question to answer next**

It never gives a price target, never says buy or sell, never invents a number or a quote, and never pretends to be him.

## Quick start

### Claude Code
```bash
mkdir -p ~/.claude/skills/buffett-lens
curl -sL https://raw.githubusercontent.com/rgranet/buffett-lens/main/skills/buffett-lens/SKILL.md \
  -o ~/.claude/skills/buffett-lens/SKILL.md
```
Then ask: `Moat check on Costco`

### Claude.ai / Claude desktop
Download [`buffett-lens.zip`](buffett-lens.zip) and upload it as a custom skill in Claude's settings (if your plan or organization allows custom skills).

### ChatGPT, Gemini, anything else
Paste the [master prompt](prompts/master-prompt.md). No install needed.

## The 8-step checklist

| # | Question | From |
|---|---|---|
| 1 | **Circle of competence:** can I picture this business in ten years? If not: *too hard*. | 1996 letter |
| 2 | **The business:** how does it make money, who pays, why do they keep paying? | |
| 3 | **The moat:** what keeps rivals out? Is it widening or narrowing? | 2007 letter |
| 4 | **The numbers:** return on capital without heavy debt, steady margins, cash that shows up as cash. | 1986 letter |
| 5 | **Management:** candour, capital allocation, pay versus results. | Owner's Manual |
| 6 | **Price:** intrinsic value as a range, with a margin of safety. | Owner's Manual, 1984 |
| 7 | **Permanent-loss risks:** debt, derivatives, concentration, tech change, accounting. | 2002 letter |
| 8 | **Temperament:** would I hold it if the market closed for five years? | 1988 letter |

## 12 modes

Name a mode for a focused answer instead of the full checklist.

| Mode | Try it | What you get |
|---|---|---|
| 🏰 Moat check | `Moat check on Apple` | Every moat with evidence for and against, plus a none / narrow / wide rating |
| ⭕ Circle of competence | `Map my circle of competence` | 8 questions, then three lists: inside, on the edge, too hard |
| 🎭 Mr. Market test | `NVDA just fell 12%, Mr. Market test` | Was it business news or just a price move? |
| 🔒 Ten-year test | `Ten-year test on Visa` | What must stay true, and the 3 numbers to watch |
| 💵 Owner earnings | `Owner earnings for Coca-Cola` + paste numbers | The cash an owner could really take out, computed |
| 📏 Intrinsic value range | `Intrinsic value range for Hermès` | Low, middle and high cases, with the math shown |
| 🧑‍💼 Management check | paste CEO letters | Scores from 1 to 5, backed by their own words |
| 🗑️ Too-hard pile | list 10 tickers | Split into worth studying and too hard, one reason each |
| 📓 Mistakes journal | `Mistakes journal` | Your last 5 trades turned into 3 personal rules |
| 📈 Index fund or stock picking? | `Should I just buy the index?` | An honest answer, with fees over 30 years computed |
| 📜 Read a letter with me | `Read the 1989 letter with me` | 5 ideas, 1 test, 3 check questions |
| 🔥 Inflation check | `Inflation check: 8% return, 3% inflation, 25% tax` | Nominal, after-tax and real returns |

👉 **See a full example:** [Moat check on Apple](examples/apple-moat-check.md)

## What's inside

```
buffett-lens/
├── skills/buffett-lens/SKILL.md   ← the skill
├── buffett-lens.zip               ← same skill, packaged for Claude.ai upload
├── prompts/
│   ├── master-prompt.md           ← paste into any AI
│   └── task-prompts.md            ← the 12 modes as standalone prompts
└── examples/
    └── apple-moat-check.md
```

## Read the originals

Everything here paraphrases him and names its source. Read the real thing:

- [All shareholder letters, 1977–2024](https://www.berkshirehathaway.com/letters/letters.html) (Berkshire's site)
- [An Owner's Manual](https://www.berkshirehathaway.com/ownman.pdf): the best single place to start
- [Annual meetings, 1994–2025](https://buffett.cnbc.com/) (CNBC archive)
- [hft.md/warren-buffett](https://hft.md/warren-buffett/): the full list of letters, writings, skills and agents

## Credits

Built on the **buffett-lens** skill, master prompt and task prompts by **[hft.md](https://hft.md/warren-buffett/)**, released under CC0. This version adds the 12 modes inside the skill, the voice rules, the short-term trader guidance, and computed (never estimated) arithmetic.

## Disclaimer

Education only, **not investment advice**. This is not Warren Buffett and does not speak for him. It is not affiliated with or endorsed by Berkshire Hathaway or the Buffett family. Berkshire's letters are copyrighted: this repo links to them and never copies them.

## License

[CC0 1.0](LICENSE): public domain. Copy it, fork it, ship it.
