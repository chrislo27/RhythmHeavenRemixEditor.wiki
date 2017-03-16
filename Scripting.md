## Note: not available until `v2.9.0`, which isn't out yet.

RHRE2 has **experimental** Lua scripting support, starting in `v2.9.0`. [Learn about Lua here](https://www.lua.org/), and [look at the style here](https://github.com/Olivine-Labs/lua-style-guide). (It should be noted that the style used here tends to lean towards Java's lowerCamelCase and using double-quotes for strings.)

## A note on immutability
You **must** use the `add/remove/change` (ex: `changeCueDuration`) methods for the objects provided. Changing their value directly **does not affect anything**, and will lead to **undefined behaviours!**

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
| `semitone` | `int` | The adjusted pitch in semitones. May be negative to indicate lower notes. |

### Tempo Change
The tempo change type is what represents a BPM change in the remix.

| Field | Type | Description |
| ------|------|-------------|
| `beat` | `float` | Beat position of the entity. |
| `seconds` | `float` | Seconds representation of the beat position. |
| `tempo` | `float` | The **new** tempo to switch to. |

# Global Variables
Here are some global variables provided in the context of each script.

----

## `remix`
The Remix table. Contains access to the track, as well as adding/removing cues.

### Fields
| Field | Type | Description |
| ------|------|-------------|
| `cues` | `table<int, entity>` | Immutable table of all the cues. The key is the index (1-based), the value is an Entity. See more info on Entities above. To modify, use the functions defined in `remix`. |
| `playbackStart` | `beat: float` | Returns the playback start in beats. |
| `musicStart` | `seconds: float` | Returns the music start in **seconds**. |
| `tempoChanges` | `table<int, tempo change>` | Immutable table of all the tempo changes. The key is the index (1-based), the value is a Tempo Change. To modify, use the functions defined in `remix`. |
| `length` | `beatLength: float` | Gets the length of the remix in beats. |
| `musicVolume` | `volume: float` | Gets the volume of the music as a percentage (0.0 to 1.0). |

----

### Functions

All functions are member functions (you must invoke it through `remix:func`).

| Function | Parameters | Return Type | Description |
|----------|----------|-------------|-------------|
| `beatsToSeconds` | `beats: float` | `seconds: float` | Converts beats to seconds. |
| `secondsToBeats` | `seconds: float` | `beats: float` | Converts seconds to beats. |
| `addCue` | `id: string, beat: float, track: int, [duration: float]` | `index: int` | Adds a cue to the remix at the specified beat, track level, and optional duration. The ID determines if it is a pattern or not (patterns use underscores, every other ID uses a forward slash). Tracks are 1-based, and the origin is bottom-left. This will allow intersections. Duration may be less than 0 to indicate inheriting the default duration. Returns the index, or -1 if it failed (duration too short). |
| `removeCue` | `index: int` | `successful: bool` | Removes a cue based on its index. Returns true if removed, false otherwise. |
| `moveCue` | `index: int, newPos: float` | `successful: bool` | Moves a cue. Returns true if successful, false otherwise. |
| `changeCueDuration` | `index: int, newDuration: float` | `successful: bool` | Changes a cue's duration. Returns true if successful, false otherwise. This can fail if the duration is too short (less than 0.125). |
| `changeCueSemitone` | `index: Int, newSemitone: int` | `successful: bool` | Change's a cue's semitone. Returns true if successful, false otherwise. This will fail if the limit has been reached, or if the cue cannot be changed. |
| `changePlaybackStart` | `newPos: double` | `oldPlayback: float` | Changes the playback tracker head. |
| `changeMusicStart` | `newPos: double` | `oldMusicStart: float` | Changes the music tracker head. |
| `changeMusicVolume` | `volume: double` | `oldVolume: float` | Changes the music volume as a percentage (0.0 to 1.0). |
| `changeMusic` | `absolutePath: string` | `successful: bool` | Changes the music, loading from an **absolute** path. Returns true if successful, false otherwise (errors printed to console). |
| `addTempoChange` | `beats: float, tempo: float` | `successful: bool` | Add a tempo change at the specified beat. Returns the new index, or -1 if it failed. Note that this is the only way to change a tempo change's tempo (remove and re-add).|
| `removeTempoChange` | `beat: float` | `successful: bool` | Remove a tempo change by its beat position. |
| `findTempoChange` | `beat: float` | `tempoChange: tempo change` | Find a tempo change by the beat it's on. Returns it if found, nil otherwise. |

----



