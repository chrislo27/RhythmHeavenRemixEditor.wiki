https://github.com/chrislo27/RhythmHeavenRemixEditor2

(This is a Markdown version of the README in the download.)

# Welcome to Rhythm Heaven Remix Editor 2!

**[Controls](#controls)**

## Starting the program
You NEED Java 1.8 (referred to as Java 8).

If you're on Windows, simply double click the `run_windows.bat` file.
Otherwise, run the jar file (double-click or right click > Run).
The second bat file (`loadAllSounds/doNotLazyLoad`) forces the game to load all the sounds at the start, rather than when you need it. It will have a MUCH LONGER loading time, but it may stop stutters when you first drag sounds in.

On macOS or Linux, use the two shell files provided.

Otherwise, use Terminal and type:
`java -jar RHRE.jar`

## Updating the program
Download the newest version from the GitHub releases, extract the zip, and copy (and overwrite) all files inside the folder into your main directory where you keep the program. This ensures you keep your custom sounds and palettes.

## Reporting an issue
Before reporting an issue, make sure to visit the troubleshooting page.
https://github.com/chrislo27/RhythmHeavenRemixEditor2/wiki/Troubleshooting
When reporting an issue, make sure to include a log file (find it in the logs folder in the directory). If you do not fill out the issue form correctly, I will most likely reject it for being invalid. Just saying "it crashes" is no help at all.
https://github.com/chrislo27/RhythmHeavenRemixEditor2/issues

## Use in YouTube videos
Yes, you can use this in your YouTube videos, monetized or not. Please use the Presentation mode by pressing the "Present" button on the toolbar before recording (since `v2.16.0`).

## Saving and loading
You should generally save as a .brhre2 file (bundled file). This means that the music is included in the file so you don't have to reload it each time. If you only want the data file, save it as a .rhre2 file.

## Custom SFX
Custom SFX can be used easily. Boot the editor up to the editor screen at least once, and a folder named `customSounds` will be made. Follow the README_SFX.txt inside.

## Recording your remixes
To record your remixes, you should use a program like Audacity and record the Stereo Mix (on Windows) output, or use recording software like OBS.

## Software license
This software is licensed under the GNU GPL-3.0 license. See the LICENSE.txt included for more detailed, or go to https://choosealicense.com/licenses/gpl-3.0/.

## Tips and Tricks
There's a silence cue under Extra > Count-Ins. You can use it to lengthen your remix (the remix plays up to the last cue) to fit the music in.

## Scripting Support
As of `v2.9.0`, experimental scripting support has been added. [View info about it here.](https://github.com/chrislo27/RhythmHeavenRemixEditor2/wiki/Scripting)

# Controls
To drag cues, select the series you want (GBA, DS, FEVER, MEGAMIX, etc.),
click on the game you want on,
then scroll on the pattern list. Click and drag out of the pattern list and it will
spawn in the pattern you've chosen.

To delete, drag to below the track area, or press DELETE or BACKSPACE.

If you can't scroll, W/S/UP/DOWN imitates scrolling.

```
Right click - change the start playback tracker
Middle click OR Ctrl+Right click - change the music's start time tracker
A/D or LEFT/RIGHT - move camera
	Hold CONTROL/SHIFT - faster
Click and drag from pattern area - place cues
Click and drag in track - Move cues
Holding ALT while clicking and dragging on an existing selection - Copy selection
SPACEBAR - Play/stop remix
SHIFT+SPACEBAR - Play/pause remix
HOME - Jump to beginning
END - Jump to end
DEL/BACKSPACE - Delete selection
1, 2, 3, ... - Tool select
Scroll while selecting cues - Change pitch
F8 - Debug mode
R while in debug mode and selecting cues - Export pattern to console
CONTROL+Z - Undo
CONTROL+Y - Redo
```

### BPM tool
```
Left click - add BPM marker
Scroll - change BPM
	Hold SHIFT - +/- 5
	HOLD CTRL  - +/-0.1
```

### Pattern split tool
```
Left click pattern - split into separate cues
```
