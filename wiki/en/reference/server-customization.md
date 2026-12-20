# Server Customization

To change global drop rates or XP, use the menu or commands in the [Configuration Guide](configuration-guide.md#options). For rules specific to a dimension, weapon family, or reward source, edit `config/runeforged-customization.json`. Singleplayer owners can use this file too.

[Dimensions](#dimensions) · [Trades](#trades) · [Monster gear](#equipment) · [Elite affixes](#affixes) · [Skills](#skills) · [Fishing and chest rewards](#pools) · [Chest tiers](#chests)

## Apply your changes {#apply}

1. Back up the original file in the game instance or server's `config` folder. The first launch creates a file with the defaults.
2. Edit the existing fields in `runeforged-customization.json` or add missing ones. Include each field only once. The [T2 chest example](#chests) uses a separate file and requires a restart.
3. Save, run `/rf config check`, then run `/rf config reload` if the check passes. If other files have [changes that require a restart](configuration-guide.md#files), all changes in this reload wait for the restart.
4. Run `/rf config explain` in the target dimension to check overrides, disabled skills, trade settings, and loot sources.

!!! warning "Keep your other custom settings"
    Omitted fields in `runeforged-customization.json` use their defaults. Supplying a list replaces the entire list. To change one trade, edit its entry in your existing list. Replacing the whole file with `{}` removes all custom rules in this file.

## Disable random Elites only in the Nether {#dimensions}

`runeforged-customization.json` · Set `random_elites` under `dimensions.minecraft:the_nether` · [Check and reload](#apply)

```json
{
  "dimensions": {
    "minecraft:the_nether": {
      "random_elites": false
    }
  }
}
```

Run `/rf config explain` in the Nether. You should see `random_elites` set to `false` for `minecraft:the_nether`. The Overworld and the End still use global settings. Existing Elites stay, and guaranteed Elites can still appear.

Use `minecraft:overworld`, `minecraft:the_nether`, or `minecraft:the_end` for the three vanilla dimensions. You can combine the switches below in one dimension. Setting `true` or `false` overrides the corresponding global switch. Remove the field to follow the global rule again. Drop rates, mob eligibility, and other conditions still apply.

| Feature | Field within a dimension |
| --- | --- |
| Random Elites | `random_elites` |
| Monster weapon and armor upgrades | `monster_weapons`, `monster_armor` |
| Rune Stone and gem drops and extra Elite rewards | `monster_currency`, `elite_bonus` |
| Chest and fishing rewards | `chests`, `fishing` |
| Modded villager and Wandering Trader offers | `villager_trades`, `wandering_trades` |

## Change villager and Wandering Trader offers {#trades}

To disable only Runeforged trades from Wandering Traders, set `wandering_enabled` to `false` under `trades`. Villagers keep their [default offers](../obtaining/chests-and-trades.md).

`runeforged-customization.json` · Change the switch under `trades` · [Check and reload](#apply)

```json
{
  "trades": {
    "wandering_enabled": false
  }
}
```

`villagers_enabled` controls villagers. `equipment_enabled` controls equipment replacement and quality marking for new offers. Existing offers and items marked for identification stay as they are. Check newly generated offers to verify your edits.

**Change just one price.** To raise a level 1 Weaponsmith's Shaping Stone price from 2 emeralds to 3, find `weaponsmith_1` in your existing `trades.villagers` list. Under its `pool.entries`, locate `"item": "shaping_stone"` and change just that entry's `price` to `3`. This keeps Reinforcement Stones, Reforging Stones, and all other professions' offers.

**Keep just one extra villager offer.** This example replaces the entire list of extra villager offers. A level 1 Weaponsmith has a 50% chance to sell 1 Shaping Stone for 3 emeralds. Wandering Trader offers are unaffected.

`runeforged-customization.json` · Replace the entire `trades.villagers` list · [Check and reload](#apply)

```json
{
  "trades": {
    "villagers": [
      {
        "id": "weaponsmith_1",
        "profession": "minecraft:weaponsmith",
        "level": 1,
        "pool": {
          "chance_percent": 50,
          "entries": [
            {
              "item": "shaping_stone",
              "price": 3,
              "count": 1,
              "max_uses": 12,
              "xp": 1
            }
          ]
        }
      }
    ]
  }
}
```

| Field | What to enter |
| --- | --- |
| `id` | Unique group name using 1–64 lowercase letters, digits, or underscores. Renaming a group may let the same villager get another offer |
| `profession`, `level` | Full profession ID and the exact level from 1 to 5 |
| `chance_percent` | Chance of an offer from this group, from 0 to 100. Defaults to 100 |
| `entries` | Each group offers at most one item. Higher `weight` makes an item more likely. The default is 1 and at least one must be positive. The trader skips an item already on sale |
| `item`, `price`, `count` | Use a short item ID such as `shaping_stone`. Emerald price and item quantity each range from 1 to 64. Quantity defaults to 1 |
| `max_uses`, `xp` | Uses before restocking must be a positive integer, default 1. Villager XP must be a nonnegative integer, default 0 |

For Wandering Traders, each entry in `trades.wandering` uses the contents of `pool` directly. An empty list `[]` clears that group's extra offers.

`trades.cursed_chance_percent` sets the chance for Cursed equipment, 20% by default. Remaining items use `magic_weight`, `rare_weight`, and `legendary_weight` for Magic, Rare, and Legendary quality. Defaults are 50, 27, and 3. Keep at least one positive weight.

## Keep monster equipment quality and disable regular affixes {#equipment}

`runeforged-customization.json` · Change two switches under `equipment` · [Check and reload](#apply)

```json
{
  "equipment": {
    "weapon_affixes": false,
    "armor_affixes": false
  }
}
```

These settings apply to newly generated monster equipment. Chests, traders, and fishing have their own rules. All `equipment` switches default to `true`. Regular affixes require quality generation. Exceptional effects, Rune-Cursed weapons, and special affixes have separate switches.

| Feature | Field under `equipment` |
| --- | --- |
| Weapon replacement | `weapon_replacement` |
| Weapon quality | `weapon_quality` |
| Regular weapon affixes | `weapon_affixes` |
| Weapon variants | `weapon_variants` |
| Exceptional weapons | `exceptional_weapons` |
| Rune-Cursed weapons | `rune_weapons` |
| Charged Gem modifications | `infused_gems` |
| Transmutation | `transmutation` |
| Special affixes | `special_affixes` |
| Non-Elite armor scaling | `armor_scaling` |
| Armor quality | `armor_quality` |
| Regular armor affixes | `armor_affixes` |
| Give weapons to unarmed Elites | `elite_fallback_weapons` |
| Give missing armor to Elites | `elite_fallback_armor` |
| Extra drops from unarmed mobs | `unarmed_drops` |

## Disable Berserk and limit Haste to Skeletons {#affixes}

`runeforged-customization.json` · Add `berserk` to `disabled_affixes` and replace the `haste` list under `affix_allowlist` · [Check and reload](#apply)

```json
{
  "disabled_affixes": ["berserk"],
  "affix_allowlist": {
    "haste": ["minecraft:skeleton"]
  }
}
```

`disabled_affixes` blocks an affix for every mob. `affix_allowlist` takes full entity IDs for mobs that can get a particular affix. An empty list blocks everyone. A global block takes priority. Data pack exclusions and normal eligibility rules still apply. A mob with no eligible affixes cannot become an Elite.

Existing Elites keep their affixes. Giant is handled separately and cannot be used in either list. These are the available [Elite affixes](../monsters/elites.md#elite-affixes).

| Affix | ID | Affix | ID |
| --- | --- | --- | --- |
| Physical Resistance | `heavy` | Heavy Armor | `heavy_armor` |
| Fire Resistance | `molten` | Frost Resistance | `crystallized` |
| Lightning Resistance | `insulated` | Holy Resistance | `corrupted` |
| Elemental Resistance | `elemental_resistance` | Revival | `revival` |
| Leech | `leech` | Haste | `haste` |
| Berserk | `berserk` | Shatter | `shatter` |
| Lightning Pulse | `conductive` | Fire Pulse | `burning` |
| Slowing Aura | `slowing` | Healing Denial Aura | `tyrant` |
| Command Aura | `domination` | Summoning Aura | `vanguard` |
| Damage Transfer | `cluster` | — | — |

## Disable only Dagger skills {#skills}

`runeforged-customization.json` · Set `dagger` under `weapon_skills` · [Check and reload](#apply)

```json
{
  "weapon_skills": { "dagger": false }
}
```

Use `dagger`, `rapier`, `scythe`, `sword`, `axe`, `greatsword`, or `spear`. A variant follows its own weapon family even when it borrows another skill. Vanilla Spear controls still work. Turning off Weapon Skills globally overrides individual families.

## Choose rewards for fishing, chests, and monsters {#pools}

This example removes Charged Gems and Celestial Mirrors from fishing, and Nature Rune Gems from chests. Other sources stay the same.

`runeforged-customization.json` · Edit `infused_gem_weight` and the matching weights under `source_pools` · [Check and reload](#apply)

```json
{
  "infused_gem_weight": 0,
  "source_pools": {
    "fishing": { "celestial_mirror": 0 },
    "chest": {
      "rune_weights": { "rune_gem_nature": 0 }
    }
  }
}
```

- **Charged Gems.** `infused_gem_weight` only affects fishing. The default `-1` follows the Infusion Gem weight. Use `0` to remove Charged Gems or a positive number for an independent weight. Infusion Gems are unaffected.
- **Change the chance of a reward.** In the [Loot tab](configuration-guide.md#loot), set `loot.advanced_currency.fishing_weight` to `0` to remove Rune Gems, Sanctification Gems, Omens of Fate, and Celestial Mirrors from fishing.
- **Choose the items each source can give.** Edit `source_pools`. Use `monster` for regular drops, including regular drops from Elites. Use `elite` for Elite bonus rewards only, `chest` for all chest tiers, and `fishing` for fishing.

Default weights are 75 for Rune Gems (`rune_gems`), 14 for Sanctification Gems (`sanctification_gem`), 10 for Omens of Fate (`omen_of_fate`), and 1 for Celestial Mirrors (`celestial_mirror`). To change all sources together, edit `loot.advanced_currency.pool` in `runeforged-general.json`. Each source inherits omitted fields from that shared table.

`rune_weights` determines which Rune Gem you get. Each defaults to 1. Use nonnegative integers and keep at least one positive weight in each active group. A Foundation weight of 3 with the other seven at 1 gives Foundation a 30% share of Rune Gems.

| Rune Gem | ID | Rune Gem | ID |
| --- | --- | --- | --- |
| Foundation Rune Gem | `rune_gem_foundation` | Military Rune Gem | `rune_gem_military` |
| Molten Rune Gem | `rune_gem_molten` | Purification Rune Gem | `rune_gem_purification` |
| Resonance Rune Gem | `rune_gem_resonance` | Bloodthirst Rune Gem | `rune_gem_bloodthirst` |
| Ancient Rune Gem | `rune_gem_ancient` | Nature Rune Gem | `rune_gem_nature` |

## Add Rune Gems, Sanctification Gems, Omens of Fate, and Celestial Mirrors to T2 chests {#chests}

This example belongs in **`config/runeforged-monsters.json`**. Find `"tier_id": "t2"` under `chest_tier_rewards` and append this object to the existing `extra_rolls` list. Separate it from the previous entry with a comma. At default multipliers, each eligible T2 chest has a 2% chance of giving 1–2 extra items from this group. **Restart the game or server** after checking the file.

```json
{
  "chance_percent": 2,
  "entry": {
    "item_id": "runeforged:advanced_currency_pool",
    "min_count": 1,
    "max_count": 2,
    "weight": 1
  }
}
```

If you add an entry for this group to T1, your entry takes precedence over the corresponding automatic setting. Extra rewards and ultra-rare rewards are configured separately.
