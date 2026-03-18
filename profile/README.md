# InfraMarkets

**Institutional-grade prediction market infrastructure for energy and commodities, built on Solana.**

## About

InfraMarkets is building the decentralized exchange layer for energy and commodity prediction markets. We provide on-chain, transparent, and accessible event contracts that allow participants to express views on real-world energy metrics — from electricity prices to natural gas benchmarks — without the barriers of traditional commodity markets.

Energy markets have long been opaque, fragmented, and restricted to a narrow set of institutional participants. InfraMarkets changes this by combining blockchain settlement with real-time data feeds, delivering a platform where price discovery is open, counterparty risk is eliminated, and access requires no credit checks or brokerage accounts.

Our infrastructure is designed for reliability and precision at institutional scale — deterministic smart contract settlement, a high-throughput matching engine, and an oracle system that aggregates data from authoritative energy and commodity sources in real time.

## Key Capabilities

- **On-chain settlement** — All trades settle on Solana via auditable smart contracts with no counterparty risk
- **Central limit order book** — High-performance matching engine with real-time WebSocket market data
- **Multi-source oracle system** — Deterministic price aggregation from multiple independent data providers with fault isolation
- **Automated market resolution** — Event contracts resolve programmatically against verified oracle data at scheduled intervals
- **API-first architecture** — Full programmatic access for automated trading strategies and liquidity provision
- **Recurring market series** — Automatic rollover of time-windowed contracts for continuous market coverage

## Data Coverage

Our oracle infrastructure ingests and normalizes data from leading energy and commodity sources, including:

- **ERCOT** — Texas electricity hub pricing
- **CAISO** — California ISO electricity markets
- **EIA** — U.S. Energy Information Administration (oil, natural gas)
- **ENTSO-E** — European electricity transmission data
- **PJM** — Mid-Atlantic and Midwest electricity markets
- **Weather** — Meteorological data for weather-linked contracts
- **Shipping & Trade** — Maritime transit and international trade flow data

## Technology

InfraMarkets is built on a modern, vertically integrated stack:

| Layer | Technology |
|-------|------------|
| Smart Contracts | Solana, Anchor (Rust) |
| Backend | TypeScript, Node.js, PostgreSQL, Redis |
| Frontend | Next.js, React, TypeScript |
| Oracle System | Python, FastAPI |
| Real-time Data | WebSocket, Server-Sent Events |

## Get in Touch

- **Website:** [inframarkets.io](https://inframarkets.io)
- **Twitter/X:** [@Inframarkets](https://x.com/Inframarkets)
