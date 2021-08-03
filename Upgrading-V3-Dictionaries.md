# Upgrading V3 Dictionaries

If you've installed Plover version 3 but have later switched to version 4, it is recommended you update main.json to stay up to date with the current learning resources. Since Plover does not remove the dictionaries on uninstallation, it is necessary to do this manually.

## Common Steps

First ensure that Plover version 4 is installed. You can download an up-to-date version of the Plover dictionary [here](https://raw.githubusercontent.com/openstenoproject/plover/master/plover/assets/main.json). Either open the link and save the file, or right click the link and press "save link as". You will need this file later to replace the old main.json dictionary.

On later versions of Plover version 4, you can open Plover's config folder via the option in the file menu:

![](https://i.imgur.com/iGRpgmh.png)

In this folder you will find the dictionaries. Simply replace the main.json file with the one you've downloaded. You will then need to either restart Plover, or reconnect the machine to refresh the dictionaries.

Alternatively, you can also delete main.json and Plover will replace it with its own version of the file on restart.

## Location of the config folder

The exact location of this folder depends on the operating system, and it is as follows.

### Windows
    C:\Users\<USERNAME>\AppData\Local\plover\plover
### Mac
    /Users/<user>/Library/Application Support/plover
### Linux (AppImage)
#### dev8 and before:
    ~/.local/share/plover
> NOTE: this location will still work for later versions of Plover due to backwards compatibility.
#### dev9 and after:
    ~/.config/plover