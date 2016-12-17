One of the biggest changes from RHRE0 to RHRE2 is that you don't need to actually edit code and recompile the editor to add a game. All of RHRE2's data is stored on json files. There are two json files you have to be worried about.

**Note:** You **MUST** have a good understanding of how json works.

An excellent pull request that added Tongue Lashing is here: https://github.com/chrislo27/RhythmHeavenRemixEditor/pull/40

To add a new game, you must __define__ it in `games.json`, and have an appropriate folder with `data.json` and `icon.png`.

***

####`games.json`
Located in `assets/data/` ([click here for the folder](https://github.com/chrislo27/RhythmHeavenRemixEditor/tree/master/core/assets/data)), this defines all the other games that must be loaded.
It is a **string array** with the IDs of all the other games, in alphabetical order.

***

####`icon.png`
A 32x32 PNG image for each game. Must be present.

***

####`data.json`
Located in `assets/sounds/cues/<gameID>/`, this defines the game, the cues to load, and patterns. There is an example at `assets/sounds/cues/example/` ([click here for the folder](https://github.com/chrislo27/RhythmHeavenRemixEditor/tree/master/core/assets/sounds/cues/example)), and you should follow that format (without comments). All the comments in the example should be self-explanatory.