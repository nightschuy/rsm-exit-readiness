# Exit Readiness Assessment — Concept

A five-question interactive assessment built as a **bottom-of-funnel campaign asset**:
the visitor self-qualifies, gets a real diagnostic read on their business, and the gap
between their score and a market-ready one becomes the reason to talk to an advisor.

> ⚠️ **Disclaimer** — Independent concept / internal demonstration. **Not affiliated with,
> authorized by, or endorsed by RSM US LLP or RSM International.** All trademarks belong to
> their respective owners. Styling reproduces publicly visible rsmus.com design tokens for
> evaluation purposes; the logo is a CSS approximation, not the official asset. The scoring
> model is illustrative and is not accounting, tax, valuation, or investment advice.

## Live demo

`https://nightschuy.github.io/rsm-exit-readiness/`

Click **Pitch mode** (top right) for the built-in speaker notes — funnel positioning,
scoring model, lead routing, brand-fidelity notes, and the AEM mapping. The page
pitches itself in the meeting.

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

Single static `index.html`. No build step, no dependencies, no framework.

### Brand fidelity

Design tokens were read from the live rsmus.com stylesheet rather than approximated:

| Token | Value | Source |
|-------|-------|--------|
| Primary green | `#3f9c35` | `.cmp-button._green primary` |
| Hover green | `#2b6c25` | `--primary-hover-green` |
| Headline band | `#009cd9` | hero h1 background |
| Primary blue | `#007eb4` | `--primary-blue` |
| Gray ramp | `#515356` / `#63666a` / `#888b8d` | `--primary-*-grey` |
| Navy | `#27455c` | hero panel |

Matched from the live site:

- **`border-radius: 0`** on every component
- **Headings at weight 300**, no negative tracking — the rsmus.com h1/h2 treatment
- **Blue headline band** over the navy hero — the signature hero move
- **Buttons** at 18px/400 with `14px 30px 13px` padding
- **High Contrast toggle** in a blue utility bar — rsmus.com ships one instead of a dark theme, so this does too (preference persists per browser)

Two substitutions, both disclosed in the page footer:

- **Prelo** is licensed and self-hosted on rsmus.com, so this uses **Barlow** at the same 300/500/700 weights. Swap `--font-sans` and it is on-brand for real.
- The **logo is a CSS approximation**, not the official asset.

Two colors are derived rather than lifted: `--rsm-orange-dark` and `--rsm-pink-dark` are darkened variants of the brand secondaries, used only where white text sits on them and the source values would fail contrast.

### Campaign integration

The assessment routes into two campaigns rather than a generic contact form.
The **weakest dimension** decides the route — that is the gap the visitor just
disclosed. Audience only breaks the tie when nothing scores badly.

| Weakest dimension | Routes to |
|---|---|
| Structure and Tax | Protect Returns Across the Lifecycle |
| Financial Quality | Driving Preference / Conviction Advantage |
| Transition Timeline | Driving Preference / Conviction Advantage |
| Management Depth | Driving Preference / Value Velocity |
| Revenue Durability | Driving Preference / Value Velocity |

Pre-close confidence questions pull toward Conviction Advantage; post-close
operating questions pull toward Value Velocity; anything structural or
after-tax pulls toward the tax campaign. Audience (PE fund / portfolio company /
corporate acquirer / founder-operator) is captured on the intro as segmentation
and never touches the score.

Every analytics event carries `audience`, `campaign` and `offering`, so
completions attribute to a campaign instead of one undifferentiated pool.

> **All campaign copy in this build is placeholder.** The structure was inferred
> from the campaign names alone — none of it is approved positioning, and it is
> tagged in yellow on the page so nobody mistakes it for real messaging.
> Campaign leads supply the actual audience framing, proof points and CTA
> language by editing the single `CAMPAIGNS` object at the top of the script;
> set `SHOW_PLACEHOLDER_FLAGS = false` to drop the tags. The routing matrix
> lives in `DIMENSION_ROUTING` — one object, deliberately easy to argue about
> and change.

### AEM mapping

Class names follow the Core Components convention already in use on rsmus.com —
`cmp-globalheader`, `cmp-hero`, `cmp-button`, `cmp-card`, `cmp-cta`, `cmp-footer` —
so this reads as a component composition rather than a one-off page.

- Hero, CTA and footer map to existing components
- The assessment is the one new component: a multifield of questions, each with options, points, and two rich-text findings fields
- Tier thresholds and tier copy are authorable, not hard-coded
- Scoring is client-side, so the page can be cached at the edge

### Other

- Keyboard operable (1–4 to answer, arrows to move, Backspace to go back)
- Screen-reader labelled radiogroup; honours `prefers-reduced-motion`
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
