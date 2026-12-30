# Changelog

## 1.0.0 — 2026-12-30 (Staged Release)

- Initial pure-JS, zero-dependency, zero-login offline release targeting VS Code `^1.85.0`, Cursor, Windsurf, VSCodium, WSL & Remote-SSH.
- Deterministic `<= 5 MB`, `O(n)` ReDoS-safe, XXE-safe parsers for all 7 ecosystems: `package-lock.json` (v1/v2/v3), `Cargo.lock`, `go.sum`, `requirements.txt`, `poetry.lock`, `composer.lock`, `pom.xml`.
- GitHub Actions `.github/workflows/*.yml` artifact `retention-days` audit flagging the 90-day default purge vs EU CRA Art. 13(10) / Annex VII 10-year (`3,652-day`) requirement.
- Bundled offline snapshot `data/offline_kev_euvd_snapshot.json` matching live CRA-Vault `kev-index.json` schema (`catalogVersion: "2026.12.29"`, `1,874` CISA KEV CVEs, `585` ENISA EUVD cross-maps).
- `O(1)` indexed matcher with ecosystem-scoped verified OSS aliases and conservative single-token watch hints.
- Deterministic SPDX expression parser (`OR` dual-licensing / `AND` conjunction) with optional custom Team/Org banlist.
- EU CRA Art. 14 deadline calculator (`24h` Early Warning, `72h` Notification, `14d` Final Report, `30d` severe incident reference).
- Exporters: CycloneDX 1.6 BOM JSON, GitHub Code Scanning SARIF 2.1.0, CWE-1236 formula-safe CSV, SHA-256 export receipts.
- Fail-closed pure-Node Ed25519 JWT offline license verifier (`PINNED_PUBLISHER_PUBLIC_KEY_PEM = null` in staging until release signing key injection).
- Async extension host architecture (zero `fs.*Sync` calls, debounced file watcher, scan sequence cancellation, TreeView sidebar, Diagnostics, Hover, Status Bar).
