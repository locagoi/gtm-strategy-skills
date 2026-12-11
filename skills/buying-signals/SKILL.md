---
name: buying-signals
description: 'Find the buying signals that came before your won deals and positive replies, make them checkable (dated, sourced, no older than MAX_SIGNAL_AGE_MONTHS) and turn them into a list recipe. Use when lists are too broad, before a signal based campaign, or when a lead magnet needs companies with a real signal.'
---

# Buying signals

A signal is an observable event that makes a company more likely to buy now. It only counts if it is dated, has a source and actually preceded deals or positive replies.

**Main KPI:** positive rate of signal based lists against lists without a signal. **Cadence:** monthly.

## Steps
1. **Look back.** For every won deal and positive reply, find the event before it: hiring for a relevant role, funding, growth, new location, leadership change, succession, a tender, a technology change, public posts about the problem. Source and date for each (`find_buying_signals`, `research`, job boards, company register, news).
2. **Rank signals** by how often they preceded a win or positive reply, and how often the same signal appears in companies that never replied. A signal that is everywhere predicts nothing.
3. **Make each signal checkable.** Definition, where to look, maximum age (`MAX_SIGNAL_AGE_MONTHS`, set by you), what does not count. Example (invented): "Acme Inspection hires a second field sales rep: job post on its careers page, dated, still online."
4. **List recipe.** Segment from `icp.md` plus the signal: which source finds it (`build_list` with the signal in the ICP text, `pool_companies` plus a check column), expected share of companies that carry it.
5. **Verify on the source.** A signal date counts only if the date and company name appear on the source page. Generated or guessed dates are dropped. When the yield is low, report the honest count. Never pad a list.

## Output
A signal table: signal, definition, source, maximum age, wins and positives that followed it (n), occurrence in non repliers, list recipe.

## Check
Every signal row cites at least one deal or reply it preceded, or is marked `hypothesis`. No signal used in copy without a dated source for that very company.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): campaigns, replies and conversations (`get_campaign_stats`, `list_leads`, `list_conversations`), companies and contacts (`get_companies`, `get_contacts`), knowledge assets (`wissen_asset_list`, `propose_wissen_change`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): company profiles and lists (`enrich_company`, `pool_companies`, `build_list`), signals (`find_buying_signals`), fit (`score_icp_fit`), open questions (`research`). Paid calls name their price first; confirm before you run them.
- **Without tools:** ask the human for exports (CRM deals as CSV, a reply list) and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `the signal section of brain/company/icp.md` as a new dated value with `source` in the front matter; mark the old value `superseded`, never delete it. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
