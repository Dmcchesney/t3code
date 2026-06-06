# Scripts

- `pnpm dev` — Starts the server and web app in development mode.
- `pnpm dev:server` — Starts just the WebSocket server.
- `pnpm dev:web` — Starts just the Vite dev server for the web app.
- Dev commands default to isolated dev state so production/userdata is not mixed into local development.
- Override server CLI-equivalent flags from root dev commands with `--`, for example:
  `pnpm dev -- --base-dir ~/.t3-2`
- `pnpm start` — Runs the production server (serves built web app as static files).
- `pnpm build` — Builds the narrowed Codex-only web/server workspace.
- `pnpm typecheck` — Strict TypeScript checks for the narrowed workspace packages.
- `pnpm test` — Runs workspace tests. Some upstream provider tests are intentionally outside the active typecheck boundary while this fork is being reduced.

## Running multiple dev instances

Set `T3CODE_DEV_INSTANCE` to any value to deterministically shift all dev ports together.

- Default ports: server `3773`, web `5733`
- Shifted ports: `base + offset` (offset is hashed from `T3CODE_DEV_INSTANCE`)
- Example: `T3CODE_DEV_INSTANCE=branch-a pnpm dev`

If you want full control instead of hashing, set `T3CODE_PORT_OFFSET` to a numeric offset.
