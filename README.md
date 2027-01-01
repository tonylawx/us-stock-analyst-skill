# US Stock Analyst Skill

Codex skill for writing and iteratively improving evidence-led Chinese US stock daily analysis. It supports both fresh-source days and news-sourced original days when no fresh update exists.

The skill lives in `us-stock-analyst/`.

## Research & Content Engineering Discipline

Rooted in institutional equity research discipline and **Industrial Content Engineering Methodology**:

- **Source hierarchy**: strict separation of primary filings/official disclosures (credit terms, collateral, drawn balance, bill status) from consensus estimates, media reporting, and subjective interpretation.
- **Five-phase section progression**: advancing consecutively numbered (`## 0`, `## 1`, ...), colon-free tension sections through *Tape Facts $\to$ Micro-Ledger Penetration $\to$ Conflict & Incentive Mapping $\to$ Historical Analogies $\to$ Decision Pivots*.
- **Claim chain**: `Conclusion → Evidence → Mechanism → Trading implication`.
- **Sector & financing micro-accounting toolkits**: concrete unit economics, cash flow conversion, export-control exposure tiers, memory forward ASP lead times, two-sided circular vendor-credit loops, ARR run-rate vs compute-commitment gaps, and reverse valuation checks for triple-digit multiples.
- **Flow & calendar realism**: distinguishing unspent vs already-consumed pension/CTA mechanical flows, net retail retention vs high-turnover "buy-and-trade" crowding, and holiday thin-liquidity tape signals.
- **Two-turn cognitive hook**: moving beyond superficial news to ledger reversal and systemic physical/capital deadlocks.
- **Half-tree principle for news days**: single-tension core spine to prevent fragmented news collages.
- **Road transition curves**: connective logic bridges ensuring smooth paragraph flow.
- **Stock price visualization**: mandatory sourced K-line candlesticks for stock/ETF share-price levels and trading zones (with explicit short-history handling for newly listed IPOs); non-price cross-entity comparisons use sourced bar charts. No fabricated OHLC.
- **Price-attribution confidence**: rigorous grading (high / medium / low) without forced percentage pseudo-precision.
- **Event scenario tree**: balanced bullish/neutral/bearish game plans with explicit invalidation points.
- **Light pre-publish research gate**: enforcing analytical rigor and prose-only richness validation before downstream publication.

## Privacy & Portability

This repository is intended to remain reusable and user-agnostic. Do not add personal biography, account-specific portfolio details, private source names, local filesystem paths, credentials, private workflow identifiers, or other identifying context. When a useful rule comes from a private case, keep only the generalized analytical rule.

## Validation

```bash
# Contract self-test
python3 us-stock-analyst/scripts/validate_research_standard.py --self-test

# Skill structure & reference integrity
python3 us-stock-analyst/scripts/validate_research_standard.py

# Daily brief draft validation (richness, metrics density, heading rules)
python3 us-stock-analyst/scripts/validate_research_standard.py --draft path/to/draft.md
```

## License

MIT © 2026 Tony Law
