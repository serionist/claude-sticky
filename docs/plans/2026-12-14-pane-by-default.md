---
title: Open the board in the pane by default
issue: "#24"
status: approved
approved_by: serionist
approved_at: 2026-12-14
---

# Open the board in the pane by default

## Goal

The board opens in its pane beside the transcript whenever it holds an item, short or long, and the pane closes when
the last item goes. Background shells alone do not open it (Q1). Today a board waits in the band above the prompt until it passes 10 lines (`BAND_LINES`), so
the pane, which shows the whole board with its details and jobs opened and leaves the prompt area alone, is what a
person sees only on a long board or after `/sticky`.

In scope: `arrange`, its tests, the docs. Out of scope: a setting to choose band or pane (a new one-way door, and
not asked for); the band's drawing, the pane's width, `/sticky`'s argument.

## Design

One rule changes in `arrange` (`plugin/hooks/register.tsx`): "long" becomes "not empty".

| `layout.mode` | Today | After |
|---|---|---|
| `auto` | pane when lines > 10 | pane when the board holds an item |
| `band` (the person closed the pane, or `/sticky` from the pane) | holds while lines > 10, then falls back to `auto` | holds while the board holds an item, then falls back to `auto` |
| `pane` (`/sticky` from the band) | pane, even when empty | unchanged |

- `BAND_LINES` and the line count go: `arrange` only needs `items.length > 0`. Background shells alone stay in the
  band, and show in the pane once it is open: a dev server should not pull a pane open, and their list refreshes only
  at a turn's end, so such a pane would outstay them. `laidOut` stays, as the drawing uses it.
- The `band` mode now holds until the board is empty: with "long" gone, holding it only while long would reopen the
  pane on the next pin after the person closed it. An empty board ends their choice, as a short one does today.
- Unchanged: a pane opened unasked that the engine does not place (a terminal under 144 columns, 110 once the person
  opened it) is closed again and the band keeps the list (the Trap in `AGENTS.md`); `/sticky` moves the board between
  the two; the band draws only its first line while the pane holds the list.
- No new hook, API or state field. The `Layout` type and the `layout` atom keep their shape; only its comment in
  `plugin/types/index.d.ts` changes. The text Claude reads (`SECTION`, the tools, the context) does not change:
  it already says "beside the conversation". No token cost.

Alternatives considered:

- A `layout` setting, band or pane: a new setting is a one-way door, and the issue asks for the pane as the default.
- Lowering `BAND_LINES` to 0 and keeping the code: leaves the `band` mode's "while long" rule, which then holds
  only on an empty board, so a closed pane would reopen on the next pin.

## Compatibility

No one-way door moves: the settings, `/sticky` and its argument, the tools, how answers read and the saved board stay
as they are. What users notice: the first pin opens the pane on a wide terminal; a narrow one keeps the band, as now. Background
shells with nothing pinned stay in the band (Q1).
A session already running when the plugin updates keeps its `layout` atom; the next change seats the board by the new
rule. No Claude Code version change.

## Steps

1. **Tests first.** In `register.test.tsx`, record `ui.open` and `ui.close` in their own list (`seats`) instead of
   `seen`, so the notification tests stop depending on where the board sits. Make a narrow terminal the test engine's
   default (`isWide` defaults to false; its comment says a real `/sticky` is placed at any width, so tests of it pass
   `isWide: true`), so the band's drawing tests keep testing the band; the pane's tests pass
   `isWide: true`. Rewrite "a long board moves to the pane and comes back when short" as "the first pin opens the
   pane and the last unpin closes it", and keep "a narrow terminal keeps the list in the band" with one item.
   Proven by: the new tests fail on the current code.
2. **`arrange`.** The rule above; `BAND_LINES` removed. Proven by: the tests from step 1 pass, with the rest.
3. **Docs**, below.

## Tests

In `plugin/hooks/register.test.tsx`:

- **New:** the first pin opens the pane (`seats` is `['open']`), the band shows only "in the Sticky pane", the pane
  draws the item on terminal, desktop, vscode and mobile (the loop of the test it replaces), and unpinning the last
  item closes it (`['open', 'close by plugin']`).
- **New:** background tasks alone keep the board in the band (`seats` stays empty); pinning an item then opens the
  pane, and the tasks draw in it.
- **Changed:** "a terminal too narrow for the pane keeps the list in the band" with a one-item board.
- **Changed:** `/sticky` and the side key: from the pane to the band and back, starting in the pane after the first
  pin; `band` holds across a second pin, and the pane opens again after the board empties and fills.
- **Changed:** "a job is one line" (line 357) no longer means anything for seating; it keeps its drawing checks.
- Not reachable in the kit: the person closing the pane (no `ui.close` of theirs). By hand, in
  `docs/testing-by-hand.md`: on a wide terminal, pin once and the pane opens; close it with `ctrl+x x`, pin again,
  and it stays closed with the list in the band; unpin everything, pin again, and it opens; on a terminal under 110 columns (or under 144 after closing the pane by hand, as the engine places an
  unasked pane from 110 for an id the person opened before) a pin, an unpin and a turn end keep the band, with no
  flash of a pane; with the pane placed, narrow the window and see whether the list stays visible somewhere.

## Docs

- `README.md`: the opening line ("keeps a board above the prompt"), the screenshot's caption ("A short board sits in
  a band above the prompt"), the line on a board of more than 10 lines moving to the pane, and the narrow-terminal
  note.
- `plugin/README.md`: the "A long board" bullet.
- `docs/design.md`: `arrange`'s rule and the close's hold, and the line "`arrange` counts a job as one line", which
  goes with the count.
- `docs/testing-by-hand.md`: the pane rows above, and the desktop and narrow-terminal lines.
- `CHANGELOG.md`: under Unreleased, Changed.
- `AGENTS.md`: none; the Trap's guard reads the same.

## Risks

- **An unplaced pane opened and closed at once, on every change, `adopt` and turn end on a narrow terminal** (the
  common case): today this happens only on a long board. The engine's API says an unasked pane below the floor
  "waits undrawn ..., no `ui.render` raised", so no flash is expected. Accepted, checked by hand (above); if it does
  flicker, `arrange` remembers the refusal until the width changes, in a follow-up.
- **A pane placed, then the window narrowed:** if the engine stops drawing it, `isInPane` stays true and the band
  shows only its first line. Possible today with long boards; this makes it the usual case. Checked by hand (above);
  a fix, if needed, is its own issue.
- **Another mod's pane open:** the sticky pane can be a tab behind it. The band's first line still says "in the
  Sticky pane", so no ask is hidden. Accepted.
- **A single ask in a pane may feel heavier than the band** to someone who liked the band: `/sticky` or closing the
  pane keeps it in the band until the board empties. Accepted; a setting can follow if users ask, through its own
  issue.
- **Merge conflicts with PR #17** in `README.md`, `docs/design.md` and `CHANGELOG.md`: resolved by rebasing after it
  merges.

## Plan review

### Round 1

**How:** a fresh general-purpose agent, Opus 5.5, 2026-12-14, on 3ea6db7. The clone had no engine types; it read the
hooks API from a copy Claude Code 2.1.294 wrote in another clone (this repo pins 2.1.332). **Verdict:** needs-answers
(only minors; Q1 open). **Now:** P1 to P4 fixed in the plan; Q1 answered and applied (Goal, Design, Compatibility,
Tests). Verdict after the answer: approved.

| # | Sev | Finding | Status |
|---|---|---|---|
| P1 | minor | The docs list misses lines that become false: README's opening line and screenshot caption ("A short board sits in a band"), design.md's "`arrange` counts a job as one line" | fixed: added to Docs |
| P2 | minor | Compatibility does not say background shells alone open the pane: a session with only a dev server gets the pane at turn end, kept until a later turn ends with none | fixed: said under Compatibility; whether it should is Q1 |
| P3 | minor | The narrow-terminal hand check fails falsely: the engine places an unasked pane from 110 columns for an id the person opened before, and the checklist has them run `/sticky` | fixed: under 110, or under 144 after a close by hand |
| P4 | minor | The flicker risk is understated: `arrange` runs on every change, `adopt` and turn end; the API says an unplaced pane waits undrawn | fixed: reworded, API cited, hand check covers unpin and turn end |

Refuted: the `band` hold after a close (the `ui.close` handler sets it only for `person`); `/sticky` both ways; a
restart through `adopt`; `session.end` clear; the narrow-terminal guard; one-way doors and the text Claude reads (none
move); test weakening (the dropped `seen === []` in the job test checks the line count the plan removes on purpose).

| # | Question | Recommendation | Answer |
|---|---|---|---|
| Q1 | Do background shells alone, with nothing pinned, open the pane? | No: open on items only (`items.length > 0`); shells show in the band, or in the pane once it is open. A dev server should not pull a pane open, and the list refreshes only at turn end | no, items only (maintainer, 2a) |

Improvements:

| Improvement | Answer |
|---|---|
| Keep the every-surface pane loop in the rewritten seating test | taken |
| Say in `World.isWide`'s comment that a real `/sticky` is placed at any width | taken |
| A hand check for a placed pane whose window is then narrowed | taken (Tests, Risks) |
| A Risks line on another mod's pane hiding sticky's as a tab | taken |
