---
type: play
name: small-firms-owners-first
evidence_level: hypothesis
---
# Play: Small firms and owners first

## When it works
Your offer fits firms where the owner or managing director decides alone, and larger firms stall in committees.

## Setup
- **Signal:** owner run, growth or hiring, succession topics.
- **List:** companies below `MAX_HEADCOUNT_SMALL` employees in your ICP; the owner as contact, found on the company website or in a public company register.
- **Channel:** email to the owner or the general address, or a phone call.
- **Message:** plain, short, about the owner's outcome, no jargon.
- **Magnet:** a short, practical asset the owner can use today.

## KPI
Main: positive replies per contact and meetings per positive, small firms against larger ones. Efficiency and cost as defined in `brain/company/kpis.md`.

## Minimum n
`MIN_CONTACTS` per size band. Set the values yourself; below them the verdict is `unclear, extend`.

## Stop criterion
small firms reply but never buy at minimum n: the offer does not fit them, stop.

## Evidence level
`hypothesis`. No public measurement is cited yet, so no numbers are given. Your own two arm test (`hypothesis-testing`) decides for your market. To raise the level, open a pull request with a public source and its n.

## Example (invented)
Acme Inspection, an invented company, runs this play on one segment for one cycle and records the verdict in its private `brain/learnings/`.
