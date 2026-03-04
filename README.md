# Merchant Cognition Framework / 商人认知框架

A Claude Code skill that synthesizes three historical merchant traditions — **Yiwu**, **Talmud**, and **Venice** — into AI system prompts for e-commerce analysis. Transforms generic business intelligence into specialized merchant strategy consulting.

将义乌、塔木德、威尼斯三大历史商业文明提炼为 AI 系统提示词，实现从通用商业智能到专业商人策略咨询的范式转换。

## The Problem

Standard AI business analysis produces **generic, metric-obsessed advice**: "Your ACoS is high, consider optimizing your campaigns." This is the equivalent of a doctor saying "You're sick, consider getting better."

Real merchants don't think in metrics — they think in **trade-offs, risks, and counter-intuitive plays**.

## The Solution: Three-Tradition Triangulation

| Tradition | Origin | Thinking Mode | Blind Spot (if used alone) |
|-----------|--------|--------------|--------------------------|
| **Yiwu 义乌** | Chinese commodity markets | Volume-first, speed, micro-profit aggregation | Runs into walls — speed without caution |
| **Talmud 塔木德** | Jewish commercial reasoning | Counterfactual reasoning, dialectical analysis | Analysis paralysis — never acts |
| **Venice 威尼斯** | Italian mercantile republic | Institutional risk management, quantification | Over-quantification — misses qualitative signals |

**Iron Law**: *Profitable ugly data > Beautiful unprofitable data*

```
ACoS 35% + margin 15%  >  ACoS 15% + margin 2%
(Total profit: €4,500)    (Total profit: €600)
```

## 7 Counter-Intuitive Rules

| # | Rule | Origin |
|---|------|--------|
| 1 | Profitable ugly > beautiful unprofitable | Yiwu |
| 2 | Cut the best (concentration >40% = danger) | Venice |
| 3 | Loss = investment (new product <3 months) | Talmud |
| 4 | Raise price, earn more (low stock + high demand) | Yiwu |
| 5 | Competitor price drop = opportunity (don't auto-follow) | Talmud + Venice |
| 6 | High returns ≠ bad product (judge by category baseline) | Venice |
| 7 | Zero-sale SKU has hidden value (catalog exposure effect) | Yiwu |

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/usernametooshort/merchant-cognition.git ~/merchant-cognition
```

### 2. Create the skill symlink

```bash
ln -s ~/merchant-cognition/skill ~/.claude/skills/merchant-cognition
```

### 3. Verify

```bash
ls ~/.claude/skills/merchant-cognition/SKILL.md
```

### 4. Use

In Claude Code, invoke with `/merchant-cognition` or ask for e-commerce analysis with merchant thinking.

## File Structure

```
merchant-cognition/
├── skill/                          # Claude Code skill files
│   ├── SKILL.md                   # Main skill definition & activation
│   ├── yiwu-thinking.md          # 义乌: Volume, speed, three-gap arbitrage
│   ├── talmud-thinking.md        # 塔木德: Counterfactual, Pilpul, Chavruta
│   ├── venice-thinking.md        # 威尼斯: Double-entry, Colleganza, Relazioni
│   └── counter-intuitive-rules.md # 7 hard-coded merchant instincts
├── docs/
│   ├── methodology.md            # Academic foundation & references
│   └── prompt-integration.md     # How to embed in AI system prompts
├── examples/
│   ├── ppc-analysis.md           # PPC campaign portfolio walkthrough
│   └── sku-diagnosis.md          # SKU portfolio diagnosis walkthrough
├── README.md
└── LICENSE
```

## Application Domains

- **SKU Portfolio Diagnosis** — Health scores, concentration risk, hidden value detection
- **PPC Campaign Strategy** — Budget allocation, campaign hierarchy, bid optimization
- **Listing Copywriting** — Counter-intuitive title/bullet strategies, buyer psychology
- **Pricing Decisions** — Expected value calculation, price elasticity, competitive response
- **Inventory Planning** — Restock vs. price-up decisions, stockout risk quantification

## Academic Foundation

The framework draws from peer-reviewed research and historical analysis:

- **Yiwu**: Low-bar rationality (低限度理性, Huang Zuji), three-gap arbitrage model, front-shop/back-factory cluster economics
- **Talmud**: Counterfactual reasoning, Pilpul analytical method, Chavruta dialectical study, reputation capital theory
- **Venice**: Double-entry bookkeeping (Pacioli 1494), Colleganza risk-sharing partnerships, maritime insurance/probability pricing, Relazioni intelligence networks

See `docs/methodology.md` for full academic references.

## Output Format

Every analysis produces:

```
## Time-Tiered Actions
### DO TODAY — [specific actions with numbers]
### THIS WEEK — [specific actions with numbers]
### THIS MONTH — [specific actions with numbers]

## Counter-Intuitive Findings
- [insights that contradict surface-level reading, with rule citations]
```

## License

MIT License. See [LICENSE](LICENSE).
