# Bassin documentation

Bassin lets you solo mine against your Bitcoin node on Umbrel. The standard configuration charges no pool fee.

### Which dashboard do I have?

As of 26 November 2026:

- **[Official Umbrel store](https://github.com/getumbrel/umbrel-apps/blob/master/bassin/umbrel-app.yml):** Bassin 2.1.20 (UI 2.1.20) with CKPool `v1.2.0-3` (merged in [PR #6404](https://github.com/getumbrel/umbrel-apps/pull/6404)) — simultaneous Stratum V1 + opt-in Noise-encrypted Stratum V2, Bitcoin Core v32+ IPC mining with RPC/ZMQ fallback, hardened Bearer-authenticated Settings with explicit Save/Restart, offline local GeoIP globe lookup, 2-container low-RAM stack, and built-in Worker Best Diff Leaderboard widget (compatible with Bitcoin Core and Bitcoin Knots).
- **[Blockdyor community store](https://github.com/blockdyor/blockdyor-umbrel-community-app-store/blob/master/blockdyor-bassin/umbrel-app.yml):** Bassin package 2.1.20 (early-access testing channel for upcoming releases). Open **Connect → Stratum**, **Connect → Stratum V2**, or **Connect → Worker Setup** for your miner’s connection details.

## Guides and support

- [Project overview and screenshots](https://github.com/blockdyor/bassin)
- [Getting started and release channels](https://github.com/blockdyor/bassin/blob/main/docs/getting-started.md)
- [Settings, Stratum V2, ZMQ, polling, and live auto-save](https://github.com/blockdyor/bassin/blob/main/docs/settings.md)
- [FAQ](https://github.com/blockdyor/bassin/wiki/FAQ)
- [What changed in the redesigned UI](https://github.com/blockdyor/bassin/blob/main/docs/whats-new.md)
- [Report a bug or request a feature](https://github.com/blockdyor/bassin/issues)

If you are still on an older 2.1.4 installation and do not see Connect, Insights, or Settings, update Bassin in Umbrel; switching stores is a migration, not a requirement for mining.

**Community Settings is protected by your Bassin app password and saves only when you click Save or Save & Restart Pool.** Stored Bitcoin RPC passwords remain safely on the server; restricted keys (`donation`, `btcaddress`, `logdir`) can only be changed directly on disk.

The documentation source is maintained in the main repository’s [docs directory](https://github.com/blockdyor/bassin/tree/main/docs).
