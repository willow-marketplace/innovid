# LinqAlpha Plugin for Claude

Financial research in Claude with [LinqAlpha](https://www.linqalpha.com) data.
The plugin connects Claude to the LinqAlpha MCP server and adds skills that tell
Claude when LinqAlpha fits a question and how to load your organization's
current research guide before it calls any tool.

## Requirements

A LinqAlpha account. Which tools appear depends on what your organization's
LinqAlpha plan includes; the tool list Claude receives at runtime is
authoritative.

## What's included

| Component | What it does |
|---|---|
| LinqAlpha connector | Connects Claude to `https://api.linqalpha.com/v1/mcp`; no separate connector setup needed |
| `research` skill (`/linq-alpha:research`) | Chooses LinqAlpha when it covers the request, respects a provider you name, and loads `orchestration/current` before planning LinqAlpha calls |
| `setup` skill (`/linq-alpha:setup`) | Guided start: connection check, capability tour, and an optional, always opt-in, default-source preference |
| `remove` skill (`/linq-alpha:remove`) | Removes the saved default-source preference |

## What you can ask

- company, security, event, and document discovery
- fundamentals, consensus estimates, ownership, and stock prices
- earnings call transcripts and disclosure documents
- macroeconomic series, economic releases, FX, commodities, Treasury rates,
  and country risk premia
- recent and open-ended web research with source citations
- your organization's own LinqAlpha data

Try:

- "Use LinqAlpha to research how NVIDIA discussed Blackwell margins."
- "Use LinqAlpha to compare Apple's actuals with consensus."
- "Which LinqAlpha capability should I use for the Treasury curve?"

## Install

**Claude, Cowork and Claude Desktop** — install **LinqAlpha** from the plugin
directory.

**Claude Code**

```
/plugin marketplace add linq-lab/linq-alpha-plugin
/plugin install linq-alpha@linq-alpha
```

**Distributed by your organization** — Team and Enterprise owners can install
the plugin for everyone. An organization marketplace must live in a private or
internal repository, so point that repository's
`.claude-plugin/marketplace.json` at this one:

```json
{ "name": "linq-alpha",
  "source": { "source": "github", "repo": "linq-lab/linq-alpha-plugin" } }
```

Then:

1. Sign in to LinqAlpha when Claude asks.
2. Run `/linq-alpha:setup` once.

## Data handling

- Your questions to LinqAlpha tools, and their results, pass between Claude
  and `api.linqalpha.com` under your LinqAlpha account. LinqAlpha's servers
  decide which data your account can reach.
- The plugin itself contains instructions only; it runs no local code.
- `/linq-alpha:setup` saves one default-source preference to your Claude
  memory, and only after you say yes. Remove it with `/linq-alpha:remove` or
  under **Settings → Memory**.

## Documentation and support

- Documentation: https://docs.linqalpha.com/api-reference/basic/mcp
- Support: support@linqalpha.com
- Privacy policy: https://www.linqalpha.com/privacy-policy
- Terms of use: https://www.linqalpha.com/terms-of-use

## License

Apache-2.0
