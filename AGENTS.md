# AGENTS.md

## Cursor Cloud specific instructions

This is `vercel/ai-action` — a GitHub Action (v2) that uses the Vercel AI SDK to send prompts to the AI Gateway. It is a single Node.js package (not a monorepo).

### Prerequisites

- **Node.js >= 24.4.0** — required by `package.json` `engines` field. The VM uses `nvm`; run `nvm install 24 && nvm use 24` if the default version is too old.

### Key commands

| Task | Command |
|------|---------|
| Install deps | `npm ci` |
| Run tests | `npm test` (runs `c8 --100 ava tests/index.js`, enforces 100% coverage) |
| Build | `npm run build` (esbuild bundles to `dist/main.cjs`) |

### Testing notes

- All tests use `undici` `MockAgent` to mock HTTP calls to `https://ai-gateway.vercel.sh`. No network or API key is needed for the test suite.
- Tests run individual `.test.js` files under `tests/` via `execa` subprocesses. Each test file imports `tests/main.js` which sets up the mock, then imports `main.js`.
- The test runner (`tests/index.js`) auto-discovers `*.test.js` files in the `tests/` directory and fails if any file there doesn't match the naming convention.
- The CI workflow (`.github/workflows/test.yml`) also runs a live E2E test against the real AI Gateway, but that requires the `AI_GATEWAY_API_KEY` secret and is not needed for local development.

### Build output

- `dist/main.cjs` is the bundled entry point referenced by `action.yml`. It is committed to the repo. After making code changes, run `npm run build` and commit the updated `dist/main.cjs`.
