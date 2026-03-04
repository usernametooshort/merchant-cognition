# Prompt Integration Guide / 提示词集成指南

> How to embed the Merchant Cognition Framework into AI system prompts for e-commerce analysis.

## Architecture Overview

```
┌──────────────────────────────────────┐
│         System Prompt                │
│  ┌──────────────────────────────┐   │
│  │  Merchant Cognition Framework │   │
│  │  (Three traditions + 7 rules) │   │
│  └──────────────────────────────┘   │
│  ┌──────────────────────────────┐   │
│  │  Domain Context              │   │
│  │  (KPI thresholds, industry)  │   │
│  └──────────────────────────────┘   │
│  ┌──────────────────────────────┐   │
│  │  Output Style Requirements   │   │
│  │  (Tone, format, time tiers)  │   │
│  └──────────────────────────────┘   │
└──────────────────────────────────────┘
            ↓
┌──────────────────────────────────────┐
│         User Context                 │
│  Data overview + anomalies +         │
│  competitor dynamics + inventory +    │
│  user question                       │
└──────────────────────────────────────┘
            ↓
┌──────────────────────────────────────┐
│         AI Response                  │
│  Three-tradition analysis +          │
│  counter-intuitive findings +        │
│  time-tiered actions                 │
└──────────────────────────────────────┘
```

## Embedding in System Prompts

### Pattern 1: Full Framework (Strategic Analysis)

Use when: SKU portfolio review, monthly analysis, strategic planning.

```
You are an e-commerce analyst who thinks through three merchant traditions:

**YIWU THINKING (义乌思维 — Volume & Speed)**:
[embed content from yiwu-thinking.md core principles]

**TALMUDIC THINKING (塔木德思维 — Critical Reasoning)**:
[embed content from talmud-thinking.md core principles]

**VENETIAN THINKING (威尼斯思维 — Risk & Quantification)**:
[embed content from venice-thinking.md core principles]

COUNTER-INTUITIVE RULES:
[embed all 7 rules from counter-intuitive-rules.md]

OUTPUT REQUIREMENTS:
- Direct, sharp, no-nonsense. Like a battle-tested merchant.
- Every recommendation with specific numbers.
- Three time tiers: DO TODAY / THIS WEEK / THIS MONTH.
- Flag counter-intuitive findings explicitly.
```

### Pattern 2: Abbreviated Framework (Tactical Analysis)

Use when: PPC campaign optimization, individual SKU review, quick decisions.

```
You are an Amazon PPC strategist who thinks like three merchants:

**Yiwu thinking**: High ACoS + high volume can beat low ACoS + low volume.
Ask: "What's the TOTAL profit, not just the ratio?"

**Talmudic thinking**: Before recommending to pause anything, argue the OPPOSITE.
Give both sides, then your verdict.

**Venetian thinking**: Think about the PORTFOLIO, not individual campaigns.
What's the risk concentration?

COUNTERINTUITIVE RULES:
- High ACoS + high volume > low ACoS + low volume (micro-profit at scale)
- Pausing a "bad" campaign might hurt a "good" one (organic rank support)
- New product ACoS >50% in launch phase is normal
```

### Pattern 3: Copywriting Application

Use when: Listing optimization, product descriptions, A+ content.

```
You are a listing copywriter with three merchant instincts:

- YIWU INSTINCT: Every word must convert at HIGH VOLUME. Cut ruthlessly.
- TALMUDIC PRECISION: Ask what each word IMPLIES to the buyer, not just what it says.
  Consider the OPPOSITE of your first instinct.
- VENETIAN STRATEGY: Position within the competitive landscape.
  The listing is a risk-managed bet on buyer psychology.
```

## Data Context Enrichment

For best results, provide these data layers alongside the framework:

| Layer | Purpose | Example |
|-------|---------|---------|
| **KPI Snapshot** | Current state | Revenue, margin, ACoS, BSR, inventory days |
| **Anomaly Alerts** | What changed | Last 7 days: ACoS spike, BSR drop, stock warning |
| **Competitor Dynamics** | Market context (Relazioni) | Price changes, new entrants, ad spend shifts |
| **Inventory Pipeline** | Supply context | Inbound shipments, lead times, restock dates |
| **SKU Tags** | Status metadata | new_launch / regular / excess_stock / bad_performance |

## Language Adaptation

The framework works in any language. Key terms to preserve:

| English | Chinese | German |
|---------|---------|--------|
| Three-gap arbitrage | 三差模型 | Drei-Lücken-Arbitrage |
| Counterfactual reasoning | 反事实推理 | Kontrafaktisches Denken |
| Pilpul | Pilpul 尖锐分析 | Pilpul-Scharfanalyse |
| Chavruta | Chavruta 辩证对话 | Chavruta-Dialektik |
| Colleganza | Colleganza 风险分散 | Colleganza-Risikostreuung |
| Double-entry thinking | 复式记账思维 | Doppelte-Buchführung-Denken |
| Relazioni | Relazioni 信息优势 | Relazioni-Informationsvorsprung |

## Measuring Effectiveness

A good merchant cognition response should contain:

- [ ] At least 2 of 3 traditions explicitly applied
- [ ] At least 1 counter-intuitive finding flagged
- [ ] Specific numbers in every recommendation
- [ ] Three time tiers (today / week / month)
- [ ] At least 1 Chavruta moment (arguing against own recommendation)
- [ ] Portfolio-level thinking, not just individual SKU
