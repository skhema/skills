# Audience adaptation

You have one strategy and several audiences — a board, a team, a new hire,
an investor. This capability decides how much each of them sees, and keeps
every version honest against the others. Run it first, before you produce
any single artifact, whenever more than one audience is in play.

The one rule that governs everything here: **same strategy, different
resolution — never a different strategy per audience.** A board sees the
decisions and the risks; a team sees what changes Monday; a new hire sees
the through-line and where they fit. Those are different zoom levels on one
map. They are not different maps. The instant two versions would contradict
each other, you have two strategies and a credibility failure waiting to
surface.

## The moves

1. **List the audiences.** Everyone who has to receive this strategy.
2. **For each, ask what they must DO with it.** Decide, execute, fund,
   join, comply? This is the whole basis for adaptation — not seniority,
   not politeness. What they do determines what they need to see.
3. **Set the altitude from the job.** Give each audience exactly the
   resolution their job requires — no more (detail they can't act on is
   noise), no less (missing what they need forces them to guess).
4. **Pick the format per audience.** Route each to the right artifact:
   board → `board-update.md`, team → `team-brief.md`, a single sign-off →
   `decision-brief.md`. A new hire or an investor may need a custom one-pager
   built on the same principle.
5. **Run the coherence check** (below). This is the step that separates
   adaptation from spin. Do not skip it.

## Altitude by job

| Audience | What they must do | What they see (resolution) |
|---|---|---|
| Board / investors | Oversee, back, fund | The decisions, the evidence, the risks carried, the asks |
| Team | Execute | The guiding policy, what's cut, what changes Monday, the why |
| New hire | Join and orient | The through-line, why it's the direction, where they fit |
| Signer of one call | Approve one decision | That decision, its evidence, its reversibility |
| Regulator / partner | Comply / rely on | The commitments that bind us, no internal deliberation |

Same strategy underneath every row. Only the resolution changes.

## The coherence check

Line up every version you've produced and test them against each other:

- **Every claim in the short version must be true in the long version.**
  The new-hire one-liner is a compression of the board's decisions, not a
  softer or bolder claim than them.
- **No version may contradict another.** If the board hears "steady
  progress" and the team hears "urgent turnaround", those aren't two
  altitudes, they're two stories. Pick the true one and resolve both from
  it.
- **Differences are resolution, not substance.** Detail dropped for a higher
  audience must be detail, never a different decision, a different risk
  posture, or a different level of confidence.

The test in one sentence: **could you put every audience in one room and
read all your versions aloud without contradicting yourself?** If yes, you
adapted. If you'd have to hope they never compare notes, you spun, and the
comparison always eventually happens.

## What good looks like

- Each audience gets the altitude their job needs and no other.
- The versions nest cleanly: zoom out from the team brief and you land on
  the board update; zoom out again and you land on the through-line.
- You would be comfortable if any audience saw any other's version.

## Failure modes to catch

- **Two stories.** Optimism for the board, alarm for the team, or vice
  versa. One true account, resolved differently. Never two.
- **Different decision per audience.** Telling one group you'll build and
  another you might buy. That's not adaptation — the strategy itself is
  moving. Fix the strategy, then communicate it.
- **Flat resolution.** Everyone gets the same altitude, so the board drowns
  in execution detail and the team gets strategic fog. Set altitude per
  job.
- **Tone-only adaptation.** You changed the warmth and the vocabulary but
  gave every audience the same depth. Adapt the resolution, not just the
  register.
- **Skipping the coherence check.** Each version was written well in
  isolation and never lined up against the others. Line them up; that is
  where the drift shows.

## Save it as a workspace document

In the Skhema environment, the artifact you just wrote has a home: save it
as a workspace document so it stays versioned with the strategy and cites
the elements it stands on.

```sh
echo '{"title":"<title>","docType":"<board_update|team_brief|decision_brief|custom>","content":"<the markdown you wrote>","elementRefs":["<element-id>", "…"]}' > doc.json
skhema document create --workspace <workspace-id> --file doc.json
```

Put every element you drew on into `elementRefs` — that tether is what lets
a later calibration pass tell the reader which briefs were built on a
judgment that has since gone stale. Working outside the Skhema environment?
The artifact is still complete as a file; save it wherever your team keeps
decisions.
