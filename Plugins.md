Plugins can be made for Plover to extend its functionality in various ways, from the tools available in the GUI to the types of dictionaries supported. They are available starting from Plover version 4.0.

## How to Install Plugins

**TODO: Insert information / screenshots about using the plugin manager in the GUI for non-developers. For developers, point them towards the development workflow section which has other options.**

## How Plugins Work

Plugins are generally implemented as separate Python packages that are installed into the Python environment that Plover uses. In order to support this, Plover's code uses a dynamic plugin discovery system via [setuptools's entry_points configuration](https://setuptools.readthedocs.io/en/latest/setuptools.html#dynamic-discovery-of-services-and-plugins) to allow other packages to define themselves as certain types of plugins for Plover. After collecting the registry of plugins in the active Python environment on initialization, Plover has hooks in its code to call into each of the different types in the registry at various parts of its life cycle.

Much of Plover's built-in functionary is actually implemented via this plugin architecture in the main repository. For example, .json and .rtf dictionary support is from dictionary plugins, keyboard, Gemini PR, TX Bolt, and more input methods are all machine plugins, the English stenography layout is a system plugin, the entire UI itself is a GUI plugin, and much more.

## Types of Plugins

The following is each type of plugin available to develop in the packaged version of Plover and their relevant technical information.

Some examples are given for each type of plugin, but also check out the setup files in the [main Plover repository](https://github.com/openstenoproject/plover) to find a bunch of plugins built into the release.

### plover.command

Command plugins are used for executing arbitrary logic in response to a stroke. The logic can interact with the stenography engine itself but can also do completely separate tasks. It is not recommended to use command plugins to manipulate the stenography translation process as other plugin types are generally more suited for that.

Examples:

* [plover_vlc_commands](https://github.com/benoit-pierre/plover_vlc_commands)
* [plover_system_switcher](https://github.com/nsmarkop/plover_system_switcher)

#### API

The following would be for a new command called "example_command".

setup.cfg:

```ini
...
[options.entry_points]
plover.command =
    example_command = plover_example_command.command:example
...
```

plover_example_command/command.py:

```python
...
def example(engine: plover.engine.StenoEngine, argument: str) -> None:
...
```

The string argument is optional, and if not provided by the stroke definition after a `:` will always be sent as `''`.

Dictionary format:

```json
{
    "S-": "{PLOVER:EXAMPLE_COMMAND:argument}",
    "T-": "{PLOVER:EXAMPLE_COMMAND}"
}
```

### plover.dictionary

Dictionary plugins are used to support other types of dictionary formats for strokes other than Plover's default .json format. They can range from other text formats to completely code-driven dictionaries.

Examples:

* [plover_python_dictionary](https://github.com/benoit-pierre/plover_python_dictionary)
* [plover_yaml_dictionary](https://github.com/nsmarkop/plover_yaml_dictionary)

#### API

The following would be for a new dictionary file format with a file extension of ".abc".

setup.cfg:

```ini
...
[options.entry_points]
plover.dictionary =
    abc = plover_example_dictionary.dictionary:ExampleDictionary
...
```

plover_example_dictionary/dictionary.py:

```python
from plover.steno_dictionary import StenoDictionary

class ExampleDictionary(StenoDictionary):
    # See the base class for details on what is available here. The basics are that
    # __load is called during initialization and __save is called after an edit.

    def __load(self, filename: str) -> None:
        # If you are not maintaing your own state format, self.update is usually
        # called here to add strokes / definitions to the dictionary state.
        pass

    def __save(self, filename: str) -> None:
        pass
    ...
```

### plover.extension

Extension plugins are used to execute arbitrary code. They are started when Plover starts and can be enabled or disabled in the Plover Configure -> Plugins menu. They are ideal for background processes that should run concurrently to the main stenography engine but can be used to perform one-time actions as well.

Examples:
* [plover_websocket_server](https://github.com/nsmarkop/plover_websocket_server)
* [plover_auto_reconnect_machine](https://github.com/tschulte/plover_auto_reconnect_machine)
* [plover_focus_track](https://github.com/benoit-pierre/plover/blob/extension_focus_track/plover/extension/focus_track.py)

#### API

setup.cfg:

```ini
...
[options.entry_points]
plover.extension =
    example_extension = plover_example_extension.main:Main
...
```

plover_example_extension/main.py:

```python
...
class Main:
    def __init__(self, engine: plover.engine.StenoEngine) -> None:
        # Called once to initialize an instance which lives until Plover exits.
        pass

    def start(self) -> None:
        # Called to start the extension or when the user enables the extension.
        # It can be used to start a new thread for example.
        pass

    def stop(self) -> None:
        # Called when Plover exits or the user disables the extension.
        pass
    ...
```

### plover.gui

### plover.gui.qt.machine_option

**TODO: Mention how this depends on the QT GUI plugin**

### plover.gui.qt.tool

**TODO: Mention how this depends on the QT GUI plugin**

### plover.machine

### plover.macro

Macro plugins are used for defining strokes that add translations to or modify translations in the translator based on existing state. Unlike commands, macro plugins have access to the entire translator object used by the engine to go from strokes to translations and are meant for manipulating the stenography translation process.

**TODO: Probably improve the description of the use cases here, especially meta vs. macro.**

Examples:

* [plover_last_translation](https://github.com/nsmarkop/plover_last_translation)
* [plover_agnostic_toggle](https://github.com/stenoshrink/plover_agnostic_toggle)

#### API

The following would be for a new macro called "example_macro".

setup.cfg:

```ini
...
[options.entry_points]
plover.macro =
    example_macro = plover_example_macro.macro:example
...
```

plover_example_macro/macro.py:

```python
def example(translator: plover.translation.Translator, stroke: plover.translation.Stroke, argument: str) -> None:
    ...
```

The string argument is optional, and if not provided by the stroke definition after a `:` will always be sent as `''`.

Through the use of `translator.get_state().translations` you can access the previously translated entries. You can undo translations using `translator.untranslate_translation(...)` and you can apply new translations onto the translator using `translator.translate_translation(...)`.

Dictionary format:

```json
{
    "S-": "{=example_macro:argument}",
    "T-": "{=example_macro}"
}
```

### plover.meta

Meta plugins are used for defining strokes that create custom formatting actions that get added to the translator. Unlike commands, meta plugins have access to the previously translated text via the formatter that maps translations to actions so they can be used for manipulating the stenography translation process.

**TODO: Probably improve the description of the use cases here, especially meta vs. macro.**

Examples:

* [plover_merge_words](https://github.com/morinted/plover_merge_words)
* [plover_retro_quotes](https://github.com/arxanas/plover_retro_quotes)
* [plover_last_translation](https://github.com/nsmarkop/plover_last_translation)
* [plover_retro_text_transform](https://github.com/nimble0/plover_retro_text_transform)

#### API

The following would be for a new meta called "example_meta".

setup.cfg:

```ini
...
[options.entry_points]
plover.meta =
    example_meta = plover_example_meta.meta:example
...
```

plover_example_meta/meta.py:

```python
def example(context: plover.formatting._Context, argument: str) -> plover.formatting._Action:
    ...
```

The string argument is optional, and if not provided by the stroke definition after a `:` will always be sent as `''`.

You will want to use either `context.new_action()` or `context.copy_last_action()` as the basis for your output value. See the source code for the various properties around an action that can be set or modified. To access the previously translated text, you can call `context.last_*` methods.

Dictionary format:

```json
{
    "S-": "{:example_meta:argument}",
    "T-": "{:example_meta}"
}
```

### plover.system

## Development Workflow

### Starting Development

**TODO: Create a suite of [template repos](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-template-repository) that can be cloned by people to start their own to make this section really simple. Also point to https://github.com/openstenoproject/plover's README about setting up a dev environment first (and maybe update that to encourage the use of venv instead of system-wide setup)**

### Testing

While developing your plugin you will need to test the functionality works as expected and the way you can test it depends on how you are running Plover. For any methods discussed, you will at minimum need to restart Plover after you make any code changes to your plugin for them to take effect.

If you are running a packaged version of Plover like what is installed from the Windows installer or the AppImage, you can run the following command on the Plover executable file to install a plugin into Plover's Python environment:

```bash
plover -s plover_plugins install -e /path/to/plugin/directory
```

On Windows you will need to use `plover_console.exe` instead of `plover.exe`. Note that what is exposed through that interface is essentially the `pip` command, so the `-e` in the example is the "editable" flag for `pip` which lets you just restart Plover to see your changes rather than having to reinstall the plugin each time. That means you also have the freedom to install plugins from local file paths, from git, etc. as you would install any Python package with `pip`.

If you are running Plover from source instead, Plover will be using whatever Python environment you execute Plover from. You can still use the above command if plover is in the PATH of the environment you're running from and you've already installed the [plugin manager](https://github.com/benoit-pierre/plover_plugins_manager) into your environment, otherwise you would just use `pip` commands like normal to install your plugin into the Python environment you're using:

```bash
pip install -e /path/to/plugin/directory
```

### Publishing

Once you've finished testing your plugin works as expected, you're ready to publish it to be installed by other users that are not developers. This is done by uploading your package to [PyPI, the Python Package Index](https://pypi.org/) with some guidelines around it.

Those guidelines up front:
* Your plugin's name as defined in your setup files should start with `plover-` to avoid clashing with general Python package namespaces
* Your plugin's setup files must define one of its keywords to be `plover_plugin` as this is how the plugin manager finds it on PyPI
* Your plugin's setup files must define its long_description as a file in .rst format; if you use another format like .md the plugin manager may not display the README as expected
* Your plugin should only use features that the distributed version of Plover supports in order to prevent errors for end users; that version can be verified by looking at Plover's setup files

The first thing you need to do to actually publish is make an account on PyPI which should be relatively straightforward.

There are a myriad of ways to actually build and publish a package but the easiest and most recommended way to publish to PyPI is by running [twine](https://twine.readthedocs.io/en/latest/) in your plugin directory like so:

```bash
python setup.py sdist bdist_wheel
twine upload dist/*
```

See its documentation for more information on how to install it and set it up. You don't need to publish to Test PyPI as it suggests unless you want to as part of your workflow. One thing to note about twine is it will automatically convert your `plover_x_name` snake case name for your plugin into a `plover-x-name` hyphenated name for the package it uploads.

Once published, your plugin will appear in the plugin manager anywhere from right away to a few hours later depending on end user caching. If you make updates to your plugin and need to publish that, just make sure to bump the version in your setup files and otherwise the steps are exactly the same.