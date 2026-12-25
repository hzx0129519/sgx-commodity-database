# SGX Commodities & Freight Historical Database

**Live Staging App (Owner Access During Pre-Release):** https://sgx-database.jh8.chatgpt.site  
**Project ID:** `SGX-COMMODITIES-2018` | **Status:** Active Pre-Release Development (Milestones S01–S09)

## Overview & Ecosystem Mission

The **SGX Commodities & Freight Historical Database** is an open-source, audit-first data engineering and analytics project serving independent traders, quantitative researchers, maritime/commodity analysts, and students across the Singapore Exchange (SGX) ecosystem and global physical-commodity supply chains.

SGX iron ore, coking coal, thermal coal, rebar, and Forward Freight Agreement (FFA) derivatives serve as global pricing benchmarks for steelmaking and seaborne trade. However, clean, point-in-time historical datasets and rigorous options volatility tools are largely locked behind costly proprietary terminals—leaving independent participants and academic researchers to rely on fragmented daily HTML settlement reports with changing layouts, contract renames, and index transitions.

This project is being built as transparent, non-fabricated public infrastructure so the community can inspect every parsing, rollover, and volatility calculation methodology line by line under strict respect for exchange market data policies.

## Scope & Core Architecture

* **24+ Futures & Swaps Benchmarks (2018–Present):** Covers SGX Iron Ore (IODEX / TSI 62% continuity, MB 65%, Lump Premium), Coking Coal (Premium Hard & Second Tier), Thermal Coal (Indonesian M42), Shanghai Rebar, and FFA dry bulk, LNG (`-174`), and container (`FBX`) routes—preserving generational overlaps and full contract histories without silently rewriting history.
* **Audit-First Data Provenance:** Separates raw official records, standardized contracts, derived metrics, and display series, tagging every field (`Reported`, `Derived`, `Reconstructed`, `Missing`, `Conflict`) with reconciliation between `T Volume Only` and `T+1 Volume & Open Interest` reports and bidirectional anchor-based historical reconstruction.
* **No-Fabrication Options Volatility Engine:** Strictly scoped to Options on Futures (`FEF` Iron Ore and verified FFA futures-option groups, excluding swap options). Features synchronized Put/Call Volatility Tables (switchable between expandable 1D/5D Delta buckets and Strike windows), bilateral Nearest-50D ATM tracking strictly from official reported IV/Delta, IV vs. Realized Volatility (VRP), and an isolated 30D/60D/90D Constant Maturity IV total-variance research series.
* **Multi-Timeframe & Seasonality Analytics:** Server-side persisted Daily, Weekly, Monthly, Quarterly, and Yearly datasets, unadjusted M1 roll-spread attribution, a safe multi-leg Formula Builder, and calendar / Lunar New Year / expiry-aligned seasonality statistics.

## Open-Source Release Roadmap

The project is currently in active pre-release development. The live staging deployment is temporarily restricted to owner-only access while core report parsers, deterministic verification suites, and compliance checks against SGX Terms of Use and Market Data Policy are finalized.

Upcoming public commits to this repository will include:
1. Multi-header settlement report parsers and product/contract continuity schemas
2. Roll-spread, multi-timeframe aggregation, and options volatility calculation engines
3. Automated mathematical verification suites and clearly labeled synthetic test fixtures (no restricted raw exchange data will be redistributed)
4. Public read-only access launch for the Singapore SGX trading and research community

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
