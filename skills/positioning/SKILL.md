---
name: positioning
description: 'Position your product from evidence: competitive alternatives buyers actually used, unique attributes, the value they enable, best fit customers and the market category, ending in one positioning sentence. Use for "how should we position", when prospects do not get what you do, or before rewriting a homepage.'
---

# Positioning

Positioning is what buyers compare you with. Ask them, do not guess.

**Main KPI:** positive rate in the target ICP after the new positioning reaches copy (measured by the strategy loop). **Cadence:** quarterly, or when win reasons change.

## Inputs
- `icp.md` and `personas.md` from `brain/company/`.
- Won deals: what did they use before? Why did they switch? Call notes, onboarding notes, reply texts.
- Lost deals: what did they choose instead and why?
- Your current website and sales material (read only).

## Steps (the positioning canvas)
1. **Competitive alternatives.** What buyers would do without you, including doing nothing, doing it by hand, hiring someone, or an agency. Source each from a deal or call. If you have no interviews yet, plan them: ask `MIN_INTERVIEWS` happy customers what they used before and why they switched. Until then mark the column `hypothesis`.
2. **Unique attributes.** What only you do compared with those alternatives. Each with proof (a feature that exists, a result with a source).
3. **Value.** What each attribute enables for the buyer, grouped into at most three themes.
4. **Best fit.** Who cares most about that value: link to the ICP segments with the highest won value and retention.
5. **Market category.** The frame in which your value is obvious. Prefer a subcategory of something buyers already know over a new category they must learn.
6. **Tailwinds.** Market changes that make the value more urgent, each with a public source.
7. **One sentence.** "For [who] who [need], [product] is a [category] that [key value]. Unlike [alternative], it [difference]."
8. **Score the current pages** (optional). Per page: does the first screen name the category, the best fit customer and the value? Score from 0 to 10 with the missing pieces listed. Rewrites are proposals, never published by this skill.

## Output
The canvas as a table with a source per cell, the sentence, and up to three text proposals for the most visible pages.

## Check
No cell without a source or the `hypothesis` mark. The human decides the category and the sentence. Further reading: obviously-awesome and storybrand-messaging in [wondelai skills](https://github.com/wondelai/skills).

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): campaigns, replies and conversations (`get_campaign_stats`, `list_leads`, `list_conversations`), companies and contacts (`get_companies`, `get_contacts`), knowledge assets (`wissen_asset_list`, `propose_wissen_change`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): company profiles and lists (`enrich_company`, `pool_companies`, `build_list`), signals (`find_buying_signals`), fit (`score_icp_fit`), open questions (`research`). Paid calls name their price first; confirm before you run them.
- **Without tools:** ask the human for exports (CRM deals as CSV, a reply list) and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/company/positioning.md` as a new dated value with `source` in the front matter; mark the old value `superseded`, never delete it. Statements without a source go to `brain/inbox/`. Text proposals go to `brain/decisions/` with `status: proposed`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
