# The Plover Wiki has Moved!

<https://plover.wiki/index.php/Plugins>

<!--
# Plugins Manager

In Plover's main window under the `Tools` dropdown menu, select "Plugins Manager". Scroll down to find the plugin you want to install, select it, and click the "Install/Update" button.

![plugins](https://github.com/openstenoproject/plover/assets/52895314/57ee6411-c5ca-47a5-b645-ecbcc6da261b)

**Make sure to restart Plover afterwards by pressing the "Restart" button.** You can also restart Plover in the main window by opening the `File` dropdown menu, and clicking `Quit Plover`, or right clicking the Plover icon in your system tray and selecting `Quit Plover`.

> **Note:** just closing the main window of Plover will not quit the application.

# Manually Installing Plugins

Some plugins are not yet in the registry and do in the show up in the plugins manager list. It is still possible to manually install plugins. **Ensure you are running Plover 4.x – version 3 and below do not include plugin support.**

## Find the plugin on PyPI or as a git repo

### Plugins on PyPI

There are a number of ways to check if a plugin is on PyPI. The easiest is to search for it by going to this link: [https://pypi.org/search/](https://pypi.org/search/). For example, searching for `plover lapwing aio` shows that this plugin is listed on PyPI in the image below:

<img alt="lapwing plugin on pypi example" src="https://github.com/openstenoproject/plover/assets/52895314/fe7becb7-6445-4b32-b1e3-8f6e527444ca" width="600px" align="center" />

If you have verified that your plugin is available, take note of the name (in this case, it is `plover-lapwing-aio`)

### Plugins not on PyPI

If the plugin is not listed on PyPI do the following steps:
1. Take note of the URL to the git repository
    * It will look something like this: [https://github.com/greenwyrt/plover2CAT](https://github.com/greenwyrt/plover2CAT)
1. [Install git](https://git-scm.com/downloads)
    * You may need to restart after installing git
1. Open a command-line window (`Command Prompt` app on Windows, `Terminal` on Linux and macOS)
1. Type `git` and press enter

You should see something the following output:

![git-command-line](https://github.com/openstenoproject/plover/assets/52895314/e2cc3e99-1793-44d1-be85-83647ff20620)

If the above command does not work, first verify you've installed git. If you are still running into an error when trying to run `git`, you may have to manually add `git` to your path (search for guides along the lines of "how to add git to path windows/mac").

## Install the plugin

See [Invoke Plover from the command line](https://github.com/openstenoproject/plover/wiki/Invoke-Plover-from-the-command-line) to access the Plover executable. If the plugin is on PyPI, run the command (replacing `plugin-name` with the actual plugin name):

```
plover -s plover_plugins install plugin-name
```

If the plugin is only available in a git repo (replacing `https://github.com/user/plugin` with the actual URL):

```
plover -s plover_plugins install git+https://github.com/user/plugin
```
-->