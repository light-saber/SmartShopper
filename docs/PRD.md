# SmartShopper — Product Requirements Document

**Version:** 1.0 (Final)
**Date:** 2026-05-11
**Status:** Approved — Ready for Implementation

---

## 1. Problem Statement

Comparing grocery prices across Zepto and Swiggy Instamart requires opening two apps, searching each item separately, and mentally tracking prices. SmartShopper collapses this into a single shopping list → price comparison → cart-add workflow inside Claude.

---

## 2. Goal

A Claude-native shopping agent that:
1. Accepts a full shopping list in natural language
2. Searches Zepto and Swiggy Instamart in parallel for every item simultaneously
3. Returns a normalized per-item price comparison table (price-per-unit for fair comparison)
4. Recommends "cheapest per item" (split) vs "best single platform" strategies
5. On user confirmation, adds each item to the right platform's cart in one shot

---

## 3. Implementation Model

**Runtime:** Claude Code (Claude agent with MCP tools)
**Invocation:** User opens Claude Code in `/Users/apple/Projects/SmartShopper` and types a shopping list. The `CLAUDE.md` in this directory instructs Claude to behave as SmartShopper automatically — no app server or separate process needed.

```
User opens Claude Code in SmartShopper/
  → CLAUDE.md loads → Claude is now SmartShopper
  → User: "1kg tomatoes, 500g paneer, 2L milk"
  → Claude fires MCP calls, compares, shows table, adds to cart
```

**MCP tools in scope:**

| Platform | MCP Prefix | Tools Used |
|---|---|---|
| Zepto | `mcp__057b968d-*` | `list_saved_addresses`, `select_saved_address`, `search_multiple_products`, `update_cart`, `view_cart` |
| Swiggy Instamart | `mcp__b436cf1c-*` | `get_addresses`, `search_products` (parallel), `update_cart`, `get_cart` |

---

## 4. Platform Capabilities

| Capability | Zepto | Swiggy Instamart |
|---|---|---|
| Batch search | Native (`search_multiple_products`) | Parallel `search_products` calls |
| Address required | Yes — `list_saved_addresses` + `select_saved_address` | Yes — `get_addresses` |
| Preferred address | L-343, Brigade Courtyard | L-343, Brigade Courtyard |
| Add to cart | `update_cart` with `productVariantId` + `storeProductId` | `update_cart` with `spinId` + `addressId` |
| View cart | `view_cart` | `get_cart` |

---

## 5. Primary User Flow

```
[Session Start — runs once, both in parallel]
  ├── Zepto:  list_saved_addresses → select address matching "L-343, Brigade Courtyard" → cache
  └── Swiggy: get_addresses → select address matching "L-343, Brigade Courtyard" → cache addressId

[Shopping List Input]
User: "1kg tomatoes, 500g paneer, 2L milk, Amul butter 100g"

  ├── Parse → [{tomato,1kg}, {paneer,500g}, {milk,2L}, {amul butter,100g}]
  │
  ├── [Fired concurrently]
  │     ├── Zepto:  search_multiple_products(["tomato 1kg", "paneer 500g", "milk 2l", "amul butter 100g"])
  │     └── Swiggy: search_products("tomato 1kg") ∥ search_products("paneer 500g") ∥ ...
  │
  ├── [Normalize] → price-per-unit for each result
  │
  ▼
[Comparison Table]

  Item              Zepto          Swiggy         Best
  ──────────────────────────────────────────────────────
  Tomato 1kg        🟢 ₹29/kg      ₹35/kg         Zepto
  Paneer 500g       ₹89 (₹178/kg)  🟢 ₹79 (₹158/kg) Swiggy
  Milk 2L           🟢 ₹98         ₹102            Zepto
  Amul Butter 100g  ₹55            🟢 ₹52          Swiggy
  ──────────────────────────────────────────────────────
  Total if all:     ₹271           ₹268

  Strategies:
  A) Cheapest per item  → Zepto: tomato + milk | Swiggy: paneer + butter = ₹257 (save ₹11)
  B) Best single platform → Swiggy all = ₹268
  C) Let me choose per item

[User picks strategy]
User: "A"

  ├── Zepto:  update_cart([{tomato}, {milk}])
  └── Swiggy: update_cart([{paneer}, {butter}], addressId)

  ✅ Zepto cart: Tomato 1kg, Milk 2L — ₹127
  ✅ Swiggy cart: Paneer 500g, Amul Butter 100g — ₹131
  💰 Total: ₹258 (saved ₹10 vs single platform)
```

---

## 6. Unit Normalization

Critical for fair comparison when platforms return different pack sizes.

**Rules:**
- All prices normalized to a canonical unit per category:
  - Weight items → ₹/kg
  - Volume items → ₹/litre
  - Count items (eggs, bread) → ₹/unit
- If requested quantity differs from available pack: pick closest pack, show actual pack size in table, flag with `*`
- Example: user asks "1kg paneer", Zepto has 200g pack at ₹36 → show "₹180/kg (200g pack)*"
- Normalized price drives the Best column; actual cart quantity added is whatever pack the platform stocks

---

## 7. Feature List — v1

### F1: Natural Language List Parsing
- Comma/newline/bullet separated lists
- Each item parsed to `{name, quantity, unit}` before search
- Colloquial → canonical: "2L milk" → "whole milk 2 litre", "atta 5kg" → "wheat flour 5kg"
- Branded items preserved: "Amul Taaza 1L" → search as-is

### F2: Parallel Batch Search
- Zepto: single `search_multiple_products` call for entire list
- Swiggy: one `search_products` call per item, all fired in parallel
- Timeout per platform: 8 seconds; if no response, show "Unavailable" for that platform
- No item search failure blocks the others

### F3: Price Comparison Table
- Columns: Item | Zepto (₹/unit) | Swiggy (₹/unit) | Best
- Show actual matched product name + pack size
- 🟢 marks cheapest per row
- "N/A" if platform has no result for that item
- Items within 2% of each other marked "~same"

### F4: Strategy Engine
After table, always show:
- **A) Cheapest per item** — split assignment, total cost, savings vs best single platform
- **B) Best single platform** — which platform wins and total
- **C) Manual** — user says "tomato from Swiggy, rest from Zepto"
- Delivery fees NOT factored in (raw item prices only)

### F5: Bulk Cart Add
- Strategy A/B: all cart calls fired simultaneously (Zepto batch + Swiggy batch in parallel)
- Strategy C: process item-by-item as user directs
- Confirm per platform: item names + cart total
- If an add fails: report which item failed, leave rest added, don't retry silently

### F6: Unified Basket View
- Triggered by "show basket" / "what's in my cart"
- Shows Zepto cart (`view_cart`) + Swiggy cart (`get_cart`) side by side
- Grouped by platform with subtotals
- Flags if any item has a cheaper alternative on the other platform

### F7: Session Init (automatic, one-time)
- On first shopping request: fetch addresses from both platforms in parallel
- Auto-select the address matching **"L-343, Brigade Courtyard"** on both — no prompt needed
- Cache selected address for the entire session on both platforms
- If address not found on a platform: surface the address list and ask user to pick once

---

## 8. Technical Architecture

```
CLAUDE.md (loaded automatically by Claude Code)
  │
  ├── Session Init [both platforms in parallel]
  │     ├── Zepto  list_saved_addresses → auto-select "L-343, Brigade Courtyard" → cache
  │     └── Swiggy get_addresses → auto-select "L-343, Brigade Courtyard" → cache addressId
  │
  ├── List Parser
  │     free text → [{name, qty, unit}, ...]
  │
  ├── Search Layer [parallel]
  │     ├── Zepto  → search_multiple_products([normalized queries])
  │     └── Swiggy → search_products(q1) ∥ search_products(q2) ∥ ...
  │
  ├── Price Normalizer
  │     result → {platform, product, pack_size, price, price_per_unit, variant_ids}
  │     picks best matching variant per platform per item
  │
  ├── Strategy Engine
  │     cheapest_per_item_total, best_single_platform, savings_delta
  │
  ├── Renderer
  │     markdown table + strategy options A/B/C
  │
  └── Cart Manager [parallel]
        ├── Zepto  → update_cart([{productVariantId, storeProductId, qty}...])
        └── Swiggy → update_cart([{spinId, qty}...], addressId)
```

---

## 9. Constraints

1. **Preferred address**: L-343, Brigade Courtyard — auto-selected on both Zepto and Swiggy at session start.
2. **Address fallback**: If "L-343, Brigade Courtyard" is not found on a platform, agent surfaces the list and asks once.
3. **Zepto cart is session-scoped**: Cart state does not persist across Claude conversations.
4. **No checkout**: Agent adds to cart only. User completes checkout in-app.
5. **Pack size mismatch**: Agent picks closest available pack and flags it — does not split packs.
6. **Zepto deviceId**: A stable `deviceId` string is needed for Zepto cart operations; hardcoded per session.

---

## 10. Out of Scope (v1)

- Delivery fee comparison
- Coupon/promo application
- Checkout / payment
- Recipe-to-list ("make biryani")
- Price alerts
- Non-grocery items

---

## 11. Success Metrics

| Metric | Target |
|---|---|
| Full list search (5 items, both platforms) | < 8 seconds |
| Items found on at least one platform | > 90% |
| Cart add success rate | > 95% |
| Correct cheapest recommendation | 100% (math, not opinion) |
