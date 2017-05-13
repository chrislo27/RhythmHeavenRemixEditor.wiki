One of the biggest changes from RHRE0 to RHRE2 is that you don't need to actually edit code and recompile the editor to add a game. All of RHRE2's data is stored on json files. There are two json files you have to be worried about.

An excellent pull request that added Tongue Lashing is here: https://github.com/chrislo27/RhythmHeavenRemixEditor/pull/40

To add a new game, you must __define__ it in `games.json`, and have an appropriate folder with `data.json` and `icon.png`.

## JSON Basics
JSON stands for JavaScript Object Notation. It is a human-readable format that all RHRE2 games use to describe their cues and patterns, be it duration, size, loopability, etc.

There are a few key syntax things you have to know.

`{}` dictates an **object**. An object contains fields, which are named values.

`[]` dictates an **array**. This is a list of objects.

```json
{
  "stringField": "Stuff",
  "booleanField": true,
  "decimalField": 1.0,
  "objectField": {
    "fieldInsideAnObject": "test"
  },
  "arrayField": [
    {
      "fieldInsideAnArray": "array field",
      "objectInsideAnArray": {
        "testObjectArrayField": false
      }
    }
  ]
}
```

## Syntactical Requirements
Use `lowerCamelCase` in ID specific cases. Not `TitleCase` or any other weird variants. If you use the wrong casing, I will immediately tell you to fix your pull request. Follow the rest of the games' formatting! Also, please indent correctly (2 spaces).

## Three Key Files
There are three key files that all newly databased games must have. Lacking any of this will result in a pull request rejection.

#### `games.json`
Located in `assets/data/` ([click here for the folder](https://github.com/chrislo27/RhythmHeavenRemixEditor/tree/master/core/assets/data)), this defines all the other games that must be loaded.
It is a **string array** with the IDs of all the other games, in alphabetical order.

#### `icon.png`
A 32x32 PNG image for each game. Must be present. If this is already present, please respect the original (do not overwrite it).

#### `data.json`
Located in `assets/sounds/cues/<gameID>/`, this defines the game, the cues to load, and patterns. There is an example at `assets/sounds/cues/example/` ([click here for the folder](https://github.com/chrislo27/RhythmHeavenRemixEditor/tree/master/core/assets/sounds/cues/example)), and you should follow that format (without comments). All the comments in the example should be self-explanatory, but I'll go into more detail about the structure.

## `data.json` Structure
```
{
  // example data.json

  "gameID": "example",
  // spaceDance, spaceball, catchyTune, etc
  "gameName": "Example Game",
  // human-readable name
  "series": "tengoku",
  // the game series this is from
  // can be tengoku, ds, fever, megamix, side
  // if a game is present in Megamix and its original game, use the original game
  // this field is optional for non-canon games

  "cues": [
    // JSON array of cue objects

    {
      "id": "gameFolder/soundFile",
      // where the editor will find the sound file
      "fileExtension": "ogg",
      // OPTIONAL - defaults to ogg
      // please use the ogg vorbis format

      "deprecatedIDs": [],
      // OPTIONAL
      // used internally in case an ID changes

      "duration": 0.5,
      // the duration in beats for this cue - use up to 6 digits (one-third is 0.333333)

      "name": "person - cue - part",
      // human-readable name, ex: gramps - let's sit down - sit

      // OPTIONAL fields below - they are not necessary

      "canAlterPitch": false,
      // if the pitch can be edited (Launch Party, Built to Scale DS, etc.) - default false
      "canAlterDuration": false,
      // if you can stretch/shrink this cue (Moai Doo-Wop, Glee Club, etc.) - default false
      // note that this will set loops to true (unless loops is set manually)

      "introSound": "gameFolder/otherSound",
      // the sound ID used for stuff like Moai Doo-Wop - the "d" sound for ooo
      // note that this sound will automatically be hidden

      "baseBpm": 105,
      // used for Manzai Birds
      // note that if this is present, canAlterPitch will always be set to false

      "loops": false
      // if the sound loops if the clip is shorter than the cue duration
      // this overrides canAlterDuration's setting
    }
  ],
  "patterns": [
    // JSON array of pattern objects
    // NOTE: this must be present even if patterns aren't used (an empty array [] will work)
    // This can be automatically generated if you enable debug mode with F8, then press R while having cues selected
    // this will export a pattern to the console/log file

    {
      "id": "example_pattern",
      // usually gameID_<name>
      "name": "Pattern 1",
      // human-readable name

      "deprecatedIDs": [],
      // OPTIONAL
      // used internally in case an ID changes

      "isStretchable": false,
      // OPTIONAL if the pattern can be stretched
      // used for stuff like Bouncy Road, Clappy Trio
      // this is automatically true if any of the cues has canAlterDuration set to true

      "cues": [
        {
          "id": "gameFolder/soundFile",
          // the sound ID
          "beat": 0.0,
          // the beat, where 0.0 is the start of the pattern (it's relative)
          "track": 0,
          // the Y-level, 0 is bottom, Y-up

          "duration": 1.0,
          // OPTIONAL - the duration (used for cues with canAlterDuration)
          "semitone": 2
          // OPTIONAL - the semitone difference - positive is higher, negative is lower
          // used for stuff like Bouncy Road where the last two notes change (but are the same sound file)
        }
      ]
    }
  ]
}
```