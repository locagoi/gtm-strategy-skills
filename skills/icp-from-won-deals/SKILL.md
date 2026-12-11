---
name: icp-from-won-deals
description: 'Derive the ideal customer profile from won, lost and churned deals, weighted by recurring revenue and retention, clustered into a few segments and checked against reply data. Use for "who is our ICP", "which segment should we target", before a new campaign or monthly with new deals.'
---

# ICP from won deals

An ICP written from a template describes who you would like to sell to. This skill describes who actually buys, stays and pays.

**Main KPI:** share of new recurring revenue explained by the defined segments. **Cadence:** monthly, or when `MIN_NEW_DEALS` new won deals have come in.

## Inputs
1. **Won deals** (CRM export or CRM tool): company, deal value, recurring or one off, start date, still a customer, who signed, how the deal started (channel, trigger).
2. **Lost and churned deals** with the loss reason in the buyer's words.
3. **Reply data per segment:** messages sent, positive replies (GTM GOAT `get_campaign_stats` with a fixed period, never a cumulative total read as a daily value). Reactions to a connection request are not positive replies.

## Steps
1. **Attributes per customer.** Research each won account (website, company register, `enrich_company`): industry, business model, headcount, revenue band, country, sales model, go to market maturity, buyer role, trigger, channel, deal size, retention, result. Every attribute gets a source. No source: `unknown`. Never guess.
2. **Weight.** Recurring revenue, retention and delivered result count. One off projects are listed separately and left out of the ICP.
3. **Cluster** into three to five segments. Your own guesses about segments are checked, not adopted. A cluster with fewer than `MIN_CUSTOMERS_PER_SEGMENT` customers is marked `thin`.
4. **Compare with replies.** Where won deals and positive replies point to different segments, name the gap. It is the most useful finding of this skill.
5. **Anti ICP** per segment from lost and churned deals and complaints: who to exclude and why.
6. **Hard and soft criteria.** Hard: exclusion rules (industry, size, country, business model). Soft: priority signals.

## Output
A table customer, attributes, segment; below it each cluster with n, share of new recurring revenue, positive rate, and the gap to replies. Example layout with invented values for Acme Inspection: see the `_example-acme.md` files of the brain template.

## Check before you report
Each customer row has a source per attribute or `unknown`; share of revenue per segment is calculated, not estimated; one off projects are shown separately. **The human picks the segments** before `persona`, `positioning` or any campaign uses them.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): campaigns, replies and conversations (`get_campaign_stats`, `list_leads`, `list_conversations`), companies and contacts (`get_companies`, `get_contacts`), knowledge assets (`wissen_asset_list`, `propose_wissen_change`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): company profiles and lists (`enrich_company`, `pool_companies`, `build_list`), signals (`find_buying_signals`), fit (`score_icp_fit`), open questions (`research`). Paid calls name their price first; confirm before you run them.
- **Without tools:** ask the human for exports (CRM deals as CSV, a reply list) and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/company/icp.md` as a new dated value with `source` in the front matter; mark the old value `superseded`, never delete it. Statements without a source go to `brain/inbox/`. Rejected segments go to `brain/decisions/` with the reason. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
