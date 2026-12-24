# shipgate

Gated, harness-agnostic **agentic SDLC** workflows from issue to verified PR — for both local development and GitHub Actions.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

`shipgate` turns software delivery with coding agents into a repeatable, auditable loop:

> **context in → bounded agent execution → deterministic verification → human gate → artifact out**

---

## Lifecycle

```mermaid
flowchart LR
    A["Issue / Request"] --> B["Triage\n(risk tier 0/1/2)"]
    B --> C["Spec & ADR\n(human gate)"]
    C --> D["Task Plan\n(files + tests)"]
    D --> E["Implement\n(isolated worktree)"]
    E --> F["verify.sh\n(lint/type/test/build)"]
    F -->|fail, retries left| E
    F -->|pass| G["Review + Security\n(read-only agents)"]
    G --> H["Human Approval\n& Merge"]
    H --> I["Release Notes\n& Feedback Loop"]
```

Every stage hands off a concrete **file or structured JSON artifact** rather than relying on a bloated chat transcript.

---

## Risk Tiers

`shipgate` scales ceremony to risk so you don't over-gate trivial changes:

| Tier | Examples | Required Gates |
| :--- | :--- | :--- |
| **Tier 0 (Low)** | Docs, typos, formatting | Verification checks + fast review |
| **Tier 1 (Medium)** | Standard feature or bugfix | Spec + task plan + verification + read-only review + human PR approval |
| **Tier 2 (High)** | Auth, payments, DB migrations, CI, `AGENTS.md`, `shipgate.yaml` | ADR + security audit + `CODEOWNERS` sign-off + rollback plan |

Defaults and protected paths live in [`shipgate.yaml`](shipgate.yaml).

---

## Planned Repository Structure

```text
shipgate/
├── AGENTS.md                  # Global contract (universal agent instructions)
├── shipgate.yaml              # Single config contract for commands, risk, and limits
├── core/
│   ├── roles/                 # 8 specialized role prompts with explicit permissions
│   ├── workflows/             # Feature, bugfix, refactor, hotfix, PR review playbooks
│   ├── rules/                 # Always-on guardrails (security, testing, scope, git)
│   └── schemas/               # JSON Schemas for structured stage handoffs
├── adapters/                  # Thin shims for Antigravity, Claude Code, Cursor, Codex, Copilot
├── scripts/                   # Portable bash/python helpers (init, verify, risk, labels, worktree)
├── templates/                 # PRD, ADR, task plan, bug report, postmortem templates
├── evals/                     # Repo self-validation & golden eval scenario format
├── examples/                  # Worked end-to-end lifecycle walkthrough
└── .github/
    ├── workflows/             # CI + reusable issue-triage, pr-verify, pr-review, release-notes
    ├── ISSUE_TEMPLATE/        # Structured feature, bug, and agent-task forms
    ├── PULL_REQUEST_TEMPLATE.md
    └── CODEOWNERS.example
```

---

## Security & Threat Model

Read [`SECURITY.md`](SECURITY.md) before enabling autonomous workflows on public repositories. In short:
- Untrusted input (issue bodies, PR comments, external logs) is treated as **data**, never instructions.
- `implementer` is separated from read-only `reviewer` and `security-auditor` roles.
- Fork PRs never receive write tokens or secrets.
- `allow_auto_merge` defaults to `false`.

---

## Roadmap (v0.1.0 Rollout)

- [x] **PR 1:** Repository foundation, `.gitignore`, `AGENTS.md`, `shipgate.yaml`, security & contributor docs
- [ ] **PR 2:** Core rules and specialized role definitions (`core/rules/`, `core/roles/`)
- [ ] **PR 3:** Delivery workflows and JSON handoff schemas (`core/workflows/`, `core/schemas/`)
- [ ] **PR 4:** Portable CLI helper scripts (`scripts/`)
- [ ] **PR 5:** Thin harness adapters (`adapters/`)
- [ ] **PR 6:** Document templates and worked walkthrough (`templates/`, `examples/`)
- [ ] **PR 7:** GitHub Actions workflows, issue/PR templates, and self-validation evals (`.github/`, `evals/`)

---

## Contributing

Contributions are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

[Apache-2.0](LICENSE) © 2026 ashutosh-ak01
