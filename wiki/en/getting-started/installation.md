# Installation & Compatibility

## Supported Environment

Choose a Runeforged file for your Minecraft version on [Modrinth](https://modrinth.com/mod/runeforged/versions). Install Fabric Loader, then put Runeforged and the matching Fabric API in your instance’s `mods/` folder.

The Fabric Loader versions below are minimum usable versions, not requirements to install the current latest release. For Fabric API, use an available build that exactly matches the selected Minecraft version.

| Minecraft | Minimum Fabric Loader | Minimum Java |
| --- | --- | --- |
| 1.21.11 | 0.17.3 | 21 |
| 26.1, 26.1.1, 26.1.2 | 0.18.4 | 25 |
| 26.2 | 0.18.4 | 25 |
| 26.3 | 0.19.3 | 25 |
| 26.4, 26.4.1 | 0.20.0 | 25 |

!!! warning "World versions"
    Worlds opened or saved by Minecraft 26.x are not supported for direct downgrade to 1.21.11. Back up worlds and use a separate instance before changing Minecraft versions.

JEI and Mod Menu are optional compatibility mods. JEI can display recipes; whether a Rune Stone can affect an item depends on its quality, affix count, and special state.

## Client and Server

Runeforged is required on both the client and server. In multiplayer, the server and every player should use the same Minecraft-specific Runeforged build. Default configuration is controlled by the server.

## Display and game rules

With Mod Menu installed, select Runeforged in the mod list and open its settings. Under **Display**, adjust damage numbers, monster nameplates, and elite boss bars. Saving these preferences only changes your view.

See the [Configuration Guide](../reference/configuration-guide.md) for menus, commands, and file locations, or the [FAQ](faq.md) if settings are unavailable.
