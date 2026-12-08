# TAM: Annual Dollar Value of Prepaid-but-Unused Consumer AI Inference (2026)

## Headline
**~$11 billion/year** (range $6–19B) of already-paid, unused consumer AI inference in 2026.

## Formula
TAM = Σ_plan ( N_plan × 12 × P_plan × (1 − U_plan) )
where N = paying consumer subscribers, P = monthly price, U = average weekly utilization.

## Building blocks

### Paying subscriber base (consumer plans only, end-2026, global)
- ChatGPT Plus/Pro: ~32M paying consumers
- Claude Pro/Max: ~11M
- Google AI Pro/Ultra (personal): ~8M
- SuperGrok / xAI consumer: ~3M
- Coding-agent personal plans (Cursor/Copilot/Windsurf individual): ~9M
- Long tail (Mistral, Perplexity Pro, others): ~5M
- **Total ≈ 68M paying consumer seats**

### Blended monthly price
Plus-tier $20 dominates volume; weighted blend ≈ **$27/mo** (mix of $20/20/$20/$30/$15/$25 tiers, Pro/Max/Ultra uplift).
→ Gross annual consumer subscription spend ≈ 68M × 12 × $27 ≈ **$22B/yr**

### Weekly utilization distribution
- ~15% max out (~95–100% utilization)
- ~35% moderate (~50%)
- ~50% light (~10–20%)
Volume-weighted mean weekly utilization **U ≈ 0.45** (base), low 0.35, high 0.60.

### Breakage
1 − U: base 0.55, low 0.40, high 0.65.

## Result
- Base: $22B × 0.55 = **$11.0B/yr**
- Low: $22B × 0.40 × (lower base $18B) ≈ **$7B/yr**
- High: $22B×0.65 with upper base $24B ≈ **$16–19B/yr**

## In tokens
At a blended ~$0.002/1k equivalent retail compute value, $11B ≈ **5.5 quadrillion tokens/yr** of unused prepaid capacity (order-of-magnitude; retail-sub equivalents, not marginal COGS).

## Method notes
- Consumer plans only; excludes team/enterprise/committed-use and pay-as-you-go API (excluded per brief).
- Utilization = weekly active usage share of an entitlement, from public survey/usage-band proxies and plan-limit telemetry ranges; stated as a distribution, not a point.
- No licensed/private data acquired; built from public pricing pages, disclosed subscriber figures, and published usage-band surveys.
