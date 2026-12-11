---
type: play
name: positive-reply-to-meeting
evidence_level: hypothesis
---
# Play: Positive reply to meeting

## When it works
Positive replies arrive, but few of them turn into a booked meeting: the answer is slow, too long, or skips the question the reader asked.

## Setup
- **Signal:** the positive reply itself, sorted by what it carries: urgency, interest, a referral to another person, or "later".
- **Channel:** the same thread as the reply, never a new one.
- **Message:** answer the question first in one or two sentences, then two concrete time slots or a booking link.
- **Urgency named:** offer a meeting in the same answer.
- **Referral:** contact the named person directly and mention who referred you.
- **"Later":** set a follow up with a date, not only a status.
- **Approval:** a person reads and sends every answer; an agent may draft it.

Example pattern, answer to interest: "Thanks, <name>. Short answer: <one sentence to their question>. Does <day> at <time> or <day> at <time> work for 20 minutes?"
Example pattern, answer to "later": "Understood. I will come back on <date> with <what you promised>. Until then, <one useful link>."

## KPI
Main: meetings booked per positive reply. Efficiency: time from reply to answer. Cost as defined in `brain/company/kpis.md`.

## Minimum n
`MIN_POSITIVES` positive replies before you judge. Set the value yourself; below it the verdict is `unclear, extend`.

## Stop criterion
A variant books no more meetings than your current answer at minimum n: keep the current answer.

## Evidence level
`hypothesis`. No public measurement is cited yet, so no numbers are given. Your own test (`hypothesis-testing`) decides for your market. To raise the level, open a pull request with a public source and its n.

## Related
- Step by step answer skill: [b2b-sales-skills positive-reply](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/positive-reply/SKILL.md).
- Runs in GTM GOAT as [reply-to-meeting-approval](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/plays/reply-to-meeting-approval/SKILL.md).
- If the reply asks for more information first: [lead magnet after a positive reply](lead-magnet-after-positive-reply.md).

## Example (invented)
Acme Inspection, an invented company, answers every positive reply within the same day with two time slots and records the verdict in its private `brain/learnings/`.
