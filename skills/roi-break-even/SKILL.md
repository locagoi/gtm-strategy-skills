---
name: roi-break-even
description: 'Calculate the return and break even from numbers the buyer gives you: work backwards from their revenue goal to meetings, positive replies, messages and cost, then return on margin. Use in sales calls, proposals and upsells, or when a buyer asks "does this pay off for us". Calculates only; sends nothing.'
---

# ROI and break even (customer view)

A return calculation is only credible if it uses the buyer's numbers and shows every assumption.

**Main KPI:** proposals with a ROI page that close, against those without. **Cadence:** per proposal.

## Inputs (from the buyer, each with its source)
Revenue goal per month or deals per month, average deal value, gross margin per deal or margin %, close rate per meeting, meetings per positive reply, period in months. Missing inputs are asked once or marked `ASSUMPTION` with your reasoning. Read the thread, CRM notes and call notes first; never ask what is already written there.

## Steps
1. **Work backwards.** Goal → deals → meetings (close rate) → positive replies (meeting rate) → messages (messages per positive) → contacts → capacity needed.
2. **Cost.** Your offer's cost for the period, plus the buyer's internal time. Use the buyer's figures or your published prices; never invent a discount.
3. **Return on margin, not revenue.** Margin earned ÷ total cost. Break even: the month in which cumulative margin covers cumulative cost.
4. **Three scenarios**: cautious, realistic, optimistic. Each input as a range, never a single forecast.
5. **Gate.** State plainly whether the realistic case reaches `MIN_ROI_MULTIPLE` and whether the cautious case breaks even. If not, say which input fails and what would have to change.
6. **Present** as one page or a short deck: inputs with sources, the chain, the three scenarios, the gate verdict, and "model calculation, not a commitment" on every calculation page.

## Rules
- Benchmarks only if they are public with a source or the buyer's own. No other customer's numbers.
- Never raise a rate to pass the gate.
- Drafts only. A human sends.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): campaigns, replies and conversations (`get_campaign_stats`, `list_leads`, `list_conversations`), companies and contacts (`get_companies`, `get_contacts`), knowledge assets (`wissen_asset_list`, `propose_wissen_change`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): company profiles and lists (`enrich_company`, `pool_companies`, `build_list`), signals (`find_buying_signals`), fit (`score_icp_fit`), open questions (`research`). Paid calls name their price first; confirm before you run them.
- **Without tools:** ask the human for exports (CRM deals as CSV, a reply list) and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/accounts/<buyer>.md (the model and its inputs; the buyer's numbers stay in your private repo)` as a new dated value with `source` in the front matter; mark the old value `superseded`, never delete it. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
