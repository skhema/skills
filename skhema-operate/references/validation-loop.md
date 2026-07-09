# The validation loop

An element that saved is not an element that's sound. Validation checks it
for completeness and coherence, hands back diagnostics, and you revise until
the judgments hold. This is a LOOP, not a final step — author, validate,
read, revise, re-validate.

## Budget first — validate is an AI action

`skhema element validate` and `skhema element rephrase` run model
inference server-side. They cost credits, unlike list/get/search which are
cheap reads. Spend accordingly:

- Don't validate after every keystroke. Author the element as well as you
  can by hand first (right type, right mood, one judgment, falsifiable),
  THEN validate.
- Batch: get a component's worth of elements into decent shape, then
  validate the ones that matter.
- Re-validate only what you changed. If diagnostics flagged element A and
  you edited A, re-validate A — not the whole component.

## The loop

**1. Validate.**

```sh
skhema element validate <element-id> --json
```

Read the `data` in the `{ ok, command, data }` envelope. It carries the
diagnostics — completeness gaps and coherence problems.

**2. Read the diagnostics as concrete defects.** Each finding maps to a
fixable defect. Translate it before you act:

- *Type/mood mismatch* — the content's mood doesn't match the element type
  (a `guiding_policy` phrased as a wish, a `key_challenge` that's actually a
  solution). Fix the wording OR change the type — whichever makes the mood
  match the intent.
- *Incompleteness* — a claim with no evidence, an outcome with no measure, a
  policy that addresses no challenge. The fix is usually a NEW linked element
  (a `supporting_fact`, a measure) plus a `skhema link create`, not an edit
  to this one.
- *Ambiguity / vagueness* — the content reads two ways, or uses a term that
  isn't pinned down. Rewrite it so a second reader reads it once way only.
- *Incoherence* — it contradicts or duplicates another element. Reconcile
  the two: merge, delete one, or make the tension explicit.

**3. Revise.** Edit directly, or ask the service to propose a rewrite:

```sh
skhema element update <element-id> --content "…the sharpened version…"
# or, to get a model-proposed rephrase (also an AI action — costs budget):
skhema element rephrase <element-id> --json
```

Treat `rephrase` output as a proposal, not a commit. Read it, decide, then
`update` with the version you actually want. Don't chain rephrase→rephrase
hoping it converges — that just burns budget.

**4. Re-validate the changed element.** Repeat 1–3 until the diagnostics
come back clean.

## Stop conditions

Stop the loop when EITHER:

- Validation returns no material findings — the judgments hold. Done.
- The remaining findings are ones you deliberately accept (e.g. an
  assumption you know is unevidenced and have typed honestly as
  `assumption_hypothesis`). Record why, and move on. Not every finding
  demands a fix; some are the map telling the truth.

Do NOT loop indefinitely chasing a perfect score. Two or three passes on a
real element is normal; more than that usually means the element is trying
to be two elements — split it and validate the halves.

## Validate the whole before you commit

Individual elements can each be sound while the strategy they form isn't.
Before committing elements into a strategy (`skhema strategy commit`), walk
the links (`references/navigate.md`) and check the cross-element story:
every challenge has a policy, every outcome has a measure, nothing
contradicts. Coherence is a property of the set, not the parts.
