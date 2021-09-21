# Manually Installing Plugins

Sometimes, it may be necessary to install plugins manually. The plugin manager may not be working and must be reinstalled using this method, or maybe the search isn't working.

## Compatible Versions

Ensure you are running Plover 4.x -- version 3 and below do not include plugin support.

## Windows

1. Find Plover's installation directory. It usually is in the format `C:\Program Files (x86)\Open Steno Project\Plover 4.0.0`. 
    
    You can find it by right-clicking a shortcut to Plover and selecting "Open File Location"

    ![Right-clicking shortcut to show Open File Location option](https://i.imgur.com/jsXQZA4.png)
2. You should see `plover.exe` and `plover_console.exe` in this folder. **Holding shift**, right-click and select "Open PowerShell Window Here" or "Open Command Prompt Window Here."

    ![Open Powershell option highlighted](https://i.imgur.com/vJAC3tE.png)
3. Type in the following command:

        .\plover_console.exe -s plover_plugins install plover-stenograph-usb

    where "plover-stenograph-usb" is replaced with the name of the plugin package you'd like to install. You can verify this name on [PyPi](https://pypi.org/search/?q=plover).

    ![Command above in Powershell](https://i.imgur.com/3AG4zfA.png)

    If the plugin is only available in a git repository (for example GitHub), type

        .\plover_console.exe -s plover_plugins install git+https://github.com/user/repo

    instead, where `https://github.com/user/repo` refers to the git URL.


4. Press Enter to run the command. Hopefully you'll see a message that says "Successfully installed" followed by a number of packages, ending with your plugin.

    ![Successful install screenshot with message highlighted](https://i.imgur.com/GfawoX3.png)
5. Restart Plover for changes to take effect.

## Mac

1. Open the Terminal app
2. Assuming Plover in installed in your Applications folder, enter this into Terminal and hit enter: `/Applications/Plover.app/Contents/MacOS/Plover -s plover_plugins install plover-stenograph-usb` where "plover-stenograph-usb" is replaced with the name of the plugin package you'd like to install. You can verify this name on [PyPi](https://pypi.org/search/?q=plover).

    If the plugin is only available in a git repository (for example GitHub), type

        /Applications/Plover.app/Contents/MacOS/Plover -s plover_plugins install git+https://github.com/user/repo

    instead, where `https://github.com/user/repo` refers to the git URL.

> `https://github.com/user/repo.git` is incorrect; make sure it is `https://github.com/user/repo`.

## Linux (AppImage)

1. `plover.AppImage -s plover_plugins install plover-stenograph-usb` where "plover-stenograph-usb" is replaced with the name of the plugin package you'd like to install. You can verify this name on [PyPi](https://pypi.org/search/?q=plover).
