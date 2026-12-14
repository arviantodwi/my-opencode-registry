---
name: devpkg
description: Maintain the global top-level package manifest at ~/devpkg.toml and run list, outdated, update, upgrade, doctor, and remove workflows. Use only through the /devpkg-* commands or when the user explicitly asks to edit the manifest.
disable-model-invocation: true
metadata:
  opencode/autoinvoke: false
---

# devpkg

Manifest: `/home/arvi/devpkg.toml`.

The manifest is the source of truth for **which packages are top-level**. The package managers are the source of truth for **what is installed and what versions exist**.

## Hard rules

- Only top-level packages belong in the manifest. Never add dependencies.
- Do not rewrite the TOML wholesale. Use targeted edits and preserve comments and grouping.
- Before changing the TOML, copy it to `~/devpkg.toml.bak`.
- `devpkg-update` only reconciles the TOML with installed state. It never upgrades packages.
- `devpkg-upgrade` only upgrades packages. It never edits the TOML.
- Do not run `apt-get autoremove` unless the user explicitly asks.
- `openchamber-bun` is external and `manage = false`. Never upgrade or remove it through devpkg.
- Use `sudo` only for apt changes. Ask before destructive actions unless the command includes `--yes`.

## Manifest shape

```toml
[[packages]]
name = "ripgrep"
manager = "apt"
package = "ripgrep"
role = "tool"
```

Fields:

| Field | Meaning |
| --- | --- |
| `name` | Unique display name. |
| `manager` | `apt`, `vp-global`, `bun-global`, `rustup`, `self`, `manual`, or `external`. |
| `package` | Required for `apt`, `vp-global`, and `bun-global`. |
| `role` | `tool`, `runtime`, `font`, or `library`. Defaults to `tool`. |
| `version_command` | Required for `self`, `manual`, and `external`. Array of strings. |
| `update_command` | Optional override for self and manual packages. |
| `remove_command` | Removal command for self and manual packages. |
| `manage` | `false` means devpkg must not upgrade or remove the entry. |
| `managed_by` | Who owns an external entry. |
| `note` | Human note preserved across edits. |

## Managers

### apt

- Installed version: `dpkg-query -W -f='${Version}' <pkg>`
- Latest: `apt-cache policy <pkg>`, use the `Candidate:` line
- Top-level check: `apt-mark showmanual <pkg>` must print the package
- Upgrade one: `sudo apt-get install --only-upgrade -y <pkg>`
- Remove one: `sudo apt-get remove -y <pkg>`

`apt-mark showmanual` is not enough to discover new top-level packages. The base image marks hundreds of packages manual. For additions, use the direct install history described in the update workflow.

### vp-global

- List: `vp list -g`
- Latest: `vp outdated -g --format json`
- Upgrade: `vp update -g <pkg>`
- Remove: `vp remove -g <pkg>`

`vp outdated` may exit nonzero when updates exist. Parse its JSON stdout and do not treat the exit code alone as failure.

### bun-global

- List top-level packages: `bun pm ls -g`, parse only the `├──` and `└──` lines
- Latest: `npm view <pkg> version`
- Upgrade: `bun update -g <pkg>`; if that fails, try `bun add -g <pkg>@latest`
- Remove: `bun remove -g <pkg>`

Do not list transitive packages from the Bun tree.

### rustup

- Installed: `rustc --version`
- Check: `rustup check`
- Upgrade: `rustup update`
- Remove: `rustup self uninstall`

### self

Use the entry's `version_command`, `update_command`, and `remove_command`. Do not invent commands.

### manual

Use the entry's `version_command`. Upgrades are unsupported unless `update_command` exists. Removal uses `remove_command`.

### external

List only. Never upgrade or remove. Report `managed_by`.

## Workflows

### list

Read the manifest and resolve each installed version live.

- Default: show all entries.
- `--tools`: hide `font` and `library` roles.
- `--json`: emit JSON.
- Report columns: name, installed version, manager, role, managed by.

### outdated

Read the manifest and compare installed against latest.

- apt: candidate differs from installed.
- vp-global: latest from `vp outdated -g --format json`.
- bun-global: latest from `npm view`.
- rustup: `rustup check` reports an update.
- self, manual, external: only include with `--all`, labelled `self-managed`, `manual`, or `external`.
- Report a table and a short count. Do not change anything.

### update

Reconcile the manifest with installed state. This is not a package upgrade.

Arguments: `--yes` applies the plan; without it, show the plan and stop. `--dry-run` is the same as omitting `--yes`.

Steps:

1. Read and validate the TOML.
2. Find removals:
   - apt: entry is not installed.
   - vp-global: package is absent from `vp list -g`.
   - bun-global: package is absent from top-level `bun pm ls -g`.
   - self, manual, external: `version_command` fails.
3. Find additions:
   - vp-global: packages in `vp list -g` that are not represented by any existing `package` or `name`.
   - bun-global: top-level packages in `bun pm ls -g` that are not represented. `@openchamber/web` is already represented by the `openchamber` entry, so skip it.
   - apt: direct installs only. Read `/var/log/apt/history.log` and rotated `.gz` variants. For blocks with `Requested-By: arvi`, parse `Install:` entries without `automatic`, strip `:arch`, keep currently installed packages, and exclude packages already represented. Never use plain `apt-mark showmanual` for additions.
   - self, manual, external: never auto-add.
4. Handle moved packages before adding: if an existing package is now present under a different top-level manager, update that entry's `manager` and `package` instead of creating a duplicate. Example: `ast-grep` moved from `bun-global` to `vp-global`.
5. Classify new apt entries: `fonts-*`, `xfonts-*`, and `ttf-*` are `font`; `lib*` is `library`; everything else is `tool`. Use the `tool` role when unsure and add a note.
6. Present the additions, removals, and manager changes as a compact diff.
7. If `--yes` is absent, stop after the plan. If present, back up the TOML, apply targeted edits, validate by parsing it with `tomllib`, and report the result.
8. Suggest running `devpkg-doctor`.

### upgrade

Upgrade packages through their origin managers. This never edits the TOML.

Arguments: optional names, `--all`, and `--yes`. Without `--yes`, show the plan and stop.

- Default selection: `tool` and `runtime` roles.
- `--all`: include fonts and libraries.
- Named arguments select only those entries.
- Skip `manual` unless `update_command` exists. Skip `external`.
- Build commands:
  - apt: `sudo apt-get install --only-upgrade -y <pkg>`
  - vp-global: `vp update -g <pkg>`
  - bun-global: `bun update -g <pkg>`, fallback `bun add -g <pkg>@latest`
  - rustup: `rustup update`
  - self: the entry's `update_command`
- Warn that upgrading `openchamber` or `vite-plus` may interrupt the running UI or toolchain.
- With `--yes`, run one entry at a time, stop on failure unless the user asked to continue, and report the outcome.

### doctor

Read and validate the manifest. Do not change anything.

- Parse the TOML and reject duplicate names.
- Every apt entry must be installed and must appear in `apt-mark showmanual`. If it is automatic, report `not top-level`.
- Every vp-global entry must appear in `vp list -g`.
- Every bun-global entry must appear in top-level `bun pm ls -g`.
- Every self, manual, and external entry's `version_command` must succeed.
- Report `manage = false` entries as external and managed by their owner.
- Optional `--extras`: list current manual apt packages not in the manifest. Warn that base-image packages appear in this list; it is a review hint, not a target list.

### remove

Remove one package through its origin manager and drop its manifest entry.

Arguments: a name, and `--yes` to apply.

1. Read the manifest and find the entry by name.
2. Refuse `manage = false` or `external` entries.
3. Build the removal command:
   - apt: `sudo apt-get remove -y <pkg>`; warn when the role is `font` or `library`.
   - vp-global: `vp remove -g <pkg>`
   - bun-global: `bun remove -g <pkg>`
   - self, manual, rustup: the entry's `remove_command`
4. Show the command and any `remove_warning`.
5. Without `--yes`, stop after the plan.
6. With `--yes`, execute the removal. On success, back up the TOML, remove only that entry, validate the TOML, and report.
7. Do not run autoremove. Do not remove dependencies manually.
