# Configuration Guide

| What you want to do | Where to start |
| --- | --- |
| Show only your damage or hide nameplates | [Display](#display) |
| Change difficulty, loot, or progression in singleplayer | Use the [Mod Menu settings](#host) or [commands](#commands) |
| Change global rules on a multiplayer server | Use [commands](#commands) or [edit server files](#files) |
| Change only the Nether, set up trades, or disable a skill or Elite affix | [Server Customization](server-customization.md) |

## Change your own display {#display}

With Mod Menu installed, open the mod list, select **Runeforged**, open its configuration screen, and choose **Display**. Turn on **Only my damage** and click **Done**. You will see only damage you deal, including arrows and skills.

To reduce clutter, lower **Nameplate distance** or set **Elite affix detail** to **Count only**. **Reset** restores defaults for the current tab. Click **Done** to save.

When you join someone else's server, only Display is editable locally. Options the server has disabled are unavailable. Your preferences are saved in `config/runeforged-client.json` on your client.

## Change rules as a host {#host}

Singleplayer and LAN hosts can use the other tabs on the same screen. **All singleplayer worlds in the same game instance share these rules.** LAN guests use the host's settings.

- **Fewer random Elites.** Under Monsters, lower Base elite chance. The preview shows the chance for a level 50 mob. To stop random Elites entirely, turn off Random Elites. A base chance of 0 still allows bonuses from levels and other sources. Guaranteed Elites are unaffected by this switch.
- **Slower world progression.** Under World, change Days per level from 10 to 20. Click Done and restart the game. The cap on levels earned from days stays the same.

## Change and verify a rule with commands {#commands}

Singleplayer owners can use every configuration command. On a server, reading, checking, and reloading require GameMaster permission. Writing a setting requires Admin permission. Commands work without Mod Menu.

**Double Rune Stone and gem drop chances from monsters.** Run each command separately to check the original multiplier, set it to 2, and verify the change.

```text
/rf config get loot.monster_currency.chance_multiplier
/rf config set loot.monster_currency.chance_multiplier 2
/rf config get loot.monster_currency.chance_multiplier
```

The default multiplier is 1. At 2, a 0.1% chance becomes 0.2%. Elite bonus rewards have separate settings. To restore the default, run `/rf config set loot.monster_currency.chance_multiplier 1`.

**Disable extra weapons in chests**

```text
/rf config get loot.chests.extra_weapon_rewards_enabled
/rf config set loot.chests.extra_weapon_rewards_enabled false
/rf config get loot.chests.extra_weapon_rewards_enabled
```

Setting this option to `false` stops chests from generating extra weapons or armor. Run the `set` command with `true` to turn the option back on. **The menu and `set` save your changes. You can skip `reload` when using either.**

- `/rf config get <option>` shows the active value. For pending changes, it also shows the value that will apply after restart.
- Run `/rf config explain` in the dimension you want to check. It reports dimension overrides, disabled skills, trade settings, Elite affix restrictions, and sources of Rune Gems and related rewards. Actual rewards still depend on drop conditions and other multipliers.

## Apply changes to configuration files {#files}

After starting the modded game or server for the first time, open the `config` folder in that instance. For a dedicated server, edit the files on the server. Save a copy of the original file first.

| File | What it controls | When it takes effect |
| --- | --- | --- |
| `runeforged-general.json` | Global switches, drop rates, XP, world progression, and combat | Most settings can be reloaded, with exceptions below |
| `runeforged-customization.json` | [Dimensions, trades, monster equipment, Elite affixes, skills, and rewards by source](server-customization.md) | Reload |
| `runeforged-monsters.json` | Regional levels, monster growth, drops, and chest rewards | Restart |
| `runeforged-affixes.json` | Eligible equipment and affix ranges by Tier | Restart |
| `runeforged-compat.json` | Compatibility with other mods | Restart |

1. Edit and save the file in a text editor. For example, find `"extra_weapon_rewards_enabled"` in the general file and change its value to `false`. Dots in a command option indicate nested sections. Look for `loot.chests.extra_weapon_rewards_enabled` under `loot`, then `chests`.
2. Run `/rf config check`. This only checks the files. Fix any errors in the file indicated and check again. Array index `[0]` means the first entry.
3. If the check passes, run `/rf config reload`. If any change requires a restart, the entire reload waits. Fully quit and reopen the game in singleplayer, or restart the dedicated server.
4. Verify with `get` or run `explain` in the target dimension. Check new spawns and new trade offers for changes. To undo edits, restore your backup and repeat the check and reload or restart.

In the general file, restart after editing world progression (`monster_progression.world_progression`), death reduction parameters (`monster_progression.death_level_down`), base fishing weights (`loot.fishing.weights`), or monster damage bands (`combat.monster_damage_soft_cap.segments`). The separate Death Level Reduction toggle can take effect without restarting.

## Menu and command reference {#options}

Type `/rf config get` or `/rf config set` followed by a space and press Tab to complete an option. Use `true` or `false` for switches. Enter `2` for 2% in a percentage field. A multiplier of `1` keeps the base value and `0.5` halves it. See [Default Configuration](default-config.md) for gameplay effects.

### Gameplay

Welcome message accepts `first_join_once` (once per player per world), `every_join`, or `disabled`. Display permissions determine which features players can enable on their own screens.

| In-game option | Command option | Default |
| --- | --- | ---: |
| Monster Levels | `monster_progression.levels_enabled` | `true` |
| Death Level Reduction | `monster_progression.death_level_down_enabled` | `true` |
| Weapon Skills | `combat.weapon_skills_enabled` | `true` |
| Infusion System | `combat.infusion_enabled` | `true` |
| Welcome message | `display.welcome_message_mode` | `first_join_once` |
| Allow Damage Popups | `display.damage_popups_enabled` | `true` |
| Allow Monster Nameplates | `display.normal_monster_nameplates_enabled` | `true` |
| Allow Elite Nameplates | `display.elite_monster_nameplates_enabled` | `true` |
| Allow Elite Boss Bars | `display.elite_boss_bars_enabled` | `true` |

### Monsters

Spawn rules affect newly spawned mobs. The chunk allowances apply only when the chunk limit is enabled.

| In-game option | Command option | Default |
| --- | --- | ---: |
| Random Elites | `elite.random_elites_enabled` | `true` |
| Base elite chance (%) | `elite.base_spawn_chance_percent` | `1` |
| Elite chance per level (%) | `elite.spawn_chance_per_level_percent` | `0.02` |
| Limit elites per chunk | `elite.random_elite_chunk_cap_enabled` | `false` |
| Base chunk limit | `elite.max_random_elites_per_chunk` | `1` |
| Persistent elite allowance | `elite.max_extra_persistent_elites_per_chunk` | `1` |
| Monster Weapons | `monster_equipment.weapon_upgrades_enabled` | `true` |
| Monster Armor | `monster_equipment.armor_upgrades_enabled` | `true` |

### Loot {#loot}

#### XP and vanilla loot

| What it controls | Command option | Default |
| --- | --- | ---: |
| XP per monster level (%) | `monster_progression.experience_bonus_per_monster_level_percent` | `2` |
| Elite XP (×) | `elite.experience_multiplier` | `5` |
| Extra vanilla loot rolls per Elite | `elite.extra_base_loot_rolls` | `4` |

#### Rune Stones and gems from monsters

| What it controls | Command option | Default |
| --- | --- | ---: |
| Rune Stone and gem drops from monsters | `loot.monster_currency.enabled` | `true` |
| Rune Stone and gem drop multiplier | `loot.monster_currency.chance_multiplier` | `1` |
| Rune Stone and gem rolls per Elite affix | `elite.currency_rolls_per_affix` | `5` |

#### Elite bonus rewards

| What it controls | Command option | Default |
| --- | --- | ---: |
| Elite Bonus Loot | `loot.elite_bonus.enabled` | `true` |
| Elite bonus chance (×) | `loot.elite_bonus.chance_multiplier` | `1` |
| Elite bonus amount (×) | `loot.elite_bonus.count_multiplier` | `1` |

#### Chests and fishing

| What it controls | Command option | Default |
| --- | --- | ---: |
| Chest Rewards | `loot.chests.enabled` | `true` |
| Extra chest reward chance (×) | `loot.chests.extra_roll_chance_multiplier` | `1` |
| Chest reward amount (×) | `loot.chests.reward_count_multiplier` | `1` |
| Extra chest weapons | `loot.chests.extra_weapon_rewards_enabled` | `true` |
| Ultra-rare chest loot | `loot.chests.ultra_rare_rewards_enabled` | `true` |
| Fishing Rewards | `loot.fishing.enabled` | `true` |
| Fishing replacements (×) | `loot.fishing.replacement_chance_multiplier` | `1` |

#### Rune Gems, Sanctification Gems, Omens of Fate, and Celestial Mirrors

Set a source to `0` to disable it or use a positive number to set it independently. For fishing and both chest settings, `-1` uses half the matching Ascension Stone value. See [defaults by source](default-config.md#advanced-currency).

| What it controls | Command option | Default |
| --- | --- | ---: |
| Regular drops relative to Ascension Stones | `loot.advanced_currency.monster_multiplier` | `0.5` |
| Elite bonus drops relative to bonus Ascension Stones | `loot.advanced_currency.elite_multiplier` | `0.5` |
| Fishing weight | `loot.advanced_currency.fishing_weight` | `-1` |
| T1 extra chest chance (%) | `loot.advanced_currency.t1_extra_chance_percent` | `-1` |
| Weight within T1 ultra-rare rewards | `loot.advanced_currency.t1_rare_weight` | `-1` |

Weights change the relative chances of items within a group. Increasing the ultra-rare weight leaves the overall chance of an ultra-rare reward unchanged.

T1 chests can give these items as either extra or ultra-rare rewards. To disable both, set the extra chance and the ultra-rare weight to 0. Custom rewards for a chest tier take priority over the corresponding automatic settings.

### World

Every setting in this tab requires a restart. Use whole numbers. Days per level, global base level cap, death window, and recovery per half day must be at least 1. Set the day bonus cap to 0 to disable levels gained from time.

| In-game option | Command option | Default |
| --- | --- | ---: |
| Days per level | `monster_progression.world_progression.days_per_level` | `10` |
| Day bonus cap | `monster_progression.world_progression.day_level_cap` | `10` |
| Global base level cap | `monster_progression.world_progression.global_level_cap` | `100` |
| Dragon level bonus | `monster_progression.world_progression.dragon_killed_level_bonus` | `10` |
| Death window (s) | `monster_progression.death_level_down.trigger_window_seconds` | `10` |
| Recovery per half day | `monster_progression.death_level_down.recovery_levels_per_half_day` | `1` |
