---
subject: "Close a pane /sticky opened when the last item goes (PR #28)"
base: main (6982da4)
head: cbe4157
date: 2026-12-14
round: 1
tier: standard (one fresh reviewer; findings checked against the code by the main session)
verdict: clean
---

# Review: Close a pane /sticky opened when the last item goes (PR #28)

One fresh general-purpose agent (Opus 5.5) read the branch against `origin/main` with every lens. It ran nothing. It
confirmed no finding.

| # | Sev | Where | Finding | Status |
|---|---|---|---|---|
| - | - | - | none | - |

Refuted: an asked open refused on a narrow terminal (the API places an open the person's command is behind at any
width); a refused unasked open followed by `/sticky`; the person's close followed by `/sticky`; the board emptying in
`pane`; the side button and `s` taking another path (all call `move`); moving to the band and closing by hand; the new
test passing on the old code (the old `move` wrote `pane`, so the pane stayed open); test data; the missing live
check (only the mode written changes, which the tests reach); the "Trivial" plan call; stale docs; saved boards,
one-way doors and the text Claude reads; a board of background shells alone counting as empty (as the docs say).

Not covered: what Claude reads, saved boards and harness integrity, which nothing in scope touches.

Improvements:

| Improvement | Answer |
|---|---|
| Rewrap CHANGELOG's 131-column line | taken |
| Untangle the nested parenthesis in design.md's `layout` row | taken |
| A hand check for `/sticky`'s pane closing with the last item on a narrow terminal | taken: a row under "Not yet tried" |
