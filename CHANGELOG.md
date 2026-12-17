# Changelog

All notable changes to `qa-verification-engineer` (**QA & Vitest Verification Engineer**) are documented in this file.

## 1.0.0

- Initial baseline release of **QA & Vitest Verification Engineer** (`qa-verification-engineer`).
- Configured **Staff Quality & Verification Engineer** persona (`PROMPT.md`) for deterministic Vitest unit/integration/E2E suites, build and asset validation gates, and structured defect reporting.
- Set execution profile to `write` mode (`coding` model tier, `auto` policy) with `qa_verdict` handoff contract and static skill `automated-vitest-verification`.
- Enforced Layer-A file access policy restricting writes strictly to test directories and `*.test.*`/`*.spec.*` files while physically blocking application source, migrations, and DevOps/CI paths.
