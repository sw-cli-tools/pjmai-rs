# pjmai-rs — USS integration design (P0–P9)

Status: Draft v0.1 (2026-11-30). Contract consumer: `sw-dev-control/docs/contracts/pjmai.md`.

## Guiding constraints

- **Backward compatibility.** Existing `config.toml` files load unchanged. New fields are `#[serde(default)]` and optional. Existing aliases and exit codes are unchanged.
- **Standalone.** No new dependency on devctl or ATN, and no network code in pjmai.
- **Secret-free exports.** Env *values* never appear in `inventory` output.
- **Strictness** stays as today: `#![deny(warnings, missing_docs)]`, edition 2024, integration tests isolated with `PJMAI_CONFIG_DIR`.

---

## P0 — Atomic, locked config writes *(correctness fix, independent of USS)*

**Problem.** `util::save_config_toml` overwrites `config.toml` in place.
With 20+ shells running `chpj` (which updates `last_used`, `history` and
`current_project`), a crash or two concurrent writers can truncate the file or
lose updates.

**Design.**

1. **Atomic write.** Write to `config.toml.tmp.<pid>`, `fsync`, then `rename`. The rename is atomic on APFS and ext4/btrfs.
2. **Advisory lock.** Take an exclusive lock on `config.lock` around each read-modify-write cycle, using `fs4` or `fd-lock`. Lock timeout is 2 s; on timeout, error with exit 4 and a clear message.
3. **Single read-modify-write helper.** Add `with_registry_mut(|reg| …)` so that commands cannot accidentally read without the lock and then write.

**Tests.** Spawn N concurrent `pjmai change` processes in the integration test, then assert that the file parses and the history count is ≤ 50.

## P1 — Stable project identity

Add `id: Option<String>` to `ChangeToProject`. On load, any project without an
id gets a UUID v7, and the file is saved on the next write. That save is lazy,
so read-only commands don't rewrite the file.

`project_key` is derived, not stored: `normalize(remote)` when a remote exists,
else `local:<hostname>:<abs path>`.

Every JSON output that includes a project (`ProjectOutput`, `ChangeOutput`,
`ContextOutput`, `ConfigExportOutput`) gains `id` and `project_key`. These are
additive fields.

`rename` keeps the id. This is the main point: nicknames can change, identity
cannot. `scan --reset` must also preserve ids by matching on path, the same way
it already preserves metadata.

## P2 — Persist git remote

Add `remote: Option<GitRemote { url, host, owner, repo }>` to `ProjectMetadata`.

- `scan` already computes `parse_remote_url` + `normalize_host`. It now stores the result.
- `add` computes it when the target has `.git/config`.
- Implement the existing TODO: honour `[host_aliases]` from config in `normalize_host`, e.g. `github.com-work = "github.com"`.

## P3 — Per-shell state (`PJMAI_SESSION_ID`)

**State scopes (T2§7):**

| State | Today | After |
|---|---|---|
| Project inventory, metadata, env | config.toml | config.toml (unchanged) |
| current project | global | **per shell** when `PJMAI_SESSION_ID` set, else global |
| push/pop stack | global | **per shell** (same rule) |
| history | global | global aggregate **plus** per-shell list |
| last_used | global | global |

**Mechanism:**

- `source-pjm.sh` exports `PJMAI_SESSION_ID` once per interactive shell if it is unset: `${HOSTNAME%%.*}-$$-$(date +%s)`, or a UUID when `uuidgen` exists. Subshells inherit it, which is intended: a tmux pane is a new shell and gets a new id.
- Runtime state lives in `$PJMAI_CONFIG_DIR/state/sessions/<id>.json` as `{ current_project, stack, history, started_at, tty, term_program, iterm_session_id, tmux_pane, pid }`. JSON is used because the file is machine-written.
- The `shell-exit` hook (`trap … EXIT`) deletes the file. `pjmai state gc` removes files whose pid is dead, and runs opportunistically about once a day.
- `stack`, `push`, `pop`, `prompt`, `show` and `context` read the per-shell state when the id is present.
- **Fallback:** with no `PJMAI_SESSION_ID` (scripts, Emacs, old shells), behaviour is exactly as today.
- Emacs: `pjmai.el` sets a per-project-buffer `PJMAI_SESSION_ID` in `process-environment` for `*pjmai:…*` shells.

**Migration.** The first per-shell call seeds its state from the global
`current_project` and stack. Global fields stay in the file so an older binary
can still read it.

## P4 — `inventory` command and devctl hook

```
pjmai --json inventory [--include-missing]
{ "schema_version": 1, "pjmai_version": "0.5.0", "host": "queenbee",
  "projects": [ { "id": "…", "name": "X_eTaL-ML", "path": "/home/mike/github/X_eTaL-ML",
                  "kind": "dir|file", "exists": true, "project_key": "github.com/softwarewrighter/x_etal-ml",
                  "remote": {…}, "language": "rust", "group": "softwarewrighter", "tags": [], "description": "…",
                  "last_used": "…", "has_env": true, "has_pjmai_sh": true, "pjmai_sh_approved": false } ] }
```

`has_env` and `has_pjmai_sh` are booleans only. Env var names and values are
never included.

**Shell hook (opt-in):**

```sh
_pjm_devctl_hook() {   # $1 = start|chpj|exit
  [ "${DEVCTL_AUTO_REGISTER:-0}" = 1 ] || return 0
  command -v devctl >/dev/null 2>&1 || return 0
  ( devctl session hook "$1" --shell-id "$PJMAI_SESSION_ID" --cwd "$PWD" >/dev/null 2>&1 & )
}
```

**Window-title marker (for Xfce Terminal on the Arch/X11 desktops).** Xfce
Terminal has no API for finding or selecting a tab. So when
`DEVCTL_AUTO_REGISTER=1`, the integration sets the terminal title with an OSC 2
escape to `<project> — <task> ⟦dc:<first 8 of PJMAI_SESSION_ID>⟧`, refreshed on
`chpj`. devctl's X11 adapter matches windows by this marker. iTerm2 on the Macs
doesn't need it, because it is matched through `ITERM_SESSION_ID`. The marker is
off unless the opt-in is set, and `PJMAI_TITLE_MARKER=0` disables it.

The hook is called from shell init (start), after a successful exit-2/5 `chpj`
(chpj), and from the EXIT trap. It runs in a detached subshell, so it never
blocks the prompt and never fails the command.

## P5 — Launch recipes

Recipes are declarative. pjmai **declares** them; devctl **executes** them.

```toml
# <project>/.pjmai.toml  (checked into the repo, optional)  OR  [project.recipes] in config.toml
[session.defaults]   agent = "claude"   transport = "iterm2"
[session.recipes.coding]   host = "queenbee"  transport = "tmux"  command = ["opencode"]
[session.recipes.editor]   transport = "emacs"
[session.recipes.demo]     transport = "browser"  url = "https://softwarewrighter.github.io/X_eTaL-ML/"
```

`pjmai --json recipes [project]` returns the merged recipes. The registry
overrides `.pjmai.toml`, and it is tagged with its source. A `.pjmai.toml` is
data, not code, so it needs no approval. Any shell it implies still goes through
the existing `.pjmai.sh` approval.

## P6 — Env script for remote launch

`pjmai --json env-script <project>` emits
`{ "script": "...", "approved": bool, "pjmai_sh": "path|null" }`.

The script is today's `generate_env_setup` output (cd + PATH + exports +
on_enter). It sources `.pjmai.sh` only if approved. devctl runs it **on the
target host** inside the new tmux or shell session, so no env crosses machines.

## P7 — Optional session aliases

These are defined only when `command -v devctl` succeeds at source time:
`lsss`, `chss`, `rgss`, `nwss`, `rmss`, `shss`, `atss`, `bkss`, `hyss`. They are
thin forwards to `devctl …`. `chpj` vs `chss`: `chpj` changes *this* shell;
`chss` takes you to an existing session elsewhere and never `cd`s the current
shell (T2§5).

## P8 — Emacs (owned here)

`pjmai.el` can switch sessions with `completing-read` over
`devctl --json session list`, guarded by `(executable-find "devctl")`. sw-dev-control ships no elisp (it is Rust/Yew/WASM only), so Emacs integration lives here.

## P9 — Fish support in `source-pjm.sh` *(nice-to-have)*

There is a gap today. A `source-pjm.fish` would carry the same exit-code
protocol, `PJMAI_SESSION_ID` and the hook.

## Risks

| Risk | Mitigation |
|---|---|
| Per-shell state confuses users who expect "current project" everywhere | `PJMAI_PER_SHELL=0` opt-out; `prpj` shows the shell's project |
| State dir growth | gc on pid liveness; cap per-shell history at 50 |
| Lock contention on slow disks | 2 s timeout, read-only commands lock-free (atomic rename gives consistent reads) |
