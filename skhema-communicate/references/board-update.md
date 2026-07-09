# Board update

The audience oversees the strategy; they do not execute it. They carry
accountability for it and hold resources you need. What they must DO with
your update: satisfy themselves the strategy is still sound, decide on the
asks you bring, and knowingly accept the risks that are being carried. Give
them exactly what those three acts require, and nothing that only flatters.

A board update is not a status report. Activity is not the unit; decisions,
evidence, risk, and asks are. If a line doesn't help them govern, cut it.

## The moves

1. **Get the baseline.** Ask: what did the board last see, and when? A board
   update is a delta. If there is no prior, state the strategy's through-line
   in one paragraph so the rest has an anchor.
2. **Ask what actually changed.** Since the last update: what did you decide,
   what did you learn, what got riskier or safer? Everything below comes from
   this, not from a calendar of what happened.
3. **Draft the five sections** below, in this order.
4. **Force every ask to have an owner and a default.** An ask with no
   decision attached is theatre. See section 5.
5. **Strip the theatre.** Read it back and delete anything that is there to
   impress rather than to inform a governance decision.

## The shape

Five sections. One page if you can.

1. **The through-line.** One short paragraph: what this strategy is and
   whether it has changed. If it hasn't changed, say so in a sentence — that
   itself is information the board needs.
2. **Decisions made.** What you decided since last time, each with the
   judgment behind it in one line — not just the outcome, the reason. The
   board is accountable for the direction; they need the "why", not just the
   "what".
3. **Evidence moved.** What you learned that changed your confidence. A bet
   that paid off or didn't, a number that came in, an assumption now
   confirmed or killed. State which way it moved your confidence and what you
   did about it.
4. **Risks carried.** The live risks, each with an owner and a trigger —
   "if X happens, we do Y". A risk with no owner and no trigger is a worry,
   not a managed risk, and the board can't accept it.
5. **Asks.** The specific decisions or resources you need FROM the board.
   Each ask states: what you're asking for, the decision it unblocks, and
   **the default if they don't act**. The default is what turns a discussion
   into a decision.

## What good looks like

- A board member could vote on every ask without asking a clarifying
  question first.
- Every decision reported comes with its reason, so the board can challenge
  the reasoning, not just the outcome.
- Every risk has a name next to it and a stated trigger.
- The asks are up top or clearly flagged, never buried in paragraph six.
- It is shorter than they expected and they still know more.

## Failure modes to catch

- **Activity dump.** "Here's everything we did." The board governs
  decisions and risk, not effort. Replace the timeline with the four
  substantive sections.
- **Buried ask.** The thing you actually need is in the last sentence. Move
  it up; a board update exists to get the asks decided.
- **Ownerless risk.** Risks listed with no owner and no trigger. The board
  cannot knowingly accept a risk nobody owns. Add both or drop the line.
- **Vanity metrics.** Numbers that go up and flatter but wouldn't change any
  governance decision. If a metric wouldn't alter an ask or a risk, it
  doesn't belong in a board update.
- **No confidence direction.** Evidence reported without saying which way it
  moved you. "We ran the pilot" is activity; "the pilot missed, so we've cut
  our confidence in the channel and paused spend" is evidence moved.
- **Reassurance in place of asks.** A whole update that reports comfort and
  asks for nothing. If there is genuinely nothing to decide, that is a
  one-line update, not a deck.

## Save it as a workspace document

In the Skhema environment, the artifact you just wrote has a home: save it
as a workspace document so it stays versioned with the strategy and cites
the elements it stands on.

```sh
echo '{"title":"<title>","docType":"board_update","content":"<the markdown you wrote>","elementRefs":["<element-id>", "…"]}' > doc.json
skhema document create --workspace <workspace-id> --file doc.json
```

Put every element you drew on into `elementRefs` — that tether is what lets
a later calibration pass tell the reader which briefs were built on a
judgment that has since gone stale. Working outside the Skhema environment?
The artifact is still complete as a file; save it wherever your team keeps
decisions.
