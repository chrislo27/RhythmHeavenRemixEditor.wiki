## Line separators
Use CRLF. (`\r\n`) You should be using a competent text editor like Notepad++ that can render these correctly, anyway.

## Encoding
Use UTF-8. Don't use anything else (includes BOM).

## Language guidelines
Separate languages into their own game.

Append the two-letter language code at the end of it.

Example ID: `fanClubJa`
```
Name     - ID ending - Icon code
English  - En        - EN
Japanese - Ja        - JA
Spanish  - Es        - ES
Korean   - Ko        - KO
French   - Fr        - FR
German   - De        - DE
Italian  - It        - IT
```

The language icon templates can be found in [this folder](https://github.com/chrislo27/RhythmHeavenRemixEditor2/tree/dev/core/assets/sounds/cues/example).

![English icon](https://raw.githubusercontent.com/chrislo27/RhythmHeavenRemixEditor2/dev/core/assets/sounds/cues/example/iconEn.png)
![Japanese icon](https://raw.githubusercontent.com/chrislo27/RhythmHeavenRemixEditor2/dev/core/assets/sounds/cues/example/iconJa.png)
![Spanish icon](https://raw.githubusercontent.com/chrislo27/RhythmHeavenRemixEditor2/dev/core/assets/sounds/cues/example/iconEs.png)
![Korean icon](https://raw.githubusercontent.com/chrislo27/RhythmHeavenRemixEditor2/dev/core/assets/sounds/cues/example/iconKo.png)
![French icon](https://raw.githubusercontent.com/chrislo27/RhythmHeavenRemixEditor2/dev/core/assets/sounds/cues/example/iconFr.png)
![German icon](https://raw.githubusercontent.com/chrislo27/RhythmHeavenRemixEditor2/dev/core/assets/sounds/cues/example/iconDe.png)
![Italian icon](https://raw.githubusercontent.com/chrislo27/RhythmHeavenRemixEditor2/dev/core/assets/sounds/cues/example/iconIt.png)

Game names should be `NAME (language name in English)`. Example: `Space Dance (English)` and `Space Dance (Japanese)`. **DO NOT** put them in the native language's name because the editor will probably not display it!

## Platform guidelines
Name your IDs and human-readable names according to the game's platform, **EXCEPT FOR** 3DS, in which case use Megamix.

Example: `builtToScaleFever`, `Built to Scale (Fever)`; `sneakySpiritsWii`, `Sneaky Spirits (Fever)`; `coinTossMegamix`, `Coin Toss (Megamix)`; `coinTossDS`, `Coin Toss (DS)`

## Naming guidelines
All pattern names should be in English. Example: "kamone!" should still be "I suppose!" even in the Japanese version. The exception to this is all unlocalized games (ex: Rap Men, Rap Women, Manzai Birds, etc).

The **purpose** of the cue/pattern should be in English, but syllables do not have to be. Example: Glee Club (Korean) has "chadange" as its "together now", and the pattern name should be "together now!". However, the syllables that make up that pattern do not have to be in English. If the sound effect is monosyllabic, it should be in English.