# TP-Link Omada CLI - Developer Instructions

## Repository Purpose

This project implements a command-line interface (CLI) for managing TP-Link Omada controllers. It is written in TypeScript/Node.js and distributed via npm/npx. The CLI is designed to be used by both humans and AI agents — human-friendly by default, machine-friendly with `--output json`.

## Tooling and Runtime

- Node.js 22 LTS.
- TypeScript 5.9 with `module`/`moduleResolution` set to `NodeNext`.
- Zod 3.x for configuration validation.
- Biome 2.x for linting and formatting.
- Commander.js for CLI argument/command parsing.

## Environment Variables

Reference `.env.example`. Primary variables:

### Omada Client Configuration

- `OMADA_BASE_URL` (required) - base URL of the Omada controller (e.g., `https://omada-controller.local`).
- `OMADA_CLIENT_ID` (required) - client ID for OAuth2 access.
- `OMADA_CLIENT_SECRET` (required) - client secret for OAuth2 access.
- `OMADA_OMADAC_ID` (required) - Omada controller ID (omadacId) to target.
- `OMADA_SITE_ID` (optional) - default site ID; can be overridden per command with `--site`.
- `OMADA_STRICT_SSL` (default: `true`) - whether to enforce strict SSL certificate validation.
- `OMADA_TIMEOUT` (default: `30000`) - request timeout in milliseconds.

### CLI Configuration

- `OMADA_CLI_LOG_LEVEL` (default: `info`) - logging verbosity (`debug`, `info`, `warn`, `error`, `silent`).
- `OMADA_CLI_OUTPUT` (default: `table`) - default output format (`table`, `json`, `yaml`, `csv`). Override per command with `--output`.
- `OMADA_CLI_NO_COLOR` (default: `false`) - disable color output.

## Code Structure

- `src/index.ts` — CLI entrypoint; registers all commands and parses argv.
- `src/config.ts` — Environment variable loading and validation via Zod.
- `src/utils/` — Utility functions (logger, error handling, output formatting).
- `src/omadaClient/` — Omada API interaction layer, organized by API tag (e.g., `src/omadaClient/device.ts`). The main client class is in `src/omadaClient/index.ts`.
- `src/commands/` — Individual command files, one per domain area (e.g., `src/commands/devices.ts`, `src/commands/clients.ts`). Each file registers its subcommands on the root program.
- `src/types/` — Centralized type definitions (API responses, CLI options, errors).
- `docs/openapi/` — Reference OpenAPI specifications for Omada endpoints, split per API tag. **Do not modify these files.**
- `tests/` — Unit and integration tests. **The test folder structure MUST mirror the src folder structure.**

## CLI Design Principles

1. **Human-friendly by default** — table output, color, human-readable column names.
2. **Machine-friendly on demand** — `--output json` emits clean JSON with no ANSI codes, suitable for AI agents and scripts.
3. **No interactive prompts** — all inputs via flags or env vars. Every command must be fully non-interactive.
4. **Structured errors** — errors go to stderr as JSON when `--output json` is set; as readable text otherwise.
5. **Meaningful exit codes** — `0` = success, non-zero = typed failure. Never swallow errors.
6. **`--quiet` flag** — suppress all output except the payload (no headers, no progress, no color).
7. **`--dry-run`** on all mutating commands — print what would happen without executing.
8. **Global flags** available on every command: `--output`, `--quiet`, `--site`, `--no-color`.

## Testing

### Unit Tests

- The project uses **Vitest** as the test framework.
- All test files should be placed in the `tests/` directory with the `.test.ts` extension.
- The test folder structure **must mirror** the `src/` folder structure with strict 1:1 file matching.
  - Example: `src/commands/devices.ts` → `tests/commands/devices.test.ts`
  - Every `src/commands/<name>.ts` must have a matching `tests/commands/<name>.test.ts`.
  - Every `src/omadaClient/<name>.ts` (except `index.ts`) must have a matching `tests/omadaClient/<name>.test.ts`.
- Run tests with `npm test` or `npm run test:watch` for watch mode.
- Test coverage can be generated with `npm run test:coverage`.
- Mock external dependencies (e.g., Omada API calls) in tests to ensure isolation.

### Coverage Thresholds

Coverage is enforced at two levels:

| Level | Metric | Threshold |
|-------|--------|-----------|
| Per-file | Lines, Statements, Functions | **90%** |
| Global | Branches | **70%** |

- Per-file thresholds are enforced by Vitest (`vitest.config.ts` — `thresholds.perFile: true`).
- The following files are excluded from coverage reporting:
  - `src/omadaClient/index.ts`
  - `src/omadaClient/request.ts`
- Focus on meaningful coverage — edge cases, error handling, optional params — not just line-hitting.

## AI Instruction Files

This repo exposes a single source of truth for AI agent instructions: **`CLAUDE.md`** (this file).

Three symlinks point to it so every AI agent picks it up automatically:

| Symlink | Used by |
|---|---|
| `AGENTS.md` | Codex / OpenAI agents |
| `.github/copilot-instructions.md` | GitHub Copilot |
| `.github/AGENTS.md` | Codex (alternate location) |

### Keeping symlinks intact

Symlink integrity is enforced at three levels:

1. **husky pre-commit hook** (`.husky/pre-commit`) — blocks any local commit if a symlink is missing or broken.
2. **PR CI check** (`.github/workflows/pull-requests.yml`) — fails the PR if symlinks are gone.
3. **Push CI check** (`.github/workflows/integrity.yml`) — fires on every direct push to `develop`/`main`.

**If symlinks are ever lost**, recreate them with:

```bash
npm run symlinks:fix
git add AGENTS.md .github/copilot-instructions.md .github/AGENTS.md
git commit -m "chore: restore AI instruction symlinks"
```

> **Never replace these symlinks with copies of the file.** A copy will drift out of sync. Always keep them as symlinks.

## Development Workflow

- Install dependencies: `npm install`.
- Development mode: `npm run dev` (tsx watcher, re-runs CLI on file change).
- Build: `npm run build` (emits to `dist/`).
- Lint: `npm run check` (Biome linting and TypeScript type checking).
- Run locally: `node dist/index.js <command>` or `npm link` for local `omada` binary.

## Formatting & Linting

- Biome is used for both formatting and linting (`npm run format` and `npm run lint`).
- Develop using the Biome settings in `biome.json`.
- Biome enforces import ordering, TypeScript best practices, and code style consistency.
- **All source files must use LF (Unix-style) line endings, not CRLF.** Run `npm run format` to fix automatically.

## API Validation Before Implementation (MANDATORY)

Before implementing any new command, the following rules apply:

1. **Verify the endpoint exists** — check `docs/openapi/` to confirm the API route is documented before writing any code.
2. **If not in `docs/openapi/`** — do NOT implement it. Raise a GitHub issue noting the missing endpoint and skip the command.
3. **Never infer or guess API routes** — only implement against verified spec paths.
4. **When fixing route mismatches** — always check `docs/openapi/` for the correct path.

## Contribution Guidelines

- Keep environment secrets out of the repo; only commit `.env.example`.
- **Before every commit**, all of the following must pass:
  0. **API route verification** — every new command's route must exist in `docs/openapi/`. Run: `grep -c "your-route" docs/openapi/*.json` to confirm.
  1. `npm run check` — Biome lint + TypeScript type check
  2. `npm run build` — TypeScript compilation
  3. `npm test` — full test suite
  4. `npm run symlinks:check` — AI instruction symlinks intact (auto-enforced by husky pre-commit)
- If any of the above fail, fix them first, then commit.
- Reference the OpenAPI spec in `docs/openapi/` when adding or updating Omada API interactions.

## GitFlow Branching Strategy

This project follows **GitFlow** strictly. Every change must go through the correct branch type before reaching `develop` or `main`.

### Branch Types and Naming

| Branch type | Pattern | Base branch | Merges into |
|-------------|---------|-------------|-------------|
| Feature | `feature/<short-description>` | `develop` | `develop` |
| Bug fix | `fix/<short-description>` | `develop` | `develop` |
| Release | `release/<version>` | `develop` | `develop` and `main` |
| Hotfix | `hotfix/<short-description>` | `main` | `main` and `develop` |

- `main` — production-ready code only. **Never commit directly to `main`.**
- `develop` — integration branch. **Never commit directly to `develop`.**

### Workflow Rules

1. **Always branch from the correct base.** Features and fixes branch from `develop`; hotfixes branch from `main`.
2. **Branch before coding.** Create the appropriate branch before making any changes.
3. **One concern per branch.** Each branch addresses a single feature, fix, release, or hotfix.
4. **All pull requests target `develop`** (or `main` for hotfixes/releases). Direct pushes to `develop` or `main` are not allowed.
5. **Ensure `npm run check` and `npm run build` pass** before opening a pull request.
6. **Ensure test coverage stays above 90%** before merging (run `npm run test:coverage`).
7. **Keep branch names lowercase and hyphenated** — e.g., `feature/add-device-list`, `fix/ssl-timeout`.

### Typical Feature Flow

```bash
git checkout develop
git pull
git checkout -b feature/<short-description>
# ... make changes, commit ...
git push -u origin feature/<short-description>
# open PR targeting develop
```

## Additional Guidelines

- Write unit tests for new commands and ensure existing tests pass.
- Follow the GitFlow branching strategy for every change.
- Keep `.env.example` and this documentation up to date with any new environment variables.
- **DON'T** modify the JSON files under `docs/openapi/`; they are reference only.
- **ONLY** implement using client credentials mode OAuth2 as described in the Omada API documentation. Credentials are provided via environment variables.
- After a command is implemented, update `README.md` with a table of supported commands. Include the command syntax, a brief description, and output format notes. Keep it short and concise.
- Avoid using `docs/openapi/00-all.json` for implementation reference — use the individual tag files. The all-file is huge and hard to navigate; the individual files are the source of truth.
- **DON'T** commit anything in `node_modules`.
- Encapsulate logging in `src/utils/logger.ts`. Use it everywhere — no direct `console.log` except in output rendering code.
- Avoid the TypeScript `any` type; prefer precise typings or `unknown`.
- **DON'T** use `process.env.` directly. All environment variables must be loaded and validated in `src/config.ts` via Zod and imported where needed.
- Output rendering (table, JSON, YAML, CSV) must be encapsulated in `src/utils/output.ts` and reused across all commands.
- All list commands must support pagination flags: `--page`, `--page-size`.
