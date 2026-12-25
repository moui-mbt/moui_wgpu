# MoUI WGPU

Out-of-tree native WGPU diagnostics for the [MoUI](https://github.com/wzzc-dev/MoUI)
framework. MoUI mainline keeps the renderer-neutral `moui_3d` addon and the
browser-facing 3D WebGPU provider; this repository owns the native
`wgpu_mbt`-backed routes.

## Modules

| Module | Version | Role |
|---|---|---|
| `wzzc-dev/moui_wgpu_renderer` | `0.11.1` | Native diagnostic 2D WGPU renderer and native text integration |
| `wzzc-dev/moui_3d_wgpu_renderer` | `0.11.1` | Native diagnostic 3D WGPU provider for `wzzc-dev/moui_3d` |

The package namespace remains `wzzc-dev/*`; only the GitHub repository moved to
`moui-mbt/moui_wgpu`.

These modules consume the published MoUI framework `0.11.3` packages from the
registry: `wzzc-dev/moui@0.11.3` and `Milky2018/wgpu_mbt@0.16.2`, plus the
`moui_3d` addon pinned at `wzzc-dev/moui_3d@0.11.0`. The examples additionally
pin `wzzc-dev/moui_skia_renderer@0.11.3`,
`wzzc-dev/moui_3d_physics@0.11.0`, and
`wzzc-dev/moui_3d_physics_rapier@0.11.0`. There is no sibling MoUI checkout or
path override in this repository.

## Examples

- `examples/three_d_viewer_native` is the native-only glTF/animation viewer.
  Its macOS composition root selects the native WGPU 3D provider while the
  shared app package remains renderer-neutral.
- `examples/three_d_physics_viewer` drives the Rapier-backed physics scene
  through the native WGPU 3D provider.

The browser-only `examples/three_d_viewer` (WASM + `moui_3d_web_renderer`)
remains in MoUI.

## Build and test

```sh
moon update
moon check --target native
moon test moui_wgpu_renderer --target native
moon test moui_3d_wgpu_renderer --target native
moon test examples/three_d_viewer_native/app --target native
moon test examples/three_d_physics_viewer/app --target native
moon fmt --check
```

CI runs the workspace check and targeted unit tests on Linux, macOS, and
Windows. Real GPU presentation is intentionally diagnostic and is not part of
the blocking matrix; run it only on a matching host with a working WGPU
backend.

## Migration note

The initial import is a clean snapshot copied from `wzzc-dev/MoUI` main at
commit `f3bf79e1e3b2bd6f1bdfbf4eb5f667a6e940b6c0` (2026-12-14, after the
Phase 1 WGPU diagnostic demotion). Full pre-migration file history remains in
the MoUI repository. The import branch contains only the two native renderer
modules, their native examples, registry-only dependency manifests, release
metadata, and CI; the `web_wasm` viewer package is deliberately excluded.

The first diagnostic release line is `0.11.1` for both modules. The 3D provider
previously used the independent `0.2.2` version inside MoUI; the move aligns it
with the MoUI 0.11 diagnostic line while keeping the package name unchanged.

## License

Apache-2.0. See [LICENSE](LICENSE).
