# TP-Link Omada CLI

> ## 🤖 AI-Developed Repository
>
> Since **March 29, 2026**, this repository contains no human-written code.
>
> All planning, development, and code review is performed by AI agents. Humans remain in the loop for direction, decisions, and final approval — but every line of code, every test, every commit, and every PR is the work of AI.
>
> This is not an experiment. This is how it works now. [Know more](https://miguel.ms)

---

A command-line interface for managing TP-Link Omada controllers. Written in TypeScript, distributed via npm. Designed for both humans and AI agents — human-friendly table output by default, structured JSON output on demand.

> **Compatibility:** Tested with Omada Controller versions 5.x and 6.x

## Quick Start

### Using with npx (no install)

```bash
npx tplink-omada-cli sites list
npx tplink-omada-cli devices list --site <siteId>
npx tplink-omada-cli clients list --output json
```

### Global install

```bash
npm install -g tplink-omada-cli
omada sites list
omada devices list --site <siteId>
```

### Configuration

Set environment variables before running (or use a `.env` file):

```bash
export OMADA_BASE_URL=https://your-omada-controller.local
export OMADA_CLIENT_ID=your-client-id
export OMADA_CLIENT_SECRET=your-client-secret
export OMADA_OMADAC_ID=your-omadac-id
```

## Features

- OAuth client-credentials authentication with automatic token refresh
- Human-friendly table output by default; `--output json` for AI agents and scripts
- No interactive prompts — fully scriptable via flags and environment variables
- Structured error output to stderr
- Meaningful exit codes
- `--dry-run` support on mutating commands
- Per-tag Omada OpenAPI references stored under `docs/openapi`

## Configuration

The CLI reads its configuration from environment variables. See `.env.example` for a complete reference.

### Omada Client Configuration

| Variable              | Required | Default | Description                                                                 |
| --------------------- | -------- | ------- | --------------------------------------------------------------------------- |
| `OMADA_BASE_URL`      | Yes      | -       | Base URL of the Omada controller (e.g., `https://omada-controller.local`)   |
| `OMADA_CLIENT_ID`     | Yes      | -       | OAuth client ID generated under Omada Platform Integration                  |
| `OMADA_CLIENT_SECRET` | Yes      | -       | OAuth client secret associated with the client ID                           |
| `OMADA_OMADAC_ID`     | Yes      | -       | Omada controller ID (omadacId) to target                                    |
| `OMADA_SITE_ID`       | No       | -       | Default site ID; can be overridden per command with `--site`                |
| `OMADA_STRICT_SSL`    | No       | `true`  | Enforce strict SSL certificate validation (set to `false` for self-signed)  |
| `OMADA_TIMEOUT`       | No       | `30000` | HTTP request timeout in milliseconds                                        |

### CLI Configuration

| Variable              | Required | Default | Description                                                                 |
| --------------------- | -------- | ------- | --------------------------------------------------------------------------- |
| `OMADA_CLI_LOG_LEVEL` | No       | `info`  | Logging verbosity (`debug`, `info`, `warn`, `error`, `silent`)              |
| `OMADA_CLI_OUTPUT`    | No       | `table` | Default output format (`table`, `json`, `yaml`, `csv`). Override with `--output`. |
| `OMADA_CLI_NO_COLOR`  | No       | `false` | Disable color output                                                        |

## Global Flags

These flags are available on every command:

| Flag             | Description                                              |
| ---------------- | -------------------------------------------------------- |
| `--output`       | Output format: `table` (default), `json`, `yaml`, `csv` |
| `--site`         | Override the default site ID for this command            |
| `--quiet`        | Suppress all output except the payload                   |
| `--no-color`     | Disable color output                                     |
| `--dry-run`      | Print what would happen without executing (write ops)    |

## Commands

> Commands are being implemented. This table will be updated as each command ships.

| Command | Description |
| ------- | ----------- |
| _(coming soon)_ | — |

## Development

### Prerequisites

- Node.js 22+
- Access to a TP-Link Omada controller

### Setup

```bash
npm install
cp .env.example .env
# Edit .env with your controller credentials
```

### Development mode

```bash
npm run dev
```

Live reload via `tsx` — re-runs the CLI on file change.

### Building

```bash
npm run build
```

### Linting

```bash
npm run check
```

### Testing

```bash
npm test               # run all unit tests
npm run test:watch     # watch mode
npm run test:coverage  # with coverage report
```

Coverage thresholds:

| Level | Metric | Threshold |
|-------|--------|-----------|
| Per-file | Lines, Statements, Functions | 90% |
| Global | Branches | 70% |

## Contributing

Contributions welcome. Please read `CLAUDE.md` for development guidelines, branching strategy, and pre-commit requirements.

Source: [github.com/MiguelTVMS/tplink-omada-cli](https://github.com/MiguelTVMS/tplink-omada-cli)

## License

This project is licensed under the [MIT License](LICENSE).
