# Repository map: what does what

This page describes where code lives. It does not say which features work;
the tests and the [issue tracker](https://github.com/shimakaze09/Engine/issues)
do that. The authoritative version of the module table is
[`docs/architecture.md`](https://github.com/shimakaze09/Engine/blob/main/docs/architecture.md).

## Dependency direction

Modules depend strictly **downward**:

```
app → editor → runtime → renderer / physics / scripting / audio → content → core / math
```

- An arrow gives the direction, not adjacency. `editor` may reach
  `renderer` directly.
- In the bottom tier, `math → core` is allowed and `core → math` is not.
- The four mid-tier subsystems (`renderer`, `physics`, `scripting`,
  `audio`) are **siblings**: they never include or link each other. They
  meet only in `runtime`, which owns the bridges between them.
- `content` is the generic asset layer and depends only on `core`.

[`tools/check_module_deps.py`](https://github.com/shimakaze09/Engine/blob/main/tools/check_module_deps.py) enforces this
in CI.

## Engine modules

Each module has a `CMakeLists.txt`, public headers under
`include/engine/<module>/`, and private implementation (including private
headers) under `src/`.

| Directory | What it does |
| --- | --- |
| [`core/`](https://github.com/shimakaze09/Engine/tree/main/core) | The base layer: bootstrap and config, platform glue (SDL, paths, native handles), logging, cvars and console, event bus, input and input maps, the virtual file system (VFS), JSON, job system, allocators, profiler, reflection, entity handles, the service locator, and shared primitives |
| [`math/`](https://github.com/shimakaze09/Engine/tree/main/math) | Header-only vectors, matrices, quaternions, transforms, bounding volumes, and component PODs |
| [`content/`](https://github.com/shimakaze09/Engine/tree/main/content) | The generic asset layer: asset identity, the metadata store, dependency edges and ordered loading, async streaming, staleness diagnostics, and the LRU cache |
| [`physics/`](https://github.com/shimakaze09/Engine/tree/main/physics) | Deterministic physics: bodies, colliders, convex hulls, heightfields, continuous collision detection, the contact solver, joints, queries, and materials |
| [`renderer/`](https://github.com/shimakaze09/Engine/tree/main/renderer) | Rendering: the asset database, mesh and texture loading, the shader system, the `RenderDevice` contract and its bgfx backend, command buffers, shadows, light culling, the post-processing stack, and the GPU profiler |
| [`audio/`](https://github.com/shimakaze09/Engine/tree/main/audio) | Audio on miniaudio: sound handles, bus groups, one-shot instance pool, 3D listener, streaming music |
| [`scripting/`](https://github.com/shimakaze09/Engine/tree/main/scripting) | Lua 5.4: the runtime and sandbox, the DAP debugger, hot reload with state persistence, generated bindings, and hand-written bindings split by domain |
| [`runtime/`](https://github.com/shimakaze09/Engine/tree/main/runtime) | Ties everything together: public `bootstrap` / `run` / `shutdown`, the frame pipeline, the `World` (ECS), scene and prefab serialization, the subsystem bridges, render prep, skeletal animation, save data, timers, cameras, and game mode/state |
| [`editor/`](https://github.com/shimakaze09/Engine/tree/main/editor) | The ImGui editor: the play-mode session, hierarchy, undoable commands, the content browser, inspector and material editor panels, and editor cameras |
| [`app/`](https://github.com/shimakaze09/Engine/tree/main/app) | The `engine_editor_app` entry point: `bootstrap()`, `run()`, `shutdown()` |

## Everything else

| Directory | What it holds |
| --- | --- |
| [`assets/`](https://github.com/shimakaze09/Engine/tree/main/assets) | Shaders and their cook manifest, the sample scene (`main.scene`, `main.lua`), per-entity scripts (`scripts/`), a shared Lua library (`lib/`), meshes, props, sounds, fonts, and starter templates (`templates/`). Each asset has a `.meta` sidecar carrying its identity |
| [`tests/`](https://github.com/shimakaze09/Engine/tree/main/tests) | `unit/`, `integration/`, `smoke/` and `benchmark/` suites, all run through CTest, plus the shared harness |
| [`tools/`](https://github.com/shimakaze09/Engine/tree/main/tools) | `asset_packer` (glTF/GLB to `.mesh`), `binding_generator` (Lua bindings), `engine_validate` (command-line scene validator), Python asset generators, and the `check_*.py` audit gates that CI runs |
| [`cmake/`](https://github.com/shimakaze09/Engine/tree/main/cmake) | Shared CMake helpers (strict compile flags) and toolchain files |
| [`docs/`](https://github.com/shimakaze09/Engine/tree/main/docs) | Architecture invariants, product vision, decision records |
| [`.claude/skills/`](https://github.com/shimakaze09/Engine/tree/main/.claude/skills) | Step-by-step procedures for contributors and agents: verifying a change, closing a finding, commenting, serialization, consolidating duplicated code, stewarding a PR |
| [`.github/`](https://github.com/shimakaze09/Engine/tree/main/.github) | CI workflows, issue templates, and the [`main` branch ruleset](https://github.com/shimakaze09/Engine/blob/main/.github/rulesets/protect-main.json) |

## How a frame runs

Each fixed simulation step runs one explicit dependency chain:

```
begin[n] → update / physics work → collision resolve → commit[n] → begin[n+1]
```

After the last commit, transform propagation and camera publication run on
the main thread. Render-prep jobs then fill per-thread command buffers,
which are merged and flushed to the bgfx backend. Stepping is
deterministic and does not depend on the worker-thread count, and CI
compares determinism hashes across every platform.

## Who owns what at runtime

| Tier | Owner | Owns |
| --- | --- | --- |
| Engine | `engine::bootstrap` / `engine::shutdown` | Core services, cvars and console, the Lua VM, the audio device, the renderer, the active `EngineConfig` |
| Run | `EnginePipeline` | The `World`, asset streaming, the command buffer, the mesh registry, bridge services |
| World | `World` | ECS, hierarchy, persistent ids, the physics context, timers, cameras |
| Editor | `EditorSession` | Editor state, behind the editor bridge |
