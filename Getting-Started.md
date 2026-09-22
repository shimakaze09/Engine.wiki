# Getting started

This page takes you from a fresh clone to a running editor and a passing
test suite. For every build option and troubleshooting entry, see the
[README](https://github.com/shimakaze09/Engine/blob/main/README.md).

## 1. Prerequisites

| Tool | Version | Why |
| --- | --- | --- |
| CMake | 3.28+ | Build system |
| Ninja | any recent | Generator used by the presets |
| Python 3 | 3.x | Generates the Lua bindings at configure/build time and runs the audit gates |
| C++23 compiler | see below | The engine uses C++23 |
| Git + internet | – | The first configure fetches SDL3, bgfx, Lua, ImGui and the other dependencies with `FetchContent` |

**Canonical compilers (Tier 1).** Use one of these for day-to-day work:

- Windows x64: `clang-cl` (the Visual Studio "C++ Clang tools" component)
- Linux x64: `clang++` (CI uses clang 19)
- macOS: AppleClang (Xcode command-line tools)

MSVC (Windows) and GCC (Linux) are Tier 2. CI builds with them to prove the
code is portable, but they are not the main development toolchains.

### Linux system packages

bgfx and SDL3 need the OpenGL, X11/Wayland and audio development headers.
On Ubuntu/Debian these are the packages CI installs:

```bash
sudo apt-get install -y clang-19 ninja-build cmake python3 \
  libgl1-mesa-dev libglu1-mesa-dev libegl1-mesa-dev \
  libx11-dev libxext-dev libxrandr-dev libxi-dev \
  libxcursor-dev libxinerama-dev libxxf86vm-dev \
  libxtst-dev libxfixes-dev \
  libxss-dev libwayland-dev libxkbcommon-dev \
  libasound2-dev libpulse-dev
```

## 2. Clone

```bash
git clone https://github.com/shimakaze09/Engine.git
cd Engine
```

## 3. Configure, build, test

Pick the canonical preset for your platform. `cmake --list-presets` lists
all of them, including the GCC, sanitizer and benchmark presets.

**Linux / macOS**

```bash
cmake --preset linux-clang-debug      # macOS: macos-clang-debug
cmake --build build --parallel
ctest --test-dir build --output-on-failure -LE gpu
```

**Windows** (in a *Developer PowerShell for VS*, so `clang-cl` and the MSVC
libraries are on `PATH`)

```powershell
cmake --preset windows-clang-cl-debug
cmake --build build --parallel
ctest --test-dir build --output-on-failure -LE gpu
```

The first configure takes a while because it downloads and builds the
third-party dependencies and cooks the shaders. Later builds are
incremental.

`-LE gpu` skips the tests that need a real GPU and a window. Leave it off
on a desktop machine with a working GPU to run everything.

## 4. Run the editor

```bash
./build/engine_editor_app            # Windows: build\engine_editor_app.exe
```

Run it from the repository root. CMake copies `assets/` into the build
output, and the editor loads `assets/main.scene` and `assets/main.lua` from
there. Press **Play** to start the simulation. The scene script spawns the
sample entities, and the arrow keys move the player box.

## 5. Useful next steps

| Want to... | Do this |
| --- | --- |
| See every test the engine holds itself to | `ctest --test-dir build -N` |
| Run one group of tests | `ctest --test-dir build --output-on-failure -R engine_unit_` (also `engine_integration_`, `engine_smoke`, `engine_bench_`) |
| Convert a glTF/GLB model into an engine mesh | `cmake --build build --target asset_packer`, then `build/tools/asset_packer/asset_packer <in.glb> <out.mesh>` |
| Validate an authored scene from the command line | Build the `engine_validate` tool |
| Write gameplay code | Read [[Lua Scripting]] |
| Change engine code | Read [[Repository Map]] and [[Contributing]] |

## Common problems

| Symptom | Fix |
| --- | --- |
| Configure cannot find SDL3 | Make sure the first configure has internet access. On Linux, install the X11 extension headers listed above |
| Configure fails because Python is missing | Install Python 3 and make it visible to CMake (`Python3_EXECUTABLE`) |
| Editor starts but assets are missing | Run it from the repository root, against the build output that holds the copied `assets/` |
| Rendering looks wrong or shaders fail | Check that the shader cook ran (`ENGINE_BGFX_SHADERC=ON`) and that `build/shaders/bgfx/cooked/` exists |

The [README's troubleshooting section](https://github.com/shimakaze09/Engine/blob/main/README.md#troubleshooting) has the
full list.
