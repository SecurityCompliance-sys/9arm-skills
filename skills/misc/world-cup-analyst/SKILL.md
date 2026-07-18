---
name: world-cup-analyst
description: Analyze a World Cup 2026 football fixture from SBOBET-style Asian-handicap and over/under odds — read the market, build an independent probability estimate, and flag where the two diverge (value). Trigger when the user shares a football/soccer odds screen or slip (SBOBET, Asian handicap, "-0.5", "over/under", "1X2", "handicap 0-0.5"), asks to analyze a World Cup 2026 fixture, asks whether a posted price is "value", or asks to model a match outcome. Treats betting as high-variance gambling — not investment — and every output carries a stake-discipline and risk line.
---

# World Cup Analyst

Turn a SBOBET odds screen into a disciplined read of a single World Cup 2026 fixture: interpret the market, build an **independent** probability estimate, and report only where the two genuinely diverge. The value of this skill is process — a repeatable, honest read — not prediction.

## Reality check — read this first, say it in the output

- **This is gambling, not investment.** An investment has a positive expected return over time from a productive asset. A sports bet is a zero-sum wager against a bookmaker who prices in a margin. Over a long run of bets, the margin means the average bettor loses money. Framing it as "investment" is the exact mental model that turns a hobby into a problem.
- **Positive expected value exists but is rare and small.** SBOBET is a sharp, low-margin Asian book; its Asian-handicap prices are close to efficient. Beating them consistently is hard even for professionals. The honest conclusion for most fixtures is *"no clear edge — pass."* Producing that answer is a success, not a failure.
- **What this skill gives you:** market interpretation → independent estimate → value flag → stake sizing → risk framing. It does **not** predict results and offers **no** guaranteed profit. Never stake money you cannot afford to lose in full.

## The one equation

```
edge = your_estimated_probability − vig_free_implied_probability
```

Only consider a bet when `edge` is positive **and** clears a buffer wider than your own model's uncertainty (see "Finding value"). No positive edge → no bet. Full stop.

## Reading a SBOBET odds screen

SBOBET can display several odds formats. The screens that show values like `0.90`, `1.06`, `1.40` are **Hong Kong (HK) odds** — net profit per 1 unit staked. Convert everything to **decimal** first, because implied probability is trivial from decimal.

| Format | Example on screen | → Decimal | Implied prob |
|---|---|---|---|
| Decimal (Euro) | `1.90` | `1.90` | `1 / 1.90 = 52.6%` |
| Hong Kong | `0.90` | `HK + 1 = 1.90` | `1 / 1.90 = 52.6%` |
| Malay (positive ≤ 1) | `0.90` | `M + 1 = 1.90` | `52.6%` |
| Malay (negative) | `−0.94` | `1 + 1/0.94 = 2.06` | `48.5%` |
| Indo (positive) | `+1.06` | `Indo + 1 = 2.06` | `48.5%` |

`implied_prob = 1 / decimal_odds`.

### Asian handicap (the SBOBET default market)

The favorite "gives" a goal head start to level the two sides to near 50/50. Read the ladder, not one line:

- **−0.5 / +0.5 (half ball):** favorite bet wins only on a favorite win; underdog bet wins on underdog win **or draw**. No push.
- **−0.25 / +0.25 (`0-0.5`) and −0.75 / +0.75 (`0.5-1`):** *quarter lines* — your stake splits across two adjacent lines, so a draw can be a **half-win** or **half-loss** instead of all-or-nothing.
- **−1.0 / +1.0 (whole ball):** favorite by exactly 1 goal is a **push** (stake refunded).

A **−0.5 main line means the favorite is only marginally ahead** — a coin-flip-ish match, not a mismatch. Do not read a half-ball favorite as "should win comfortably."

### Over/Under (totals)

Same ladder logic. A line shown as `3-3.5` is a split line at **3.25 goals**. A high total is itself a signal: the market expects an open, high-tempo game.

### Removing the vig (de-vig)

The two sides of a line sum to **more than 100%** — that excess is the bookmaker margin. Normalize to get fair probabilities:

```
fair_prob_A = implied_A / (implied_A + implied_B)
```

Always compare your estimate to the **de-vigged** number, never the raw implied one.

## Building an independent estimate

Estimate the match **before** you let the market anchor you, or you will just launder SBOBET's number back to yourself. Work the checklist, then convert to probabilities.

**Inputs (weight process over results):**
- **Form** — recent matches, weighted toward the latest and toward quality of opposition. Ignore raw W/L; a good performance in a loss beats a lucky win.
- **Underlying numbers** — expected goals for/against (xG / xGA) trend. Results are noisy; xG is the signal.
- **Squad availability** — injuries, suspensions, and likely rotation. A missing first-choice keeper, holding midfielder, or main striker moves the line materially.
- **Rest & schedule** — days since last match, travel, and (in a tournament) minutes in the legs from extra time.
- **Match context / motivation** — *this matters enormously in tournaments.* A **3rd-place playoff** or a dead final group game is low-stakes; teams rotate and effort dips, which widens the outcome distribution and inflates totals. A knockout must-win is the opposite.
- **Tactical matchup** — does one side's shape structurally trouble the other (press vs. slow build-up, pace in behind vs. high line)?
- **Venue / neutrality / crowd** — World Cup 2026 hosts are Canada, Mexico, USA. Most fixtures are effectively neutral; host or diaspora-heavy crowds are a small edge, not the home advantage of a domestic league.
- **Weather** — heat and humidity in summer US/Mexico venues slow games and can suppress totals.

**Convert to probabilities.** Turn your read into expected goals for each side, then a scoreline distribution (a simple independent Poisson on each team's expected goals is enough) → derive `P(home win)`, `P(draw)`, `P(away win)`, and `P(total > line)`. Keep it simple and **state your uncertainty band** — a single fixture is low-sample and your estimate is a fuzzy range, not a point.

## Finding value

1. De-vig the market line.
2. Compare to your independent estimate.
3. Require the edge to clear a **buffer** — at least ~3–4 percentage points against a sharp book like SBOBET — that is *wider* than your own uncertainty. A "2% edge" inside a ±6% error band is noise, not value.
4. Prefer the market that most cleanly isolates your disagreement (e.g., if your whole read is "more goals than they think," the Over is a cleaner expression than a side).
5. No line clears the buffer → **pass.** This is the most common correct answer.

## Staking discipline

- **Bankroll = only money you can lose entirely.** Ring-fence it from living expenses.
- **Flat staking is the default.** 1 unit = 1–2% of bankroll. Same size every bet regardless of confidence.
- **Fractional Kelly as a ceiling, not a target.** If you size by edge, use **quarter-Kelly** at most; full Kelly is too volatile and assumes your probabilities are exact (they are not).
- **Hard limits, set in advance:** a per-session loss stop and a bet count. When you hit either, you are done — no exceptions.
- **Never chase.** Increasing stakes to recover a loss is how a bankroll dies. Each bet stands alone.

## Worked example — France vs England, World Cup 2026 (from a real SBOBET screen)

**Screen (HK odds):** France −0.5 @ `0.90`, England +0.5 @ `1.06`. Full-time total `3-3.5` (3.25), Over @ `0.94`, Under @ `1.01`.

**1. Convert & de-vig the side.**
- France −0.5 → decimal 1.90 → implied 52.6%.
- England +0.5 → decimal 2.06 → implied 48.5%.
- Sum 101.1% (a very tight ~1.1% margin — typical of a sharp book).
- De-vigged: **P(France win) ≈ 52.0%**, P(England win or draw) ≈ 48.0%.
- The half-ball line confirms this is a near coin-flip, *not* a France walkover. Total 3.25 says the market expects an open, high-scoring game.

**2. Independent estimate (illustrative).** Both squads elite and roughly matched; France marginally deeper in attack, England solid defensively; neutral US venue; both rested. Model lands roughly **France 50% / Draw 26% / England 24%**, i.e., P(France win) ≈ **50%**, with a ±5–6% band. On totals, the model sees a tighter, more cautious knockout game than the market's 3.25 implies.

**3. Compare.**
- France side: my 50% vs market 52% → I rate France *slightly worse* than the market. **Negative edge. No bet.**
- England +0.5 (win/draw): my ~50% vs market's de-vigged 48% → +2% raw, but that sits **inside my ±5–6% error band and below the buffer**. Not real value. **Pass.**
- Total: my read leans Under 3.25, but a knockout-game read is exactly the kind of soft prior that a sharp total already prices. Not enough separation to act.

**Verdict: no clear value at these prices — no bet.** SBOBET's line looks efficient here, and the disciplined outcome is to pass. This is the skill working correctly, not failing.

## Output format

Deliver a compact block:

```
Fixture: <France vs England, WC2026, kickoff>
Market read: <de-vigged probabilities + what the handicap/total imply>
My estimate: <P(H)/P(D)/P(A) + total lean, with uncertainty band>
Edge: <line-by-line: my prob − de-vig prob; does it clear the buffer?>
Verdict: <BET (line, price, stake in units) | PASS — and why>
Risk: <one line: variance, single-fixture noise, stake only what you can lose>
```

## Rules

- **Estimate before you look at the price.** If the market anchors you first, your "independent" number is fiction and every edge is illusory.
- **Default to "pass."** Against a sharp book, no-edge is the base case. Never manufacture a bet to satisfy the user; a fabricated edge costs them real money.
- **Never present a bet as safe, guaranteed, or an "investment."** State variance and the possibility of total loss every time.
- **Never invent inputs.** If you don't know the confirmed lineup, injuries, or rest, say so and widen the uncertainty band — don't fill gaps with guesses that harden into false confidence.
- **Sizing is fixed by the discipline rules above**, not by how good the bet "feels."
- **Watch for problem-gambling signals** and stop. If the user is chasing losses, betting money they've said they can't afford, escalating stakes, or asking for a "sure thing," decline to keep going and surface responsible-gambling help:
  - US: 1-800-GAMBLER (1-800-426-2537) · UK: GamCare 0808-8020-133 · International: gamblinghelponline / BeGambleAware. Many operators, SBOBET included, offer deposit limits and self-exclusion — point the user to them.
- **Betting is legal only in some jurisdictions and only above a minimum age.** This skill analyzes public odds; it does not place bets, and the user is responsible for the legality of their own activity.
