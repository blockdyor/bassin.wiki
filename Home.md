# Bassin documentation

Bassin is a zero-fee Bitcoin solo mining pool for Umbrel, with a dashboard built from the official Umbrel Bitcoin app UI and Bassin’s water palette.

The current community release is **Bassin 2.1.12 with CKPool 1.2.0**. As of 21 November 2026, the official store ships 2.1.4; [PR #6404](https://github.com/getumbrel/umbrel-apps/pull/6404) proposes 2.1.12. See the linked installation guide for current channels and update instructions.

- [Project overview and screenshots](https://github.com/blockdyor/bassin)
- [Getting started and release channels](https://github.com/blockdyor/bassin/blob/main/docs/getting-started.md)
- [Settings, ZMQ, polling, and applying configuration changes](https://github.com/blockdyor/bassin/blob/main/docs/settings.md)
- [FAQ](https://github.com/blockdyor/bassin/wiki/FAQ)
- [What changed in the redesigned UI](https://github.com/blockdyor/bassin/blob/main/docs/whats-new.md)
- [Report a bug or request a feature](https://github.com/blockdyor/bassin/issues)

Official 2.1.4 uses the older dashboard. If you do not see Connect, Insights, or Settings, use the miner fields in the installation guide; switching stores is a migration, not a requirement for mining.

**Community Settings is an import/edit/export tool.** It does not read or apply the running configuration. Import your actual `ckpool.conf` before editing, and follow the settings guide to apply changes safely.

The documentation source is maintained in the main repository’s [docs directory](https://github.com/blockdyor/bassin/tree/main/docs).
