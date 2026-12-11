---
type: play
name: signal-based-over-volume
evidence_level: hypothesis
---
# Play: Signal based over volume

## When it works
Your addressable market is large, generic messages get few replies, and buyers act after identifiable events (hiring, growth, funding, leadership change, succession).

## Setup
- **Signal:** one event from `buying-signals`, dated and sourced, no older than `MAX_SIGNAL_AGE_MONTHS`.
- **List:** ICP segment filtered to companies that carry the signal; list size is whatever the signal yields, never padded.
- **Channel:** the channel with the best positive rate for this persona.
- **Message:** refer to the signal openly and briefly; the reason to reply is what typically follows that event.
- **Magnet:** optional, a short note on how others handle the same event.

## KPI
Main: positive replies per contact, signal list against a non signal list of the same segment. Efficiency and cost as defined in `brain/company/kpis.md`.

## Minimum n
`MIN_MESSAGES` per arm and `MIN_POSITIVES` in total. Set the values yourself; below them the verdict is `unclear, extend`.

## Stop criterion
after the minimum n, the signal list does not beat the control: stop the signal or try the next one.

## Evidence level
`hypothesis`. No public measurement is cited yet, so no numbers are given. Your own two arm test (`hypothesis-testing`) decides for your market. To raise the level, open a pull request with a public source and its n.

## Example (invented)
Acme Inspection, an invented company, runs this play on one segment for one cycle and records the verdict in its private `brain/learnings/`.
