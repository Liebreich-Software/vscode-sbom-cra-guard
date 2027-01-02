# Liebreich Offline SBOM, CRA & KEV Guard (VS Code / Cursor / Windsurf / VSCodium `.vsix`)

<p align="center">
  <img src="marketplace/icon-256x256.png" alt="Liebreich Offline SBOM, CRA & KEV Guard" width="96" />
</p>

**Zero login. Zero cloud. Zero native binaries. `< 200 ms` local lockfile security & EU Cyber Resilience Act (CRA) compliance directly inside VS Code, Cursor, Windsurf, VSCodium, WSL & Remote-SSH.**

- **Product Page & Architecture:** https://liebreichsoftware.com/apps/sbom-cra-guard/
- **Companion GitHub Action (`0` Egress CI Gate):** [Liebreich-Software/cra-sbom-guard-action](https://github.com/Liebreich-Software/cra-sbom-guard-action) *(canonical #1)*
- **Companion 10-Year Annex VII WORM GitHub App (`CRA-Vault`):** https://liebreichsoftware.com/apps/cra-vault-github/ · https://liebreichsoftware.com/cra-vault/
- **Free Online CRA-Vault Tool:** https://liebreichsoftware.com/tools/cra-vault/

![Offline Lockfile Security & EU CRA Guard Overview](marketplace/screenshot-01-overview.png)

---

## Install Now (1 Command — Free Forever Local Core)

Download the verified `v1.0.1` `.vsix` package directly from [GitHub Releases](https://github.com/Liebreich-Software/vscode-sbom-cra-guard/releases/tag/v1.0.1) (works in **VS Code, Cursor, Windsurf, VSCodium, WSL & Remote-SSH**):

```bash
curl -fsSLO https://github.com/Liebreich-Software/vscode-sbom-cra-guard/releases/download/v1.0.1/liebreich-sbom-cra-guard-1.0.1.vsix
curl -fsSLO https://github.com/Liebreich-Software/vscode-sbom-cra-guard/releases/download/v1.0.1/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
code --install-extension liebreich-sbom-cra-guard-1.0.1.vsix
```

*(Replace `code` with `cursor`, `windsurf`, or `codium` for your editor. Zero login, zero telemetry.)*

---

## Ironclad Free Promise (No Bait-and-Switch)

Your solo developer workflow stays **100% free offline forever**:
- **ZERO** cloud account or mandatory login (works cleanly on WSL2, Remote-SSH, Cursor, Windsurf & VSCodium)
- **ZERO** telemetry, analytics, or outbound requests during scanning (`0` bytes egress)
- **ZERO** scan quotas or private-repo penalties
- **ZERO** native binaries (`dependencies: {}`, pure JavaScript CommonJS)

---

## What It Scans (7 Lockfile Ecosystems + GitHub Actions Workflows)

| File | Ecosystem | Extracted Fields | Safety Guards |
|---|---|---|---|
| `package-lock.json` (v1/v2/v3) | npm | name, version, scoped `%40` purl, SPDX license, SHA integrity, dev/prod, line | `<= 5 MB`, iterative v1 traversal |
| `Cargo.lock` | crates.io | name, version, purl, checksum, line | `<= 5 MB`, linear TOML state machine |
| `go.sum` | Go modules | module path, version (`/go.mod` deduped), purl, `h1:` hash, line | `<= 5 MB`, linear |
| `requirements.txt` | PyPI | PEP 503 name, version/constraint, continuations, markers, purl, line | `<= 5 MB`, linear |
| `poetry.lock` | PyPI | PEP 503 name, version, dev/group flags, purl, line | `<= 5 MB`, linear TOML state machine |
| `composer.lock` | Composer | vendor/package, version, license array, shasum, dev/prod, line | `<= 5 MB`, line map |
| `pom.xml` | Maven | `groupId:artifactId`, `${property}` version resolution, scope, purl, line | `<= 5 MB`, **XXE/DTD rejected**, `O(n)` tag scan |
| `.github/workflows/*.yml` | GitHub Actions | `actions/upload-artifact` `retention-days` vs 10-year Annex VII (`3,652d`) | Flags `3,562-day` default 90d purge gap |

Benchmarked at **`< 200 ms`** (`36–89 ms` on 2,500-package `package-lock.json` vs. **1,874 CISA KEV CVEs & 585 ENISA EUVD cross-maps**, `catalogVersion: 2026.12.29`).

---

## Screenshots

| EU CRA Art. 14 Statutory Clocks (`24h / 72h / 14d`) | CycloneDX 1.6 · SARIF 2.1.0 · CWE-1236 CSV Exports |
|---|---|
| ![Art. 14 Deadlines](marketplace/screenshot-02-art14-clock.png) | ![Compliance Exports](marketplace/screenshot-03-exports.png) |

![Offline Pure-JS vs Cloud Scanner Comparison](marketplace/screenshot-04-offline-vs-cloud.png)

---

## Pricing (Free Forever Solo · Optional Offline B2B Compliance Pack)

Instant self-serve checkout via **Stripe** at [liebreichsoftware.com/apps/sbom-cra-guard/#pricing](https://liebreichsoftware.com/apps/sbom-cra-guard/#pricing) (final EUR prices under German `§ 19 UStG`, no VAT charged, cancel anytime). Paid features unlock immediately in `v1.0.1` via an **offline Ed25519-signed `EdDSA` JWT license key** verified locally against the pinned Liebreich Software public key (`vscodeKid: fd8daa08e0f15e47`, published at `/api/v1/pro-license/pubkey`) — **still zero cloud account, zero phone-home**.

| Tier | Price | Included |
|---|---|---|
| **Free Local Core** | **`€0` forever** | Full offline 7-lockfile scanner, 1,874 KEV / 585 EUVD badges, SPDX class counts, workflow 90d-vs-10yr warnings, hover details, TreeView, status bar |
| **Team (Offline Ed25519 Key)** | **`€29 / mo`** *(up to 10 devs, final § 19 UStG)* | CycloneDX 1.6 JSON, SARIF 2.1.0, CWE-1236 formula-safe CSV + SHA-256 receipts, custom SPDX banlist (`AGPL-3.0`, `GPL-3.0`, `SSPL-1.0`), EU CRA Art. 14 countdown board |
| **Org (Offline Ed25519 Key)** | **`€79 / mo`** *(unlimited devs, final § 19 UStG)* | Everything in Team for one legal entity |
| **CRA-Vault GitHub App** *(optional companion)* | **See [CRA-Vault](https://liebreichsoftware.com/apps/cra-vault-github/)** | Org-wide **10-year immutable WORM Annex VII vault** closing GitHub's 90d/400d purge gap + Ed25519 Audit ZIPs |

---

## Try With Included Sample Fixtures

Open [`samples/`](samples/) in your editor to inspect synthetic `package-lock.json`, `pom.xml`, `Cargo.lock`, and `.github/workflows/ci-90d-gap.yml` diagnostics immediately.

---

## Security, Privacy & Issues

- **Zero-Egress Guarantee:** See [PRIVACY_AND_SECURITY.md](PRIVACY_AND_SECURITY.md) and [SECURITY.md](SECURITY.md).
- **Bug Reports & Ecosystem Requests:** [GitHub Issues](https://github.com/Liebreich-Software/vscode-sbom-cra-guard/issues) or `support@liebreichsoftware.com`.
- **Terms & Privacy:** https://liebreichsoftware.com/terms.html · https://liebreichsoftware.com/privacy.html

> **Disclaimer:** Deterministic technical software output only. Not legal advice (§ 2 RDG), not a Conformity Assessment / Notified Body under EU Regulation 2024/2847 (Cyber Resilience Act). Offline CISA KEV metadata stores vendor/product pairs rather than SemVer affected ranges, so alias hits are explicitly labeled for pinned-version confirmation.

---

## Enterprise Security, Zero-Egress Trust Pack & B2B Partner Kit

- **Security & Disclosure Policy:** [SECURITY.md](SECURITY.md) (`support@liebreichsoftware.com` · `<= 24h` acknowledgment / `<= 72h` triage SLA)
- **Art. 28 GDPR AVV & Zero-Egress Security Pack (PDF):** [liebreich-zero-egress-security-avv-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-zero-egress-security-avv-2027.pdf)
- **Enterprise CAIQ-Lite v4.0.3 Security Questionnaire (PDF):** [liebreich-enterprise-caiq-lite-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-enterprise-caiq-lite-2027.pdf)
- **CycloneDX 1.5 Portfolio SBOM Index (JSON):** [liebreich-sbom-index-2027.json](https://liebreichsoftware.com/assets/docs/liebreich-sbom-index-2027.json)
- **B2B2B Agency, Steuerberater & ERP White-Label Partner Kit (PDF):** [liebreich-b2b2b-agency-api-partner-kit-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-b2b2b-agency-api-partner-kit-2027.pdf)
- **Trust Center & Pricing:** [liebreichsoftware.com/trust/](https://liebreichsoftware.com/trust/) · [liebreichsoftware.com/pricing/](https://liebreichsoftware.com/pricing/)

© 2027 Liebreich Software. All rights reserved.
