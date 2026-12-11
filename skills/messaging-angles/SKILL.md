---
name: messaging-angles
description: 'Pick and rank messaging angles from evidence: which angle produced positive replies per persona, with the proof that backs it and the words to avoid. Use before writing sequences, when reply rates drop, or to retire angles that do not work.'
---

# Messaging angles

An angle is the reason a message gives for replying. Rank angles by the positive replies they produced, not by taste.

**Main KPI:** positive rate per angle and persona. **Cadence:** monthly.

## Steps
1. **Collect sent messages and replies** (GTM GOAT `list_conversations`, sequence variants, `get_campaign_stats` per variant over a fixed period).
2. **Tag each message with its angle** (pain, outcome, signal, proof, question, peer comparison, contrarian insight). Tag the reply: positive, neutral, negative, out of office. Automated replies and invitation reactions are not positives.
3. **Rank** angles per persona by positive rate, with n. Below `MIN_MESSAGES` per angle: `unclear`.
4. **Proof per angle.** Each surviving angle needs one proof the reader can check (a public case, a number with a source, a named feature). No proof, no claim.
5. **Words to avoid**: phrases that drew negative replies or complaints, quoted with source.
6. **First lines.** Do not open with generated specifics about the reader that you cannot back with a source. Do not claim a shared history that is not documented.

## Output
Angle table per persona: angle, example line (invented, marked as example), positive rate, n, proof, status (`use`, `test`, `retire`).

## Check
Every `use` angle has n at or above `MIN_MESSAGES` and a proof. New angles enter as `test` through `hypothesis-testing`.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): campaigns, replies and conversations (`get_campaign_stats`, `list_leads`, `list_conversations`), companies and contacts (`get_companies`, `get_contacts`), knowledge assets (`wissen_asset_list`, `propose_wissen_change`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): company profiles and lists (`enrich_company`, `pool_companies`, `build_list`), signals (`find_buying_signals`), fit (`score_icp_fit`), open questions (`research`). Paid calls name their price first; confirm before you run them.
- **Without tools:** ask the human for exports (CRM deals as CSV, a reply list) and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/company/messaging.md` as a new dated value with `source` in the front matter; mark the old value `superseded`, never delete it. Statements without a source go to `brain/inbox/`. Retired angles go to `brain/learnings/does-not-work.md` with n. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
