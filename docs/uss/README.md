# pjmai-rs × Universal Session Switcher (USS)

pjmai-rs's share of the cross-repository *Universal Session Switcher* effort.
The master documents live in the new repository `sw-dev-control`
(`docs/requirements.md`, `architecture.md`, `design.md`, `plan.md`,
`contracts/pjmai.md`).

**pjmai-rs's role:** *Where and how do I work on a project, in this shell?*

pjmai remains the source of truth for:

- the per-host project inventory and nicknames
- env and `.pjmai.sh` approvals
- per-shell context
- launch-recipe declarations

It stays a **standalone** CLI. Every change here is useful without devctl, and
every devctl hook is an opt-in no-op when devctl is absent.

| Doc | Content |
|---|---|
| [design.md](design.md) | Design of items P0–P9 |
| [plan.md](plan.md) | Agentrail-ready saga and steps |
