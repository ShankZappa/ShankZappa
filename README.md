## Franck Reisner

Founder of [Studio89](https://studio89.ee) (Estonia's first Dolby Atmos-approved music studio) in Tallinn. I turn real operational and technical problems into working software, data tools, and clear decisions.

Most of my work sits between people who know what is broken and the technical systems or engineers needed to fix it: I define the problem, scope and release gates, make the trade-offs, and direct the implementation (often with AI coding agents). These repositories show both the working tools and the decisions behind them, including what was deliberately left unbuilt.

### Public Repositories

| Project | What it is | Status |
|---|---|---|
| [**mp32-control**](https://github.com/ShankZappa/mp32-control) | Cross-platform control panel for legacy Antelope MP32 audio hardware (macOS, Windows, iOS) | Open source, MIT |
| [**daw-virtual-instruments-session-migrator**](https://github.com/ShankZappa/daw-virtual-instruments-session-migrator) | Audit, Expression Map conversion, and byte-exact (delta=0) virtual instrument migration for `.npr`/`.cpr` DAW sessions | Open source, MIT |
| [**riigikogu-indeksid**](https://github.com/ShankZappa/riigikogu-indeksid) | Indicators of how the Estonian parliament works, computed from the Riigikogu open data API (299 months, 21,227 votes) | Working prototype |
| [**daw-project-cleaner**](https://github.com/ShankZappa/daw-project-cleaner) | Safety-first audit and recoverable cleanup of Cubase/Nuendo project archives | In progress (final cleanup steps deliberately locked) |
| [**nuendo-project-builder**](https://github.com/ShankZappa/nuendo-project-builder) | Product specification and decision log for preparing film sound sessions for Nuendo | Concept & spec |

Each README opens with **Product owner notes**: the problem, key decisions and why they were made, and what comes next.

### Other Systems in Daily Use (Private)

- **lkkk.ee & virgopood.ee** — custom WordPress site, automated single-source student intake (with legacy record migration and PIN-protected personal data), and a 234-product WooCommerce store with Montonio payments and CDN media delivery.
- **Private operations & invoicing dashboard** — zero-token Python automation for calendar/room conflict detection, ISO 20022 (`camt.053`) XML bank reconciliation, PDF invoice parsing, and reporting.

### MP32 Control

[**mp32-control**](https://github.com/ShankZappa/mp32-control) is an independent, MIT-licensed control panel for compatible Antelope Audio MP32 microphone preamplifiers (whose vendor control software froze in 2016). It runs natively on macOS and Windows and serves a mobile web UI over the local network, with multi-client sync, automatic host failover, and 162 automated checks. Not affiliated with Antelope Audio.

---

[LinkedIn](https://www.linkedin.com/in/franckreisner/) | [Studio89](https://studio89.ee)
