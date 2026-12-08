# KygekClearConsole

[![Build](https://github.com/thebigcrafter/KygekClearConsole/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/thebigcrafter/KygekClearConsole/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/thebigcrafter/KygekClearConsole)](https://github.com/thebigcrafter/KygekClearConsole/releases)
[![Downloads](https://img.shields.io/github/downloads/thebigcrafter/KygekClearConsole/total)](https://github.com/thebigcrafter/KygekClearConsole/releases)
[![License](https://img.shields.io/github/license/thebigcrafter/KygekClearConsole)](LICENSE)
[![Discord](https://img.shields.io/discord/1087729577004122112?label=Discord&color=5865F2&logo=discord)](https://discord.gg/PykBfE2TZ9)

> [!IMPORTANT]
> Since version `2.1.2`, thebigcrafter's KygekClearConsole plugin is tailored mainly to work with the [Axolotl-PM](https://github.com/axolotl-pm/PocketMine-MP) server software. Plugin support on other post-PMMP forks are not guaranteed nor endorsed by thebigcrafter; if you would like to expand support into other post-PMMP forks, consider forking the [*`PM5-PMMP`*](https://github.com/thebigcrafter/KygekClearConsole/tree/pm5-pmmp) branch (which will bring you back to the original PMMP 5 version) into a new repository.

## Requirements

- PHP 8.4.
- Axolotl-PM API 5.0.0 minimum, with compatibility checked through PocketMine-MP release 5.52.0.

# 📖 About

A PocketMine-MP plugin that clears the server console with a command. It is roughly equivalent to the `cls` command on Windows or the `clear` command on Linux.

This plugin is not planned to be released on Poggit, because it may break Rule A1 or A2 (see [Poggit Rules](https://poggit.pmmp.io/rules.edit) for more information, and remember to use common sense!).

# ❔ How Does This Plugin Work

This plugin clears the console when the `clearconsole` command (alias: `cc`) is executed. It prints the `\e[H\e[J` control sequence to clear the console. The plugin handles the command through `CommandEvent` and restricts the clear operation to console senders; player attempts are cancelled to avoid unexpected command output.

# 🧩 Features

- Only works in console
- The command is hidden from player command suggestions and help pages
- Sends an unknown-command message when a player tries to execute the command
- API to clear the console (`ClearConsole::clear()`)

# ⬇️ Installation

1. Download the latest version from GitHub Releases or Poggit CI below:
    - Stable version (Recommended for most users): [Latest](https://github.com/thebigcrafter/KygekClearConsole/releases/latest) | [All releases](https://github.com/thebigcrafter/KygekClearConsole/releases)
    - Build version (Only recommended for advanced users): [Poggit CI](https://poggit.pmmp.io/ci/thebigcrafter/KygekClearConsole/~)
2. Drop the downloaded `KygekClearConsole.phar` plugin file into your PocketMine-MP server's `plugins` directory.
3. Restart your server and you're ready to test the plugin!

# 📜 Commands

| Command | Description | Aliases |
| --- | --- | --- |
| `/clearconsole` | Clears server console | `/cc`, `/cls` and `/clr` |

# ⚖️ License

Licensed under the [GNU General Public License v3.0](https://github.com/thebigcrafter/KygekClearConsole/blob/main/LICENSE).
