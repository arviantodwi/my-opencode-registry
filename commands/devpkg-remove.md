---
description: Remove one package through its origin manager and drop its ~/devpkg.toml entry (requires --yes)
subagent: false
---

Load the skill `devpkg` by ID and run its `remove` workflow. User arguments: `$ARGUMENTS`

This removes the package and its manifest entry. Without `--yes`, present the plan and stop.
