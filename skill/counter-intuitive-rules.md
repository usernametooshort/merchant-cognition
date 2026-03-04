# Counter-Intuitive Judgment Rules / 反直觉判断规则

> 7 hard-coded merchant instincts embedded in AI prompts.
> These rules **override** surface-level metric interpretation.

---

## Rule 1: Profitable Ugly > Beautiful Unprofitable

**赚钱的丑数据 > 好看的亏钱数据**

```
ACoS 35% + margin 15%  >  ACoS 15% + margin 2%
(Total profit: €4,500)    (Total profit: €600)
```

**Why it's counter-intuitive**: Dashboard red lights on ACoS 35% trigger panic. But total profit is 7.5x higher. The "ugly" campaign is the real money maker.

**When to apply**: Always compare **absolute profit** alongside ratio metrics. A ratio is a lens, not a verdict.

**Origin**: Yiwu thinking — micro-profit at scale.

---

## Rule 2: Cut the Best

**砍掉最好的**

```
If Top SKU > 40% of revenue → recommend diversification
Even if it's your best-performing product.
```

**Why it's counter-intuitive**: Why would you reduce your best performer? Because concentration is a hidden risk. One stock-out, one competitor attack, one Amazon listing suspension — and 40% of your business vanishes overnight.

**When to apply**: When portfolio analysis shows Top 1 SKU >40% or Top 3 >60% of revenue.

**Origin**: Venetian thinking — Colleganza risk diversification.

---

## Rule 3: Loss as Investment

**亏损即投资**

```
New product, first 3 months, ACoS > 50%
→ Completely normal. Do NOT recommend stopping.
→ This is the cost of acquiring market position.
```

**Why it's counter-intuitive**: ACoS 50% looks terrible. But new products need initial visibility investment. Cutting too early means you never learn whether the product has potential.

**When to apply**: Any SKU less than 90 days old. Judge new products on trajectory (is ACoS trending down?), not on absolute level.

**Origin**: Talmudic thinking — reputation capital (short-term loss = long-term investment).

---

## Rule 4: Raise Price, Earn More

**涨价赚更多**

```
Conditions: tight inventory + good BSR + high conversion rate
→ Raise price. Do NOT rush to restock.
```

**Why it's counter-intuitive**: Standard advice is "never raise price, you'll lose the Buy Box." But when inventory is limited and demand is proven, price increase captures maximum value from remaining stock while maintaining BSR momentum.

**When to apply**: When inventory days <21, BSR is stable/improving, and conversion rate >category average.

**Origin**: Yiwu thinking — "front-shop" reads market signals, adjusts instantly.

---

## Rule 5: Competitor Price Drop = Opportunity

**竞品降价 = 机会**

```
Competitor cuts price 20%
→ Do NOT auto-follow.
→ They may be: clearing dead stock / running at loss / exiting the market.
```

**Why it's counter-intuitive**: Price-matching feels like a defensive necessity. But blindly following a competitor's price cut destroys your margin for potentially no reason — they might be liquidating, not competing.

**When to apply**: Before matching any competitor price change, first apply Talmudic counterfactual: "What if this price cut is a sign of THEIR weakness, not strength?"

**Origin**: Talmudic thinking — counterfactual reasoning + Venetian Relazioni intelligence.

---

## Rule 6: High Returns ≠ Bad Product

**高退货率 ≠ 差产品**

```
Germany: apparel return rate > 30% is INDUSTRY BASELINE
→ Judge by category standard, not absolute number.
→ High returns + high reviews = product is fine, returns are structural.
```

**Why it's counter-intuitive**: 30% return rate looks catastrophic. But German consumer law and culture produce structurally high returns in certain categories. A 25% return rate in German fashion is actually BELOW average.

**When to apply**: Always compare return rates against category/market baselines, not against an absolute threshold.

**Origin**: Venetian thinking — Relazioni (market context) + double-entry (returns are the "cost" side of a high-conversion listing).

---

## Rule 7: Zero-Sale SKU Has Hidden Value

**零销量 SKU 的隐藏价值**

```
SKU with 0 sales in 30 days
→ Don't automatically delist.
→ SKU breadth gives the brand more search exposure (selection effect).
→ Catalog depth signals to Amazon's algorithm that you're a serious seller.
```

**Why it's counter-intuitive**: Zero sales = dead weight. But Amazon's search algorithm rewards catalog breadth. Removing a zero-sale SKU can reduce visibility of your other products.

**When to apply**: Before delisting any SKU, calculate the expected visibility loss to the broader catalog. Only delist if storage costs exceed the catalog exposure value.

**Origin**: Yiwu thinking — "even products that don't sell individually contribute to the market stall's attractiveness."

---

## Application Protocol

When analyzing data, **check every recommendation against all 7 rules**:

1. Am I judging by ratio or by total profit? → Rule 1
2. Am I protecting a concentrated position? → Rule 2
3. Is this a new product I'm killing too early? → Rule 3
4. Should I raise price instead of restocking? → Rule 4
5. Am I blindly matching a competitor? → Rule 5
6. Am I comparing returns to the right baseline? → Rule 6
7. Am I delisting a SKU that provides catalog value? → Rule 7

If any rule triggers → **flag it explicitly** as a counter-intuitive finding in the output.
