# Frequently Asked Questions

## Which Minecraft versions are supported?

Runeforged 0.2.5 supports Minecraft 1.21.11, 26.1 through 26.1.2, 26.2, 26.3, 26.4, and 26.4.1. Install the Runeforged JAR and Fabric API build made for your exact Minecraft version.

## Must Fabric Loader and Fabric API be the latest versions?

No. Use the minimum Fabric Loader version in the [installation table](installation.md) or newer, and a Fabric API build that matches Minecraft.

## Is the mod required on both client and server?

Yes. The server and all players should use the same Minecraft-specific Runeforged build and mutually compatible versions of Minecraft, Fabric Loader, and Fabric API.

## Can I directly downgrade a 26.x world to 1.21.11?

No. Use separate instances for different Minecraft versions, back up the world before changing versions, and do not open a world saved by 26.x directly in 1.21.11.

## How can I see only my damage?

Open Runeforged settings through Mod Menu. Under **Display**, enable **Only my damage**. This includes your arrows, skills, burning, and freezing damage.

## How can I make nameplates less distracting?

Under **Display**, reduce nameplate range or duration. **Elite affix detail** can show just an affix count or only the monster's level and name. Hiding elite boss bars leaves the vanilla Ender Dragon and Wither bars visible.

## Why are some settings grayed out in multiplayer?

The server controls which displays are available. An option may be unavailable while rules sync or when the server disables it. Your personal preference is saved.

## Why do values differ from this wiki?

The wiki lists [default settings](../reference/default-config.md). Servers can change progression, elites, loot, and affix values. Once connected, open settings to view the rules shared by the server.

## How do I change settings and check that they took effect?

See the [Configuration Guide](../reference/configuration-guide.md) for display preferences, host settings, and commands. After editing files, run `/rf config check`, then use `/rf config reload` or restart as shown in the [file reference](../reference/configuration-guide.md#files). Admins can run `/rf config explain` in the target dimension to check for [local overrides](../reference/server-customization.md#dimensions).
