---
type: loop
name: strategy
owner: <agent or person>
cadence: monthly
status: draft
---
# Loop: strategy

Monthly review of ICP, personas, signals, messaging and plays from new wins, losses and replies. Follows the loop standard in [gtm-agent-team loops](https://github.com/locagoi/gtm-agent-team/tree/main/loops). Copy this file into your private repo and fill the head.

## Head
| Field | Value |
|---|---|
| Metric (main KPI) | share of positive replies that come from the target ICP |
| Efficiency KPI | positive rate per segment and per persona |
| Cost KPI | time, money and tokens per strategy run |
| Baseline | <value, period, source> |
| Target | <value, by YYYY-MM-DD> |
| Check date | <YYYY-MM-DD> |
| Minimum n | `MIN_POSITIVES` and `MIN_MESSAGES` per segment, `MIN_NEW_DEALS` for an ICP change (set in `brain/company/kpis.md`) |
| Cadence | monthly, first working day |

## What this loop may change
- **On its own:** measure, rerun `icp-from-won-deals`, `persona`, `buying-signals` and `messaging-angles` as drafts, write proposals, mark angles and plays `unclear`.
- **Only after a yes:** a change to the approved ICP, personas, positioning, offer, prices or terms, anything that changes live copy or targeting.

## Data sources
| Number | Source |
|---|---|
| Positives by segment and persona | GTM GOAT `get_campaign_stats` and `list_conversations` for the month, tagged with the segment from `icp.md` |
| New won, lost and churned deals | CRM export or CRM tool |
| Signals before new wins | Research Agent `find_buying_signals`, `research` |
| Cost | tool credits, time log, token log |

## Each run
1. `brain-read`: `kpis.md`, `icp.md`, `personas.md`, `messaging.md`, learnings tagged `strategy`, open decisions.
2. Measure the main KPI and the positive rate per segment and persona for the month. Same definition as the baseline.
3. New wins and losses since the last run: below `MIN_NEW_DEALS` no ICP change is proposed, only noted.
4. Verdict per running change and per play in use: works, does not work, unclear (below minimum n or thresholds not set: unclear, extend).
5. At most three proposals to `brain/decisions/` (`status: proposed`), each with evidence, the change on yes and the learning on no. Typical: drop a segment, add a persona, retire an angle, try a play.
6. Report: result and input used (time, money, tokens).
7. `brain-write`: one row per verdict in `brain/learnings/`.

## After approval
- Implement only the approved change, one variable at a time, and note it in the decision file.
- `works` at the next check: the change becomes the new value in `brain/company/`.
- `does not work`: revert it and add a row to `does-not-work.md`.

## Skills this loop uses
[`icp-from-won-deals`](../skills/icp-from-won-deals/SKILL.md) · [`persona`](../skills/persona/SKILL.md) · [`buying-signals`](../skills/buying-signals/SKILL.md) · [`messaging-angles`](../skills/messaging-angles/SKILL.md) · [`hypothesis-testing`](../skills/hypothesis-testing/SKILL.md) · [`plays/`](../plays/README.md)

## Schedule
- **Claude Code:** `/loop` or a scheduled task: "run loops/strategy.md" monthly.
- **Codex and Cursor:** a cron job that starts the agent headless with the same instruction.
Nothing in this loop sends, publishes or changes live copy without approval.

## Run log
| Run | Verdict | Proposals | Approved | Report |
|---|---|---|---|---|
