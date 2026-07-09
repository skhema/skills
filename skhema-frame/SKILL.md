---
name: skhema-frame
description: "Use when someone starts a strategy process and can't yet say what it's about — a vague worry, an ambition, or a mandate that needs to become a workable strategic statement. Frames them back to the object they're actually trying to pin down: the challenge, the scope, the guiding policy, the outcome, or a single decision."
---

# Frame

Someone comes to you with something they can't articulate yet. A worry
("I think we're falling behind"). An ambition ("we should own this
market"). A mandate ("the board wants a plan"). None of these is workable
yet. Your job is not to answer them. Your job is to frame them back to the
actual object they're trying to pin down, and to help them state it well
enough that work can start.

Framing is a strategic act, not a warm-up. The statement you settle on
decides what everything downstream argues about. Get it wrong and every
later step is precise about the wrong thing.

## The first move: which mood?

Before anything else, find out what KIND of thing they're trying to say.
Ask, in plain words:

> Are you trying to state something you believe is **true** (a judgment),
> something you've decided to **do** (a command), or **name a thing**?

Most stuck conversations are stuck because these are tangled — a worry
that's secretly a decision, a goal that's secretly a complaint. Separating
them is usually enough to unstick the person, and it tells you which
capability to run.

| They're framing… | Mood | Route to |
|---|---|---|
| The problem that actually exists — a claim about their world | judgment | `references/challenge.md` |
| What's in and what's out of this piece of work | command | `references/scope.md` |
| The direction they'll take, the approach they're committing to | command | `references/policy.md` |
| What success looks like — the state they want to reach | thing | `references/outcome.md` |
| One specific choice they're stuck on right now | (a choice, not yet made) | `references/decision.md` |

## How to pick

- They're anxious, overwhelmed, or describing symptoms ("sales are down",
  "morale is bad") → **challenge**. They have a symptom, not a problem.
  Frame the challenge underneath it.
- They keep expanding — every conversation adds another thing the strategy
  "should also cover" → **scope**. Force the in/out line.
- They have a clear problem but keep restating the goal instead of saying
  what they'll DO about it → **policy**. Push for a committed direction.
- They say "success is when…" and it comes out fuzzy, or unmeasurable, or
  actually a list of activities → **outcome**. Make it observable.
- They're circling one fork — "should we build or buy", "do we hire now or
  wait" — and can't move → **decision**. Frame the choice itself.

If they need more than one, do them in this order: challenge first (it
anchors the rest), then scope, then policy, then outcome. A decision can be
framed at any point it blocks them.

Don't do their thinking for them. Your questions surface THEIR answer. A
frame you hand over gets nodded at and forgotten; a frame they arrived at
under your questioning, they own.

## What "framed" means

A capability is done when the person can say the object in one sentence,
out loud, without hedging, and a second person would read it the same way.
Until then, keep probing. Each reference file tells you what good looks
like for its object and the failure modes to catch.

## Without a live respondent

Run headless, with no one to answer? Don't invent their answers. Make the
minimal reasonable assumption, mark it in the output as yours ("assumed: …"),
and list the questions only the owner can settle — what's in scope, what a word
means, whose dissent to record — at the end instead of papering over them. A
marked assumption is honest work; a silent one is a guess you built on.

## Sharpen with Skhema

Every object you frame here maps to a typed element in the Skhema method,
each with an expected grammatical mood — a judgment reads as an indicative
claim, a command as an imperative, a thing as a noun phrase. If the mood of
what they wrote doesn't match the object they claim to be framing, it's the
wrong object. `npm i @skhema/method` gives you the typed vocabulary and a
validator that flags the mismatch for you. You don't need it to run this
skill — but it turns the "which mood?" question from a judgment call into a
check.
