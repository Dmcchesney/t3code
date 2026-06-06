# Mr. Z Workspace T3 Fork

This fork is the Mr. Z workspace exploration branch built from T3 Code. The active runtime is Codex-only while we reshape the app into a teacher-focused workspace with education integrations.

## Installation

> [!WARNING]
> This fork currently supports Codex only.
> Install and authenticate Codex before use:
>
> - Codex: install [Codex CLI](https://developers.openai.com/codex/cli) and run `codex login`

### Run locally

```sh
pnpm install
T3CODE_NO_BROWSER=1 T3CODE_HOST=127.0.0.1 pnpm dev
```

Default dev URLs:

- Web: `http://localhost:5733`
- Server: `http://localhost:13773`

## Some notes

We are very very early in this project. Expect bugs.

We are not accepting contributions yet.

There's no public docs site yet, checkout the miscellaneous markdown files in [docs](./docs).

## Documentation

- [Getting started](./docs/getting-started/quick-start.md)
- [Architecture overview](./docs/architecture/overview.md)
- [Provider guides](./docs/providers/codex.md)
- [Operations](./docs/operations/ci.md)
- [Reference](./docs/reference/encyclopedia.md)

## If you REALLY want to contribute still.... read this first

### Install `vp`

T3 Code uses Vite+ so you'll need to install the global `vp` command-line tool.

#### macOS / Linux

```bash
curl -fsSL https://vite.plus | bash
```

#### Windows

```bash
irm https://vite.plus/ps1 | iex
```

Checkout their getting started guide for more information: https://viteplus.dev/guide/

### Install dependencies

```bash
vp i
```

Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening an issue or PR.

Need support? Join the [Discord](https://discord.gg/jn4EGJjrvv).
