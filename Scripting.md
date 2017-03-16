## Note: not available until `v2.9.0`, which isn't out yet.

RHRE2 has **experimental** Lua scripting support, starting in `v2.9.0`. [Learn about Lua here](https://www.lua.org/), and [look at the style here](https://github.com/Olivine-Labs/lua-style-guide). (It should be noted that the style used here tends to lean towards Java's lowerCamelCase and using double-quotes for strings.)

# Types

### Entity
The entity type is what represents a cue or pattern.

| Field | Type | Description |
| ------|------|-------------|
| `beat` | `double` | Beat position of the entity. |
| `duration` | `double` | Duration of the entity in beats. |
| `track` | `int` | 1-based track position of the entity. Origin is bottom-left. |
| `id` | `string` | The ID of the entity. |
| `isPattern` | `bool` | If the entity is a pattern. |
| `semitone` | `int` | The adjusted pitch in semitones. May be negative. |

# Global Variables
Here are some global variables provided in the context of each script.

----

### `remix`
The Remix table. Contains access to the track, as well as adding/removing cues.

| Field | Type | Description |
| ------|------|-------------|
| `cues` | `table<int, entity>` | Immutable table of all the cues. The key is the index (1-based), the value is an Entity. See more info on Entities above. |

| Function | Parameters | Return Type | Description |
|-|----------|-------------|-------------|
| `addCue` | `id: string, beat: double, track: int, [duration: double]` | `index: int` | Adds a cue to the remix at the specified beat, track level, and optional duration. The ID determines if it is a pattern or not (patterns use underscores, every other ID uses a forward slash). Tracks are 1-based, and the origin is bottom-left. |
| `removeCue` | `index: int` | `successful: bool` | Removes a cue based on its index. Returns true if removed, false otherwise. |

Example:
```lua
local index = remix.addCue("frogHop/one", 5.0, 3) -- Adds the Frog Hop "one" count-in cue at beat 5.0 on the third track

local didRemove = remix.removeCue(index) -- Remove the cue, store the boolean result
print("Removed? " .. tostring(didRemove))
```

----



