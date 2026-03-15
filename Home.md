<div align="center">
<img src="https://github.com/zenangst/KeyboardCowboy/blob/main/Assets/Wiki/Home/Bento.png?raw=true" width="100%" alt="Application image" align="center" />
</div>

## Overview
- **[Groups](https://github.com/zenangst/KeyboardCowboy/wiki/Groups)**
  - [The Role of Groups](https://github.com/zenangst/KeyboardCowboy/wiki/Groups#the-role-of-groups)
  - [Flexibility and Ease of Use](https://github.com/zenangst/KeyboardCowboy/wiki/Groups#flexibility-and-ease-of-use)
- **[Workflows](https://github.com/zenangst/KeyboardCowboy/wiki/Workflows)**
  - [What Are Workflows?](https://github.com/zenangst/KeyboardCowboy/wiki/Workflows#what-are-workflows)
  - [Sequential Workflows](https://github.com/zenangst/KeyboardCowboy/wiki/Workflows#sequential-workflows)
  - [Concurrent Workflows](https://github.com/zenangst/KeyboardCowboy/wiki/Workflows#concurrent-workflows)
  - [How to Organize Workflows](https://github.com/zenangst/KeyboardCowboy/wiki/Workflows#how-to-organize-workflows)
- **[Triggers](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers)**
  - [Triggers](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers#triggers)
  - [Keyboard Shortcut Triggers](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers#keyboard-shortcut-triggers)
    - [Allow Repeat](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers#allow-repeat)
    - [Keep Last Partial Match](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers#keep-last-partial-match)
    - [Leader Key](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers#leader-key)
    - [Passthrough Feature](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers#passthrough-feature)
    - [Hold for X Seconds](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers#hold-for-x-seconds)
  - [Application Triggers](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers#application-triggers)
    - [Future Developments](https://github.com/zenangst/KeyboardCowboy/wiki/Triggers#future-developments)
- **[Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands)**
  - [Applications Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#application-commands)
  - [Menu Bar Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#menu-bar-commands)
  - [URL Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#url-commands)
  - [Open Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#open-commands)
  - [Keyboard Shortcut Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#keyboard-shortcuts-commands)
  - [Shortcuts Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#shortcuts-commands)
  - [Script Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#scripts-commands)
  - [Type Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#type-commands)
  - [Macro Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#macros)
  - [System Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#system-commands)
  - [Window Navigation Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#window-navigation-commands)
  - [Window Tiling Commands](https://github.com/zenangst/KeyboardCowboy/wiki/Commands#window-tiling-commands)

## Configuration

Keyboard Cowboy stores its configuration in `~/.config/keyboardcowboy/`.

The main configuration file is `~/.config/keyboardcowboy/config.json`. Each time the application updates, Keyboard Cowboy also creates a backup of the configuration in `~/.config/keyboardcowboy/backups/`, using filenames such as `config.2712.json`, where the trailing digits represent the build number of the version that created the backup.
