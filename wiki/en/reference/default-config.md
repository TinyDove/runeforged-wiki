# Default Configuration

Probabilities and scaling in this wiki use a fresh installation's defaults. A server may save custom configuration, so its settings take precedence.

To change settings, start with the [Configuration Guide](configuration-guide.md). See [Server Customization](server-customization.md) for dimension rules, trades, and rewards.

## What can I change on my screen?

With Mod Menu installed, choose Runeforged in the mod list and open **Display**. Saving changes only affects your view. Servers allow damage numbers, normal and Elite nameplates, and Elite boss bars by default. You can hide any of these but cannot enable a display the server has disabled.

| What you want to change | Options |
| --- | --- |
| Too many damage numbers | Show only your damage, show only crits, or pick Highlights for crits, weaknesses, and Slayer hits |
| Numbers blocking your view | Adjust their size or shorten the default duration of 0.9 seconds |
| Distant nameplates | Limit their range or shorten their duration, up to 5 seconds |
| Elite details | Show the full affix list, just the count, or neither. Hiding Elite boss bars leaves the vanilla Ender Dragon and Wither bars visible |

## Host and server rules

All singleplayer worlds in a game instance share the same rules. LAN guests use the host's rules. When you join a server, you can view the settings it shares.

### Monsters and World

| Rule | Default |
| --- | --- |
| [Monster levels](../monsters/monster-levels.md) and world progression | On. Monsters give 2% more XP per level. The world gains 1 level every 10 days, up to 10 from time |
| First Ender Dragon defeat | Adds 10 world levels and raises the base level cap from 50 to 100 |
| Random levels at spawn | Up to 5 before the dragon and 10 after. Stops short of the next multiple of 25 |
| Death level reduction | Can trigger on death within 10 seconds of taking monster damage. Recovers 1 level every half game day |
| [Random Elites](../monsters/elites.md) | On. Base chance of 1% plus 0.02 percentage points per base level. Guaranteed Elites still appear with random Elites off |
| Random Elites per chunk | Limit off. When enabled, the default is 1 per chunk with up to 1 extra slot for a persistent random Elite |
| Elite affixes, XP, and loot | Usually 1–4 affixes, ×5 XP. Elite drop level is capped at 100 and still subject to the world cap |

### Loot and combat

| Rule | Default |
| --- | --- |
| [Monster drops](../obtaining/monster-drops.md) | Equipment upgrades, armor drops, and Rune Stone and gem drops enabled. Drop rate multiplier ×1 |
| [Elite bonus loot](../monsters/elites.md#bonus-drops) | On, chance and amount both ×1 |
| [Chests](../obtaining/chests-and-trades.md) | Rewards, extra equipment, and ultra-rare loot on, chance and amount both ×1. The chance of an ultra-rare reward is 0.15% per T3 chest and 0.3% per T2 or T1 chest |
| [Fishing](../obtaining/fishing.md) | Open-water rewards on, multiplier ×1 |
| Weapon Skills and Infusion | Both on |
| Weakness indicator | Matching resistance at or below −20% |
| Welcome message | Once on first join |

### Sources of Rune Gems, Sanctification Gems, Omens of Fate, and Celestial Mirrors {#advanced-currency}

[Rune Gems, Sanctification Gems, Omens of Fate, and Celestial Mirrors](../obtaining/monster-drops.md#currency-drops) share these sources by default. Hosts can adjust each one under **Loot** and [change which items each source can give](server-customization.md#pools). Monster sources require drop level 30 or higher.

| Source | Default setting | Effective value |
| --- | ---: | --- |
| Regular monster loot | `0.5` | Half the regular Ascension Stone chance |
| Elite bonus loot | `0.5` | Half the bonus Ascension Stone chance. Both regular and bonus loot can drop together |
| Open-water fishing | `-1` | Weight 0.5 |
| T1 extra chest reward | `-1` | 0.25% per chest |
| T1 ultra-rare chest reward | `-1` | Weight 10 within the group |

`-1` uses half the matching Ascension Stone value for that source. See [Loot](configuration-guide.md#loot) to adjust these settings.

### Monster damage soft cap

On by default. Only damage within a band uses that band's multiplier. The table shows the base thresholds.

| Damage band | Damage kept in this band |
| --- | ---: |
| 0–12 | 100% |
| 12–18 | 60% |
| 18–24 | 40% |
| 24–32 | 30% |
| 32+ | 20% |

At the base thresholds, for an 18-damage hit, the first 12 points count in full and the next 6 count at 60%, leaving 15.6 damage before further reductions. Hard difficulty raises the thresholds by 25%. Each monster level adds 0.5 percentage points. Some special mobs have additional bonuses.

## Server settings

See the examples for [monster equipment](server-customization.md#equipment), [Elite restrictions](server-customization.md#affixes), [trades](server-customization.md#trades), and [custom chest rewards](server-customization.md#chests).

Servers can also use data packs to prevent specific mobs from becoming random Elites or gaining particular Elite affixes. Existing Elites keep their affixes.
