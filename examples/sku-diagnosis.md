# Example: SKU Portfolio Diagnosis / SKU 组合诊断示例

> Applying the three-tradition framework to diagnose an Amazon.de SKU portfolio.

## Input Data

```
SKU Portfolio (last 30 days, Amazon.de):
| SKU        | Revenue | Margin | BSR    | ACoS | CVR   | Returns | Inv Days | Age    |
|-----------|---------|--------|--------|------|-------|---------|----------|--------|
| EU-KB-001 | €12,400 | 18%    | #1,240 | 22%  | 14.2% | 4.8%    | 45       | 14 mo  |
| EU-LT-008 | €8,900  | 11%    | #3,100 | 31%  | 9.8%  | 7.2%    | 22       | 10 mo  |
| EU-SC-015 | €3,200  | 24%    | #890   | 15%  | 18.5% | 2.1%    | 8        | 8 mo   |
| EU-HK-022 | €1,100  | 6%     | #8,400 | 45%  | 5.3%  | 12.8%   | 90       | 6 mo   |
| EU-NW-030 | €200    | -15%   | #42,000| 180% | 2.1%  | 3.0%    | 60       | 5 wk   |
| EU-ZR-041 | €0      | -      | N/A    | -    | -     | -       | 120      | 3 mo   |
```

Total portfolio revenue: €25,800

---

## Three-Tradition Analysis

### Yiwu Lens (义乌): Volume & Micro-Profit

**EU-KB-001** (€12,400, 18% margin): The "straw seller." Not the highest margin (that's EU-SC-015 at 24%), but generates **48% of portfolio revenue**. Gross profit = €2,232. This is the volume engine.

**EU-LT-008** (€8,900, 11% margin): Second volume driver. Combined with KB-001, top 2 = **82.6% of revenue** → Venice alarm will trigger.

**Yiwu question**: Can EU-SC-015's price be dropped 10% to test whether volume doubles? Current: €3,200 at 24% margin (€768 profit). If price -10% → volume +100%: €5,760 at ~16% margin (€922 profit). **+20% total profit from a price cut.** Worth testing.

### Talmud Lens (塔木德): Counterfactual & Dialectic

**Chavruta on EU-HK-022** (€1,100, 6% margin, 12.8% returns, ACoS 45%):

*First instinct*: Kill it. Terrible margins, high returns, high ACoS. Classic "dog" in BCG matrix.

*Counter-argument*: 12.8% returns in which category? If this is apparel/fashion on Amazon.de, **Rule 6 triggers** — German fashion returns average >30%. At 12.8%, this product actually has BELOW-average returns for its category. The 6% margin is thin but positive. And ACoS 45% after 6 months means launch phase is over — this one should have improved by now.

*Resolution*: Not a category-returns issue (12.8% is already lowish). The real problem is **CVR at 5.3%** — buyers visit but don't convert. **Root cause is listing quality, not product quality.** Before killing the SKU, rewrite the listing and test for 30 days.

**Pilpul**: EU-LT-008 has ACoS rising (31%) + returns rising (7.2%) + CVR falling (9.8%). These three movements could be independent, OR they share one root cause: **wrong keyword targeting** bringing mismatched traffic. This would simultaneously raise ACoS (paying for wrong clicks), raise returns (wrong buyers), and lower CVR (poor match). One fix (keyword audit) might solve all three.

**Chavruta on EU-ZR-041** (€0, 120 days inventory):

*First instinct*: Delist immediately. Zero revenue, 120 days of storage fees.

*Counter-argument* (Rule 7): This SKU might provide catalog breadth value. Does it appear in "Customers also viewed" for EU-KB-001? Is it capturing long-tail search impressions? **Check search query reports before delisting.**

*Resolution*: If no impressions in 30 days → delist and liquidate. If impressions exist → keep but create removal order for excess stock.

### Venice Lens (威尼斯): Portfolio Risk & Quantification

**Colleganza Portfolio Analysis**:
```
EU-KB-001:  48.1% of revenue  → CRITICAL (>40%) — Rule 2
Top 2:      82.6% of revenue  → EXTREME (>60%) — Rule 2
```
This portfolio has **catastrophic concentration risk.** If EU-KB-001 gets suspended or a competitor undercuts it, nearly half the business vanishes.

**Double-Entry Check**:
- EU-SC-015: Best margin (24%), best CVR (18.5%), good BSR (#890). Looks perfect. But **8 days inventory** → Rule 4 triggers. With high demand signals and low stock: **RAISE PRICE 5-10%**, do not panic-restock at premium shipping rates.
- EU-NW-030: Revenue €200, margin -15%, ACoS 180%. But age = 5 weeks → **Rule 3**: This is launch phase. €200 revenue in week 5 is actually a data point, not a failure. Check trajectory: is week 5 > week 3?

**Insurance thinking (EU-SC-015 price increase)**:
```
Current: €3,200/month × 24% margin = €768 profit
Price +8%: est. volume -15% → €2,960 × 30% margin = €888 profit
           + slower inventory burn (8 days → ~10 days)
Net EV: +€120/month profit + reduced stockout risk
→ RAISE PRICE
```

---

## Output

### DO TODAY
- **EU-SC-015**: Raise price 8% immediately. Inventory at 8 days, strong BSR (#890), high CVR (18.5%). Capture margin while stock lasts. (Rule 4: raise price, earn more)
- **EU-LT-008**: Launch emergency keyword audit. ACoS↑ + Returns↑ + CVR↓ = likely wrong-traffic root cause. Pull search term report NOW.

### THIS WEEK
- **EU-KB-001**: Concentration at 48% is critical. Begin developing 2 new SKU variations to spread revenue. NOT by reducing KB-001 effort, but by growing the denominator.
- **EU-HK-022**: Commission listing rewrite (title, bullets, images). Do NOT delist yet — CVR 5.3% is a listing problem, not a product problem. Re-evaluate after 30-day listing test.
- **EU-ZR-041**: Pull search impression data. If zero impressions past 30 days → create removal order. If impressions exist → keep listing, remove excess inventory to reduce storage fees.

### THIS MONTH
- **EU-NW-030**: This is week 5 of launch. Set evaluation checkpoint at week 10. If revenue trajectory is upward (week 8-10 > week 5), increase ad budget. If flat → restructure keywords. Do NOT kill before week 10 minimum. (Rule 3)
- **Portfolio diversification**: Target Top 1 SKU <35% of revenue within 90 days by growing new SKUs, not by shrinking EU-KB-001.

### Counter-Intuitive Findings

1. **EU-SC-015 should be MORE EXPENSIVE, not restocked urgently** — 8 days inventory + strong demand = capture margin, don't burn cash on expedited shipping (Rule 4)
2. **EU-KB-001 is your biggest risk, not your biggest asset** — 48% concentration means one disruption = business crisis. Best SKU = biggest vulnerability (Rule 2)
3. **EU-HK-022's 12.8% return rate is actually FINE** — if category baseline is >20%, this is outperforming. The real diagnosis is listing CVR, not product quality (Rule 6)
4. **EU-LT-008's three "separate" problems are probably ONE problem** — Pilpul analysis: wrong keyword targeting explains ACoS↑, Returns↑, CVR↓ simultaneously
