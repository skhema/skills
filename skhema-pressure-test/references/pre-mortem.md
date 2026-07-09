# Pre-Mortem — assume it already failed, then make the strategy carry the causes

Most people ask "what could go wrong?" and get polite, vague answers. The
pre-mortem cheats that instinct: you don't ask *if* it fails, you declare that
it *has*, and work backwards from the wreckage. Then — the part people skip —
you convert every failure cause into something the strategy visibly carries: a
named assumption or a named risk with a tripwire. A failure cause you can name
but don't write down is a failure cause you'll walk straight into.

## The moves

### 1. Set the scene — it failed, no hedging

Put them eighteen months in the future. The strategy is a clear, acknowledged
failure. Not "might struggle" — it *failed*, and everyone knows it. Make them
sit in it before they start explaining it away.

"It's eighteen months from now. This strategy failed. Not partially — it's the
thing people point to as the mistake. You're in the room where that's obvious to
everyone. Don't tell me it might not happen. It happened. Now tell me the story
of how."

The certainty is the trick. "What could go wrong" invites optimism and
defensiveness. "It failed, why?" gives people permission to say the thing they
were quietly worried about.

### 2. Narrate backwards to a decision made today

Get the top failure story, then walk the causal chain back. Keep asking "and
what caused *that*?" until you land on a decision or assumption that exists
*today*. The whole value is connecting the future wreck to a present choice they
can still change.

"So it failed because enterprise buyers never showed up. And why not? Because
sales couldn't sell upmarket. And why couldn't they? Because you assumed — today
— that your current team could learn enterprise selling, and you never tested
it. There. That's a decision you're making right now."

### 3. Run it from each adversary

Don't stop at one obituary. The same strategy fails different ways depending on
who kills it. Walk the pre-mortem from each:

- **The competitor killed it** — what did they do that you didn't survive?
- **The market killed it by indifference** — nobody changed their behaviour;
  the thing you built, nobody wanted enough to switch.
- **You killed it yourselves** — you couldn't execute; the capability, focus, or
  resources weren't there.

Each lens surfaces a different class of cause. The internal-execution one is the
most commonly skipped and the most often fatal.

### 4. Harvest every distinct cause

List them. One line each, plainly. Don't smooth them into a narrative — you want
the discrete causes, because each one becomes a thing the strategy has to carry.

```
FAILURE CAUSES
1. Assumed current sales team could sell upmarket; never tested.
2. Competitor cut price and we had no answer.
3. Onboarding was too hard; users never reached the value moment.
4. We under-resourced the migration and it slipped two quarters.
```

### 5. Convert each cause into a carried judgment

This is the move that makes the pre-mortem worth doing. For every cause, turn it
into one of two things the strategy now holds *in the open*:

- **A typed assumption** — a thing you're *betting is true*. State it as a claim
  about the world, then attach the evidence that would confirm or kill it, and
  whether you actually have that evidence. ("We assume our sales team can learn
  enterprise selling. Evidence: none yet. Status: untested bet.")
- **A named risk with a tripwire** — a thing that could go wrong, plus the
  signal you'll watch and the action you'll take if it fires. ("Risk:
  competitor price cut. Tripwire: their published price drops below ours;
  action: we compete on X, not price.")

Which type? If the cause is *a belief you're relying on*, it's an assumption. If
it's *an event that could hit you*, it's a risk. The distinction between "a
thing we've decided is true" and "a thing we've decided to do about a danger" is
the whole discipline — an assumption you never test and a risk you never watch
are the same landmine wearing two hats.

**Encoding this in Skhema.** There is no `risk` element type in the taxonomy, so
both halves land as `assumption_hypothesis`. A belief is the bet stated as a
claim. A risk is *also* an `assumption_hypothesis` — the bet that the danger
stays away — paired with a linked `experiment` or `action` that carries the
tripwire: the signal you'll watch and what you'll do when it fires. The tripwire
condition itself goes in the element's `reasoning` field until the taxonomy
grows a better home for it. Don't reach for a `risk` type; it doesn't exist.

```
CAUSE 1 → ASSUMPTION: Sales team can sell upmarket.
           Evidence held: none. Status: untested. Action: run 3 enterprise
           deals before committing the plan to this.
CAUSE 2 → RISK: Competitor price cut.
           Tripwire: their price < ours. Response: compete on integration
           depth, do not match on price.
CAUSE 3 → ASSUMPTION: Users can self-onboard to the value moment.
           Evidence held: current activation rate 22% — weak. Status: shaky.
CAUSE 4 → RISK: Migration under-resourced.
           Tripwire: any milestone slips > 2 weeks. Response: pull in help now,
           don't wait for the second slip.
```

### 6. Hand back what the strategy now carries

The output is the list from move 5: the assumptions the strategy is betting on
and the risks it's watching, each one traceable to a way this could actually
fail. Give it to them and let them decide which to act on now, which to
instrument, and which they're willing to bet on with eyes open.

The strategy hasn't changed yet — but it's stopped pretending. Every quiet
worry is now written down, typed, and owned.

## What good looks like

- The framing was "it failed," not "it might fail" — no hedging allowed.
- At least one cause traced back to a decision or assumption live *today*.
- All three adversaries got a turn; the internal-execution failure wasn't
  skipped.
- Every harvested cause was converted — none left as a loose worry.
- Each assumption names its evidence (or admits it has none); each risk names a
  tripwire and a response.

## Common failure modes

- **Letting them hedge.** "It probably would've been fine, but…" — cut it. It
  failed. Why?
- **Stopping at symptoms.** "Revenue was low" is not a cause. Chase it back to a
  decision made today.
- **Only the external villains.** Competitor and market are easy to blame;
  "we couldn't execute" is the one that's usually true and usually skipped.
- **Harvesting without converting.** A list of scary stories you file away is a
  wasted pre-mortem. The point is the assumptions and risks the strategy carries
  out the other side.
- **Assumptions with no evidence line.** If you don't record what would confirm
  or kill the bet, you've made a wish, not an assumption.
