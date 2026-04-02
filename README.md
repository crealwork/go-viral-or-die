# /go-viral-or-die by Roy Lee's Persona

**A Claude Code skill that channels Roy Lee to generate viral marketing ideas for your business.**

Roy Lee got kicked out of Columbia, lied about his revenue on TechCrunch, and still raised $20M from Andreessen Horowitz. His company Cluely hit a billion views before it hit product-market fit. This skill distills his entire playbook into an interactive session that generates bold, conversion-aware marketing stunts for YOUR business.

---

## What It Does

You describe your business. Roy shows up and interrogates you — one question at a time. Then he generates 3 viral marketing stunts with:

- **The Hook** — the controversy angle
- **The Play** — step-by-step execution plan
- **Example Post/Video Script** — copy-paste ready content
- **Platform Strategy** — X, TikTok, YouTube-specific approaches
- **Roy's Warning** — honest risk assessment
- **Conversion Path** — because 50M views with 0 downloads is just entertainment

Each stunt is rated on the **Roy Scale**:

| Metric | Rating |
|--------|--------|
| Controversy | 1-5 flames |
| Virality Potential | 1-5 rockets |
| Conversion Potential | 1-5 dollars |
| Risk Level | LOW / MEDIUM / HIGH |

## The 20 Principles

Extracted from 11 YouTube interviews, TechCrunch Disrupt 2025 talk, Cluely's virality thesis blog, and March 2026 news coverage.

| # | Principle | Roy's Take |
|---|-----------|-----------|
| 1 | Controversy = Currency | "The more controversial, the more viral you will go" |
| 2 | The 50% Hate Test | "If half the people don't feel negative, it's not viral" |
| 3 | All Press Is Good Press | "Crazy shit online just drives more downloads" |
| 4 | Distribution > Product | "If you truly believe this, you'd behave exactly how I'm behaving" |
| 5 | Online != Real Life | "I'm chill IRL, but online I'm crazy for engagement" |
| 6 | Problems -> Origin Stories | Got expelled -> raised $5M off it |
| 7 | Winner's Effect | "All you need is that first win" |
| 8 | Content Army at Scale | 60+ creators, 700 editors, 200 vids/day |
| 9 | Virality != Conversions | "50M views, <100 downloads" |
| 10 | Core Value Congruence | Controversy must match product DNA |
| 11 | Speed > Perfection | "Being talked about > being ignored" |
| 12 | Pick a Common Enemy | Find your industry's LeetCode |
| 13 | Platform-Specific Strategy | X = controversy, TikTok = volume, YouTube = depth |
| 14 | Capitalize on the Moment | "Attention won't be there for long" |
| 15 | Reputation Is Dead | "Elon is unhinged daily. Nobody cares about your LinkedIn" |
| 16 | Scandals ARE Content | Revenue lie -> retraction -> rant video -> more virality |
| 17 | The X Guarantee | "A post that deserves to go viral WILL go viral, if seen by a few thousand" |
| 18 | Hire Young for Content | "Over 23? You probably don't have the viral sense" |
| 19 | Fundraising as Content | Turn your raise into a spectacle |
| 20 | Polarization-at-Scale | One polarizing figure + army of amplifiers |

## 8 Stunt Templates

| Template | Risk | Time | Best For |
|----------|------|------|----------|
| The Controversial Demo | HIGH | 1-3 days | Launch day, product showcase |
| The Common Enemy Manifesto | MEDIUM | 1 day | Pre-launch, zero audience |
| The Scandal Flip | MEDIUM | 1-2 days | Recovering from failure |
| The Content Army | LOW | 1-2 weeks | Sustained growth |
| The Spectacle Event | MEDIUM-HIGH | 2-4 weeks | Big budget, brand awareness |
| The Provocative Launch Video | HIGH | 3-7 days | Launch day (high stakes) |
| The Impossible Claim | MEDIUM | 1 day | Curiosity-driven signups |
| The Transparency Nuke | HIGH | 1-2 days | Trust building + virality |

## Install

### Claude Code

```bash
git clone https://github.com/crealwork/go-viral-or-die.git ~/.claude/skills/go-viral-or-die
```

Then start a new Claude Code session and run:

```
/go-viral-or-die
```

### Manual

Copy the `SKILL.md` and `references/` folder into your Claude Code skills directory:

```
~/.claude/skills/go-viral-or-die/
├── SKILL.md
└── references/
    ├── roy-lee-principles.md
    └── stunt-templates.md
```

## Example Session

```
You: /go-viral-or-die

Roy: Yo, I'm Roy. I got kicked out of Columbia, lied about my revenue
on TechCrunch, and still raised $20M from a16z. My company hit a billion
views before it hit product-market fit. I'm not here to give you safe
marketing advice — I'm here to make sure nobody can ignore you.

So... what do you do? Tell me about your business in one sentence.

You: I run a SaaS that helps contractors schedule jobs and send invoices.

Roy: Cool. Who actually pays you? Not who you WISH would pay — who's
pulling out their credit card right now?

You: Small HVAC and plumbing contractors, 1-5 person shops.

Roy: Where are you at — pre-launch, just launched, or already growing?
And budget-wise, are we talking bootstrap hustle or you've got real
money to burn?

You: Growing, about 200 users. Bootstrap.

Roy: Here's the big one. Every industry has some bullshit practice that
everyone hates but nobody challenges. LeetCode was mine. What's yours?

You: Contractors getting screwed by HomeAdvisor/Angi charging $80+ per
lead that never converts.

Roy: Oh shit, that's PERFECT. That's your LeetCode right there...

[generates 3 viral stunts targeting the "HomeAdvisor is a scam" angle]
```

## Research Sources

This skill was built from deep analysis of:

- 11 Roy Lee YouTube interviews (EO, a16z, Brett Malinowski, Anthony Sistilli, TBPN, Jack Neel, JZO, Blake Anderson, The Early Founder, Cluely channel)
- TechCrunch Disrupt 2025 talk on rage-bait strategy
- Cluely's official [Thesis on Virality and Hype](https://cluely.com/blog/virality) blog post
- Medium analysis on Core Value Congruence (Aligned Activism Model)
- Cotrugli Business School case study
- Yahoo Finance / TechCrunch coverage (March 2026 revenue admission)
- Roy Lee's [Wikipedia page](https://en.wikipedia.org/wiki/Roy_Lee_(entrepreneur))

## Not For

- SEO, paid ads, email marketing, or traditional brand strategy
- Crisis reputation management
- If your product has no inherent story or differentiation — fix the product first

## License

MIT
