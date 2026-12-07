---
name: dev-development
description: "Development guidance from Oursky's engineering handbook. Use when asking about API versioning, Golang SSRF, Python or React rules, PostgreSQL for Python backends, pnpm audit/embargo config, WordPress setup, dogpile caching, or non-breaking changes."
user-invocable: false
---

<!-- handbook-reviewed: 321fa5c52c5915aade6ae98dec3ef1f3f3868011 -->

## Cache root

CACHE="${HANDBOOK_CACHE_DIR:-${XDG_CACHE_HOME:-$HOME/.cache}/oursky-handbook}"

## Files in this topic

- development/deprecating-api.md — six-step workflow for deprecating an API version without breaking existing clients
- development/hard-technical-requirements.md — non-negotiable requirements that apply to all projects regardless of client pressure
- development/harden-golang-http-client.md — how to prevent SSRF in a Golang HTTP client used for webhook delivery
- development/index.md — topic overview table; consult to orient, then read the relevant file above
- development/mcp.md — Python MCP server tech stack reference (libraries and architecture choices)
- development/non-breaking-changes.md — how to change function or API behavior without breaking existing callers
- development/python-caching-dogpile.md — dogpile.cache patterns for Python backend caching, avoiding thundering herd
- development/python.md — Oursky's default Python tech stack and library choices for backend and CLI projects; PostgreSQL everywhere (local, agent loop, CI, deploy), standard SQL only
- development/testing-approaches.md — when and how to use example-based vs property-based testing
- development/wordpress-setup.md — WordPress server stack and setup best practices
- development/must-support-multiple-email-providers.md — send mail through a sender interface (console, Slack, SendGrid, SMTP) with default providers per environment
- development/react.md — default React + TypeScript stack (Tailwind, pnpm, Vite, Vitest, React Router, TanStack Query, React Hook Form, Zod) and usage rules; pnpm embargo (`minimumReleaseAge`) and `pnpm audit` config in `pnpm-workspace.yaml`, CI-only `--ignore-unfixable`

## How to answer

1. Identify which file(s) cover the question.
2. Read the relevant file(s) in **full** from `$CACHE/dev/development/`.
   Do not excerpt or paraphrase from memory — quote the file.
3. For an exact-string lookup (e.g. a config value, command, or rule):
   `rg -l "search term" "$CACHE/dev/development/"`
