# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability, ABI safety issue, or leak in the
**MoThRA SDK** (`@tsotchkecorp/mothra` or compiled binary releases):

- **Do not** open a public GitHub issue for undisclosed security vulnerabilities.
- Report privately via **GitHub Security Advisories** on
  [Tsotchke-Corporation/mothra-sdk/security/advisories](https://github.com/Tsotchke-Corporation/mothra-sdk/security/advisories).

## Artifact Integrity Verification

Every release in `Tsotchke-Corporation/mothra-sdk` includes a `SHA256SUMS.txt`
manifest. Verify downloaded packages and the bundled `mothra_portable_policy.wasm`
binary against the published SHA-256 digests before deploying to production.

## Supported Versions

| Version | Supported |
| --- | --- |
| `0.2.x` | Yes |
| `0.1.x` | Yes |
