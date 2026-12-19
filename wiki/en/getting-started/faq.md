# Frequently Asked Questions

## Which Minecraft versions are supported?

Use Runeforged 0.2.4 for Minecraft 26.3 and 26.4 Snapshots 3 and 4. Use 0.2.3 for 1.21.11, 26.1 through 26.1.2, 26.2, and 26.4 Snapshots 1 and 2. See the [installation table](installation.md) for downloads. The 26.4 snapshot builds do not list the stable 26.4 or 26.4.1 releases as supported.

## Must Fabric Loader and Fabric API be the latest versions?

No. The minimum Fabric Loader is 0.17.3 for Minecraft 1.21.11, 0.18.4 for Minecraft 26.1 and 26.2, and 0.19.3 for Minecraft 26.3 and 26.4. Fabric API only needs to be a compatible build for the selected Minecraft version.

## Is the mod required on both client and server?

Yes. The server and all players should use the same Minecraft-specific Runeforged build and mutually compatible versions of Minecraft, Fabric Loader, and Fabric API.

## Can I directly downgrade a 26.x world to 1.21.11?

No. Use separate instances for different Minecraft versions, back up the world before changing versions, and do not open a world saved by 26.x directly in 1.21.11.

## Why do wiki values differ from a server?

The wiki documents default configuration. A server or modpack can change `runeforged-general.json`, `runeforged-affixes.json`, `runeforged-monsters.json`, and `runeforged-compat.json`.
