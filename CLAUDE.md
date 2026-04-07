# CLAUDE.md — caddy-buildpack-heroku

Custom Heroku buildpack that ships a pre-compiled [Caddy](https://caddyserver.com/) binary and a `Caddyfile.template` into the app slug at build time.

## What this buildpack does

1. **`bin/detect`** — Always returns `Caddy` (unconditional match).
2. **`bin/compile`** — Copies `caddy` (Linux amd64 binary), `Caddyfile.template`, and `start_caddy.sh` into the Heroku build directory (`$1`).
3. **`bin/release`** — Returns an empty YAML release config (no addons, no env vars injected).

At runtime the app's own `Procfile` is expected to call `start_caddy.sh`, which:
- Formats `Caddyfile.template` in-place via `caddy fmt`
- Copies it to `Caddyfile`
- Starts Caddy in the foreground with `--watch` (hot-reload on config changes)

## File layout

```
caddy-buildpack-heroku/
├── bin/
│   ├── compile       # Heroku build hook — copies binary + templates
│   ├── detect        # Heroku detect hook — always matches
│   └── release       # Heroku release hook — empty
├── dev/              # Local macOS (arm64) dev helpers — NOT deployed
│   ├── Caddyfile     # Dev Caddyfile (TLS off, localhost virtual hosts)
│   ├── caddy_darwin_arm64
│   ├── exportConfig.sh  # fmt + adapt to JSON (debug)
│   ├── fmt.sh           # fmt only
│   ├── reload.sh
│   ├── run.sh           # foreground start
│   ├── start.sh         # background start
│   └── stop.sh
├── caddy             # Linux amd64 binary (committed, copied by bin/compile)
├── Caddyfile.template  # Template copied into app slug at build
├── Procfile.template   # Example Procfile (not auto-applied)
└── start_caddy.sh    # Runtime startup script
```

## Caddyfile.template

The shipped template is tailored for the **tiny-url** service:

- Listens on `$PORT` (Heroku-injected)
- `/api/*` → reverse-proxied to `0.0.0.0:3000` (PostgREST)
- All other paths → dynamic redirect lookup via `map`; 404 if not found

Apps that need a different routing config should override `Caddyfile.template` in their own repo before this buildpack runs, or supply their own `Caddyfile` directly.

## Local development (macOS arm64)

All scripts in `dev/` use `caddy_darwin_arm64`. The `dev/Caddyfile` disables TLS and sets up two virtual hosts (`api.localhost`, `redir.localhost`).

```bash
# Start Caddy in foreground (hot-reload)
cd dev && ./run.sh

# Start in background
cd dev && ./start.sh

# Export current config as JSON (useful for debugging)
cd dev && ./exportConfig.sh
```

## Updating the binary

The `caddy` binary (Linux) and `dev/caddy_darwin_arm64` are committed directly to the repo. To upgrade:

1. Download the new binary for `linux/amd64` from [caddyserver.com/download](https://caddyserver.com/download).
2. Replace `caddy` at the repo root (no extension).
3. Download `darwin/arm64` and replace `dev/caddy_darwin_arm64`.
4. Commit both.

No build step is needed — `bin/compile` copies the binary as-is.
