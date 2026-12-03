# AGENTS.md

Guidance for AI agents working in this repository.

## Project overview

Ansible role `wf72.systemd_timesyncd`. Sets the system timezone and configures
time synchronization. Which NTP implementation is used depends on the OS:

- **systemd-timesyncd** — Debian 12+, Ubuntu 22.04 and 24.04
- **chrony** — Ubuntu 26.04

The dispatch logic lives in `tasks/main.yml` as `include_tasks` with `when`
conditions based on `ansible_facts['distribution']` and
`ansible_facts['distribution_major_version']`. When changing OS support, keep
all of these in sync:

- `tasks/main.yml` — include conditions
- `handlers/main.yml` — service restart conditions
- `molecule/default/molecule.yml` — test platforms
- `molecule/default/verify.yml` — per-OS assertions (`is_systemd_timesyncd_os`, `is_chrony_os`)
- `meta/main.yml` — Galaxy platforms (Ubuntu codenames: jammy, noble, resolute; Debian: bookworm, trixie)
- `README.md` — Requirements section

## Repository layout

- `tasks/main.yml` — entry point: installs `util-linux-extra`, sets timezone, dispatches to implementation
- `tasks/systemd_timesync.yml` — installs/configures systemd-timesyncd
- `tasks/chrony.yml` — installs/configures chrony
- `templates/timesyncd.conf.j2`, `templates/chrony.conf.j2` — config templates
- `defaults/main.yml` — all role variables with defaults (document them in `README.md`)
- `handlers/main.yml` — service restarts, hwclock write
- `molecule/default/` — test scenario (docker driver)

## Conventions

- YAML style is enforced by `.yamllint` (run `yamllint .` before finishing).
- Use FQCN for modules (`ansible.builtin.apt`, not `apt`).
- Service tasks must be guarded with `ansible_facts['service_mgr'] == 'systemd'`
  so the role also works in Docker containers without systemd.
- New role variables go to `defaults/main.yml` with a safe default and must be
  documented in the `README.md` variables tables.

## Testing

- Lint: `yamllint .`
- Full test: `molecule test` (requires molecule + docker; not always installed
  locally — CI runs it via GitHub Actions on every push).
- Platform matrix in molecule mirrors the supported OS list; when adding or
  dropping an OS, update it together with the `when` conditions.
- Containers run without systemd as PID 1, so service start/restart tasks are
  skipped in tests; verify.yml checks configs and timezone, not service state.

## Commit conventions

All commits must follow [Conventional Commits](https://www.conventionalcommits.org/):
`feat:`, `fix:`, `perf:`, `refactor:`, `revert:` trigger releases;
`docs:`, `test:`, `ci:`, `chore:` do not. `!` after the type marks a breaking
change (major version bump). The full mapping is documented in `README.md`
("Commit conventions") and encoded in `cliff.toml` — keep both in sync when
changing it.

## CI / release

- `.github/workflows/main.yml` — molecule tests (`robertdebock/molecule-action`);
  runs on pushes to non-main branches, on PRs, and is reused by the release
  workflow via `workflow_call`.
- `.github/workflows/release.yml` — automated releases on every push to `main`:
  tests → version bump and `CHANGELOG.md` via git-cliff (`cliff.toml`) →
  tag → GitHub release → Galaxy publish (`robertdebock/galaxy-action`).
  Tags have no `v` prefix (e.g. `1.2.0`).
- Releases are driven purely by commit history — there is no manual tagging
  step. `workflow_dispatch` with a forced bump type exists for manual releases.
- The workflow commits `CHANGELOG.md` and tags using `GITHUB_TOKEN`; such
  pushes do not re-trigger workflows, so no `[skip ci]` is needed.
- Do not reintroduce Travis CI or the legacy `tests/` scaffold — they were removed.
