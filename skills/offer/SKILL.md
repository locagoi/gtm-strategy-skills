---
name: offer
description: 'Shape the offer from evidence: the outcome buyers paid for, the obstacles that stopped them, the components that remove each obstacle, risk reversal, naming and scope. Use for "make the offer more compelling", "why do prospects say it is too expensive", or before a new package. Writes a proposal; prices and terms are decided by the human.'
---

# Offer

An offer is the dream outcome, made believable, fast and easy. Build it from what won deals bought and what lost deals feared.

**Main KPI:** share of proposals that close. **Efficiency:** time from first call to signature. **Cadence:** quarterly or after `MIN_LOST_DEALS` new losses.

## Inputs
- `positioning.md`, `icp.md`, `personas.md`.
- Won deals: what result did the customer get, by when, with which proof?
- Lost deals and stalled proposals: objections and loss reasons in the buyer's words.
- Your current offer and terms (read only).

## Steps
1. **Dream outcome** in the buyer's words, from won deals.
2. **Value levers.** For each: how to raise perceived likelihood of success (proof, references with permission, a measured result), and how to cut time to value and effort (done for them, onboarding, templates).
3. **Obstacles to components.** List every obstacle from lost deals and objections. Each obstacle gets one component of the offer that removes it. An obstacle without a component is a gap.
4. **Risk reversal.** A guarantee or a staged start that you can actually keep. Write the exact condition. If you cannot measure the condition, do not promise it.
5. **Name** the package after the outcome, not after the service.
6. **Scope and terms.** What is included, what is not, minimum term, start. Pricing logic only (value, anchor, terms); concrete prices are set by the human.
7. **Score the current offer** from 0 to 10 against these steps and list what is missing.

## Output
Offer proposal: outcome, components mapped to obstacles, risk reversal with condition, name, scope. Each line with a source.

## Rules
- This skill never changes prices or terms. It writes a proposal to `brain/decisions/`; the human approves it.
- Never promise what you cannot measure. Never give the service away to get a meeting.
- Further reading: hundred-million-offers in [wondelai skills](https://github.com/wondelai/skills).

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): campaigns, replies and conversations (`get_campaign_stats`, `list_leads`, `list_conversations`), companies and contacts (`get_companies`, `get_contacts`), knowledge assets (`wissen_asset_list`, `propose_wissen_change`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): company profiles and lists (`enrich_company`, `pool_companies`, `build_list`), signals (`find_buying_signals`), fit (`score_icp_fit`), open questions (`research`). Paid calls name their price first; confirm before you run them.
- **Without tools:** ask the human for exports (CRM deals as CSV, a reply list) and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/company/offer.md (only after approval; before that `brain/decisions/<date>-offer.md`)` as a new dated value with `source` in the front matter; mark the old value `superseded`, never delete it. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
