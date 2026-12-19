---
"@reaatech/agent-handoff": minor
"@reaatech/agent-handoff-compression": minor
"@reaatech/agent-handoff-routing": minor
"@reaatech/agent-handoff-transport": minor
"@reaatech/agent-handoff-validation": minor
"@reaatech/agent-handoff-protocol": minor
---

Modernize all packages to Node 22.18+, pnpm 12.30.1, TypeScript 7, Vitest 5, tsup 9, Zod 4, and current dependencies. Standardize CI, strict audit, Trivy, CodeQL, packed-package verification, benchmarks, OIDC npm publishing with provenance, and GitHub Packages mirroring.

Validate A2A endpoint URLs, require HTTPS outside development, reject embedded credentials, and enforce the 50 MB handoff limit before transport send. Declare Zod as a runtime dependency because the validation entrypoint imports it directly, and migrate benchmarks to Tinybench.
