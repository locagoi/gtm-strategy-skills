---
type: play
name: deliverability-before-copy
evidence_level: hypothesis
---
# Play: Deliverability before copy

## When it works
Email reply rates dropped suddenly, or a new domain or mailbox set is about to start. Copy tests are pointless while messages land in spam.

## Setup
- **Signal:** none; this play is about the sending setup.
- **List:** unchanged.
- **Channel:** email.
- **Message:** unchanged during the check, so placement is the only variable.
- **Magnet:** none.
- **Steps:** authenticate domains (SPF, DKIM, DMARC), warm new mailboxes, run placement tests with real sequence copy, keep bounce rate low, remove role addresses if your sending tool blocks them, separate recipients by mail provider if needed. Only then test copy.

## KPI
Main: inbox placement and bounce rate first, then positive replies per contact. Efficiency and cost as defined in `brain/company/kpis.md`.

## Minimum n
`MIN_PLACEMENT_SEEDS` per provider per test. Set the values yourself; below them the verdict is `unclear, extend`.

## Stop criterion
placement stays below `MIN_INBOX_RATE` after the fixes: pause the affected mailboxes, do not send more.

## Evidence level
`hypothesis`. No public measurement is cited yet, so no numbers are given. Your own two arm test (`hypothesis-testing`) decides for your market. To raise the level, open a pull request with a public source and its n.

## Example (invented)
Acme Inspection, an invented company, runs this play on one segment for one cycle and records the verdict in its private `brain/learnings/`.
