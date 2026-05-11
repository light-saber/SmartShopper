# SmartShopper

Compare grocery prices across Zepto and Swiggy Instamart instantly. Give it a shopping list, get a price comparison table, pick the cheapest strategy, and add everything to cart — without opening a single app.

## How it works

SmartShopper runs entirely inside Claude Code. The `CLAUDE.md` in this repo turns Claude into a shopping agent that:
1. Searches both platforms in parallel for every item in your list
2. Normalizes prices to ₹/kg or ₹/litre for a fair comparison
3. Recommends the cheapest split or single-platform strategy
4. Adds items to the right cart(s) in one shot

No server. No build step. No API keys in this repo.

## Prerequisites

1. **Claude Code CLI** — install from [claude.ai/code](https://claude.ai/code)
2. **Zepto MCP** — connect via Claude Code MCP settings
3. **Swiggy Instamart MCP** — connect via Claude Code MCP settings
4. Saved delivery address on both apps (the agent auto-selects your preferred address)

## Usage

```bash
cd SmartShopper
claude
```

Then just type your shopping list:

```
1kg tomatoes, 500g paneer, 2L milk, Amul butter 100g
```

The agent will:
- Search both platforms simultaneously
- Show a price comparison table with ₹/unit normalization
- Offer three strategies (cheapest per item / best single platform / manual)
- Add to cart once you confirm

### Other commands

```
show basket          # view both carts side by side
how much is milk?    # single item lookup
```

## Example Output

```
| Item            | Zepto           | Swiggy          | Best   |
|-----------------|-----------------|-----------------|--------|
| Tomato 1kg      | 🟢 ₹29 (₹29/kg) | ₹35 (₹35/kg)    | Zepto  |
| Paneer 500g     | ₹89 (₹178/kg)   | 🟢 ₹79 (₹158/kg)| Swiggy |
| Milk 2L         | 🟢 ₹98 (₹49/L)  | ₹102 (₹51/L)    | Zepto  |
| Amul Butter 100g| ₹55 (₹550/kg)   | 🟢 ₹52 (₹520/kg)| Swiggy |
|                 | Total: ₹271     | Total: ₹268     |        |

Strategies:
A) Cheapest per item → Zepto: Tomato + Milk | Swiggy: Paneer + Butter = ₹257 (saves ₹11)
B) Best single platform → Swiggy for all = ₹268
C) Manual → Tell me which platform for each item
```

## What stays local (never commit)

Your MCP credentials and auth tokens live in `~/.claude/` on your machine — they are not part of this repo and should never be committed.

## Scope (v1)

- ✅ Zepto + Swiggy Instamart price comparison
- ✅ Full shopping list in one query
- ✅ Price-per-unit normalization
- ✅ Split or single-platform strategy
- ✅ Bulk cart add
- ✅ Unified basket view
- ❌ Checkout (complete in-app)
- ❌ Delivery fee comparison
- ❌ Coupons / promos
