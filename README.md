# AutoHotkey Script Generator for controlling Galaxy Buds Client

This self-contained web page generates an AutoHotkey v2 script that triggers [Galaxy Buds Client](https://github.com/timschneeb/GalaxyBudsClient) actions using your own keyboard shortcuts. This is a workaround for the Windows hotkey registration bug reported in [issue #523](https://github.com/timschneeb/GalaxyBudsClient/issues/523).

# **[Run the hotkey generator](https://pbarney.github.io/galaxy-buds-hotkeys/)**

## How to use it

1. Install [AutoHotkey v2](https://www.autohotkey.com/).
2. Open the generator and enter the *full* path to your Galaxy Buds Client executable.
3. Choose your shortcuts and the associated actions.
4. Download the generated `.ahk` file and double-click it to run it.

You need to keep Galaxy Buds Client running in the background. If you want to launch the script automatically when signing in to Windows, put a shortcut to the script in `shell:startup` (typically something like `C:\Users\%USERNAME%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`).

## About this script

The generator is a standalone HTML file with no external dependencies. It doesn't access the network and runs entirely in your browser. It can be used offline by saving `index.html` to your computer and running it from there. It doesn't modify Galaxy Buds Client or its configuration... it controls it by sending command line instructions directly to GBC.

This is also version 1, so let me know if you have any problems by opening a new issue at https://github.com/pbarney/galaxy-buds-hotkeys/issues

This is just an independent, unofficial utility and is not affiliated with Galaxy Buds Client or Samsung.
