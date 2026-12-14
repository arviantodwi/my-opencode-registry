---
description: Reconcile ~/devpkg.toml with installed top-level packages (plan by default; --yes applies)
subagent: false
---

Load the skill `devpkg` by ID and run its `update` workflow. User arguments: `$ARGUMENTS`

This updates the TOML, not package versions. Without `--yes`, present the plan and stop.
