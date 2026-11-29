# LLM API prices (open data)

Official LLM API prices for 107 models from 12 providers, with a link to the provider's own pricing page for every price.
Free to use, no registration. Maintained by the LLM Cost team at [llmcost.tech](https://llmcost.tech).

- Live file: <https://llmcost.tech/prices.json> (same content as `prices.json` here)
- Browse and compare: <https://llmcost.tech/pricing-data>, calculator: <https://llmcost.tech>
- License: [CC BY 4.0](LICENSE)

## Files

| File | What it is |
|---|---|
| `prices.json` | Full dataset: providers, models, prices, source links, notes |
| `prices.csv` | Flat table of the same prices (one row per model) |
| `CHANGELOG.md` | Price changes and added models, newest first |

## Fields (per model)

| Field | Meaning |
|---|---|
| `provider`, `id`, `slug`, `name` | Provider key, model id, URL slug on llmcost.tech, display name |
| `inputPer1M`, `outputPer1M` | USD per 1M input / output tokens (standard rate) |
| `cachedInputPer1M` | USD per 1M cached input tokens, where the provider offers prompt caching (otherwise null) |
| `batchInputPer1M`, `batchOutputPer1M` | USD per 1M tokens in the provider's batch mode, where offered (otherwise null) |
| `contextTokens`, `minCacheTokens` | Context window and minimum cacheable prompt size, where the provider publishes them |
| `checkedAt` | Date we last compared this row with the provider's page |
| `sourceUrl` | The official provider page the price comes from |
| `notes` | Conditions that apply (promotional prices, prompt-length tiers, regions) |

The top-level `updatedAt` is the most recent `checkedAt` in the file.

## How fresh is it

Prices are transcribed by hand from official provider pages, with no fixed schedule. Check `checkedAt` on each row and follow
`sourceUrl` before relying on a number. This is reference data, provided as is, and may be outdated or wrong.

## Use and attribution

You may copy, redistribute and build on the data, commercially too, as long as you give credit. Suggested wording:

> LLM API prices: llmcost.tech (https://llmcost.tech/pricing-data), CC BY 4.0

Prices are facts published by each provider. The license covers our compilation and our own notes and calculations; it does not
grant any rights in provider content or trademarks. Model and company names belong to their owners and are used only to identify
products. llmcost.tech is not affiliated with or endorsed by any provider.

## Corrections

Found a wrong or stale price? Open an issue with the model id and the provider page that shows the right number, or write to
hello@llmcost.tech.
