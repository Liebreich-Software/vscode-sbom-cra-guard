# Security Policy — `Liebreich Offline SBOM, CRA & KEV Guard`

## Zero-Egress & Offline License Model
- **0 runtime dependencies** (`dependencies: {}`)
- **0 outbound network modules** in extension source (`no http/https/net/tls/dns/fetch/child_process`)
- **0 telemetry / 0 analytics / 0 cloud login**
- Optional Team/Org Ed25519 license keys are verified strictly offline via Node.js `crypto.verify` (`alg === "EdDSA"` pinned to publisher SPKI public key, stored in VS Code OS-backed `SecretStorage`).

## Reporting a Vulnerability
Email `support@liebreichsoftware.com` with subject `[SECURITY] vscode-sbom-cra-guard`.
Please do not disclose unpatched security issues in public GitHub issues.
Target initial acknowledgement: within 2 business days (Mon–Fri, CET/CEST).
