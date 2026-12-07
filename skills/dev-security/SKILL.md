---
name: dev-security
description: "Security guidance from Oursky's engineering handbook. Use when asking about secrets, GPG, SOPS, package audit, Trivy Dockerfile/Helm scanning, version pinning, supply-chain embargo, secure SDLC, maintaining a dormant codebase, or how to keep a new project secure."
user-invocable: false
---

<!-- handbook-reviewed: 321fa5c52c5915aade6ae98dec3ef1f3f3868011 -->

## Cache root

CACHE="${HANDBOOK_CACHE_DIR:-${XDG_CACHE_HOME:-$HOME/.cache}/oursky-handbook}"

## Files in this topic

- security/gpg-sops-secrets.md — how to encrypt repo secrets with GPG + SOPS (never commit plaintext, not even test keys); file naming convention, .sops.yaml setup, key rotation, and remote key custody via keyservice
- security/package-audit-scanning.md — dependency vulnerability auditing (`make audit` / `make security`): CI fails on High/Critical, production suppression rules, tooling for Python, Go, JS/TS (pnpm), Ruby, Android, iOS; Trivy for Dockerfile/Helm misconfiguration
- security/secure-project-setup.md — foundational security controls for new projects: .gitignore, .dockerignore, CI validation, pinning exact package versions, 7-day supply-chain embargo, TLS minimums, mobile secure storage and cert pinning
- security/index.md — topic overview table (consult to orient, then read the relevant file above)
- security/maintenance-project.md — maintenance checklist for projects not under active development: runtime/dependency/k8s updates, OWASP Top 10 report, version selection vs EOL
- security/secure-sdlc.md — secure SDLC for active projects: per-sprint minor upgrades, agent-flagged major upgrades, immediate response to high-impact CVEs
- security/package-audit-scanning-research.md — research note (2026-10, not policy): Android/Gradle auditing without NVD via Gradle dependency submission or OSV-Scanner

## How to answer

1. Identify which file(s) cover the question.
2. Read the relevant file(s) in **full** from `$CACHE/dev/security/`.
   Do not paraphrase rules from memory — quote the file.
3. For an exact-string lookup (e.g. a config value, command, or rule):
   `rg -l "search term" "$CACHE/dev/security/"`
