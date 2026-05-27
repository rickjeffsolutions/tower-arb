# CHANGELOG

All notable changes to TowerArb are documented here.

---

## [2.4.1] - 2026-04-03

- Fixed a regression in the arbitrage scoring pipeline that was occasionally returning null scores for leases in rural zoning density tiers — traced it back to a bad assumption in the comp aggregation step (#1337)
- Patched carrier revenue normalization for AT&T macro sites after their Q4 reporting format changed slightly and broke our parser
- Minor fixes

---

## [2.4.0] - 2026-02-14

- Renegotiation brief generator now pulls a tighter comps radius (down to 8mi from 15mi) for metro markets, which was producing way more relevant carrier benchmarks in dense urban corridors (#892)
- Added zoning density overlay support for five new metro areas: Phoenix, Nashville, Columbus, Salt Lake City, and San Antonio — these were the most-requested gaps in coverage
- The 40% undervaluation threshold is now configurable per-lease instead of a global setting, which a few brokers had been asking about for a while
- Performance improvements

---

## [2.3.2] - 2025-11-30

- Hotfix for a data ingestion issue where FCC tower registration lookups were timing out intermittently under load — added retry logic and a fallback cache layer (#441)
- Improved how we handle ground lease escalator clauses in the brief output; fixed cases where CPI-linked escalators were being displayed as flat-rate increases

---

## [2.3.0] - 2025-09-08

- Initial release of the renegotiation brief export — outputs a PDF-ready summary with comps table, score breakdown, and carrier revenue context for the subject site
- Arbitrage scoring now factors in tower class (monopole vs. lattice vs. rooftop) after noticing class was meaningfully affecting comp validity in a way we weren't accounting for
- Rewrote the lease rate comparable pull logic from scratch; the old approach was too dependent on a third-party data source that kept going stale
- Minor fixes