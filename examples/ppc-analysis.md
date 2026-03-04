# Example: PPC Campaign Analysis / 广告分析示例

> Applying the three-tradition framework to an Amazon PPC portfolio review.

## Input Data

```
Campaign Portfolio (last 30 days):
| Campaign      | Spend  | Sales   | ACoS  | Orders | CPC   |
|--------------|--------|---------|-------|--------|-------|
| SP-Auto-Main | €3,200 | €8,500  | 37.6% | 425    | €0.42 |
| SP-Exact-Top | €1,800 | €14,200 | 12.7% | 380    | €1.20 |
| SP-Brand     | €900   | €2,100  | 42.9% | 65     | €0.95 |
| SD-Retarget  | €600   | €4,800  | 12.5% | 160    | €0.38 |
| SP-New-SKU   | €1,400 | €800    | 175%  | 28     | €0.85 |
```

---

## Three-Tradition Analysis

### Yiwu Lens (义乌): Volume & Total Profit

**SP-Auto-Main**: ACoS 37.6% looks bad. But 425 orders at estimated 12% margin on €8,500 = **€1,020 gross profit - €3,200 ad spend = -€2,180**. Wait — but this campaign drives organic ranking and discovery. If we estimate 2x organic multiplier, actual attributed revenue = €17,000. Real ACoS = 18.8%.

**SP-New-SKU**: ACoS 175% is "terrible." But this is a **3-week-old product**. → **Rule 3 (Loss = Investment)** triggers. The €1,400 spend is buying initial reviews, keyword ranking, and BSR momentum. Evaluate trajectory, not snapshot.

**Key Yiwu insight**: SP-Auto-Main generates the most total orders (425). At Yiwu logic, this is the "straw" — low margin per unit but massive volume. Don't cut it.

### Talmud Lens (塔木德): Counterfactual & Dialectic

**Chavruta on SP-Brand** (ACoS 42.9%):

*Argument FOR cutting*: ACoS 42.9% with only 65 orders. €900 could be reallocated to SP-Exact-Top which has 12.7% ACoS.

*Argument AGAINST cutting*: Brand campaigns defend against competitor conquesting. If we stop, competitor branded ads appear on our product pages. The €900/month is **defensive insurance**, not offensive marketing. Also: brand searches that click our ad instead of organic still count as ad-attributed, making ACoS look worse than reality.

**Verdict**: Keep SP-Brand but reduce to €600/month (defensive minimum). The counter-argument partially won.

**Pilpul**: SP-Exact-Top has the best ACoS (12.7%) but CPC is €1.20 — 3x higher than SP-Auto. If CPC rises 20% more, this "best" campaign becomes unprofitable quickly. **The best-looking campaign has the most fragile economics.**

### Venice Lens (威尼斯): Portfolio Risk & Quantification

**Colleganza portfolio check**:
- SP-Exact-Top = 53% of total ad revenue → **DANGER: >40% concentration** → Rule 2 triggers
- If this one campaign breaks (bid war, keyword shift), majority of ad-driven revenue disappears

**Double-entry**: Total ad spend = €7,900. Total ad sales = €30,400. Portfolio ACoS = 26%. But margin after COGS? If average margin is 15% (€4,560), ad spend (€7,900) exceeds margin. **The portfolio is net-negative on direct ad economics.** Must rely on organic multiplier to justify.

**Insurance thinking (expected value)**:
- Increasing SP-Auto budget by €500/month → expected +120 orders → €2,400 revenue → €360 margin. EV = €360 - €500 = -€140 direct, but +120 orders boosts BSR → estimated €1,200 organic revenue. Net EV = +€1,060. **Positive EV → do it.**

---

## Output

### DO TODAY
- **SP-New-SKU**: Do NOT pause despite 175% ACoS. Product is <30 days old. Monitor daily, set review alert at day 60.
- **SP-Exact-Top**: Reduce CPC bid from €1.20 → €0.95. Current CPC is fragile and 53% revenue concentration is dangerous.

### THIS WEEK
- **SP-Auto-Main**: Increase daily budget from €107 → €140 (+€33/day). This campaign's volume drives organic. Positive EV including organic multiplier.
- **SP-Brand**: Reduce budget €900 → €600/month. Maintain defensive presence but trim excess.

### THIS MONTH
- **Diversify**: Launch 2 new exact-match campaigns targeting long-tail keywords to reduce SP-Exact-Top concentration from 53% → <35%.
- **SP-New-SKU re-evaluate at day 60**: If ACoS hasn't dropped below 80% by then, consider restructuring keywords (not pausing).

### Counter-Intuitive Findings
1. **SP-Auto-Main (ACoS 37.6%) deserves MORE budget, not less** — volume play + organic multiplier makes it net positive (Rule 1: profitable ugly > beautiful unprofitable)
2. **SP-Exact-Top (ACoS 12.7%) is your RISKIEST campaign** — best metric, worst concentration. One bid war away from collapse (Rule 2: cut the best)
3. **SP-New-SKU (ACoS 175%) should be PROTECTED** — launch phase investment, killing it now wastes all sunk cost (Rule 3: loss = investment)
