## Summary

This PR hardens all audited GitHub Actions workflows after running `zizmor . --persona=auditor`.

- Remediates all reported findings across CI/release workflows, reducing risk from insecure defaults and unsafe patterns.
- Pins previously unpinned GitHub Actions to immutable commit SHAs to prevent mutable-tag drift and malicious retagging.
- Tightens permission scopes and checkout behavior to follow least privilege and reduce token exposure.
- Reworks unsafe expression interpolation in shell `run` blocks to avoid template/command injection vectors.
- Adds/adjusts concurrency and trigger choices to reduce race conditions and insecure trust-boundary execution.

## Security Changes

### 1) Supply-chain hardening (high impact)

Pinned all previously unpinned `uses:` references to immutable commit SHAs in:

- `.github/workflows/autofix.yml`
- `.github/workflows/bundle-size.yml`
- `.github/workflows/check-skills.yml`
- `.github/workflows/client-nav-benchmarks.yml`
- `.github/workflows/labeler.yml`
- `.github/workflows/pr.yml`
- `.github/workflows/release.yml`

Why this matters:

- Mutable refs like `@main` / `@v4` can be retargeted or compromised upstream.
- Pinning to commit SHAs prevents unexpected action code changes and is a core CI/CD supply-chain defense.

### 2) Credential persistence controls

Added `persist-credentials: false` to `actions/checkout` steps where missing.

Why this matters:

- Prevents automatic persistence of `GITHUB_TOKEN` in local git config during jobs.
- Reduces token leakage pathways and lowers blast radius if job steps are compromised.

### 3) Least-privilege permissions

- Moved broad workflow-level write permissions down to job-level where required.
- Added explanatory comments for elevated permissions to document necessity.

Why this matters:

- Limits what a compromised step can do.
- Improves reviewability and prevents privilege creep over time.

### 4) Template injection mitigation

Refactored shell command construction to avoid direct `${{ ... }}` expansion in `run:` blocks for attacker-influenced values.

Why this matters:

- Prevents command injection opportunities caused by unsafe template expansion in shell contexts.

### 5) Trigger/trust-boundary hardening

- Replaced `pull_request_target` with `pull_request` in `labeler.yml` and `bundle-size.yml` to eliminate dangerous-trigger findings.

Why this matters:

- `pull_request_target` runs in a privileged context and is frequently a source of PR-based escalation if not extremely constrained.

### 6) Concurrency improvements

- Added/updated workflow concurrency controls where missing.

Why this matters:

- Reduces overlapping runs and race-condition-style operational/security issues.

## Validation

Audit command run before and after:

```bash
zizmor . --persona=auditor
```

Final result:

- `No findings to report. Good job!`

## Risk Assessment

- **Primary risk addressed:** CI/CD supply-chain compromise through unpinned actions.
- **Secondary risks addressed:** token overexposure, command injection via template expansion, overly broad permissions, and unsafe trigger trust boundaries.
- **Residual risk:** normal dependency/action trust remains; pinned SHAs should be periodically reviewed and updated intentionally.

## Reviewer Notes

- No product/runtime code paths were changed; this PR is workflow-security hardening only.
- Expect no functional behavior changes for normal CI execution, aside from safer trigger/permission boundaries.
