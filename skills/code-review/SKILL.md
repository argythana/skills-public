---
name: code-review
description: >
  Use this skill when the user wants a production-grade review of Python code,
  a Python pull request, or a Python-focused diff. Check architecture,
  security, code quality, tests, documentation, deployment risk, and
  code-documentation consistency. Trigger on requests like "review this Python
  PR", "audit this diff", "check code quality", or "give me a fix plan". Do
  NOT use it for non-Python code review, writing new features, dependency-only
  changes, pytest-suite-specific audits where `pytest-suite-review` is a
  better fit, or iterative review-fix-rerun loops where `code-review-loop` is a
  better fit.
---

# Python Code Review

Systematic code review with actionable feedback organized by severity.

## Process

1. **Gather context**
   ```bash
   git diff --name-only main
   git diff main
   git log main..HEAD --oneline
   ```

2. **Run automated checks**
   ```bash
   ruff check --output-format=json <files>
   vulture --min-confidence=80 <files>
   mypy <files>
   ```

3. **Apply review checklists** - see references below

4. **Generate report** with issues and fix plan

## Severity Levels

| Level | Definition | Action |
|-------|------------|--------|
| Critical | Security flaws, data loss, breaking changes | Blocks merge |
| High | Resource leaks, wrong layer, N+1 queries, undocumented decisions | Fix before merge |
| Moderate | Missing tests, complexity >10, swallowed exceptions | Should address |
| Low | Style beyond linter, minor refactoring | Optional |

## Review Categories

Apply these checklists to changed files:

1. **Architecture** - Layer violations, dependency direction, god classes
   - See [references/architecture.md](references/architecture.md)

2. **Security** - Injection, secrets, path traversal, deserialization
   - See [references/security.md](references/security.md)

3. **Quality** - Complexity, error handling, performance
   - See [references/quality.md](references/quality.md)

4. **Testing** - Coverage, assertions, isolation, fixtures
   - See [references/testing.md](references/testing.md)

5. **Documentation** - Docstrings, README accuracy
   - See [references/documentation.md](references/documentation.md)

6. **Deployment** - Dockerfile, Helm, migrations
   - See [references/deployment.md](references/deployment.md)

7. **Consistency** - Code-docs sync, signature matches
   - See [references/consistency.md](references/consistency.md)

8. **Decisions** - Every choice the diff makes is settled in the task spec or
   an ADR with its alternatives
   - See "Decisions: shift left, never assume" below

## Decisions: shift left, never assume

The user makes every decision the work needs, and makes it while the tasks are
created. Implementation, review, testing and shipping never choose.

- A decision is any choice between ways the work could go: a behaviour, a
  value, size or limit, a default, an interface, a placement, a process step,
  or what a rule covers. Filling in a value the task spec does not give is a
  decision.
- A decision is settled only when the user has made it and it is written down:
  in the task spec, and, when it falls within the scope of an ADR (the
  repository's decision records), in the ADR text with the alternatives
  considered, the trade-offs of each and why it was chosen over them.
- Here: report every decision the diff embodies that the task spec or ADR does
  not settle (an undocumented decision) as `High`, so `Status` cannot be
  `PASS`, even when the choice looks right. Its fix is the user's decision
  recorded in the ADR, never the author's or the reviewer's choice.
- A choice you are about to make that no ADR records with its alternatives is
  evidence that you must stop and ask, even when it looks obvious or safe.
- Ask with the decision, the options, the trade-offs of each and a
  recommendation. The answer goes into the ADR and the task spec before the
  work that depends on it continues.

## Output Format

```markdown
# Code Review Report

**Status**: PASS | NEEDS_WORK | BLOCKED

## Issues
| Severity | Count |
|----------|-------|
| Critical | N |

### [Category]
- [severity] file:line - description
  - Fix: specific suggestion

## Fix Plan
1. [Issue] - [Action]
```

## Principles

- Be specific: "Add try/except at line 42" not "improve error handling"
- Verify first: Check functions exist before suggesting them
- Focus on changes: Don't refactor untouched code
- Provide working examples
