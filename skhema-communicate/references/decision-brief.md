# Decision brief

One decision. One page. The audience reads it to say yes or no, and to have
a record of why later. What they must DO with it: judge the reasoning — not
just receive the recommendation — and be able to reconstruct, months from
now, what was known and what was merely believed when the call was made.

The discipline that makes a decision brief work: **evidence before
recommendation, and reversibility called out first.** A reader handed the
recommendation first can only agree or disagree with you; a reader handed
the evidence first can form their own view and then check yours against it.

## The moves

1. **State the decision as a command, in one sentence.** "We will build X in
   house." Not "should we build or buy?" — a brief resolves a fork, it
   doesn't host the debate.
2. **Classify reversibility first.** One-way door or two-way door? Can we
   undo this cheaply, or are we stuck with it? This sets how much rigour the
   rest of the brief deserves — over-analysing a reversible call wastes
   everyone; under-analysing an irreversible one is how disasters get
   waved through.
3. **Lay out the evidence before your recommendation.** Separate what is
   known from what is assumed, and mark the confidence on each. The reader
   should be able to reach the recommendation themselves from the evidence
   you show.
4. **Show the options you rejected, each as a claim, with why.** A decision
   with only one option shown isn't a decision, it's an announcement.
5. **Record the dissent.** Who disagreed, and their actual reason, in their
   terms — not smoothed into consensus. Disagreement erased from the record
   is disagreement you'll relitigate later with no memory of why.
6. **State the revisit trigger.** What would make us reopen this — a number,
   an event, a date.

## The shape (one page)

1. **The decision.** One sentence, imperative. What we will do.
2. **Owner and date.** Who is accountable, and when it was decided.
3. **Reversible or not.** Two-way door (undo cheaply) or one-way (committed).
   Say which, and let it set the depth of everything below.
4. **The evidence.** Facts first, each marked known or assumed, with
   confidence. This comes before the recommendation, deliberately.
5. **Options considered.** Each stated as a claim, each with why it was
   rejected — including the option of doing nothing.
6. **Recommendation.** The call, and the judgment that gets you from the
   evidence to it.
7. **Dissent.** Who disagreed and why, recorded straight.
8. **Revisit trigger.** What would make us reopen this.

## What good looks like

- A reader could reach your recommendation from your evidence section
  before they read your recommendation.
- The reversibility call is explicit and the depth of analysis matches it.
- Facts and assumptions are visibly separated; no assumption is dressed as
  a fact.
- The strongest objection is on the page in its own words.
- A year later, someone can see exactly what was known and believed at
  decision time.

## Failure modes to catch

- **Recommendation first.** The call leads and the evidence is arranged to
  support it. The reader can only rubber-stamp. Put evidence first.
- **No reversibility call.** The brief agonises over a two-way door, or
  nods through a one-way one. Classify it and match the rigour.
- **Assumptions as facts.** Beliefs stated in the confident voice of
  evidence. Mark each one; a claim with no evidence behind it is an
  assumption and gets labelled as one.
- **Straw options.** Alternatives listed only to be knocked down. Show the
  real case for each before the reason it lost.
- **Sanded-off dissent.** "The team is aligned" when someone wasn't. Record
  the objection; consensus theatre destroys the paper trail's whole value.
- **No revisit trigger.** The decision is framed as permanent when it isn't.
  State what would reopen it, so a changed world reopens it on purpose
  rather than by crisis.

## Save it as a workspace document

In the Skhema environment, the artifact you just wrote has a home: save it
as a workspace document so it stays versioned with the strategy and cites
the elements it stands on.

```sh
echo '{"title":"<title>","docType":"decision_brief","content":"<the markdown you wrote>","elementRefs":["<element-id>", "…"]}' > doc.json
skhema document create --workspace <workspace-id> --file doc.json
```

Put every element you drew on into `elementRefs` — that tether is what lets
a later calibration pass tell the reader which briefs were built on a
judgment that has since gone stale. Working outside the Skhema environment?
The artifact is still complete as a file; save it wherever your team keeps
decisions.
