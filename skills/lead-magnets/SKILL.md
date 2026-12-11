---
name: lead-magnets
description: 'Design and deliver lead magnets per offer: a useful asset for the reader (for example a short strategy with a list of companies that carry a real signal), delivered in the same thread after a positive reply, plus a scorecard check variant. Use for "build a lead magnet", after a positive reply that asks for more, or when a sequence needs an offer to reply to.'
---

# Lead magnets

A lead magnet earns a reply when it is useful on its own. It loses trust when it is padded or explains your internal process.

**Main KPI:** meetings per delivered magnet. **Efficiency:** time from positive reply to delivery. **Cadence:** per offer; reviewed monthly.

## One magnet per offer
For each offer in `brain/company/offer.md`, define the magnet: the reader's question it answers, the format, what it contains, how long it takes to read. Typical formats:
- **Strategy with a target list:** ICP, signals, approach, channels and an honest expectation for the reader's own offer, plus a list of companies that fit it.
- **Scorecard check:** a short self assessment with a score and a result per tier (see below).
- **Teardown or benchmark** built only from public sources with links.

## The signal rule
A target list contains only companies with a real, dated, sourced signal (`buying-signals`). Fewer than `N_MIN_SIGNAL_COMPANIES` such companies: do not deliver the list, report the honest count and offer the strategy part alone. **Never pad** with companies without a signal.

## Delivery after a positive reply
1. **Read the thread and history first** (`list_conversations`, CRM). Duplicate, running conversation, existing customer or open deal: hold and tell the human.
2. **Build** the magnet for this reader: research their offer (`enrich_company`, `research`), then the list (`pool_companies` or `build_list`, signal check per company, confirm costs first).
3. **Draft the reply in the same thread.** Never start a new thread. One question first, then the magnet as a link (not an attachment), then a meeting suggestion. Mirror the reader's form of address.
4. **Reader value, not process.** No tool names, internal steps, scores or costs in the magnet.
5. **A human approves** the draft and the link sharing. This skill never sends.

## Scorecard check variant
A quiz of 10 to 15 questions about the reader's situation, a score, three tiers with a different next step each, the lowest tier pointing to self help, the highest to a conversation. Questions measure readiness for your offer; each tier text uses an angle from `messaging.md`. Further reading: scorecard-marketing in [wondelai skills](https://github.com/wondelai/skills).

## Measure
Per magnet: delivered, meetings booked, time to delivery, the human's edits to the draft (a learning signal for tone). Below `MIN_POSITIVES` deliveries: `unclear`.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): campaigns, replies and conversations (`get_campaign_stats`, `list_leads`, `list_conversations`), companies and contacts (`get_companies`, `get_contacts`), knowledge assets (`wissen_asset_list`, `propose_wissen_change`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): company profiles and lists (`enrich_company`, `pool_companies`, `build_list`), signals (`find_buying_signals`), fit (`score_icp_fit`), open questions (`research`). Paid calls name their price first; confirm before you run them.
- **Without tools:** ask the human for exports (CRM deals as CSV, a reply list) and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/company/offer.md (magnet per offer) and, per delivery, brain/accounts/<company>.md` as a new dated value with `source` in the front matter; mark the old value `superseded`, never delete it. Statements without a source go to `brain/inbox/`. Delivery results go to `brain/learnings/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
