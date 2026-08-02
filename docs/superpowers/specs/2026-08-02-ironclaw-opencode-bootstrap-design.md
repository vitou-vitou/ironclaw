# IronClaw + OpenCode Low-Config Bootstrap Design

## Goal

A new machine should reach a working IronClaw WebUI pointed at a local OpenCode
proxy with **one bootstrap command** and **one launcher command**, without
hand-editing `config.toml`, `providers.json`, WSL/Windows dual-home tokens, or
port/API-key glue discovered during ad-hoc setup.

## Success criteria

On a fresh WSL2-or-Linux host where:

- the Linux `ironclaw` binary is on `PATH`, and
- OpenCode serves OpenAI-compatible APIs at `http://127.0.0.1:10100/v1`,

an operator can run:

```bash
./scripts/ironclaw-opencode-bootstrap.sh
ironclaw-ui
```

and get:

1. a single login URL that authenticates against the **same** Reborn home the
   server uses,
2. active provider `opencode` with base URL `http://127.0.0.1:10100/v1`,
3. Settings → Inference → OpenCode → **Fetch models** returning the live catalog
   (88 models today; count is not hard-coded),
4. chat using a concrete default model (`anthropic/claude-opus-4-6` unless
   overridden by env).

## Non-goals (v1)

- Fixing Windows-native `ironclaw serve` filesystem CAS/`fsync` failures.
- Auto-installing OpenCode, Rust, or the IronClaw binary.
- Adding a first-class `ironclaw ui setup` subcommand to the product CLI.
- Shipping a static baked-in model list; listing always comes from `/v1/models`.
- Changing IronClaw core so upserts stop clearing `setup.can_list_models`
  (workaround lives in the bootstrap/ensure helper).

## Environment model

| Host | Serve binary | Reborn home | OpenCode | Notes |
|------|--------------|-------------|----------|-------|
| WSL2 | Linux `ironclaw` | `~/.ironclaw/reborn` on the **Linux** filesystem | Usually Windows `:10100` | Prefer WSL mirrored networking so `127.0.0.1:10100` works from WSL |
| Native Linux | Linux `ironclaw` | `~/.ironclaw/reborn` | Local `:10100` | Same script path |
| Windows native | **Unsupported for serve in v1** | N/A | May host OpenCode | Bootstrap detects and directs the user to WSL |

The dual-home failure mode (Windows `ironclaw status` login token ≠ WSL server
token → HTTP 401) is treated as a product of mixed binaries. The launcher must
only ever talk to the Linux home and Linux serve process.

## Approach

**Repo bootstrap + personal launcher (hybrid).**

- `scripts/ironclaw-opencode-bootstrap.sh` — idempotent installer / configurator
  checked into the repo.
- Installed artifacts under `~/.ironclaw/`:
  - `ui.sh` — day-to-day entrypoint (`open|start|stop|status|login`)
  - `ensure-opencode-provider.py` — re-applies listable OpenCode overlay after
    upserts that wipe `setup`
  - optional PATH wrappers (`ironclaw-ui`) for WSL, Git Bash, and Windows cmd
    that only invoke the WSL/Linux launcher

No changes to Reborn product crates in v1.

## Components

### 1. `scripts/ironclaw-opencode-bootstrap.sh`

Idempotent. Safe to re-run. Responsibilities in order:

1. **Detect environment**
   - Refuse Windows-native serve (Git Bash/cmd without WSL path) with a clear
     message to run inside WSL.
   - Detect WSL vs native Linux (`/proc/version` contains `microsoft` / `WSL`).
2. **Preconditions**
   - `ironclaw` on `PATH` (Linux binary).
   - Optional: `curl`/`python3` for probes and JSON edits.
3. **Onboard**
   - If `~/.ironclaw/reborn/webui-token` is missing, run
     `ironclaw onboard --no-service`.
4. **Provider + config**
   - Ensure `providers.json` contains custom provider `opencode` with:
     - `protocol` / adapter `open_ai_completions`
     - `default_base_url` = `http://127.0.0.1:10100/v1` (override via
       `LLM_BASE_URL`)
     - `setup.kind` = `open_ai_compatible`
     - `setup.secret_name` = `llm_opencode_api_key`
     - `setup.can_list_models` = `true`
   - Ensure `[llm.default]` in `config.toml` has
     `provider_id = "opencode"`, `base_url`, `api_key_env = "LLM_API_KEY"`, and
     a default `model` (`LLM_MODEL` or `anthropic/claude-opus-4-6`).
5. **Install launcher**
   - Write/refresh `~/.ironclaw/ui.sh` and `ensure-opencode-provider.py`.
   - Install `ironclaw-ui` onto a user PATH location when possible
     (`~/bin`, or document `alias`).
6. **Start + credential seed**
   - Start WebUI via `ui.sh start` (auto-pick free port starting at 3000).
   - Persist API key `LLM_API_KEY` (default `sk-opencode-local`) through
     `POST /api/webchat/v2/llm/providers` so list-models / chat do not depend on
     an interactive `config set` TTY.
   - Re-run ensure helper after upsert (upsert clears `setup`).
7. **Probe**
   - `GET {base}/models` — warn with WSL mirrored-networking hint if unreachable.
   - `POST .../llm/list-models` with provider `opencode` + base URL — require
     `ok: true` and `len(models) > 0` for a green bootstrap; otherwise print
     remediation and exit non-zero.
8. **Output**
   - Print login URL from `ui.sh login` only (never a Windows-home token).

### 2. `~/.ironclaw/ui.sh` (`ironclaw-ui`)

Day-to-day surface. Commands: `open` (default), `start`, `stop`, `status`,
`login`/`url`.

- Exports `LLM_API_KEY` / `LLM_BASE_URL` defaults before `serve`.
- Calls `ensure-opencode-provider.py` on `start`.
- Uses native Linux Reborn home only.
- Chooses an available listen port; persists choice for the session via the
  running process / status output.

### 3. `ensure-opencode-provider.py`

Small repair pass: if `opencode` exists but `setup.can_list_models` is not true,
restore the OpenCode setup block and ensure `[llm.default].base_url` is present
when `provider_id` is `opencode`. Invoked from `ui.sh start` and at the end of
bootstrap after credential upsert.

## Data / defaults

| Knob | Default | Override |
|------|---------|----------|
| OpenCode base URL | `http://127.0.0.1:10100/v1` | `LLM_BASE_URL` |
| API key | `sk-opencode-local` | `LLM_API_KEY` |
| Default model | `anthropic/claude-opus-4-6` | `LLM_MODEL` |
| Provider id | `opencode` | fixed in v1 |
| WebUI host | `127.0.0.1` | fixed in v1 |
| WebUI port | first free in `3000..3010` | `IRONCLAW_UI_PORT` |

## Error handling

- Missing `ironclaw`: exit 1 with install hint (`cargo install` / release binary).
- Windows-native invocation: exit 1 with “use WSL” instructions; do not attempt
  Windows `serve`.
- OpenCode unreachable: bootstrap still installs launcher/config, but exits
  non-zero after printing mirrored-networking steps for WSL
  (`networkingMode=mirrored` in `.wslconfig`, then `wsl --shutdown`).
- list-models fails after key upsert: print last API message; do not claim
  success.
- Port busy: try next port in range; if none free, exit 1 with `ss`/`status`
  hint.

## Testing

- **Manual matrix (required for v1 sign-off):**
  1. WSL2 + OpenCode on Windows with mirrored networking — full green path.
  2. Native Linux + OpenCode local — full green path.
  3. Re-run bootstrap on an already-configured home — idempotent, still green.
  4. WSL without OpenCode reachability — non-zero exit + actionable warning.
- **Automated (light):** shellcheck-friendly script; optional pytest/python unit
  tests for `ensure-opencode-provider.py` JSON rewrite behavior if placed under
  `scripts/` with a tiny companion test. No Reborn integration-test requirement
  for v1 (no crate changes).

## Rollout

1. Land script + ensure helper + short usage comment in
   `scripts/ironclaw-opencode-bootstrap.sh` header.
2. Optionally link from a one-line note in existing local-dev docs only if a
   natural home already exists; do not create a large new doc set in v1.
3. Existing machines: run bootstrap once to normalize launcher/PATH.

## Open follow-ups (out of v1)

- Product fix: provider upsert must not clear `can_list_models` / `setup`.
- `ironclaw ui setup` first-class CLI.
- Windows-native serve fix so WSL is optional.
