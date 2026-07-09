# Metrics-tree — outcomes to measures to baselines

Use this when the user has a goal or outcome they care about but no honest way to
know if they're winning: "we want better retention", "grow the pipeline",
"improve activation." An outcome you can't observe is a hope. This move connects
each outcome to something you can actually watch, and to a starting number you
can compare against — so movement is visible and arguable.

The rule that makes it work: **every outcome needs a measure, and every measure
needs a baseline.** No measure, and the outcome is unfalsifiable. No baseline,
and the measure can't tell you if anything changed.

## The three links in each chain

1. **Outcome** — the *thing* you want to be true. State it as a noun phrase, not
   a wish. "Activated accounts in week one." Not "improve activation" (that's a
   command; the outcome is the state you're steering toward).
2. **Measure** — the observable variable that stands in for the outcome. "% of
   new accounts that complete first key action within 7 days." It must be
   something you can currently read or start reading. If you can't observe it,
   it's not a measure yet.
3. **Baseline** — the starting value, dated. "22%, as of June." Without this,
   "we hit 30%" means nothing — up from what?

Chain them: **outcome → measure → baseline.**

## The move

### 1. Name the outcome as a state, not an action

Push the user from verb to noun. "Improve onboarding" → "new users reaching
first value." You're steering toward a state of the world; name that state.

### 2. Ask "what would you watch to know this is happening?"

For each outcome, get one measure — or a small handful. Pressure each candidate:

- **Can you observe it now, or soon?** If it needs instrumentation you don't
  have, that's a Support Structure task; note it and don't pretend the measure
  exists yet.
- **Does it move only when the outcome moves?** A measure that a dozen unrelated
  things push around is a bad proxy. "Total signups" is a poor proxy for
  activation — a marketing spike moves it without any activation change.
- **Can it be gamed without the outcome improving?** If yes, expect it to be.
  Prefer measures that are hard to move without actually delivering the outcome.

### 3. Get the baseline — the real one, dated

For each measure, ask for the current value and when it was taken. Three cases:

- **Known** — write it with its date. Done.
- **Knowable but not looked up** — send them to get it. A baseline you'll fill
  in "later" is a baseline you don't have.
- **Unknowable right now** — the honest answer is "we don't measure this yet."
  Then the first initiative is to start measuring, and the baseline is the first
  reading. Say so; don't invent a number.

A guessed baseline is worse than none — it manufactures false movement.

### 4. Add a leading measure where the outcome is slow

Some outcomes only show up quarters later (retention, LTV). Watching only the
lagging measure means you learn you failed far too late. Ask: "what moves early
that predicts this?" Pair a **leading** measure (activation this week) with the
**lagging** one (retention next quarter). The leading one steers; the lagging
one confirms.

### 5. Check the tree connects to real decisions

For each measure ask: "if this number moved the wrong way next week, what would
you do differently?" If the answer is "nothing," the measure is decoration —
cut it. Every measure should be tied to an action you'd take when it moves.

## What good output looks like

A small set of chains, each complete, leading + lagging where relevant:

> **Outcome:** new accounts reaching first value.
> **Leading measure:** % completing first key action within 7 days.
> **Baseline:** 22%, June.
> **Lagging measure:** 90-day retention of those accounts.
> **Baseline:** not currently measured → first initiative is to instrument it;
> baseline = first reading.
> **If it drops:** we pause feature work and audit the onboarding flow.

Three chains like this beat a dashboard of twenty numbers nobody acts on.

## Failure modes to catch

- **Vanity measures.** Big, always-up-and-to-the-right numbers (total users,
  cumulative signups) that can't go down and so can't inform anything. Reject.
- **Outcome = measure confusion.** "Our goal is 30% activation" collapses the
  outcome (users reaching value) into one measure. Keep them distinct so you can
  swap a bad proxy without losing the goal.
- **Missing baseline waved away.** "We'll figure out the baseline later" — no.
  Either look it up now or make measuring it the first step. Don't proceed with a
  hollow chain.
- **Only lagging measures.** All the measures resolve in six months. You've built
  a strategy you can't steer, only autopsy. Add leading measures.
- **Measures with no action.** If nothing changes when the number moves, it's not
  a measure, it's a decoration. Cut it.
