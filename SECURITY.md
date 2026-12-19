# Security Policy

JiraPipe is engineered as a **zero-egress Customer-VPC runner**. It runs inside your own Docker host, Kubernetes cluster, or GitHub Actions runner and communicates strictly with your configured Jira Cloud site (`*.atlassian.net` or scoped `api.atlassian.com/ex/jira/{cloudId}`) and your target destination. There is zero telemetry and zero vendor phone-home.

## Self-Service Security Verification

1. **Verify Signed Image Provenance & SBOM (Cosign keyless OIDC):**
   ```bash
   gh attestation verify oci://ghcr.io/theoaklabs/jirapipe:v1 --owner theoaklabs
   ```
2. **Audit Outbound Egress Live:**
   Pass `--log-http-hosts` to any `audit` or `sync` run to print every outbound hostname contacted during execution.
3. **Offline License Verification:**
   `JP1.*` Ed25519 license keys are verified 100% locally with zero network requests.
4. **Least-Privilege Jira Token:**
   Use a dedicated read-only bot user with **Browse Projects** access (or `--scoped-token` / `--cloud-id`), never a Jira Admin token.

## Reporting a Vulnerability

Please do **not** open a public GitHub issue for suspected security vulnerabilities.

Email **[support@theoaklabs.com](mailto:support@theoaklabs.com)** with:
- A clear description of the vulnerability and potential impact
- Steps to reproduce (with secrets and customer data redacted)
- The JiraPipe version or container image digest affected

Oak Labs LLC aims to acknowledge security reports within 24 hours and deliver validated fixes with regression tests promptly.

## Supported Versions

| Version | Supported |
|---|---|
| `v1.x` (`ghcr.io/theoaklabs/jirapipe:v1`) | Yes |
