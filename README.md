# Indian-Mutual-Fund-Closet-Index
Two-factor excess-return analysis detecting closet indexing in Indian large-cap mutual funds.
Closet Indexer Detector

Do Indian large-cap mutual funds behave differently from the Nifty 50, and do they beat it after accounting for risk? This project screens 26 large-cap Direct Growth funds using a two-factor regression on 166 months of data (Feb 2013 to Nov 2026).

 Method
- Monthly returns from AMFI NAV data via mfapi.in
- Excess-return regression: fund minus risk-free = alpha + b1 x (Nifty 50 minus Rf) + b2 x (Nifty Next 50 minus Rf)
- Benchmarks: UTI Nifty 50 Index Fund and ICICI Pru Nifty Next 50 Index Fund (Direct Growth); risk-free proxy: Nippon India Liquid Fund
- Newey-West (3-lag) standard errors; Benjamini-Hochberg correction across 26 funds
- Validation: two Nifty 50 index funds as controls (R² = 1.00, tracking error < 0.31%, alpha ~ 0)

Findings
- No fund behaved like a pure index fund (lowest tracking error: 2.96%).
- 2 of 26 funds showed statistically significant positive alpha after correction (ICICI Prudential Large Cap, Mirae Asset Large Cap); none showed significantly negative alpha.
- 24 funds were statistically indistinguishable from zero alpha. Median alpha: +1.07% a year.

 Limitations
- Survivorship bias: merged or closed funds are excluded
- Benchmarks are index funds with their own fees (alpha slightly overstated)
- Six funds have under 10 years of data
- No expense-ratio or portfolio-holdings (Active Share) data
- Low statistical power: roughly +2.5% annual alpha is needed to be detectable
- Not investment advice. Past alpha does not predict future returns.


