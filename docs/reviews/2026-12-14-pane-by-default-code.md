---
subject: "Open the board in the pane by default (PR #25)"
base: main (c306cc8)
head: c5fca03
date: 2026-12-14
round: 1
tier: standard (one fresh reviewer; findings checked against the code by the main session)
verdict: clean
---

# Review: Open the board in the pane by default (PR #25)

One fresh general-purpose agent (Opus 5.5) read the branch against `origin/main` with every lens. It ran nothing. The
main session checked each finding against the files. The code change was correct and no test was weakened. There were
four minor docs findings, all fixed in 0a3bb91, so no second round.

| # | Sev | Where | Finding | Status |
|---|---|---|---|---|
| F1 | minor | `docs/testing-by-hand.md`, Already tried live | The "the pane" row expected `/sticky` to move the board beside the transcript, but after the setup's pins the pane is already open, so a tester sees the opposite | fixed (0a3bb91): replaced by the pane-by-default rows and a `/sticky` row from the band |
| F2 | minor | `plugin/README.md`, opening line | It still said "Keeps a board above the Claude Code prompt", against the root README's new line | fixed (0a3bb91) |
| F3 | minor | `README.md`, `plugin/README.md`, `CHANGELOG.md`, `arrange`'s comment | The docs said the pane closes with the last item. A pane `/sticky` opened (mode `pane`) stays open and empty until the person closes it | fixed (0a3bb91): the docs say so; the code follows the plan's table |
| F4 | minor | `docs/testing-by-hand.md`, README Limits | Hand checks the PR showed live were still listed as untried, against the doc's own rule. The close step named `ctrl+x x`, which did nothing on this Windows terminal | fixed (0a3bb91): moved to Already tried live, the close by the pane's mark, `ctrl+x x` pointing to #26 |

Refuted: `/sticky` both ways; the person's close holding until empty; restart through `adopt`; `/clear` through
`session.end`; a turn end with background tasks alone; a refused open; weakened tests (the `seats` split keeps every
notification test exact, the job test's dropped `seen === []` checked the removed line count, and the four new or
rewritten tests fail on the old rule); stale `BAND_LINES` or "10 lines" text; one-way doors and the text Claude reads.

Not covered: the gate (the reviewer runs nothing; it passed on c5fca03 and 0a3bb91 in this session); what only a real
session shows (below).

Improvements:

| Improvement | Answer |
|---|---|
| `move` sets `auto` instead of `pane` when going to the pane with items, so that pane also closes with the last item | later: changes the plan's design; for the maintainer to decide in a follow-up |
| Rewrap `plugin/README.md`'s 194-column line | taken (0a3bb91) |
| A test starting from a kept board on a wide terminal, expecting the pane to open | left: auto mode could not evaluate the edit in this session; `adopt` ends in the same `arrange` the other tests cover |

## Live run

Windows 11, Claude Code 2.1.321, this branch loaded with `claude --plugin-dir plugin`.

- Shown: the first pin opens the pane and the band keeps its first line; closing the pane by its mark moves the board
  to the band, a later pin leaves it there, and after the board empties the next pin opens the pane; a background
  shell alone stays in the band; a placed pane stays drawn when the window narrows.
- Not shown: a terminal under 144 columns (a pin opened the pane, but the window's width could not be confirmed); the
  desktop app.
- Found: `ctrl+x x` does not close the pane on this terminal (#26).
