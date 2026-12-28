# MMBedwars by Leonidq_

BedWars for Paper with an in-game arena editor, temporary match worlds and cross-server matchmaking.

**[Read the full Wiki](https://github.com/rickm7/MMBedwars-1.0.0/wiki)** · [First arena](https://github.com/rickm7/MMBedwars-1.0.0/wiki/First-arena) · [Commands and permissions](https://github.com/rickm7/MMBedwars-1.0.0/wiki/Commands-and-permissions) · [Network setup](https://github.com/rickm7/MMBedwars-1.0.0/wiki/Network) · [Troubleshooting](https://github.com/rickm7/MMBedwars-1.0.0/wiki/Troubleshooting)

## Multilingual Update · v1.0.1

**[Download both plugins (ZIP)](https://github.com/rickm7/MMBedwars-1.0.0/releases/latest/download/MMBedWars.zip)** · [Release notes and SHA-256](https://github.com/rickm7/MMBedwars-1.0.0/releases/tag/v1.0.1)

Use Java 21 or newer. This build was tested on Paper 1.21.8. Stop the server, back up your configuration and extract the ZIP. Replace any previous copy of the plugin in each server’s `plugins/` folder, then restart Paper.

| Server role | Install |
| --- | --- |
| Standalone Paper or game server | `MMbedwars.jar` |
| Separate Paper lobby | `mmbedwars-proxy.jar` |

For a network, update the game servers and lobby together. The lobby JAR runs on Paper. Leave the Velocity or BungeeCord proxy unchanged.

### Choose a language

Open the globe in `/bw` or run `/bw lang` during a match. For example, `/bw lang it` switches to Italian. In a separate lobby, use `/bwproxy lang it`.

Each player’s choice is saved individually. Menus, recognized items and the scoreboard refresh on the next tick. Entity labels refresh on their next update. Previous chat messages stay unchanged. Server owners can translate custom text by adding matching keys to `plugins/MMBedwars/lang/<code>.yml`.

English (`en`) · Italiano (`it`) · Français (`fr`) · Español (`es`) · Deutsch (`de`) · Русский (`ru`) · 日本語 (`ja`) · 中文 (`zh`) · 한국어 (`ko`)

### First match

On a standalone server, keep **MULTIARENA** as the server type. Run **/mmbw** as an administrator to configure and validate an arena. Players can then join with **/bw quickjoin**.

Choose **MMBedWars.zip** under Assets. The automatic GitHub archives contain only this README.
