# Getting started

This page takes you from a fresh machine to a built engine and a passing
test suite. Pick your platform, then copy the commands in order. For every
build option and troubleshooting entry, see the [README](https://github.com/shimakaze09/Engine/blob/main/README.md).

| Platform | What you get | Section |
| --- | --- | --- |
| Linux: Ubuntu / Debian | Editor + full test suite | [apt](#linux-ubuntu--debian-apt) |
| Linux: Fedora | Editor + full test suite | [dnf](#linux-fedora-dnf) |
| Windows 10/11 x64 | Editor + full test suite | [winget](#windows-winget) |
| macOS | Build + headless tests only (no editor, see [decision 0002](https://github.com/shimakaze09/Engine/blob/main/docs/decisions/0002-macos-is-a-test-lane.md)) | [Homebrew](#macos-homebrew) |

Every platform needs **CMake 3.28+**, **Ninja**, **Python 3**, **Git**, a
**C++23 compiler**, and internet access for the first configure. That
first configure downloads SDL3, bgfx, Lua, ImGui and the other
dependencies with `FetchContent`, and builds bgfx's shader compiler, so it
takes a while. Later builds are incremental.

---

## Linux: Ubuntu / Debian (apt)

Needs Ubuntu 24.04+ or Debian 13+. Use **clang 19**: the default clang 18 on
Ubuntu 24.04 cannot compile the engine's use of `<expected>`.

**1. Install the toolchain and the system libraries** that bgfx and SDL3
need:

```bash
sudo apt-get update
sudo apt-get install -y git cmake ninja-build python3 clang-19 \
  libgl1-mesa-dev libglu1-mesa-dev libegl1-mesa-dev \
  libx11-dev libxext-dev libxrandr-dev libxi-dev \
  libxcursor-dev libxinerama-dev libxxf86vm-dev \
  libxtst-dev libxfixes-dev libxss-dev \
  libwayland-dev libxkbcommon-dev \
  libasound2-dev libpulse-dev
```

**2. Clone, configure, build, test.** The `clang-19` package installs its
binaries as `clang-19` / `clang++-19`, so point the preset at them:

```bash
git clone https://github.com/shimakaze09/Engine.git
cd Engine
cmake --preset linux-clang-debug -DCMAKE_C_COMPILER=clang-19 -DCMAKE_CXX_COMPILER=clang++-19
cmake --build build --parallel
ctest --test-dir build --output-on-failure -LE gpu
```

**3. Run the editor:**

```bash
./build/engine_editor_app
```

---

## Linux: Fedora (dnf)

Needs Fedora 41+, which ships clang 19 or newer as plain `clang` /
`clang++`. That is what the preset expects, so no compiler override is
needed.

**1. Install the toolchain and the system libraries:**

```bash
sudo dnf install -y git cmake ninja-build python3 clang libstdc++-devel \
  mesa-libGL-devel mesa-libGLU-devel mesa-libEGL-devel \
  libX11-devel libXext-devel libXrandr-devel libXi-devel \
  libXcursor-devel libXinerama-devel libXxf86vm-devel \
  libXtst-devel libXfixes-devel libXScrnSaver-devel \
  wayland-devel libxkbcommon-devel \
  alsa-lib-devel pulseaudio-libs-devel
```

**2. Clone, configure, build, test:**

```bash
git clone https://github.com/shimakaze09/Engine.git
cd Engine
cmake --preset linux-clang-debug
cmake --build build --parallel
ctest --test-dir build --output-on-failure -LE gpu
```

**3. Run the editor:**

```bash
./build/engine_editor_app
```

---

## Windows (winget)

The canonical Windows compiler is **clang-cl**, which comes with Visual
Studio's "C++ Clang tools" component. It also needs the MSVC libraries and
the Windows SDK, which the C++ build tools workload installs.

**1. Install the tools.** Run in PowerShell. Each command may raise a UAC
prompt.

```powershell
winget install --id Git.Git -e
winget install --id Kitware.CMake -e
winget install --id Ninja-build.Ninja -e
winget install --id Python.Python.3.12 -e
winget install --id Microsoft.VisualStudio.2022.BuildTools -e --override "--wait --passive --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.Llvm.Clang --includeRecommended"
```

If you already have Visual Studio 2022 (17.13+) or 2026, open the Visual
Studio Installer instead. Under *Desktop development with C++*, tick
**C++ Clang tools for Windows**.

**2. Open a fresh PowerShell and enter the x64 developer environment.**
This puts `clang-cl` and the MSVC libraries on `PATH`. The default
*Developer PowerShell* shortcut targets x86, so use this instead:

```powershell
& "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\Common7\Tools\Launch-VsDevShell.ps1" -Arch amd64 -HostArch amd64
clang-cl --version   # should print clang 19 or newer
```

For a full Visual Studio install, replace `BuildTools` in the path with
`Community`, `Professional` or `Enterprise`. The *x64 Native Tools
Command Prompt* shortcut also works.

**3. Clone, configure, build, test** in that same shell:

```powershell
git clone https://github.com/shimakaze09/Engine.git
cd Engine
cmake --preset windows-clang-cl-debug
cmake --build build --parallel
ctest --test-dir build --output-on-failure -LE gpu
```

**4. Run the editor:**

```powershell
.\build\engine_editor_app.exe
```

---

## macOS (Homebrew)

macOS is a **build and headless-test platform only**. There is no macOS
editor, and the shader cook is turned off because bgfx's shader compiler
does not build with AppleClang. Use macOS to check that your change
compiles under AppleClang and passes the headless tests.

**1. Install the tools:**

```bash
xcode-select --install          # AppleClang; skip if Xcode is already installed
brew install git cmake ninja python
```

(No Homebrew yet? Install it from [brew.sh](https://brew.sh).)

**2. Clone, configure, build, test:**

```bash
git clone https://github.com/shimakaze09/Engine.git
cd Engine
cmake --preset macos-clang-debug -DENGINE_BGFX_SHADERC=OFF
cmake --build build --parallel
ctest --test-dir build --output-on-failure -LE gpu
```

---

## After the first build

**The editor** (Linux and Windows) loads `assets/main.scene` and
`assets/main.lua` from the build output, where CMake copies `assets/`.
Run it from the repository root. Press **Play** to start the simulation.
The scene script spawns the sample entities, and the arrow keys move the
player box.

**`-LE gpu`** skips the tests that need a real GPU and a window. Leave it
off on a desktop with a working GPU to run everything.

| Want to... | Do this |
| --- | --- |
| See every configure, build and test preset | `cmake --list-presets` |
| Build optimised | Use the `-release` preset (for example `linux-clang-release`) |
| See every test the engine holds itself to | `ctest --test-dir build -N` |
| Run one group of tests | `ctest --test-dir build --output-on-failure -R engine_unit_` (also `engine_integration_`, `engine_smoke`, `engine_bench_`) |
| Convert a glTF/GLB model into an engine mesh | `cmake --build build --target asset_packer`, then `build/tools/asset_packer/asset_packer <in.glb> <out.mesh>` |
| Write gameplay code | Read [[Lua Scripting]] |
| Change engine code | Read [[Repository Map]] and [[Contributing]] |

## Common problems

| Symptom | Fix |
| --- | --- |
| `CMAKE_CXX_COMPILER` not found on Ubuntu | You installed `clang-19` but ran the preset without `-DCMAKE_CXX_COMPILER=clang++-19` |
| Errors in `<expected>` or about `__cpp_concepts` | Your clang is older than 19. Install clang 19+ |
| `clang-cl` not recognised on Windows | You are not in the x64 developer shell (step 2), or the *C++ Clang tools* component is not installed |
| Configure cannot find SDL3 | Make sure the first configure has internet access. On Linux, install the X11 packages listed above |
| Configure fails because Python is missing | Install Python 3 and make sure it is on `PATH` (or set `Python3_EXECUTABLE`) |
| Changed compiler and now configure fails | Delete `build/` and configure again. CMake caches the first compiler it sees |
| Editor starts but assets are missing | Run it from the repository root, against the build output that holds the copied `assets/` |
| Rendering looks wrong or shaders fail | Check that the shader cook ran (`ENGINE_BGFX_SHADERC=ON`) and that `build/shaders/bgfx/cooked/` exists |

The [README's troubleshooting section](https://github.com/shimakaze09/Engine/blob/main/README.md#troubleshooting) has the
full list.
