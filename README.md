# CryptoEngine — public case study

This repository is the **public case-study site** for CryptoEngine.

The production/source repository is private. This public repository contains **no
application source code** and no credentials, API keys, account data, or
production host identifiers.

## What CryptoEngine is

An event-driven **crypto market analysis and notification engine**:

- public market-data ingestion and normalization
- deterministic evaluation on closed bars
- single-item notification adapters
- replay/backtest and acceptance gates
- audit log and read-only dashboard
- Docker-based self-hosted deployment

The commercial analysis edition excludes exchange order execution, private API
credentials, custody, and investment advice. It is decision support, not a
profit guarantee.

## Stack

Go, Python/FastAPI, PostgreSQL, Next.js, Docker, GitHub Actions.

## Site

GitHub Pages serves `index.html` from the `main` branch root.
