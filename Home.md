# Engine wiki

**Engine** is an open-source C++23 game engine built from scratch: SDL3 for
windowing and input, bgfx for rendering (deferred + forward, PBR/IBL), a
fixed-capacity ECS, CPU-deterministic physics, Lua 5.4 gameplay scripting,
miniaudio, and an ImGui editor.

It is **not production-complete**. The engine itself is the product. The
bundled Island Hopper template and sample content are there as integration
and test fixtures.

## Who works where

| You are... | You work in... | Start with |
| --- | --- | --- |
| A **game author** | Lua scripts and the editor | [[Getting Started]], then [[Lua Scripting]] |
| An **engine contributor** | C++ under strict rules | [[Getting Started]], [[Repository Map]], then [[Contributing]] |

## Pages

- **[[Getting Started]]**: install the prerequisites, build, run the editor, run the tests.
- **[[Repository Map]]**: what each directory and module does, and how they depend on each other.
- **[[Lua Scripting]]**: how a script is structured, and where the samples are.
- **[[Contributing]]**: branches, pull requests, CI, and how `main` is protected.

## Where the authoritative information lives

This wiki is an orientation guide. When it disagrees with one of these
sources, the source wins:

| Source | Owns |
| --- | --- |
| [`README.md`](https://github.com/shimakaze09/Engine/blob/main/README.md) | Prerequisites, presets, build options, troubleshooting |
| [`CLAUDE.md`](https://github.com/shimakaze09/Engine/blob/main/CLAUDE.md) | The contributor contract: the rules every change must satisfy |
| [`docs/architecture.md`](https://github.com/shimakaze09/Engine/blob/main/docs/architecture.md) | Architecture invariants and module ownership |
| [`docs/vision.md`](https://github.com/shimakaze09/Engine/blob/main/docs/vision.md) | Product direction and priorities |
| [`docs/decisions/`](https://github.com/shimakaze09/Engine/tree/main/docs/decisions) | Decision records, with dates and reasons |
| [Issue tracker](https://github.com/shimakaze09/Engine/issues) | Open scope: bugs, findings, tech debt |
| `ctest --test-dir build -N` | Which behaviors have a test behind them |

The repository deliberately has no feature-status list (see
[decision 0008](https://github.com/shimakaze09/Engine/blob/main/docs/decisions/0008-evidence-before-status.md)). A
feature counts as working only when a test covers it.
