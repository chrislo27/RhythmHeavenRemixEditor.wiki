## Note: not available until `v2.9.0`, which isn't out yet.

RHRE2 has **experimental** Lua scripting support, starting in `v2.9.0`. [Learn about Lua here](https://www.lua.org/), and [look at the style here](https://github.com/Olivine-Labs/lua-style-guide).

# Global Variables
Here are some global variables provided in the context of each script.

----

### `remix`
The Remix table. Contains access to the track, as well as adding/removing cues.

| Function | Return Type | Description |
|----------|-------------|-------------|
| `addCue(id: string, beat: double, track: int, [duration: double])` | `index: int` | Adds a cue to the remix at the specified beat, track level, and optional duration. The ID determines if it is a pattern or not (patterns use underscores, every other ID uses a forward slash). |
| `removeCue(index: int)` | `successful: bool` | Removes a cue based on its index. Returns true if removed, false otherwise. |

----



