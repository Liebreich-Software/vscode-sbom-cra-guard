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

## Enterprise Trust & Verification Artifacts (2027)

- **Security Contact & SLA:** `support@liebreichsoftware.com` (`<= 24h` acknowledgment / `<= 72h` triage SLA)
- **Art. 28 GDPR AVV & Zero-Egress Security Pack (PDF):** https://liebreichsoftware.com/assets/docs/liebreich-zero-egress-security-avv-2027.pdf
- **Enterprise CAIQ-Lite v4.0.3 Questionnaire (PDF):** https://liebreichsoftware.com/assets/docs/liebreich-enterprise-caiq-lite-2027.pdf
- **CycloneDX 1.5 Portfolio SBOM Index (JSON):** https://liebreichsoftware.com/assets/docs/liebreich-sbom-index-2027.json
- **B2B2B Agency & ERP Partner Kit (PDF):** https://liebreichsoftware.com/assets/docs/liebreich-b2b2b-agency-api-partner-kit-2027.pdf

© 2027 Liebreich Software
