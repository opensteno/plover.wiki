# The Plover Wiki has Moved!

<https://plover.wiki/index.php/Installation_Guide>

<!--

**Table of Contents**

- [Install Plover on Windows](#install-plover-on-windows)
- [Install Plover on Mac](#install-plover-on-mac)
- [Install Plover on Linux](#install-plover-on-linux)
- [Troubleshooting](#troubleshooting)
- [Setting up my machine](#setting-up-my-machine)
- [Other installation methods](#other-installation-methods)
- [For developers: running from source](#for-developers-running-from-source)

# Install Plover on Windows

Plover can be installed or ran as a portable ZIP. It may be useful to use the portable ZIP if you are running Plover off of a USB stick or the if the host machine has restricted permissions. For all other use cases, however, the installer method is recommended.

## [Download the Windows installer here](https://github.com/openstenoproject/plover/releases/download/v4.0.0rc2/plover-4.0.0rc2-win64.setup.exe)

Run the installer and follow the onscreen instructions. You may need to [grant permissions for the app to bypass Windows Defender SmartScreen.](https://www.windowscentral.com/how-disable-smartscreen-trusted-app-windows-10)

### [Download the Windows portable ZIP here](https://github.com/openstenoproject/plover/releases/download/v4.0.0rc2/plover-4.0.0rc2-win64.zip)

Extract the entire folder to the location that you'd like to run Plover from. Inside the folder, run `plover.exe` to start Plover.

--------------------

# Install Plover on Mac

## [Download Plover for Mac here](https://github.com/openstenoproject/plover/releases/download/v4.0.0rc2/plover-4.0.0rc2-macosx_10_13_x86_64.dmg)

1. Open the `.dmg` file.
1. In the mounted disk, drag the `Plover.app` to your `Applications` folder.
1. Open the Applications folder, and [follow the guide to launch a program from an unidentified developer.](https://support.apple.com/en-ca/guide/mac-help/mh40616/mac)
1. Open `System Preferences > Security & Privacy > Privacy > Accessibility`.
1. Click the `+` Button, and go to your applications and select `Plover.app`.

Plover is set up! You can run Plover like you would any other application.

> **Note**: Other "keyboard helper"-type applications (e.g. Karabiner Elements and text expanders) may interfere with Plover.

### If you had previously uninstalled Plover or upgraded your system

Repeat step 4, and remove Plover from the list. **Do not just uncheck Plover; you will have to explicitly remove Plover by using the `-` button**. Once Plover has been removed, readd `Plover.app` by repeating step 5.

--------------------

# Install Plover on Linux

Plover is provided as an AppImage. This is the only officially supported method to using Plover on Linux.

Please note that **Plover is not officially supported on systems running Wayland at this moment**. Many distros use Wayland by default and you will need to switch back to use Plover. Follow a tutorial like [this one](https://helpdesk.psionline.com/hc/en-gb/articles/13470827149332-How-to-perform-the-switch-from-the-Wayland-display-server-to-Xorg-X11-on-Linux-Ubuntu-22-04-LTS) to determine if you're running Wayland and how to switch. 

## [Download the Plover AppImage here](https://github.com/openstenoproject/plover/releases/download/v4.0.0rc2/plover-4.0.0rc2-x86_64.AppImage)

To use it:

1. Download it
1. [Make it executable](http://discourse.appimage.org/t/how-to-make-an-appimage-executable/80)
1. Launch it like a standard executable

## Allow Access to Serial Ports

All hobbyist steno keyboards by default use serial protocols to communicate with Plover. You will have to give your user the right privileges in order for these keyboards to work with Plover. You can do this by adding your user to the relevant group.

To find the name of the relevant group, plug in your steno keyboard and open a terminal to run the following command:

```
stat -c "%G" /dev/ttyACM*
```

You should see `dialout` or `uucp` depending on your distro. If the above command results in a "file not found" error, try replacing `ACM` with `USB` and verify that your keyboard is connected with a working cable.

Once you know the correct group, add your user to it by running the following command:

```
sudo usermod -aG <group> $USER
```

Replace `<group>` with the output of the previous command.

**Once you have added yourself to the right group, restart your computer.**

## Error relating to xcb

You may run into the following error when trying to run Plover:

> Could not load the Qt platform plugin "xcb" in "" even though it was found. This application failed to start because noQt platform plugin could be initialized. Reinstalling the application may fix this problem.

Ensure that the following packages are installed:

- `libxcb`
- `xcb-util`
- `qt5-qtstyleplugins`
- `libxcb-cursor0`

Note that the names of these packages may differ depending on the distro you are using. If the error still persists, run the following:

```
./plover-4.0.0rc2-x86_64.AppImage -s plover_plugins install -v 'PyQt5==5.14.2' 'PyQt5-sip==12.7.2'
```

# Setting up my machine

Initially, Plover is set up to use your computer keyboard as a steno machine. If you have a steno machine, you'll need to configure Plover to look for your machine. Please check the [Supported Hardware page](https://github.com/openstenoproject/plover/wiki/Supported-Hardware) to find instructions specific to your machine.

# Other installation methods

## Other releases

You can browse various other releases of Plover by scrolling through the [releases page](https://github.com/openstenoproject/plover/releases). To download a release, click on "Assets" and download the applicable file for your operating system.

![Downloading releases](https://github.com/openstenoproject/plover/assets/52895314/7e886397-e35d-41f9-b23b-2e7d22a658e9)

## Homebrew Cask

If you have [**Homebrew Cask**](https://caskroom.github.io/) installed on your system, you can run `brew install --cask plover` at the command-line.

## Arch AUR package

Two AUR packages are provided:

1. [plover](https://aur.archlinux.org/packages/plover/) for the latest stable release
2. and [plover-git](https://aur.archlinux.org/packages/plover-git/) for the current `master`

Note: the plugins manager is not part of `plover-git`, and is available as a [separate package](https://aur.archlinux.org/packages/plover_plugins_manager/).

## Gentoo git ebuild

Currently, only a git ebuild for the `master` branch is provided.

[Personal overlay.](https://framagit.org/3/ebuilds) (out of date dependencies)

## Void Linux package

Plover is packaged in the Void Linux repositories under the package name `plover`.

Note: the plugins manager has not been packaged yet.

# Troubleshooting

If you get stuck, you can:

- Check the [troubleshooting guide.](https://github.com/openstenoproject/plover/wiki/Troubleshooting:-Common-Issues)
- Search for your problem in our [issue tracker](https://github.com/openstenoproject/plover/issues) and our [Discussions forum.](https://github.com/openstenoproject/plover/discussions)
- If you can't find your particular problem, [open a support request](https://github.com/openstenoproject/plover/issues/new/choose) or [start a Discussion.](https://github.com/openstenoproject/plover/discussions/new)

We also have a [Plover Discord Server](https://discord.gg/0lQde43a6dGmAMp2), the [steno community](https://github.com/openstenoproject/plover/wiki/Links-to-the-Steno-Community), and a [GitHub Discussions forum](https://github.com/openstenoproject/plover/discussions) if you have a general idea or discussion topic.

# For developers: running from source

If you want to build from source (e.g. if you are a developer), follow the guide for your operating system:

- [`plover/windows`](https://github.com/openstenoproject/plover/tree/master/windows)
- [`plover/linux`](https://github.com/openstenoproject/plover/tree/master/linux)
- [`plover/osx`](https://github.com/openstenoproject/plover/tree/master/osx)

-->