# GTM Strategy Skills: positioning, offer, ICP and plays from your own evidence, for Claude Code, Codex and Cursor

**Your coding agent builds your go to market strategy from what actually happened: won and lost deals, positive replies and loss reasons. Not from a blank template.** Nine skills write positioning, offer, ICP, personas, buying signals, messaging angles, a customer side ROI, test plans and lead magnets into one shared company brain. A library of plays and a monthly loop keep them honest.

## Start here

1. **Sign up for GTM GOAT** to read your campaigns, replies and companies through MCP: [app.cegtec.net/register](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)
2. **Connect your agent.** Sign in runs through OAuth in the browser on first use. Clients without OAuth use the workspace key from **Extensions** in the web app ([docs](https://www.cegtec.net/en/gtm-goat/docs/interfaces/connecting-agents/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills)).

   **Claude Code**
   ```bash
   claude mcp add --transport http gtm-goat https://app.cegtec.net/api/mcp
   ```
   **Codex** (`~/.codex/config.toml`)
   ```toml
   [mcp_servers.gtm-goat]
   url = "https://app.cegtec.net/api/mcp"
   ```
   **Cursor** (`~/.cursor/mcp.json` or `.cursor/mcp.json`)
   ```json
   { "mcpServers": { "gtm-goat": { "url": "https://app.cegtec.net/api/mcp" } } }
   ```
3. **Optional: Research Agent** for company lists, contacts, enrichment and buying signals: sign up at [research-agent.net](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills) and connect it as described in [lead-research-skills](https://github.com/cegtec/lead-research-skills).
4. **Install the skills.**
   - **Claude Code:** `/plugin marketplace add locagoi/gtm-strategy-skills`, then `/plugin install gtm-strategy@gtm-strategy-skills`. Or copy `skills/*` into `.claude/skills/` of your project.
   - **Codex and Cursor:** clone the repo next to your project and add one line to `AGENTS.md` (Codex) or a rule in `.cursor/rules/` (Cursor): "For strategy work, read and follow `gtm-strategy-skills/skills/<name>/SKILL.md`."
5. **First command:** `icp-from-won-deals`. It reads your won and lost deals and writes `brain/company/icp.md`. Every other skill builds on it.

The skills also work without any tool: they then ask you for exports (CRM deals, reply lists) and mark every gap.

> This describes a way of working, not a promise of results.

## The skills

| Skill | Writes | Evidence it needs |
|---|---|---|
| [`icp-from-won-deals`](skills/icp-from-won-deals/SKILL.md) | `brain/company/icp.md` | won, lost and churned deals; positive replies per segment |
| [`persona`](skills/persona/SKILL.md) | `brain/company/personas.md` | who signed, who replied, call notes |
| [`buying-signals`](skills/buying-signals/SKILL.md) | signal section of `icp.md` | the event before each won deal and positive reply |
| [`positioning`](skills/positioning/SKILL.md) | `brain/company/positioning.md` | what customers used before, why they switched |
| [`offer`](skills/offer/SKILL.md) | `brain/company/offer.md` (as a proposal) | outcomes delivered, objections, loss reasons |
| [`messaging-angles`](skills/messaging-angles/SKILL.md) | `brain/company/messaging.md` | reply texts by angle, positive rate by angle |
| [`roi-break-even`](skills/roi-break-even/SKILL.md) | a model for one buyer, in `brain/accounts/` | the buyer's own numbers, marked assumptions |
| [`hypothesis-testing`](skills/hypothesis-testing/SKILL.md) | `brain/decisions/`, `brain/learnings/` | a measured baseline and weekly volume |
| [`lead-magnets`](skills/lead-magnets/SKILL.md) | a magnet per offer, a delivery draft | companies with a real, dated signal |

Plus [`plays/`](plays/README.md), a library of go to market plays with an evidence level each, and [`loops/strategy.md`](loops/strategy.md), the monthly loop that updates ICP, personas and plays from new wins and losses.

## How it differs from a template

- **Evidence first.** Every statement carries a source (deal, reply, call note, tool run). A statement without one is written as `hypothesis`, never as a fact.
- **One brain.** All skills read and write the same `brain/` folder as [gtm-agent-team](https://github.com/locagoi/gtm-agent-team): strategy skills fill `brain/company/`, outbound and sales skills write `brain/learnings/` and `brain/meetings/`. If you do not use that repo, the skills create the folders they need.
- **Nothing goes live without you.** The skills write files and drafts. Changing prices, publishing copy, enrolling or sending stays with the human.
- **Unclear is an answer.** Below your minimum n the verdict is "unclear, extend", never a claimed success.

## The loop

```
won / lost deals, replies, loss reasons
  -> icp-from-won-deals, persona, buying-signals
  -> positioning, offer, messaging-angles
  -> hypothesis-testing (one variable, two arms)
  -> measure on the check date: works / does not work / unclear
  -> brain/learnings -> next month's strategy run
```

## Further reading

General frameworks these skills apply to your own evidence (MIT licensed, linked, not copied): [wondelai skills](https://github.com/wondelai/skills) with obviously-awesome (positioning), hundred-million-offers (offer), storybrand-messaging and scorecard-marketing.

## Runs in GTM GOAT

These modules run natively in GTM GOAT; with any agent via the GTM GOAT MCP. They live in the canonical repo [gtm-outbound-skills](https://github.com/locagoi/gtm-outbound-skills):

- [01-knowledge-from-customer-data](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/modules/01-knowledge-from-customer-data.md) (module): ICP, persona, offer and proof from real customer data
- [02-playbook-and-workspace-map](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/modules/02-playbook-and-workspace-map.md) (module): playbook with pinned knowledge and its tables

## Related repos

[gtm-agent-team](https://github.com/locagoi/gtm-agent-team) (hub, brain and loops) · [gtm-outbound-skills](https://github.com/locagoi/gtm-outbound-skills) (build and run campaigns) · [lead-research-skills](https://github.com/cegtec/lead-research-skills) (lists and contacts) · [ai-search-skills](https://github.com/locagoi/ai-search-skills) · [agent-friendly-website](https://github.com/locagoi/agent-friendly-website)

**Powered by GTM GOAT:** your campaigns, replies and a hosted brain with a knowledge graph in one place. [Sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=gtm-strategy-skills).

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md). MIT, see [LICENSE](LICENSE).
