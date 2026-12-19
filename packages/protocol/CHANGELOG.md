# @reaatech/agent-handoff-protocol

## 0.2.0

### Minor Changes

- [#115](https://github.com/reaatech/agent-handoff-protocol/pull/115) [`3347b3b`](https://github.com/reaatech/agent-handoff-protocol/commit/3347b3b3d3193163b32534a709002208f4dadfb4) Thanks [@reaatech](https://github.com/reaatech)! - Modernize all packages to Node 22.18+, pnpm 12.30.1, TypeScript 7, Vitest 5, tsup 9, Zod 4, and current dependencies. Standardize CI, strict audit, Trivy, CodeQL, packed-package verification, benchmarks, OIDC npm publishing with provenance, and GitHub Packages mirroring.

  Validate A2A endpoint URLs, require HTTPS outside development, reject embedded credentials, and enforce the 50 MB handoff limit before transport send. Declare Zod as a runtime dependency because the validation entrypoint imports it directly, and migrate benchmarks to Tinybench.

### Patch Changes

- [#39](https://github.com/reaatech/agent-handoff-protocol/pull/39) [`4edb996`](https://github.com/reaatech/agent-handoff-protocol/commit/4edb996f80412f2fc1108e4bb98be76fc50f8aba) Thanks [@reaatech](https://github.com/reaatech)! - Fix: CI failing on main: All Checks Passed, Security Audit

  Closes [#38](https://github.com/reaatech/agent-handoff-protocol/issues/38)
- Updated dependencies [[`3347b3b`](https://github.com/reaatech/agent-handoff-protocol/commit/3347b3b3d3193163b32534a709002208f4dadfb4), [`4edb996`](https://github.com/reaatech/agent-handoff-protocol/commit/4edb996f80412f2fc1108e4bb98be76fc50f8aba)]:
  - @reaatech/agent-handoff@0.2.0
  - @reaatech/agent-handoff-compression@0.2.0
  - @reaatech/agent-handoff-routing@0.2.0
  - @reaatech/agent-handoff-transport@0.2.0
  - @reaatech/agent-handoff-validation@0.2.0
