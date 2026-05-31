# Star Digital: Measuring the True Impact of Display Advertising

How much does display advertising actually move the needle — and where should every dollar go?

This project analyzes a randomized controlled experiment run by Star Digital across six websites to answer three core business questions: whether online advertising causally increases purchases, whether serving more impressions drives higher conversion, and which ad placements deliver the best return per dollar spent.

---

## The Business Problem

Star Digital spends over $100 million annually on advertising, with a growing share directed toward online display ads. Traditional metrics like click-through rates and view-through rates are unreliable — they either undercount or overcount the true effect of advertising. The only way to cleanly isolate causality is through a controlled experiment, which is exactly what Star Digital designed.

---

## Experimental Design

Consumers were randomly assigned — before any ad was served — to one of two groups:

- **Treatment (90%):** Shown Star Digital advertisements
- **Control (10%):** Shown charity advertisements in their place

The 90/10 split was a deliberate cost-benefit decision: given 45 million users reached and a very low baseline conversion rate (~0.153%), a 10% control group provides adequate statistical power while minimizing opportunity cost. Because assignment was random and permanent, any difference in purchase outcomes between groups can be causally attributed to advertising exposure.

---

## Key Findings

**1. Does advertising work?**

Yes. The treatment group had 8% higher odds of purchasing than the control group (OR = 1.080, p = 0.061). The borderline p-value reflects the small control group size (n = 2,656), not a weak effect — the direction and magnitude are consistent and economically meaningful at scale.

**2. Does frequency matter?**

Yes, significantly. Each additional impression increases purchase odds by ~3% (OR = 1.030, p < 0.001). Purchase rates rise monotonically from 43.7% at 1–5 impressions to 79.7% at 21+ impressions — but with clear diminishing returns, suggesting an optimal frequency window.

| Impressions | Purchase Rate |
|-------------|--------------|
| 1–5 | 43.7% |
| 6–10 | 60.5% |
| 11–20 | 71.3% |
| 21+ | 79.7% |

**3. Where should the budget go?**

Sites 1–5 (ad network) outperform Site 6 despite a higher CPM:

| Metric | Sites 1–5 | Site 6 |
|--------|-----------|--------|
| Odds ratio per impression | 1.033 | 1.014 |
| Revenue per impression | $9.66 | $4.32 |
| Cost per impression | $0.025 | $0.020 |
| **Revenue per dollar spent** | **$386** | **$216** |

The network delivers nearly twice the return per advertising dollar. Site 6's lower CPM does not compensate for its weaker conversion impact.

---

## Recommendations

1. **Continue display advertising** — the campaign causally increases purchase probability with meaningful ROI at the scale Star Digital operates
2. **Implement frequency floors and caps** — ensure users receive enough impressions to convert, but cut off spend where marginal returns fall below marginal cost
3. **Prioritize Sites 1–5 over Site 6** — reallocate incremental budget to the higher-ROI network; Site 6 can supplement reach but should not replace network spend
4. **Institutionalize controlled experimentation** — this RCT demonstrates the clear advantage of randomized measurement over proxy metrics like CTR

---

## Files

| File | Description |
|------|-------------|
| `Star-Digital-Ad-Analysis.Rmd` | Full R Markdown analysis: randomization check, logistic regressions, frequency analysis, site-level ROI |
| `Star-Digital-Ad-Report.pdf` | Written report with methods, findings, visualizations, and recommendations |

---

## Tools

R · tidyverse · ggplot2 · broom · R Markdown
