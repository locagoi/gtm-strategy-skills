---
name: persona
description: 'Write buyer personas from the people who actually signed, replied and objected: role and title variants, pain in their own words, trigger, objection, who decides and who influences. Use after icp-from-won-deals, when copy feels generic, or when replies come from unexpected roles.'
---

# Persona

A persona is useful only if it predicts who replies and what they say. Build it from replies, calls and signatures, not from a template.

**Main KPI:** positive rate per persona. **Cadence:** monthly with the strategy loop.

## Inputs
- `brain/company/icp.md` (approved segments). Without it, run `icp-from-won-deals` first.
- Who signed each won deal, who replied positively, who objected (GTM GOAT `list_conversations`, CRM contacts, `brain/meetings/`).
- Reply texts and call notes: the exact words people used.

## Steps
1. **Count roles.** For each segment: titles of signers, of positive repliers, of negative repliers. Group title variants into roles.
2. **Decider, influencer, user.** Who signed, who brought it in, who works with it daily. Size of company changes this: in small firms the owner is often all three.
3. **Pain in their words.** Quote the reply or call note verbatim with its source. Paraphrase is marked as such.
4. **Trigger.** What happened before they replied or bought (new role, hiring, growth, a failed tool, a lost deal). Link to `buying-signals`.
5. **Objection and answer.** The most frequent objection per persona and what moved the deal forward, with the deal as source.
6. **Where they are reachable.** Channel with the best positive rate for this persona from your own data; no data: `hypothesis`.
7. **Do not write to.** Roles that never reply or never buy, with n.

## Output per persona
Role and title variants · decider, influencer or user · pain (quotes) · trigger · objection and answer · best channel · n behind each line.

## Check
A persona with fewer than `MIN_POSITIVES` positive replies behind it is marked `hypothesis`. No invented quotes. The human confirms before copy uses a new persona.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): campaigns, replies and conversations (`get_campaign_stats`, `list_leads`, `list_conversations`), companies and contacts (`get_companies`, `get_contacts`), knowledge assets (`wissen_asset_list`, `propose_wissen_change`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): company profiles and lists (`enrich_company`, `pool_companies`, `build_list`), signals (`find_buying_signals`), fit (`score_icp_fit`), open questions (`research`). Paid calls name their price first; confirm before you run them.
- **Without tools:** ask the human for exports (CRM deals as CSV, a reply list) and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/company/personas.md` as a new dated value with `source` in the front matter; mark the old value `superseded`, never delete it. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
