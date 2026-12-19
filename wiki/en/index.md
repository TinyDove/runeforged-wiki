# Runeforged Wiki

**Runeforged 0.2.4** is available for Minecraft 26.3 and 26.4 Snapshots 3 and 4. For other versions, see the 0.2.3 downloads in [Installation & Compatibility](getting-started/installation.md).

Runeforged is a vanilla-plus ARPG mod centered on equipment growth. Equipment can gain quality, affixes, and special states, while monsters scale with world progression and may carry elite abilities, elemental resistances, and special rewards.

This wiki documents items, operations, mechanics, and default data. Exact effects, eligible equipment, conditions, and probabilities are listed in the relevant system pages and data tables.

For a first reading, begin with [Quick Start](getting-started/quick-start/index.md). It introduces the system framework and links to every complete rule page.

## What's New

- **0.2.4** fixes burning damage blocking later attacks and corrects [damage cooldowns](combat/damage-pipeline.md#damage-cooldown) for multi-element hits, lava damage, and consecutive dagger strikes.
- **0.2.3** adds [five Charged Gems and 70 Gem Weapons](equipment/infused-gems.md), the [Celestial Reforging Stone](equipment/currency-workflow.md#reforging-stone), and [Celestial recipes for all eight Rune-Cursed archetypes](equipment/rune-cursed-weapons.md).

## Contents

| System | Contents | Pages |
| --- | --- | --- |
| Equipment | Quality, Affix Tiers, Charged Gem modifications, Material Upgrade, Infusion, Cursed equipment, and endgame Masterwork | [Quality & Affixes](equipment/quality-and-affixes.md), [Charged Gem Modifications](equipment/infused-gems.md), [Material Upgrade](equipment/material-upgrade.md), [Infusion](equipment/infusion.md), [Cursed Equipment](equipment/curses.md), [Masterwork](equipment/masterwork.md) |
| Currency | How each Rune Stone is used and what it changes | [Equipment Currency](equipment/currency-workflow.md) |
| Weapons | Base stats, flat-damage coefficients, Transmutations, variants, Rune-Cursed Weapons, and Weapon Skills | [Weapon Base Stats](reference/weapon-base-stats.md), [Weapon Transmutation](equipment/weapon-transmutation.md), [Special Weapon Variants](equipment/special-weapon-variants.md), [Rune-Cursed Weapons](equipment/rune-cursed-weapons.md) |
| Combat | Damage order, armor, resistance, elements, Enchantments, and status effects | [Damage Calculation](combat/damage-pipeline.md), [Elemental Enchantments](combat/elemental-enchantments.md), [Elements & Resistances](combat/elements-and-resistances.md) |
| Monsters | Levels, stat growth, Elite Affixes, and rewards | [Monster Levels](monsters/monster-levels.md), [Elite Monsters](monsters/elites.md) |
| Obtaining | Monster drops, chests, fishing, and trades | [Monster Drops](obtaining/monster-drops.md), [Chests & Trades](obtaining/chests-and-trades.md), [Fishing](obtaining/fishing.md) |
| Data | Complete affix tables, currency, and default configuration | [Data Tables](reference/index.md) |
| Commands | Look up equipment, levels, and other player information | [Player Commands](reference/commands.md) |

!!! note "Server configuration"
    The wiki shows default configuration. Servers and modpacks can change `config/runeforged-*.json`; when values differ, the server's configuration and in-game results take precedence.
