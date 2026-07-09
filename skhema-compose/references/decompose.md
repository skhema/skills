# Decompose — big question into discrete judgments

Use this when the user has a strategic question too big to reason about in one
sitting: "what do we do about the platform shift?", "how do we fix retention?",
"should we move upmarket?" The goal is not to answer it. The goal is to break it
into the smaller judgments it secretly depends on, so each can be decided on its
own and in the right order.

A question is decomposed well when every piece is something a person could argue
is true or false, or decide yes or no, without first answering another piece.

## The move

Work through this WITH the user. Don't hand them a finished tree — build it in
front of them, one question at a time.

### 1. Restate the question as a single sentence

Make them commit to one sentence. If they can't, that's the first finding: the
"question" is two or three questions wearing a trench coat. Split it and pick
one to decompose now.

### 2. Ask "what would have to be true or decided for this to have an answer?"

This is the whole engine. For the top question, ask it once and collect every
piece the user surfaces. Push for pieces, not prose. Bad: "we need to understand
the market better." Good: "will incumbents cut price when we enter?" — that's a
judgment someone can hold a position on.

Keep asking until pieces stop being decidable and start being restatements of
the top question. Then stop.

### 3. Sort each piece into its kind

For every piece, tag it out loud:

- **Judgment** (a claim about the world) — "churn is driven by onboarding, not
  price." Right or wrong; carries evidence.
- **Command** (a decision to act) — "we will not build a mobile app this year."
  Followed or not; carries consequences.
- **Thing** (a named object) — "the activation metric", "the SMB segment."

If a piece won't sort cleanly, it's usually two pieces fused. "We should target
enterprise because they don't churn" is a command ("target enterprise") welded
to a judgment ("enterprise don't churn"). Split it. The judgment can be wrong
while the command still stands, or vice versa — that's exactly why they must be
separate.

### 4. Draw the dependencies

For each piece, ask: "does deciding this depend on any other piece first?" Draw
the arrows. You are looking for three shapes:

- **Roots** — pieces that depend on nothing. These get decided first. Often
  they're judgments about the world (facts to check, assumptions to test).
- **Chains** — B can't be decided until A is. Sequence the work along these.
- **Independent** — pieces with no arrows between them can be worked in
  parallel, possibly by different people.

The dependency shape IS the plan of attack. A judgment everything else hangs on
("do enterprise buyers actually churn less?") is the one to resolve first,
because being wrong about it collapses everything downstream.

### 5. Mark confidence and the load-bearing pieces

For each judgment, ask the user how sure they are and what it rests on. Flag the
ones that are (a) load-bearing — lots of arrows point out of them — and (b)
low-confidence. That intersection is where the strategy is most fragile. Say so
plainly: "your whole plan assumes X, and you told me you're guessing about X.
Resolve X before anything else."

## What good output looks like

A short, dependency-ordered list. For example, decomposing "should we move
upmarket to enterprise?":

- **Judgment, root, low confidence:** enterprise buyers churn less than SMB.
  *(load-bearing — three other pieces depend on it; resolve first)*
- **Judgment, root:** our current product clears enterprise security review.
- **Judgment, depends on the two above:** we can reach enterprise buyers without
  a field sales team.
- **Command, depends on all judgments above:** shift the next two quarters of
  roadmap to enterprise readiness.
- **Thing:** "enterprise-ready" — needs its own definition before the command
  above means anything.

Notice the last line: decomposition often surfaces a *thing* that nobody has
defined, and the strategy can't proceed until it's named. Surfacing that is a
win, not a loose end.

## Failure modes to catch

- **Boiling the ocean.** If you've generated 30 pieces, you decomposed the
  universe, not the question. Prune to the pieces that actually gate a decision.
- **Fake pieces.** "We need more data" is not a judgment or a command. Ask: data
  about *what*, to decide *what*? until it becomes a real piece or disappears.
- **Restatement loops.** If a "smaller" piece is just the big question reworded,
  you've hit the bottom. Stop decomposing that branch.
- **Solutions in disguise.** Users smuggle in the answer they already want as if
  it were a neutral piece. Name it: "that's a command you've pre-decided — is it
  actually settled, or are we deciding it here?"
- **All commands, no judgments.** A decomposition that's all "we will…" with no
  underlying claims about the world is a wish list. Every command should trace
  back to a judgment that justifies it.
