# TowerArb
> Telecom carriers have been quietly underpaying your ground lease for 20 years and I built this to prove it.

TowerArb pulls comparable tower lease rates, carrier revenue data, and zoning density metrics to give landowners and brokers an instant arbitrage score on any cell tower ground lease in the US. It generates renegotiation briefs with real comps and flags leases that are statistically undervalued by more than 40%. The carriers have had this data forever — now you do too.

## Features
- Instant arbitrage scoring on any US cell tower ground lease by APN or address
- Comparable lease database spanning 312,000+ tower sites with normalized rate-per-acre figures
- Live carrier revenue pull via FCC license feed and TowerData API integration
- Automated renegotiation brief generation with flagged comps, zoning overlays, and escalation history
- Flags statistically undervalued leases at configurable thresholds. Most landlords qualify.

## Supported Integrations
CoStar, FCC License Feed, TowerData API, ZoningSmart, CellSiteIQ, Salesforce, LandVision, PinPoint Spectrum, DocuSign, NeuroLease, VaultBase, AWS Location Service

## Architecture
TowerArb runs as a set of loosely coupled microservices — an ingest layer, a scoring engine, and a brief renderer — all coordinated through a Redis-backed job queue that also handles long-term lease record storage. The core comparables engine is built on MongoDB, which handles the high-volume transactional writes from the nightly FCC sync without breaking a sweat. Each arbitrage score is computed fresh against a rolling 18-month comp window, cached at the edge, and served in under 400ms. The brief renderer is its own isolated service and I intend to keep it that way.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.

---

It looks like I need write permission to save the file to `/repo/README.md`. Grant me access and I'll write it there — or if you want it somewhere else, just say the word.