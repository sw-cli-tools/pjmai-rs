# pjmai-rs — USS saga plan

Agentrail-ready: one step equals one session and one commit. The suggested saga
name is `uss-contracts`, followed later by `uss-recipes`. Every step ends with
`cargo fmt`, `cargo clippy --all-targets --all-features -- -D warnings` and
`cargo test`, plus updates to `CHANGES.md`, `README`/`CLAUDE.md` where user
facing.

## Saga `uss-contracts` (master plan milestones M0–M1)

| # | Slug | Item | Deliverables | Acceptance |
|---|---|---|---|---|
| 1 | `atomic-config-writes` | P0 | `with_registry_mut`, temp+rename, `config.lock` (fd-lock), 2 s timeout | Concurrent-change integration test (16 procs) leaves valid TOML |
| 2 | `stable-project-ids` | P1 | `id` UUID v7, lazy assignment, `project_key`, JSON outputs extended, rename/scan-reset preserve id | Tests: id stable across rename, reset, reload; old config loads |
| 3 | `persist-git-remote` | P2 | `metadata.remote`, `[host_aliases]` honoured | Tests on ssh alias / https / ssh:// remotes; scan fills remote |
| 4 | `per-shell-state` | P3 | `PJMAI_SESSION_ID` in source-pjm.sh (bash/zsh), state files, gc, fallback, pjmai.el support | Two simulated sessions keep independent stacks; no-id path unchanged (all existing 181 tests pass) |
| 5 | `inventory-and-hook` | P4 | `inventory --json` (schema_version 1), `_pjm_devctl_hook`, docs | JSON schema snapshot test; grep test proves no env values; hook is a no-op without devctl |

## Saga `uss-recipes` (master plan milestones M4, M9)

| # | Slug | Item | Deliverables |
|---|---|---|---|
| 1 | `launch-recipes` | P5 | `.pjmai.toml` parsing, registry recipes, `recipes --json` |
| 2 | `env-script` | P6 | `env-script --json` reusing `generate_env_setup` |
| 3 | `session-aliases` | P7 | Conditional `*ss` aliases + completion via `devctl complete` |
| 4 | `emacs-sessions` | P8 | `pjmai-switch-session` (completing-read) |
| 5 | `fish-integration` | P9 | `source-pjm.fish` |

## Not in pjmai-rs (by design)

Session registry, host inventory, SSH fan-out, daemons, activation of other
applications, network APIs. Those belong to `sw-dev-control`.
