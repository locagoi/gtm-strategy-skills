---
type: play
name: lead-magnet-after-positive-reply
evidence_level: hypothesis
---
# Play: Lead magnet after a positive reply

## When it works
Positive replies stall before the meeting, or the reply asks "send me more information".

## Setup
- **Signal:** the positive reply itself.
- **List:** for the magnet, companies with a real signal that fit the reader's own offer (see `lead-magnets`), never padded.
- **Channel:** the same thread as the reply, never a new one.
- **Message:** one question, the magnet as a link, a meeting suggestion.
- **Magnet:** built for this reader, reader value only, no process internals.

## KPI
Main: meetings per delivered magnet, against positive replies answered without a magnet. Efficiency and cost as defined in `brain/company/kpis.md`.

## Minimum n
`MIN_POSITIVES` per arm. Set the values yourself; below them the verdict is `unclear, extend`.

## Stop criterion
no more meetings than without a magnet at minimum n: stop building them, answer directly.

## Evidence level
`hypothesis`. No public measurement is cited yet, so no numbers are given. Your own two arm test (`hypothesis-testing`) decides for your market. To raise the level, open a pull request with a public source and its n.

## Example (invented)
Acme Inspection, an invented company, runs this play on one segment for one cycle and records the verdict in its private `brain/learnings/`.
