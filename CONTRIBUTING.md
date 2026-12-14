# Contributing

This repo is the pinned, reproducible CI layer for the d2s Darwin port's GPU stack. The build scripts and patch sets themselves live upstream in [Scion-Project/scion-kernel](https://github.com/Scion-Project/scion-kernel); changes here are about pins, workflow fixes, and patch-hunk maintenance.

## Ground rules

- **Only public open-source code.** No Apple OS images, firmware, or proprietary binaries in commits, issues, or artifacts.
- **Pins stay pinned.** Upstream fetches use full commit SHAs (`scion_ref`, SPIRV-Headers). A pin bump is its own change: say what changed upstream and re-check every patch hunk in the workflows against the new tree.
- **Patch hunks are documented.** If a hunk stops applying, don't silently drop it — note which upstream change obsoleted it, the way the `frontend-dexr` / `frontend-turned` rotation hunks are handled in `metal.yml`.

## Making a change

1. Fork, branch, edit.
2. Run both workflows (`gpu-userland` and `metal`) on your fork. A change is ready when both are green, or when the PR explains exactly which upstream breakage keeps one red.
3. Open a PR linking the workflow runs. Build failures in issues should include the run link and the failing step's log tail.

## Good first contributions

Issues labeled `good first issue` are scoped to be finishable without device hardware: checksums, pin-bump docs, CI hygiene.
