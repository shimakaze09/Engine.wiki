# Lua scripting

Game authors write gameplay in **Lua 5.4** against the `engine` table the
runtime exposes. Scripts run in a sandbox: `dofile` and `loadfile` are
not available, `load` accepts text only, and every file path a script
uses must be relative and stay inside the asset root.

## The two kinds of script

**The scene script**, [`assets/main.lua`](https://github.com/shimakaze09/Engine/blob/main/assets/main.lua), is attached
to the *Scene Controller* entity. It sets up the scene and spawns
gameplay entities.

**Entity scripts**, such as
[`assets/scripts/player.lua`](https://github.com/shimakaze09/Engine/blob/main/assets/scripts/player.lua), give one
entity its behavior. You attach one like this:

```lua
engine.add_script_component(entity, "assets/scripts/player.lua")
```

## Script structure

Every script is a **module**: it returns a table of lifecycle functions.

```lua
local M = {}

-- Called once when Play is pressed.
function M.on_begin_play(self)
    engine.log("hello from " .. tostring(self))
end

-- Called once per rendered frame that advanced the simulation.
-- dt is that frame's total simulated time.
function M.on_tick(self, dt)
    if engine.is_key_down(engine.KEY_UP) then
        local vx, vy, vz = engine.get_velocity(self)
        engine.set_velocity(self, vx, vy, -5.0)
    end
end

return M
```

| Hook | When it runs |
| --- | --- |
| `on_begin_play(self)` | Once, when play starts |
| `on_tick(self, dt)` | Once per rendered frame that advanced the simulation. It does **not** run once per fixed step. |
| `on_end_play(self)` | When play stops |
| `on_save_state(self)` → table | Before a hot reload, to keep state across it |
| `on_reload(self, state)` | After a hot reload, with the table `on_save_state` returned |

`self` is an opaque, generation-checked entity handle. Older scripts that
use the `on_start` / `on_update` / `on_end` names still work as fallbacks.

## What the API covers

Look at the sample scripts for real usage. The API covers:

- Spawning and destroying entities (`engine.spawn_shape`, `engine.destroy_entity`, `engine.find_entity_by_name`)
- Transforms and physics (`get_position` / `set_position`, `get_velocity` / `set_velocity`, mass, friction, restitution, rotation locks)
- Materials (`set_roughness`, `set_metallic`, ...)
- Input (`engine.is_key_down(engine.KEY_...)`) and raycasts (`engine.raycast_all`)
- Timers: `engine.set_timeout()` and `engine.set_interval()`
- Coroutines: `engine.wait()`, `engine.wait_frames()` and `engine.wait_until()`
- Logging: `engine.log()`

Some bindings are generated from annotated C++ accessors
(`tools/binding_generator`). The hand-written bindings live in
per-domain files under [`scripting/src/`](https://github.com/shimakaze09/Engine/tree/main/scripting/src). Those
sources, plus the integration tests under
[`tests/integration/`](https://github.com/shimakaze09/Engine/tree/main/tests/integration), are the reference for the
exact API surface.

## Sample scripts

| Script | Shows |
| --- | --- |
| [`assets/main.lua`](https://github.com/shimakaze09/Engine/blob/main/assets/main.lua) | Scene setup, idempotent spawning, and hot-reload state |
| [`assets/scripts/player.lua`](https://github.com/shimakaze09/Engine/blob/main/assets/scripts/player.lua) | Input-driven movement, ground checks with raycasts, respawning |
| [`assets/scripts/moving_platform.lua`](https://github.com/shimakaze09/Engine/blob/main/assets/scripts/moving_platform.lua) | A scripted kinematic platform |
| [`assets/scripts/falling_rock.lua`](https://github.com/shimakaze09/Engine/blob/main/assets/scripts/falling_rock.lua) | A simple hazard |
| [`assets/scripts/island_hopper.lua`](https://github.com/shimakaze09/Engine/blob/main/assets/scripts/island_hopper.lua) | The Island Hopper template's game logic |
| [`assets/lib/utils.lua`](https://github.com/shimakaze09/Engine/blob/main/assets/lib/utils.lua) | A reusable helper module, loaded with `local utils = engine.require("assets/lib/utils.lua")` |
