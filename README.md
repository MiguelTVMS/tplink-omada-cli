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

Add your first controller account:

```bash
# Client credentials (non-interactive, best for scripts and AI agents)
omada auth add home \
  --url https://omada.local \
  --omadac-id <omadacId> \
  --client-id <clientId> \
  --client-secret <clientSecret>

# Authorization code (browser-based OAuth login)
omada auth add home \
  --url https://omada.local \
  --omadac-id <omadacId> \
  --client-id <clientId> \
  --client-secret <clientSecret> \
  --redirect-url http://localhost:8080/callback
```

Credentials are stored in `~/.config/omada-cli/`. No `.env` file required.

## Features

- Multi-account support — manage multiple controllers with named accounts
- Two OAuth 2.0 grant types: client credentials (non-interactive) and authorization code (browser)
- Automatic token refresh — commands never fail on an expired token if a refresh path exists
- Human-friendly table output by default; `--output json` for AI agents and scripts
- No interactive prompts — fully scriptable via flags and environment variables
- Structured error output to stderr
- Meaningful exit codes
- `--dry-run` support on mutating commands
- Per-tag Omada OpenAPI references stored under `docs/openapi`

## Configuration

Accounts are managed via `omada auth` commands and stored in `~/.config/omada-cli/`. See [Authentication](#authentication) below.

### Environment Variables

Each setting can be passed as a flag per command or set as an environment variable to apply globally.

| Variable          | Flag          | Default  | Description                                              |
| ----------------- | ------------- | -------- | -------------------------------------------------------- |
| `OMADA_ACCOUNT`   | `--account`   | -        | Active account name                                      |
| `OMADA_SITE_ID`   | `--site`      | -        | Default site ID                                          |
| `OMADA_OUTPUT`    | `--output`    | `table`  | Output format: `table`, `json`, `yaml`, `csv`            |
| `OMADA_NO_COLOR`  | `--no-color`  | `false`  | Disable color output                                     |
| `OMADA_LOG_LEVEL` | -             | `info`   | Logging verbosity: `debug`, `info`, `warn`, `error`, `silent` |

## Authentication

Accounts are identified by a name you choose (e.g. `home`, `office`). Credentials are stored in `~/.config/omada-cli/accounts/<name>.json`.

```bash
omada auth add <name> [flags]   # add a controller account
omada auth list                 # list all accounts
omada auth status [<name>]      # show account info and token state
omada auth default <name>       # set the default account
omada auth remove <name>        # remove an account
omada auth test [<name>]        # test connection and token validity
```

**Account resolution order per command:**
1. `--account <name>` flag
2. `OMADA_ACCOUNT` environment variable
3. Configured default (`omada auth default <name>`)

### Client Credentials

All credentials passed directly. Non-interactive. Best for scripts and AI agents.

```bash
omada auth add home \
  --url https://omada.local \
  --omadac-id <omadacId> \
  --client-id <clientId> \
  --client-secret <clientSecret>
```

### Authorization Code

Browser-based OAuth 2.0 login. The CLI spins up a temporary local HTTP server on the redirect URL's port to catch the callback, exchanges the code for tokens, then shuts down.

```bash
omada auth add home \
  --url https://omada.local \
  --omadac-id <omadacId> \
  --client-id <clientId> \
  --client-secret <clientSecret> \
  --redirect-url http://localhost:8080/callback
```

The redirect URL must match exactly what is registered in the Omada controller's OAuth application settings.

## Global Flags

These flags are available on every command:

| Flag             | Description                                              |
| ---------------- | -------------------------------------------------------- |
| `--account`      | Use a specific named account for this command            |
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
```

To point at a real controller during development, add an account:

```bash
omada auth add dev \
  --url https://omada.local \
  --omadac-id <omadacId> \
  --client-id <clientId> \
  --client-secret <clientSecret>
omada auth default dev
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
