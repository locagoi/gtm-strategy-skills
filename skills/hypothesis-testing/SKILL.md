---
name: hypothesis-testing
description: 'Plan, approve, run and evaluate one hypothesis at a time as a two arm test (copy, ICP, source, channel or magnet): required n per arm, runtime estimate, no peeking, verdict works / does not work / unclear, learning with evidence. Use for "what do we test next", "is this test conclusive", "how long must it run".'
---

# Hypothesis testing

Small volumes make most tests inconclusive. Plan the test so it can reach a verdict, or do not run it.

**Main KPI:** share of tests that reach the planned n per arm within the estimated runtime. **Cadence:** each test; reviewed by the loop.

## Steps
1. **Write the hypothesis:** "If we change X, the positive rate rises from p0 to p1." p0 and weekly volume come from a measurement over a fixed period, not from memory.
2. **Plan.** Exactly two arms, one variable. Required n per arm = the larger of `MIN_MESSAGES` and the sample size for the expected effect at 80 % power. Runtime = n per arm × 2 ÷ weekly volume. Longer than `MAX_TEST_WEEKS`: not testable at today's volume. Options: more volume per arm instead of more arms, a bolder change with a larger effect, a proxy metric (reply rate) clearly labelled as proxy, or park it.
3. **Queue.** At most one running test per sequence. Other sequences can run in parallel.
4. **Approval.** The human approves the test and the start date. New copy also needs approval before its first send.
5. **Run without peeking.** Interim numbers are not results.
6. **Evaluate** at the planned n: a winner only if the confidence intervals (Wilson) do not overlap. "No difference" only at the planned n. A missing arm in the data is an assignment problem, not a result.
7. **Learn.** Winner becomes a rule in the skill or copy that owns it. Loser is stopped. Both get a row with numbers, n and source.

## Output
`brain/decisions/<date>-test-<slug>.md` (hypothesis, arms, n, runtime, check date, approval) and on evaluation one row in `brain/learnings/`.

## Rules
Two arms. Main metric positive replies per contact. No claim without n. Volume and rate are measured again at start and at evaluation.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): campaigns, replies and conversations (`get_campaign_stats`, `list_leads`, `list_conversations`), companies and contacts (`get_companies`, `get_contacts`), knowledge assets (`wissen_asset_list`, `propose_wissen_change`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)): company profiles and lists (`enrich_company`, `pool_companies`, `build_list`), signals (`find_buying_signals`), fit (`score_icp_fit`), open questions (`research`). Paid calls name their price first; confirm before you run them.
- **Without tools:** ask the human for exports (CRM deals as CSV, a reply list) and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/learnings/works.md, does-not-work.md or unclear.md` as a new dated value with `source` in the front matter; mark the old value `superseded`, never delete it. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
