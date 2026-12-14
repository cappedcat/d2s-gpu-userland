# d2s-gpu-userland

Reproducible CI builds of the open-source GPU stack for the Galaxy Note 10+ (d2s, Exynos 9825) Darwin port: Mesa/Panfrost OpenGL compositor libraries and a Metal-on-Vulkan bundle, cross-built from pinned public sources on GitHub's macOS runners.

Only public open-source code is built. No Apple OS images or firmware are in this repo or its artifacts; the build uses Xcode's iPhoneOS SDK on the runner, the same way any Apple-platform open-source project is built.

## What it builds

| Workflow | Artifact | Contents |
|---|---|---|
| `gpu-userland` | `gl-compositor` | Mesa 25.0.7 + Panfrost (Mali), sbca, libsbgl, libOSMesa |
| `metal` | `metal-bundle` | Mesa 26 PanVK, SPIRV-to-Metal translation bundle (StarbiteMetal), small libraries |

Both workflows fetch [Scion-Project/scion-kernel](https://github.com/Scion-Project/scion-kernel) at a pinned commit (default `8accc9c`) and apply the small patch fixes kept in the workflow files. The `metal` workflow also pins [SPIRV-Headers](https://github.com/KhronosGroup/SPIRV-Headers) (`cb42dec`) to the revision its translator was built against.

## Run it

1. Fork this repo.
2. Actions → `gpu-userland` → **Run workflow**. Optionally set `scion_ref` to another scion-kernel commit.
3. Download the `gl-compositor` artifact from the finished run. Repeat with `metal` for `metal-bundle`.

Builds run on `macos-15` runners with Xcode 16.4 (selected by the workflows). Expect roughly 3 minutes for `gpu-userland` and 15 minutes for `metal`.

## Status

Experimental. Both workflows are green as of 2026-12-06 (`gpu-userland` run #2, `metal` run #5). On-device integration with the d2s port is in progress; artifacts are not yet tested as a released set.

## The d2s port

This repo is the graphics piece of a wider bring-up effort: booting an open-source Darwin-based system on the Galaxy Note 10+ (d2s), an old Exynos phone, and getting its Mali GPU working with open drivers. Other maintainers are bringing up the same device — GPU layer, brightness, Bluetooth, sound, battery, and S Pen support have been reported working — and this repo's job is to keep the GPU stack buildable from public sources, with pinned revisions and documented patch fixes, so anyone can reproduce the artifacts. Port progress is posted on Reddit ([u/somelarper](https://www.reddit.com/user/somelarper)).

## Related

- Upstream sources: [Scion-Project/scion-kernel](https://github.com/Scion-Project/scion-kernel) — the build scripts and patch sets live there; this repo is the pinned, reproducible CI layer on top.
- [Mesa / Panfrost](https://docs.mesa3d.org/drivers/panfrost.html), [SPIRV-Headers](https://github.com/KhronosGroup/SPIRV-Headers)

## License

MIT — see [LICENSE](LICENSE). Upstream components keep their own licenses (Mesa: MIT/X11 family).
