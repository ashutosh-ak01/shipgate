# Security Policy & Threat Model

Autonomous coding workflows expand the blast radius of mistakes and prompt injection. `shipgate` treats security boundaries as first-class repository artifacts.

## Threat Model

| Threat | Mitigation in `shipgate` |
| :--- | :--- |
| **Prompt injection via issue/PR text** | Roles treat external text as untrusted data. Workflows pass event text via `env:` instead of inline `${{ ... }}` shell interpolation. |
| **Self-approved bad code** | `implementer` is separated from read-only `reviewer` and `security-auditor` roles. `allow_auto_merge` defaults to `false`. |
| **Unauthorized CI / policy tampering** | `.github/workflows/**`, `AGENTS.md`, `shipgate.yaml`, and auth/migration paths are marked `protected_paths` and flagged by `scripts/risk-classify.sh`. |
| **Secret exfiltration / accidental commit** | Rules forbid reading/committing secrets; workflows use minimal `permissions:` blocks and no write tokens on untrusted fork PRs. |
| **Runaway cost / infinite retry loops** | Workflows enforce `timeout-minutes`, `concurrency` cancellation, `max_auto_fix_retries`, and a global `shipgate:pause` kill switch. |

## Hardening Checklist for Adopters
Before enabling autonomous workflows on a public repository:
1. Enable branch protection / rulesets on `main` requiring PRs, status checks, and human review.
2. Restrict label-triggered agent write workflows to repository maintainers/collaborators.
3. Never use `pull_request_target` to execute untrusted fork code with secrets.
4. Pin third-party GitHub Actions to full commit SHAs before running in production.
5. Configure `CODEOWNERS` using `.github/CODEOWNERS.example`.
6. Keep `agent.provider: "dry-run"` until you verify permissions on a staging repo.

## Reporting a Vulnerability
Please report security issues privately via **GitHub Security Advisories** on this repository (Security → Report a vulnerability) rather than opening a public issue. Include steps to reproduce and the affected file/workflow.
