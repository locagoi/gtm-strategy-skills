---
type: play
name: linkedin-connect-without-pitch
evidence_level: hypothesis
---
# Play: LinkedIn connect without a pitch

## When it works
Your buyers are active on LinkedIn, they react to posts in your topic, and a pitch in the first message gets ignored or blocked.

## Setup
- **Signal:** people who react to or comment on your own posts, or on posts of others in your topic.
- **List:** only people who fit your ICP; check company and role before you connect.
- **Channel:** LinkedIn only. Connect without a note or with one plain sentence about the shared topic.
- **Message:** after the connection is accepted, one help message: a question about their situation or a useful resource, no offer, no meeting ask.
- **Comment:** comment on their next post with substance before any second message.
- **Offer:** only when they reply with a need. Then follow [positive reply to meeting](positive-reply-to-meeting.md).

Example pattern, connection note: "Saw your comment on <topic>. I work on the same question, happy to connect."
Example pattern, help message: "Thanks for connecting. How do you handle <specific problem> today? If useful, I can send you <guide or checklist>."

## KPI
Main: replies with a stated need per accepted connection. Efficiency and cost as defined in `brain/company/kpis.md`. Count only real replies, never "thanks for connecting".

## Minimum n
`MIN_ACCEPTED` accepted connections per arm. Set the value yourself; below it the verdict is `unclear, extend`.

## Stop criterion
No more replies with a need than a pitch in the first message at minimum n: stop the arm and keep the cheaper motion.

## Evidence level
`hypothesis`. No public measurement is cited yet, so no numbers are given. Your own two arm test (`hypothesis-testing`) decides for your market. To raise the level, open a pull request with a public source and its n.

## Runs in GTM GOAT
The same motion as an executable play: [own-post-engagers](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/plays/own-post-engagers/SKILL.md) and [thought-leader-engagement](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/plays/thought-leader-engagement/SKILL.md).

## Example (invented)
Acme Inspection, an invented company, connects with the people who commented on its last three posts, sends one help message after acceptance and records the verdict in its private `brain/learnings/`.
