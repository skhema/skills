# Options — compare alternatives as typed judgments

Use this when the user is stuck between paths: "should we build or buy?", "A or
B or C?", "do we go upmarket or double down where we are?" The trap is that
options get argued in prose — a paragraph for each, each written to sound good,
none comparable. This move forces every option through the *same* criteria, so
the comparison is real and the trade-offs are explicit instead of buried in
adjectives.

An option set is compared well when a reader can see, for each option, how it
scores on every criterion, what it costs you, and what evidence backs the score —
and could disagree with a specific cell rather than a vibe.

## Why prose comparisons lie

Written as paragraphs, each option gets described on the dimensions where it
happens to look good and stays quiet on the rest. Option A's paragraph talks
speed; Option B's talks robustness; they never meet on the same axis. The
decision then goes to whoever wrote the most persuasive paragraph. Typing the
comparison — same criteria for all, evidence per cell — kills that.

## The move

### 1. State each option as one committable sentence

Each option is a **command** — a course of action you could actually choose.
"Build our own billing system." "Buy Stripe Billing and integrate it." Make each
one a single sentence the user would commit to, not a theme. If an "option" is
vague ("improve billing somehow"), it's not an option yet — it's a goal; send it
to decompose.

### 2. Fix the criteria BEFORE looking at the options

This is the discipline that makes the whole thing honest. Agree the criteria
first, with the options out of view, so nobody tunes the criteria to favor a
pre-chosen winner. Good criteria are:

- **Decision-relevant** — something that would actually change the choice.
- **Comparable across all options** — every option can be scored on it.
- **Few** — four to six. More than that and you're hiding the real drivers in
  noise.

Typical: cost, time-to-value, reversibility, risk, fit with the strategy,
capability required.

### 3. Score every option on every criterion — same scale, evidence per cell

Build the grid: options as rows, criteria as columns. For each cell, give a score
(a number, or high/med/low) AND the evidence or reasoning behind it. A score with
no evidence is a guess typed as a judgment — mark it explicitly as an assumption
so its weight is visible. Fill every cell; a blank cell is usually the option's
weakness hiding.

### 4. Name the trade-off on each option out loud

Every option buys something and pays for it somewhere. State both:
"Build gives us full control and costs two quarters of engineering we'd take from
the roadmap." "Buy ships next month and locks us to their pricing and limits."
The point of options is not to find a free lunch; it's to choose which price you
prefer to pay. If an option looks strictly best on every criterion, you've
either found the obvious answer or your criteria are missing the dimension where
it's weak — check the latter first.

### 5. Separate reversible from one-way choices

Flag whether each option is easy to undo or hard. A cheap, reversible option
that scores second-best is often the right first move — you learn, then choose
again. A one-way door demands more evidence before you walk through it. Weight
the scores by this: on a reversible choice, bias toward acting and learning; on
an irreversible one, bias toward resolving the load-bearing judgments first.

### 6. Surface the load-bearing judgment under the choice

Most option decisions actually hinge on one uncertain judgment about the world.
"Build vs buy" often reduces to "will our needs outgrow the vendor's product?"
Name that judgment. Sometimes resolving it decides the whole thing and the grid
becomes unnecessary — that's a great outcome. Hand it to decompose if it needs
breaking down.

## What good output looks like

A grid, then a recommendation with its trade-off named:

| Criterion | A: Build | B: Buy | C: Partner |
|---|---|---|---|
| Time to value | 2 qtrs *(eng estimate)* | 3 wks *(vendor docs)* | 6 wks *(assumption)* |
| Cost | High *(2 eng, 2 qtrs)* | Med *(usage fee)* | Low upfront |
| Reversibility | Low — sunk build | High — swap vendor | Med |
| Strategy fit | High | Med | Low — off-mission |

> **Recommendation:** B. It's reversible and ships this quarter, buying us the
> learning to decide whether A is ever worth it. **Trade-off accepted:** vendor
> pricing risk and a feature ceiling we may hit in a year.
> **Load-bearing judgment:** will our billing needs outgrow the vendor within 18
> months? If yes, revisit; if no, B stands. Currently a guess — worth resolving.

## Failure modes to catch

- **Criteria tuned to the winner.** If the criteria appeared *after* someone
  fell for an option, they're rigged. Set criteria first, options hidden.
- **Uneven scoring.** Option A judged on best case, Option B on worst. Use one
  standard for all — same scale, same rigor per cell.
- **Straw options.** Two real contenders and one obviously bad option added to
  make a favorite look inevitable. Every listed option should be one someone
  could honestly defend.
- **Scores with no evidence.** A full grid of confident numbers, none backed by
  anything, is prose in a table. Mark unbacked cells as assumptions.
- **Ignoring reversibility.** Scoring a one-way, bet-the-company choice the same
  way as a cheap experiment. Always flag which doors swing both ways.
