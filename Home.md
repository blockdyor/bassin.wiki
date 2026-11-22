# Bassin documentation

Bassin lets you solo mine against your Bitcoin node on Umbrel. The standard configuration charges no pool fee.

### Which dashboard do I have?

As of 22 November 2026:

- **[Blockdyor community store](https://github.com/blockdyor/blockdyor-umbrel-community-app-store/blob/master/blockdyor-bassin/umbrel-app.yml):** Bassin package 2.1.16 (UI 2.1.16) with CKPool `v1.2.0-2` (2-container low-RAM stack, built-in Worker Best Diff Leaderboard & Hashrate widgets, Stratum V1 + Noise-encrypted Stratum V2, live auto-saving Settings, compatible with Bitcoin Core and Bitcoin Knots). Open **Connect → Stratum**, **Connect → Stratum V2**, or **Connect → Worker Setup** for your miner’s connection details.
- **[Official Umbrel store](https://github.com/getumbrel/umbrel-apps/blob/master/bassin/umbrel-app.yml):** Bassin 2.1.4 uses the older dashboard. [PR #6404](https://github.com/getumbrel/umbrel-apps/pull/6404) proposes 2.1.16 for this store.

## Guides and support

- [Project overview and screenshots](https://github.com/blockdyor/bassin)
- [Getting started and release channels](https://github.com/blockdyor/bassin/blob/main/docs/getting-started.md)
- [Settings, Stratum V2, ZMQ, polling, and live auto-save](https://github.com/blockdyor/bassin/blob/main/docs/settings.md)
- [FAQ](https://github.com/blockdyor/bassin/wiki/FAQ)
- [What changed in the redesigned UI](https://github.com/blockdyor/bassin/blob/main/docs/whats-new.md)
- [Report a bug or request a feature](https://github.com/blockdyor/bassin/issues)

Official 2.1.4 uses the older dashboard. If you do not see Connect, Insights, or Settings, use the miner fields in the installation guide; switching stores is a migration, not a requirement for mining.

**Community Settings loads your running `ckpool.conf` automatically, auto-saves valid changes, and reloads CKPool within seconds.** Stored Bitcoin RPC passwords remain safely on the server; Import and Download remain available for backups.

The documentation source is maintained in the main repository’s [docs directory](https://github.com/blockdyor/bassin/tree/main/docs).
