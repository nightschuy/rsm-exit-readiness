# Exit Readiness Assessment — Concept

A five-question interactive assessment built as a **bottom-of-funnel campaign asset**:
the visitor self-qualifies, gets a real diagnostic read on their business, and the gap
between their score and a market-ready one becomes the reason to talk to an advisor.

> ⚠️ **Disclaimer** — Independent concept / internal demonstration. **Not affiliated with,
> authorized by, or endorsed by RSM US LLP or RSM International.** All trademarks belong to
> their respective owners. The scoring model is illustrative and is not accounting, tax,
> valuation, or investment advice.

## Live demo

`https://nightschuy.github.io/rsm-exit-readiness/`

Click **Pitch mode** (top right) for the built-in speaker notes — funnel positioning,
scoring model, lead routing, and tracking plan. The page pitches itself in the meeting.

## The mechanic

| Step | What happens |
|------|--------------|
| 1 | Five questions, one per screen, auto-advancing |
| 2 | Score reveals **immediately and free** — animated dial, tier, per-dimension bars |
| 3 | Email gate unlocks the question-by-question report |
| 4 | Tier-specific CTA into the sales conversation |

**Why the score is not gated:** gating the number kills completion. Gating the
*explanation* does not — by the time the score appears the visitor is invested and now
has a specific question only the report answers.

## Scoring model

Five dimensions, 0–4 points each, 20 total. Each maps to a distinct service line, so the
score doubles as a routing signal.

| Dimension | Question |
|-----------|----------|
| Financial Quality | How are your financial statements prepared? |
| Management Depth | What happens if you are unavailable for 90 days? |
| Revenue Durability | Share of revenue from your top three customers |
| Structure and Tax | Have you modeled after-tax proceeds? |
| Transition Timeline | Where are you in the process? |

| Score | Tier |
|-------|------|
| 17–20 | Market-Ready |
| 12–16 | Positioned, With Gaps |
| 7–11 | Foundational Work Required |
| 0–6 | Early Stage |

### Lead routing

Score alone is not the signal — **score crossed with timeline** is. The lowest scores with
the soonest timelines are the best conversations, not the worst; a form alone would never
surface that pairing.

## Tracking

Events push to `window.dataLayer` for GA4 (open the console to watch them fire):

`assessment_start` · `assessment_question` · `assessment_complete` ·
`assessment_abandon` · `generate_lead` · `assessment_cta` · `assessment_restart`

Question-level events give a per-question drop-off curve, so weak wording gets found
rather than guessed at.

## Tech

Single static `index.html`. No build step, no dependencies, no framework. Inter via
Google Fonts; everything else is inline.

- Brand tokens are four CSS variables at the top of the file — swap them and the page re-skins
- Keyboard operable (1–4 to answer, arrows to move, Backspace to go back)
- Screen-reader labelled radiogroup; honours `prefers-reduced-motion`
- Light and dark themes
- `?embed=1` strips the page chrome for an iframe drop-in

## Run locally

```bash
python3 -m http.server 4447
```

## Not production-ready

Deliberately. Before this ships:

- The form does not submit — needs a marketing automation endpoint and consent/privacy handling
- CTAs are inert — need real scheduler and CRM destinations
- Benchmark thresholds are illustrative and need practice-team sign-off
- Copy needs compliance and risk-management review
