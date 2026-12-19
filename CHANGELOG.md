# Changelog

## 1.10.0
- Bump bundled gadriel npx pin to 1.10.0: post-quantum readiness (a
  cryptographic inventory with NIST IR 8547 levels and four policy profiles,
  a CSV register, an offline container-image scan and a CI gate), the
  `crypto-diff` gate for weakened TLS settings, stable finding fingerprints
  with `validate --fingerprints`, `fix --apply`, JSON output on every
  result-printing command, and fixes from the all-parameters CLI sweep
  (`--scan-iac` no longer hangs on Terraform).

## 1.9.0
- Bump bundled gadriel npx pin to 1.9.0: mcp skills-store double-open
  lock race fixed, cbom --spec 1.6 schema-validation crash fixed, a
  crypto-finding location-dedup bug that hid the pqc-readiness
  framework's PQC-02 control from compliance reports fixed, plus a
  10-repo real-world SAST false-positive audit (weak-hash,
  prototype-pollution, Gson, Gin, Axios).

## 1.7.0
- Bump bundled gadriel npx pin to 1.7.0 (ADR-241 rev 6/7: real
  JKS/PKCS#12 parsing, Maven/Gradle, CI/CD signing, declared-inventory
  reconciliation, container discovery, key-cert linking, git-history
  exposure, literal key material, managed-key references).

## 1.5.0
- Bump bundled gadriel npx pin to 1.5.0.

## 1.4.1
- Bump bundled gadriel npx pin to 1.4.1.

## 1.4.0
- Initial release: registers the Gadriel MCP server (via the MCP server
  definition provider API) and adds the "Gadriel: Scan Repository" command.
