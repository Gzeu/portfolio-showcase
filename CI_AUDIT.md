# CI audit — portfolio-showcase

Last detected failure: build: npm cache is not found

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (HTML)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
