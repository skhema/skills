# Author elements in the environment

Elements are the unit of strategy in Skhema: one typed judgment, decision,
or thing. This capability is about getting well-formed elements INTO a
workspace and keeping them clean. The thinking — what the challenge is, how
to phrase the policy — is the practice skills' job (`skhema-frame`,
`skhema-compose`). Do that first; then land it here.

## Before you write anything

1. **Know the workspace.** Set it once: `skhema workspace use <id>`. Every
   command below then omits `--workspace`.
2. **Know the component it belongs in.** Elements live inside components,
   and components follow the five-part flow: Diagnosis → Method &
   Positioning → Portfolio of Initiatives → Measures → Support Structures.
   List what exists: `skhema component list`. Create one if needed:
   `skhema component create --type diagnosis --name "Diagnosis"`.
3. **Know the element's type and its expected mood.** Every element type
   carries an expected grammatical mood. If the content doesn't match the
   mood, the type is wrong:
   - **indicative** — a claim about the world (judgments): key_challenge,
     supporting_fact, impact, competitor_move, constraint,
     assumption_hypothesis, estimate, baseline.
   - **imperative** — a command (decisions to act): guiding_policy, scope,
     experiment, action, principle.
   - **noun_phrase** — a thing: solution, investment, outcome,
     performance_variable, capability, system.

   Plain check: is this element stating something you believe is TRUE,
   something you've decided to DO, or NAMING a thing? A `guiding_policy`
   phrased as a wish ("we want to be the leader") is mistyped — a policy is
   a command ("compete only on integration depth, never price").

## Placement is enforced — and it is not the same question as mood

Two different questions; don't conflate them. **Mood** (step 3) tells you how
to *write* the element — indicative for a judgment, imperative for a command,
a noun phrase for a thing. It is a check on the sentence. **Placement** tells
you *where the element is allowed to live*, and the platform enforces a strict
type→component allow-list that does NOT follow mood. Put a type in the wrong
component and `element create` rejects it. There is no discovery command for
this; the allow-list is:

| Component | Element types it accepts |
|---|---|
| Diagnosis | key_challenge, supporting_fact, impact |
| Method & Positioning | guiding_policy, competitor_move, scope, constraint |
| Portfolio of Initiatives | solution, assumption_hypothesis, experiment, action, estimate, investment |
| Measures | baseline, outcome, performance_variable |
| Support Structures | capability, system, principle |

Where this bites if you place by mood: `constraint` is a claim about the world
but lives in **Method**, not Diagnosis. `assumption_hypothesis` and `estimate`
are judgments but live in the **Portfolio of Initiatives** — so an evidence-gap
assumption goes in the Portfolio, not Diagnosis, even though it feels
diagnostic. Place by this table, then flag the semantic oddity in the element's
`reasoning`.

## Create one element

Quick path — flags:

```sh
skhema element create \
  --component-type diagnosis \
  --element-type key_challenge \
  --content "Enterprise buyers churn at renewal because onboarding never proved value."
```

Full-payload path — for anything richer than content + types, write JSON and
pipe it. This avoids shell-quoting pain and lets you set fields the flags
don't cover:

```sh
skhema element create --file ./element.json
cat element.json | skhema element create --file -
```

Use `--json` on the command to get back `{ ok, command, data }`; read
`data.id` for the new element id.

## Edit an element

```sh
skhema element update <element-id> --content "Sharper restatement of the same judgment."
skhema element update <element-id> --file ./patch.json
```

Change the type when the content's mood shifts — e.g. a `key_challenge` that
you've now decided how to attack becomes a separate `guiding_policy`
element, not a retyped one. One element, one judgment; don't overload.

## Write good element content

- **One judgment per element.** If content contains an "and" joining two
  claims, split it into two elements and link them.
- **Falsifiable, not vague.** "Improve customer experience" is not a
  challenge; "first-response time exceeds 48h for 40% of tickets" is.
- **Evidence separate from claim.** A `supporting_fact` cites; a
  `key_challenge` asserts. Don't smuggle the evidence into the challenge.
- **State it so a second reader reads it the same way.** Ambiguity here
  becomes disagreement three components downstream.
- **Meta-annotations go in `reasoning`, never in `content`.** Evidence-gap
  notes, pre-mortem provenance ("surfaced by the competitor pre-mortem"),
  tripwire conditions, confidence caveats — none of that belongs in `content`.
  `content` is the clean claim a reader sees in the workspace; `reasoning` is
  where you record why the element is there and what's shaky about it.

## Link elements to show the reasoning

Elements gain meaning from their relationships. A policy addresses a
challenge; a measure tracks an outcome. Make those explicit:

```sh
# link create takes --source/--target flags; notes go in a --file payload:
echo '{"sourceElementId":"<policy-id>","targetElementId":"<challenge-id>","notes":"policy addresses this challenge"}' > link.json
skhema link create --file link.json
skhema link create --file ./link.json
```

Two things about links as they stand today:

- **`--type` is accepted but not persisted.** The stored link keeps only
  `sourceElementId`, `targetElementId`, `confidenceLevel`, `notes`, and
  `status` — no type field. Don't rely on `--type` to carry `addresses` /
  `tracks` / `supports`; put the relationship's meaning in `notes` as plain
  text.
- **Element links have no read path.** There is no `skhema link list`. You can
  create, update, and delete a link but not enumerate links later, so you
  cannot reconstruct the reasoning graph from links after the fact. Capture
  anything you'll need later in the element's `reasoning` or the link's `notes`
  at write time.

## After authoring: validate

Don't declare an element done because it saved. Run the validation loop —
`references/validation-loop.md` — to check completeness and coherence, read
the diagnostics, and revise. Authoring and validating are one cycle, not two
steps.

## Attach evidence as resources

A claim backed by a document is stronger than one that isn't. Attach files,
URLs, or citations to the element:

```sh
skhema resource upload ./market-study.pdf --element <element-id> --attribution "Q2 buyer survey"
skhema resource list --element <element-id>
```

## Verify attachment after create

The create response is `{ element: {…}, componentId: "…" }` — the attachment
proof is the **top-level `componentId`**, NOT `element.componentId` (that
nested field is always null; checking it reports a false orphan on every
create). A null top-level `componentId` means the element was created but
attached to nothing — stop, note the element id, and don't retry into that
component (known platform bug).
