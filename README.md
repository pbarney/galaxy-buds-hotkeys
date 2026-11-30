# Galaxy Buds Hotkey Generator

Generate an AutoHotkey v2 script to trigger [Galaxy Buds Client](https://github.com/timschneeb/GalaxyBudsClient) actions using custom keyboard shortcuts. This provides a workaround for the Windows hotkey registration failure reported in [issue #523](https://github.com/timschneeb/GalaxyBudsClient/issues/523).

**[Open the hotkey generator](https://pbarney.github.io/galaxy-buds-hotkeys/)**

## Usage

1. Install [AutoHotkey v2](https://www.autohotkey.com/).
2. Open the generator and enter the full path to your Galaxy Buds Client executable.
3. Choose your shortcuts and their associated actions.
4. Download the generated `.ahk` file and double-click it to run it.

Keep Galaxy Buds Client running in the background. To launch the script automatically when signing in to Windows, place a shortcut to it in `shell:startup`.

## About

The generator is a single standalone HTML file with no external dependencies. It runs entirely in your browser and can also be used offline by opening `index.html` locally. It does not modify Galaxy Buds Client itself; the generated script invokes its CLI.

This is an independent, unofficial utility. The generated script has not yet been end-to-end tested on Windows.
