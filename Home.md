# Bassin documentation

Bassin lets you solo mine against your Bitcoin node on Umbrel. The standard configuration charges no pool fee.

### Which dashboard do I have?

As of 9 December 2026:

- **[Official Umbrel store](https://github.com/getumbrel/umbrel-apps/blob/master/bassin/umbrel-app.yml):** Currently live at Bassin **2.1.21** (`CKPool v1.2.0-5`, merged in [PR #6467](https://github.com/getumbrel/umbrel-apps/pull/6467)), with **2.2.0** (`CKPool v1.9.0-1`) submitted in [PR #6522](https://github.com/getumbrel/umbrel-apps/pull/6522) and refreshed gallery previews in [PR #219](https://github.com/getumbrel/umbrel-apps-gallery/pull/219).
- **[Blockdyor community store](https://github.com/blockdyor/blockdyor-umbrel-community-app-store/blob/master/blockdyor-bassin/umbrel-app.yml):** Bassin **2.2.0** (Bassin UI `2.2.0` + CKPool `v1.9.0-1` — tagged upstream `v1.9.0`, Stratum V2 security hardening & channel limits, live Mining Block height on Insights, compact `BGEO v2` offline GeoIP, pre-compressed gzip assets, Bitcoin Core v32+ IPC with RPC/ZMQ fallback, hardened Bearer-authenticated Settings, and built-in Worker Best Diff Leaderboard widget). Open **Connect → Stratum**, **Connect → Stratum V2**, or **Connect → Worker Setup** for your miner’s connection details.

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
