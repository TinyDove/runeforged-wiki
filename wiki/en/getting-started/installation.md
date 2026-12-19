# Installation & Compatibility

## Supported Environment

Choose the Modrinth download for your Minecraft version below. Install Fabric Loader, then place Runeforged and the matching Fabric API build in your instance's `mods/` folder.

| Minecraft | Runeforged download | Minimum Fabric Loader | Java |
| --- | --- | --- | --- |
| 26.3 | [0.2.4](https://modrinth.com/mod/runeforged/version/r4nr7lFy) | 0.19.3 | 25 or newer |
| 26.4 Snapshots 3 and 4 | [0.2.4](https://modrinth.com/mod/runeforged/version/UMH2Wd3c) | 0.19.3 | 25 or newer |
| 26.4 Snapshots 1 and 2 | [0.2.3](https://modrinth.com/mod/runeforged/version/sIJTQbym) | 0.19.3 | 25 or newer |
| 26.2 | [0.2.3](https://modrinth.com/mod/runeforged/version/dOI0y6qq) | 0.18.4 | 25 or newer |
| 26.1, 26.1.1, 26.1.2 | [0.2.3](https://modrinth.com/mod/runeforged/version/5jNA0y1G) | 0.18.4 | 25 or newer |
| 1.21.11 | [0.2.3](https://modrinth.com/mod/runeforged/version/aXBsDEPu) | 0.17.3 | 21 or newer |

!!! note "26.4 snapshots and stable releases"
    The `26.4` in the filename identifies the Minecraft series. Both 26.4 builds above list only the indicated snapshots. For stable 26.4 or 26.4.1, check the [Modrinth version list](https://modrinth.com/mod/runeforged/versions) for a build that explicitly supports your release.

!!! warning "World versions"
    Worlds opened or saved by Minecraft 26.x are not supported for direct downgrade to 1.21.11. Back up worlds and use a separate instance before changing Minecraft versions.

Mod Menu and JEI are optional. The 26.4 snapshot builds have JEI integration disabled. On other versions, JEI can display recipes. A Rune Stone's eligibility depends on the item's quality, affix count, and special state.

## Client and Server

Runeforged is required on both the client and server. In multiplayer, the server and every player should use the same Minecraft-specific Runeforged build. Default configuration is controlled by the server.

## Configuration Files

The first launch creates these files under `config/`:

- `runeforged-general.json`
- `runeforged-affixes.json`
- `runeforged-monsters.json`
- `runeforged-compat.json`

Check these files when server values differ from this wiki.
