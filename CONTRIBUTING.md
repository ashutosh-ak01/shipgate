# Contributing to shipgate

Thanks for contributing! `shipgate` is designed to stay **small, readable, harness-agnostic, and safe by default**.

## What makes a great contribution
- **New harness adapters** under `adapters/<tool>/` that point back to `core/` without duplicating rules.
- **Role / workflow improvements** grounded in real engineering failure modes.
- **Language presets** or example walkthroughs under `examples/`.
- **Eval scenarios** under `evals/scenarios/` to catch regressions in prompts and schemas.
- **CI security hardening** for `.github/workflows/`.

## Design Principles
1. **No vendor lock-in:** Keep core workflows plain Markdown and JSON Schema.
2. **Single source of truth:** Never hardcode stack commands inside role prompts — reference `shipgate.yaml`.
3. **Least privilege:** Every role explicitly declares whether it is read-only or write-enabled.
4. **Minimal dependencies:** Prefer POSIX/bash, standard `python3`, and `jq`.

## Pull Request Checklist
- Keep changes focused on a single concern and reasonably sized.
- Update `README.md` or `CHANGELOG.md` when adding user-facing behavior.
- Never weaken security boundaries in `SECURITY.md` or `shipgate.yaml` without clear justification and review.

