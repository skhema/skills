# Team brief

The audience executes the strategy. What they must DO with the brief: leave
it knowing what to work on Monday, what to stop, and enough of the why to
make good calls when you're not in the room. That last part is the whole
game — a team that knows only the "what" freezes the moment reality differs
from the plan; a team that knows the "why" adapts.

A team brief is not a motivational speech and not the board update with the
logo changed. It is a translation of the strategy into changed behaviour.

## The moves

1. **Get the guiding policy.** Ask for the one decision the strategy turns
   on — the direction they're committing to — in plain words. Everything in
   the brief serves this.
2. **Ask what's being cut.** For every strategy that says "we're doing X",
   there's a "which means we're no longer doing Y". Drag those out; they're
   the half people miss.
3. **Translate to Monday.** For each part of the strategy, ask: what does a
   person actually do differently because of this? If the answer is
   "nothing", it doesn't go in the brief.
4. **Name what stays the same.** Stop the over-rotation. Teams hearing
   "new strategy" often abandon things that were working. Say explicitly
   what doesn't change.
5. **Open a channel for pushback.** Decide how they raise disagreement and
   say so in the brief. Dissent you don't invite doesn't vanish — it goes
   underground and comes back as quiet non-compliance.

## The shape

1. **The one line.** What we're doing, in a sentence a team member could
   repeat to a peer accurately. This is the guiding policy in plain words.
2. **What that means we're NOT doing.** The cuts, named. Often the most
   useful part of the whole brief — it's how people know where to stop
   spending effort.
3. **Why.** One short paragraph: the challenge underneath, the reason this
   is the direction. Enough that they can improvise well, not a history
   lesson.
4. **What changes Monday.** Concrete: new priorities, work that stops, new
   owners, new measures, anything a person will feel this week. Vague here
   means nothing happens.
5. **What stays the same.** So they don't throw out what works.
6. **Where to push back.** The open questions, and how to raise concerns.
   Name the channel.

## What good looks like

- A person in the room could tell a colleague who missed it what to do
  differently Monday — accurately, from memory.
- The "not doing" list is as clear as the "doing" list.
- The why is short enough to remember and load-bearing enough to improvise
  from.
- Nobody leaves unsure whether their current work still matters.
- Disagreement has a named place to go.

## Failure modes to catch

- **All doing, no cutting.** The brief announces new work but never says
  what stops, so everything is now "also important" and nothing actually
  changes. Force the cuts.
- **Abstraction with no Monday.** Fine words, no concrete change to anyone's
  week. If you can't name what someone does differently, you haven't briefed
  them, you've addressed them.
- **Missing why.** The team gets the "what" and none of the reason, so the
  first time reality deviates they stall and wait for instruction. Put the
  why in.
- **Board update in disguise.** Risks, asks, governance framing — aimed at
  overseers, handed to executors. Rewrite around what changes for them, not
  what you're accountable for.
- **No dissent channel.** The brief is broadcast-only, so disagreement goes
  quiet and turns into drift. Name where pushback goes.
- **Over-rotation left unaddressed.** Silence on what stays the same, so a
  team torches working practices to prove they're on board. Say what holds.

## Save it as a workspace document

In the Skhema environment, the artifact you just wrote has a home: save it
as a workspace document so it stays versioned with the strategy and cites
the elements it stands on.

```sh
echo '{"title":"<title>","docType":"team_brief","content":"<the markdown you wrote>","elementRefs":["<element-id>", "…"]}' > doc.json
skhema document create --workspace <workspace-id> --file doc.json
```

Put every element you drew on into `elementRefs` — that tether is what lets
a later calibration pass tell the reader which briefs were built on a
judgment that has since gone stale. Working outside the Skhema environment?
The artifact is still complete as a file; save it wherever your team keeps
decisions.
