# OpenCode

A Bun + TypeScript monorepo workspace snapshot of OpenCode V2: the CLI/TUI, the
Effect-based HTTP server, the Solid web app, desktop clients, shared UI packages,
and supporting services.

- Version: `2.4.1`
- Package manager: Bun `1.4.4` (see `packageManager` in `package.json`)
- License: MIT

## Requirements

- [Bun](https://bun.sh) `1.4.4` or newer
- Git
- Windows, macOS, or Linux

## Quick start

```bash
# Install every workspace dependency from the lockfile
bun install --frozen-lockfile

# Start the CLI/TUI
bun dev

# Start the V2 HTTP API and web server on port 4096
bun dev serve --port 4096
```

The `serve` command serves the prebuilt web UI from `packages/app/dist`. Build it
first if that directory does not exist:

```bash
bun run --cwd packages/app build
```

Then open <http://127.0.0.1:4096>.

For local UI development with hot reload, run the backend and the Vite app
separately:

```bash
# Terminal 1: backend on 4096
bun dev serve --port 4096

# Terminal 2: web app on 4444 (targets http://localhost:4096)
cd packages/app
bun dev -- --port 4444
```

Then open <http://localhost:4444>.

## Authentication

By default the server requires authentication. It prints a generated password
when it starts, and clients can connect with Basic auth (`opencode:<password>`) or
with a pairing link from `opencode pair`.

For local development only, authentication can be disabled:

```bash
bun dev serve --port 4096 --no-auth
```

Do not use `--no-auth` on a server reachable by other machines.

## Common commands

Run these from the repository root unless noted otherwise.

| Command | Description |
| --- | --- |
| `bun dev` | Run the CLI/TUI from `packages/cli` |
| `bun dev serve --port 4096` | Run the V2 API and web server |
| `bun dev:web` | Run the web app with Vite |
| `bun dev:desktop` | Run the desktop app |
| `bun dev:site` | Run the website service |
| `bun run check` | Canonical lint and type-check verification |
| `bun run lint` | Lint and repository policy checks |
| `bun run typecheck` | Type-check all packages through Turbo |
| `bun run typecheck:tsc` | Type-check with the official TypeScript compiler |
| `bun run pack` | Build the packaged CLI |

For focused type checking, run `bun typecheck` from the affected package

```bash
cd packages/core
bun typecheck
```

## Repository layout

| Path | Contents |
| --- | --- |
| `packages/cli` | `opencode` CLI entry point, commands, TUI startup, service management |
| `packages/server` | Effect `HttpApi` server process, routes, authorization |
| `packages/protocol` | Public HTTP operations and transport error definitions |
| `packages/schema` | Public domain shapes, config, and durable event payloads |
| `packages/core` | Session execution, tools, providers, persistence, filesystem |
| `packages/client` | Runtime client (promise, Effect, and Solid bindings) |
| `packages/sdk` | Composed SDK built from Client, Core, and Server |
| `packages/app` | Solid + Vite web app |
| `packages/desktop` | Electron desktop shell |
| `packages/tui` | OpenTUI terminal client |
| `packages/ui`, `packages/session-ui`, `packages/gui-plugins` | Shared UI, session timeline, and GUI plugins |
| `packages/ai`, `packages/plugin`, `packages/util` | AI integration, plugin system, shared utilities |
| `services/site`, `services/data`, `services/updates`, `services/files` | Cloudflare services |
| `specs/v2` | Cross-module contracts and architecture decision records |
| `sdks/vscode` | VS Code SDK integration |
| `.opencode` | Project-local agents, commands, skills, themes, and tools |

Dependency direction is enforced by package boundaries:

```text
Schema  ->  Core
Schema  ->  Protocol
Core    ->  Server
Protocol -> Server
Client  ->  Schema, Protocol   (never Core or Server)
SDK     ->  Client, Core, Server
```

## Testing

Tests must run from the package that owns them. Running from the repository root
is intentionally blocked.

```bash
cd packages/core
bun test
```

Package-specific test commands are listed in each `package.json`. Before writing
or changing tests, read the matching guide in `.opencode/skills`
(`unit-tests`, `tui-tests`, `app-e2e-tests`, or `component-tests`).

## Local changes in this checkout

This workspace includes two changes on top of the imported snapshot:

- `serve --no-auth` starts the server without authentication for local use.
- Windows source-asset serving normalizes recursive directory paths, so the dev
  web UI resolves `/_assets/*` correctly.

## Contributing

Follow the contributor rules in [`AGENTS.md`](./AGENTS.md), especially:

- Keep changes consistent with the existing package structure and style.
- Use conventional commit messages, for example `fix(cli): ...`.
- Run `bun run check` before pushing when possible.
- Do not commit `.changeset` files, `node_modules`, or build output.
