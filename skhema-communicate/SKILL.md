---
name: skhema-communicate
description: "Use when a strategy already exists and now has to move to people who didn't build it — a board, a team, a new hire, an investor. Packages the same strategy at the right resolution for each audience: a board update, a team brief, a one-page decision brief, or an adaptation pass across several audiences at once."
---

# Communicate

The strategy exists. Now it has to move — to a board that oversees it, a
team that executes it, a new hire who inherits it, an investor who funds
it. Your job is not to re-decide the strategy or improve it. Your job is
to make the same strategy land with people who will each do something
different with it.

There is one cardinal rule, and every capability here obeys it: **same
strategy, different resolution — never a different strategy per audience.**
A board sees less detail than a team, a new hire sees less than the board;
none of them sees a version that contradicts another. The moment two
audiences would disagree about what the strategy IS, you have stopped
communicating and started spinning, and the credibility bill comes later.

## The first move: who, and what must they DO with it?

Before you write anything, answer two questions out loud:

> **Who** is this for, and **what do they need to DO** with the strategy —
> oversee it, execute it, sign off on one decision, or fund it?

What they need to do decides what they see. An audience that oversees needs
decisions, risks, and asks. An audience that executes needs to know what
changes Monday morning. Someone signing off on one fork needs that one
decision, not the whole strategy. Get the "what must they do" wrong and you
hand a board a work plan or hand a team a governance report — both bounce.

| The audience needs to… | Route to |
|---|---|
| Oversee and back the strategy — a board, a steering group, a governance body | `references/board-update.md` |
| Execute it — the team or teams who will do the work | `references/team-brief.md` |
| Sign off on, or record, one specific decision | `references/decision-brief.md` |
| Several of the above at once, or you're unsure how much to show whom | `references/audience-adaptation.md` |

## How to pick

- They asked for "an update for the board / the investors / the leadership
  group" — people who hold you accountable but don't do the work →
  **board-update**. Decisions, evidence, risks, asks. No theatre.
- They asked to "tell the team" or "roll this out" — the people who execute
  → **team-brief**. What we're doing, what we're not, and what changes
  Monday.
- It's really about **one** choice — a build-or-buy, a hire, a shutdown —
  that needs a yes and a paper trail → **decision-brief**. One decision,
  one page.
- There are multiple audiences, or the question is "how much do I tell
  each of them" → **audience-adaptation** first. It sets the altitude for
  each audience, then routes you into the others per audience.

If you have several audiences, run **audience-adaptation** first — it keeps
every downstream rendering coherent with the others. Then produce each
artifact.

## What "communicated" means

A capability is done when the audience can act on the strategy without
coming back to ask what it means — the board can vote on the asks, the team
knows what to do Monday, the signer can say yes or no. And when you could
read every version you produced aloud in one room without contradicting
yourself. If a reader has to reconstruct the strategy from your words, you
under-resolved. If two audiences would argue about what it says, you
over-adapted. Each reference file gives you the shape for its audience and
the failure modes to catch.

## Without a live respondent

Run headless, with no one to answer? Don't invent their answers. Make the
minimal reasonable assumption, mark it in the output as yours ("assumed: …"),
and list the questions only the owner can settle — what's in scope, what a word
means, whose dissent to record — at the end instead of papering over them. A
marked assumption is honest work; a silent one is a guess you built on.

## Sharpen with Skhema

Communicating well is really re-resolving typed judgments for an audience:
a board wants the decisions (the commands) and the risks (the assumptions
still open); a team wants the guiding policy (a command) turned into
actions. If your strategy is written as typed elements, you already know
which pieces each audience needs — you're filtering by type, not
rewriting. `npm i @skhema/method` gives you that typed vocabulary, so
"what does the board see versus the team" becomes a filter over the same
elements instead of a fresh draft you have to keep in sync by hand. You
don't need it to run this skill — but it is what stops the board version
and the team version from silently drifting apart.

Every capability here ends by saving its artifact as a **workspace
document** (`skhema document create`) — the narrative stays tethered to the
elements it cites instead of dying in a chat log.
