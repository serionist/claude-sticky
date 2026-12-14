---
title: Open the board in the pane by default
issue: "#24"
status: draft
approved_by:
approved_at:
---

# Open the board in the pane by default

## Goal

The board opens in its pane beside the transcript whenever it holds anything, short or long, and the pane closes when
the board is empty. Today a board waits in the band above the prompt until it passes 10 lines (`BAND_LINES`), so
the pane, which shows the whole board with its details and jobs opened and leaves the prompt area alone, is what a
person sees only on a long board or after `/sticky`.

In scope: `arrange`, its tests, the docs. Out of scope: a setting to choose band or pane (a new one-way door, and
not asked for); the band's drawing, the pane's width, `/sticky`'s argument.

## Design

One rule changes in `arrange` (`plugin/hooks/register.tsx`): "long" becomes "not empty".

| `layout.mode` | Today | After |
|---|---|---|
| `auto` | pane when lines > 10 | pane when lines > 0 |
| `band` (the person closed the pane, or `/sticky` from the pane) | holds while lines > 10, then falls back to `auto` | holds while lines > 0, then falls back to `auto` |
| `pane` (`/sticky` from the band) | pane, even when empty | unchanged |

- `BAND_LINES` and the line count go: `arrange` only needs whether the board, its parts or the background tasks hold
  anything (`items.length + tasks.length > 0`). `laidOut` stays, as the drawing uses it.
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
as they are. What users notice: the first pin opens the pane on a wide terminal; a narrow one keeps the band, as now.
A session already running when the plugin updates keeps its `layout` atom; the next change seats the board by the new
rule. No Claude Code version change.

## Steps

1. **Tests first.** In `register.test.tsx`, record `ui.open` and `ui.close` in their own list (`seats`) instead of
   `seen`, so the notification tests stop depending on where the board sits. Make a narrow terminal the test engine's
   default (`isWide` defaults to false), so the band's drawing tests keep testing the band; the pane's tests pass
   `isWide: true`. Rewrite "a long board moves to the pane and comes back when short" as "the first pin opens the
   pane and the last unpin closes it", and keep "a narrow terminal keeps the list in the band" with one item.
   Proven by: the new tests fail on the current code.
2. **`arrange`.** The rule above; `BAND_LINES` removed. Proven by: the tests from step 1 pass, with the rest.
3. **Docs**, below.

## Tests

In `plugin/hooks/register.test.tsx`:

- **New:** the first pin opens the pane (`seats` is `['open']`), the band shows only "in the Sticky pane", and
  unpinning the last item closes it (`['open', 'close by plugin']`).
- **New:** background tasks alone open the pane, and clear when they end.
- **Changed:** "a terminal too narrow for the pane keeps the list in the band" with a one-item board.
- **Changed:** `/sticky` and the side key: from the pane to the band and back, starting in the pane after the first
  pin; `band` holds across a second pin, and the pane opens again after the board empties and fills.
- **Changed:** "a job is one line" (line 357) no longer means anything for seating; it keeps its drawing checks.
- Not reachable in the kit: the person closing the pane (no `ui.close` of theirs). By hand, in
  `docs/testing-by-hand.md`: on a wide terminal, pin once and the pane opens; close it with `ctrl+x x`, pin again,
  and it stays closed with the list in the band; unpin everything, pin again, and it opens; on a terminal under 144
  columns a pin keeps the band, with no flash of a pane.

## Docs

- `README.md`: the line on a board of more than 10 lines moving to the pane, and the narrow-terminal note.
- `plugin/README.md`: the "A long board" bullet.
- `docs/design.md`: `arrange`'s rule and the close's hold.
- `docs/testing-by-hand.md`: the pane rows above, and the desktop and narrow-terminal lines.
- `CHANGELOG.md`: under Unreleased, Changed.
- `AGENTS.md`: none; the Trap's guard reads the same.

## Risks

- **A pane on every first pin on a narrow terminal, opened and closed at once:** today this happens only on a long
  board. If the engine draws the unplaced pane for a frame, a narrow terminal flickers on each change. Accepted, to
  check by hand (above); if it flickers, `arrange` remembers the refusal until the terminal's width changes, in a
  follow-up.
- **A single ask in a pane may feel heavier than the band** to someone who liked the band: `/sticky` or closing the
  pane keeps it in the band until the board empties. Accepted; a setting can follow if users ask, through its own
  issue.
- **Merge conflicts with PR #17** in `README.md`, `docs/design.md` and `CHANGELOG.md`: resolved by rebasing after it
  merges.

## Plan review

