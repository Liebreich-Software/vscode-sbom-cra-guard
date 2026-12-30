# Privacy, Security & Verification Architecture

## Zero-Egress & Zero-Telemetry Guarantee

- **Zero runtime dependencies:** `package.json` ships `"dependencies": {}`.
- **Zero outbound network calls in `src/`:** No `http`, `https`, `net`, `tls`, `dns`, `fetch`, or `child_process` modules are imported anywhere in `src/`.
- **Zero telemetry / zero analytics / zero login:** All parsing, KEV/EUVD matching, SPDX evaluation, Art. 14 deadline math, license verification, and export generation execute exclusively inside local RAM.
- **Explicit external link only:** `vscode.env.openExternal("https://liebreichsoftware.com/cra-vault/")` runs solely when a user explicitly clicks a plan/vault action.
- **Non-blocking extension host:** `src/extension.js` performs zero `fs.*Sync` calls and enforces a strict `5 MiB` per-file limit via `fs.promises.stat` before reading.

## Input Parsing Safety

- **File size guard:** Files exceeding `5 MiB` (`5,242,880` bytes) are skipped cleanly with a diagnostic summary message.
- **XXE / DTD guard:** `pom.xml` rejects any `<!DOCTYPE` or `<!ENTITY` declaration before scanning.
- **ReDoS immunity:** All lockfile and workflow scanners operate linearly (`O(n)` indexOf / line-by-line state machines) with zero nested backtracking regexes.
- **v1 lockfile stack cap:** Iterative traversal capped at `50,000` nodes prevents stack overflow on deeply nested synthetic `package-lock.json` v1 trees.
- **CWE-1236 CSV neutralization:** Exported CSV cells prefix `'` before any value beginning with `=`, `+`, `-`, `@`, `\t`, `\r` (including after leading spaces) and apply RFC 4180 quoting.
- **MarkdownString hardening:** Hover tooltips set `md.isTrusted = false`.

## Offline Ed25519 License Key Security Model

- Uses pure Node `crypto.verify(null, signingInput, publicKey, signatureBuf)`.
- Enforces `alg === "EdDSA"` exclusively (rejects `none`, `HS256`, `RS256`, non-canonical base64url, malformed keys, missing `exp`, expired keys, future `iat`/`nbf`, wrong `iss`/`aud`, invalid `plan`, invalid `team` seat count).
- **No workspace override:** Public key pinning cannot be bypassed via `.vscode/settings.json`.
- **Staged fail-closed key slot:** `PINNED_PUBLISHER_PUBLIC_KEY_PEM` is intentionally `null` in this staged build so no forged token can validate before the owner injects the offline-generated production Ed25519 SPKI public key during release packaging. Private signing keys never touch this repository.
- License keys are stored locally in VS Code's OS-backed `context.secrets` (`SecretStorage`).

## Data Provenance & Freshness

- `data/offline_kev_euvd_snapshot.json` mirrors the live CRA-Vault `kev-index.json` schema (`catalogVersion`, `dateReleased`, `count`, `euvdCount`, `cves`).
- Snapshot freshness is checked strictly offline against `dateReleased` (flags `isStale: true` after 14 days without contacting any server).
- Because CISA KEV metadata stores vendor/product rather than SemVer affected ranges, KEV hits are explicitly labeled as product matches requiring pinned-version verification.

## Legal Disclaimer

Deterministic technical software output only. Not legal advice (§ 2 RDG) and not a Notified Body conformity assessment under EU Regulation 2024/2847 (Cyber Resilience Act). Support: `support@liebreichsoftware.com` · `https://liebreichsoftware.com/privacy.html`.
