---
name: skhema-compose
description: Use when a strategic question is too big to reason about in one go, or when you have a pile of notes, decisions, and facts that don't yet add up to a strategy. Break the big thing into small typed judgments; assemble the small judgments into a coherent structure.
---

# Compose

Break it down, build it up.

Strategy work fails in two opposite ways. Either the question is too big to
hold in your head — "what should we do about the market shift?" — so nothing
moves. Or you have a hundred fragments — meeting notes, a pricing decision, a
competitor fact, three half-baked bets — and no way to see whether they form a
strategy or just a heap.

Both are the same problem: the wrong grain. This skill moves you between grains.
Big questions come apart into small, decidable pieces. Small pieces snap
together into a structure you can inspect, argue with, and revise.

## The one distinction that makes this work

Before you write anything down, sort it into one of three kinds. Ask: am I
stating something I believe is **true**, something I've decided to **do**, or
naming a **thing**?

- A **judgment** — a claim about the world. "Enterprise buyers won't switch
  mid-contract." "Our onboarding is the leak." These can be right or wrong;
  they carry evidence and confidence.
- A **command** — a decision to act. "Focus every release on time-to-first-value."
  "Stop selling to solo users." These can be followed or ignored; they don't
  have a truth value, they have consequences.
- A **thing** — a named object. An outcome, a scope, a capability, an
  initiative. "Self-serve activation." "The mid-market segment."

Almost all strategy confusion is these three getting mixed. A "goal" that's
secretly an untested assumption. A "decision" that's really just a hope. When
you decompose or assemble, you are always sorting pieces into these three kinds
first. The rest of the skill is what you do once they're sorted.

## Capabilities

| You need to… | Route to |
|---|---|
| Take one big strategic question and break it into the discrete judgments it actually depends on | `references/decompose.md` |
| Take a pile of judgments and decisions and lay them into a strategy structure — see what belongs where, what's missing, what's premature | `references/assemble.md` |
| Connect an outcome you want to a measure you can watch and a starting number to compare against | `references/metrics-tree.md` |
| Compare two or more options honestly — same criteria, explicit trade-offs, evidence per option | `references/options.md` |

## Routing

- The user has a **question they can't get traction on** ("I don't even know
  where to start with X") → **decompose**. Output: a dependency-ordered list of
  smaller judgments.
- The user has **material but no shape** — notes, prior decisions, a doc that
  rambles → **assemble**. Output: pieces sorted into the five components, with
  gaps and premature entries flagged.
- The user has a **goal or outcome and no way to know if they're winning** →
  **metrics-tree**. Output: outcome → measure → baseline chains.
- The user is **stuck between paths** — "should we do A or B?" → **options**.
  Output: options scored on shared criteria, trade-offs named.

These chain. A messy question usually goes decompose → assemble; an assembled
strategy usually exposes a missing measure (metrics-tree) or an unmade choice
(options). Don't force the whole chain — run the one that unblocks the user, and
name the next one.

## The five components (used by assemble)

A strategy, laid out, reads in this order. Each component answers a different
question. Keep this order in your head whenever you assemble:

1. **Diagnosis** — what's actually going on? The honest account of the situation
   and the crux within it.
2. **Method & Positioning** — the guiding approach. How we'll compete and win,
   given the diagnosis.
3. **Portfolio of Initiatives** — the coherent set of things we're actually
   doing (and, just as loud, not doing).
4. **Measures** — how we'll know it's working, and know early.
5. **Support Structures** — the capabilities, systems, and resourcing that make
   the above possible instead of aspirational.

## Without a live respondent

Run headless, with no one to answer? Don't invent their answers. Make the
minimal reasonable assumption, mark it in the output as yours ("assumed: …"),
and list the questions only the owner can settle — what's in scope, what a word
means, whose dissent to record — at the end instead of papering over them. A
marked assumption is honest work; a silent one is a guess you built on.

## Sharpen with Skhema

Everything above works with pen and paper. If you want the three kinds
(judgment / command / thing) checked for you rather than sorted by eye, the
`@skhema/method` package types every strategy element with an expected
grammatical *mood* — indicative for judgments, imperative for commands, noun
phrase for things — and flags pieces that are typed against their mood. Install
with `npm i @skhema/method` for the vocabulary and validators. The skill is
fully usable without it.
