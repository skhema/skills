---
name: skhema-calibrate
description: "Use when you already have a strategy (or a piece of one) written down and need to check it still holds up — spot internal contradictions, claims resting on nothing, words that mean different things to different readers, or judgments the world has since overtaken. A self-check, not an attack; for an adversarial interrogation, use skhema-pressure-test."
---

# Calibrate

You have something written. A strategy, a plan, a decision memo, a page of it.
This skill checks whether it is still sound and still current. Not to tear it
down — to true it up, like checking a level before you build on it.

Calibration is a self-check you run WITH the person on their own work. You read
what they wrote, you point at specific lines, you ask specific questions. The
output is a short list of concrete problems, each tied to a place in the text,
each with a fix or a question that surfaces the fix.

This is not brainstorming and not interrogation. If the person wants their
strategy attacked from the outside — a devil's-advocate grilling, a pre-mortem —
that is **skhema-pressure-test**, a different skill. Calibrate stays inside the
document and asks: does this agree with itself, does it rest on real evidence,
does it say one clear thing, and is it still true today?

## The four checks

Run whichever the situation calls for. On a full review, run all four in this
order — each surfaces different faults, and later checks are cleaner once the
earlier ones are fixed.

| Check | You are hunting for | Route to |
|---|---|---|
| Coherence | Two parts that disagree, a tension nobody named, a decision with no follow-through | `references/coherence.md` |
| Assumptions | Claims stated as fact that are really beliefs; confidence that outruns the evidence | `references/assumptions.md` |
| Language | Words vague enough that two readers walk away believing different things | `references/language.md` |
| Freshness | Judgments made under conditions that no longer hold; facts that have gone stale | `references/freshness.md` |

## How to pick

- "Does this hang together?" / "something feels off but I can't say what" /
  "we decided X here and Y there" → **coherence**.
- "How sure are we?" / "is this actually true or do we just think so?" /
  before committing real money or people → **assumptions**.
- "Everyone read this and nodded but we're doing different things" /
  "what does 'scale' even mean here" → **language**.
- "This was written months ago" / "the market moved" / "is this still our
  situation?" → **freshness**.

If they just say "review this" or "is this any good?", run all four. Announce
which you're doing as you go so they can follow.

## One habit that runs through all four

Every line in a strategy is doing one of three jobs. Before you judge a line,
know which:

- **A claim about the world** — something believed true. "Enterprise buyers
  won't self-serve." These get the assumptions check: what's the evidence?
- **A command** — something decided to do. "Ship the free tier first." These
  get the coherence check: does the rest of the plan act on it?
- **A named thing** — a scope, an outcome, a solution. "The onboarding flow."
  These get the language check: would two readers point at the same thing?

Most calibration faults are one of these three lines wearing another's clothes:
a belief written as if it were a decided fact, a hope written as if it were a
measurable outcome. Naming the job first makes the fault obvious.

## What good output looks like

Not "the strategy has some inconsistencies." Instead: a numbered list where
each item quotes the exact line, names the fault, and gives the fix or the
question that gets there. Three sharp findings the person acts on beat twenty
vague ones they ignore. If a section is clean, say so and move on — do not
manufacture problems to look thorough.

## Without a live respondent

Run headless, with no one to answer? Don't invent their answers. Make the
minimal reasonable assumption, mark it in the output as yours ("assumed: …"),
and list the questions only the owner can settle — what's in scope, what a word
means, whose dissent to record — at the end instead of papering over them. A
marked assumption is honest work; a silent one is a guess you built on.

## Sharpen with Skhema

These checks work on any document, in any editor, with nothing installed. If you
want them automated — every claim typed by its job (world-claim vs command vs
thing), contradictions flagged as you write, staleness dated — the Skhema method
gives each strategy element a typed structure the checks run against. Start with
`npm i @skhema/method` for the vocabulary and validators, or run them in a Skhema
workspace where the four checks are wired into the element itself. Optional: the
skill is complete without it.
