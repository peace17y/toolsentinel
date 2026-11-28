# Contributing to ToolSentinel

Thanks for helping make ToolSentinel safer and easier to use.

## Before contributing

- Read the README and architecture document.
- Read the security threat model.
- For significant changes, open an issue or design discussion first.
- Never include real credentials, private files, customer data, or production logs in issues or tests.

## Development setup

Requirements: Git, Node.js 22 LTS (or the version specified by `.nvmrc`), and npm.

```bash
git clone https://github.com/REPLACE_WITH_ORG/toolsentinel.git
cd toolsentinel
npm install
npm run typecheck
npm test
```

Some commands may be placeholders until their corresponding implementation issues are completed.

## Workflow

1. Fork the repository.
2. Create a focused branch: `feat/policy-simulator`, `fix/path-normalization`, or `docs/client-setup`.
3. Make a small, testable change.
4. Add or update tests.
5. Run formatting, type checking, tests, and build.
6. Open a pull request with context, behavior changes, tests, and security impact.

## Coding expectations

- TypeScript strict mode.
- Prefer small modules and explicit interfaces.
- Keep policy evaluation deterministic and independent of LLM calls.
- Validate all external input.
- Do not use shell interpolation to spawn processes.
- Do not log raw secrets, environment variables, or complete tool arguments by default.
- Fail closed when policy or approval behavior is uncertain.
- Document platform-specific behavior.
- Avoid adding dependencies without explaining why.

## Pull request checklist

- [ ] The change addresses an issue or explains its motivation.
- [ ] Tests cover normal and adversarial inputs.
- [ ] Documentation is updated.
- [ ] No secrets or personal data are included.
- [ ] Security implications and residual limitations are documented.
- [ ] Typecheck, tests, and build pass.

## Security-sensitive changes

Changes to policy matching, path handling, approval, process spawning, transport parsing, audit redaction, or release workflows require focused review and adversarial tests. Do not merge a security-sensitive change solely because generated tests pass.

## Commit messages

Use a simple conventional format:

- `feat: add policy validation`
- `fix: reject path traversal`
- `test: cover approval timeout`
- `docs: add Cursor setup guide`

## Community

Be respectful, specific, and constructive. Report vulnerabilities privately as described in `SECURITY.md`.
