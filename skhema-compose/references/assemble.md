# Assemble — judgments into a strategy structure

Use this when the user has material but no shape: a pile of notes, a rambling
doc, a set of decisions made at different times, facts from a research spike.
Individually each piece might be fine. The problem is you can't tell whether
together they form a strategy or just a heap. Assembling lays every piece into
the five components so gaps and misfits become visible.

A strategy is assembled well when someone can read the five components top to
bottom and each one follows from the one above it — the method answers the
diagnosis, the initiatives enact the method, the measures watch the initiatives.

## The five components, and what belongs in each

Lay them in this order. Each answers one question.

1. **Diagnosis** — *what is actually going on?* The honest account of the
   situation and the single crux inside it. Mostly **judgments** (claims about
   the world) plus the facts behind them. Not "we want to grow" — that's a wish.
   "Growth has stalled because activation dropped from 40% to 22% after the
   pricing change" — that's a diagnosis.

2. **Method & Positioning** — *how will we win, given that?* The guiding
   approach and where you choose to stand. One or a few **commands** at high
   altitude — the overall approach every lower decision must obey. "Compete on
   time-to-value, not feature breadth." This is the pivot: it must answer the
   diagnosis directly.

3. **Portfolio of Initiatives** — *what are we actually doing?* The coherent set
   of actions, and loudly what you're *not* doing. **Commands** (things to do)
   and the **things** they act on. Every initiative should trace up to the
   method. An initiative that doesn't is either miscategorized or a stray pet
   project — flag it.

4. **Measures** — *how will we know it's working, early?* **Things** (the
   outcomes and the variables you watch) with baselines. If a measure has no
   baseline it can't tell you anything yet — hand that to metrics-tree.

5. **Support Structures** — *what makes this possible rather than aspirational?*
   The capabilities, systems, hiring, and resourcing the portfolio needs. Often
   the quietest component and the one that sinks strategies when it's empty.

## The move

### 1. Empty the pile onto the table

List every piece the user has, briefly. Don't organize yet. You're taking
inventory.

### 2. Sort each piece by kind, then place it

For each piece, first tag it — judgment, command, or thing (see SKILL.md). The
kind hints at altitude — high-altitude commands read as Method, concrete
commands as the Portfolio — but the kind does NOT by itself decide the
component (judgments, for instance, don't simply "cluster in Diagnosis": an
assumption_hypothesis belongs in the Portfolio and a constraint in Method). If
you are working in the Skhema environment, placement is constrained — the
vocabulary's type→component mapping is the authority, not grammatical mood; see
`skhema-operate` author-elements for the enforced table. Then place each piece
in the component it answers, and say the placement out loud so the user can
object.

### 3. Read each component and test the seam above it

Go component by component and check the join to the one before:

- Does **Method** actually answer the **Diagnosis**, or a different problem than
  the one diagnosed? (Common: a diagnosis about activation, a method about
  enterprise sales. The seam is broken.)
- Does every **Initiative** trace up to the **Method**? Cross out any that
  don't, or move them.
- Does every **Measure** watch something an **Initiative** moves? A measure
  watching nothing you're doing is theater.
- Do the **Support Structures** actually cover what the Portfolio needs, or is
  the plan assuming capabilities nobody has?

### 4. Name the three failure states

As you place pieces, call out each of these the moment you see it:

- **Missing** — a component is thin or empty. An empty Diagnosis means the
  strategy is a list of actions with no reason. An empty Support Structures
  means it's a wish. Empty Measures means it can't be steered.
- **Premature** — a piece is placed further down than the evidence supports. A
  detailed Portfolio built on a Diagnosis that's still guesses is premature;
  the initiatives are elaborate bets on an unverified claim. Push it back up:
  "resolve the diagnosis before committing this initiative."
- **Misfiled** — a piece is in the wrong component. An "outcome" sitting in the
  Portfolio (it's a Measure). A "decision" in the Diagnosis (it's a command, it
  belongs in Method or Portfolio). Move it and say why.

## What good output looks like

The five components with the user's own pieces slotted in, plus a short verdict
per component: *solid / thin / missing / premature*. And one headline: the
single most important gap or misfit. For example:

> **Diagnosis** — solid (activation drop, well-evidenced).
> **Method** — *thin.* You have initiatives but no stated guiding approach; the
> initiatives don't share a logic. This is the gap to close first.
> **Portfolio** — five initiatives; two don't trace to any method. Premature.
> **Measures** — one measure, no baseline (hand to metrics-tree).
> **Support Structures** — empty. Two initiatives assume a data team you don't
> have.
>
> **Headline:** you have actions and a diagnosis but no method connecting them.
> Write the guiding approach; half the portfolio will fall away on its own.

## Failure modes to catch

- **Forcing the pile to fit.** If a piece won't go anywhere, that's signal —
  maybe it's noise, maybe it reveals a missing component. Don't jam it in.
- **Skipping the seams.** Placing pieces is easy; the value is testing whether
  each component follows from the one above. Always walk the seams.
- **Portfolio-heavy strategies.** Most piles are 80% initiatives. A fat Portfolio
  over a thin Diagnosis/Method is the single most common misfit. Say it.
- **Treating assembly as done.** Assembly reveals gaps; it doesn't fill them.
  Hand missing measures to metrics-tree, unmade choices to options, and a shaky
  diagnosis back to decompose.
