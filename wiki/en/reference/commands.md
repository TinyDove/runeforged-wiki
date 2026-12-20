# Player Commands

Runeforged player commands begin with `/rf`. Ordinary query and guide commands require no administrator permission.

## Player commands

| Command | Result |
| --- | --- |
| `/rf help` | Command index |
| `/rf guide` | In-game stage-hint index |
| `/rf guide start` | First Steps hints |
| `/rf guide forge` | Gear Forging hints |
| `/rf guide weapon` | Weapons and Skills hints |
| `/rf guide elements` | Element Counters hints |
| `/rf guide late` | Late Paths hints |
| `/rf level` | Shows the local base monster level and its modifiers. Random and Elite levels on individual mobs are extra |
| `/rf level restore` | Immediately removes your own level reduction after death. Other players and world settings stay the same |
| `/rf dps` | Main-hand weapon's theoretical panel DPS, hit or shot damage, speed or charge time, and rating |
| `/rf info` | Quick-reference index for elemental and Physical Damage |
| `/rf info fire` | Fire weaknesses, resistances, environment, and effect |
| `/rf info frost` | Frost weaknesses, resistances, environment, and effect |
| `/rf info lightning` | Lightning weaknesses, resistances, environment, and effect |
| `/rf info holy` | Holy weaknesses, resistances, and effect |
| `/rf info physical` | Physical armor-break effect |

## DPS Panel Scope

Melee DPS includes expected Critical Strikes, the active Blessing, and active Single-Wield Damage. It excludes Slayer Damage, Elemental Resistance Penetration, Armor Penetration, Leap/Dash conditional damage, Attack Range, and other unstable factors.

Ranged DPS includes expected Critical Strikes, expected extra projectiles, and the active Blessing. It excludes draw/reload speed, Long-Range Damage, Slayer Damage, and other conditional factors. Use this number to compare weapons. Actual DPS varies by target.

## World level commands {#world-level}

These commands work in game for the singleplayer owner or players with GameMaster permission. They apply across dimensions and are unavailable from the server console.

| Command | Effect |
| --- | --- |
| `/rf level set <1–100>` | Locks the base level in place of regional, time, and boss progression and clears temporary death penalties for all players. Requires Creative mode |
| `/rf level extra <1–100>` | Adds levels to the natural or locked base level and raises its cap by the same amount |
| `/rf level clear` | Removes both the lock and the extra levels to restore natural progression |

## Server configuration

Singleplayer owners can use all configuration commands. On a server, viewing, checking, and reloading require GameMaster permission. Changing an option requires Admin permission. All worlds in the same game instance share these settings.

| Command | Effect |
| --- | --- |
| `/rf config get <option>` | Shows the active value and any saved value awaiting a restart |
| `/rf config explain` | Shows dimension overrides, disabled skills, Elite affix restrictions, trade settings, and reward sources |
| `/rf config check` | Validates the files without applying changes |
| `/rf config reload` | Reloads the configuration. If any change needs a restart, the entire update waits |
| `/rf config set <option> <value>` | Saves the new value and tells you if a restart is required |

Press Tab to complete option names. For example, `/rf config get elite.base_spawn_chance_percent` shows the base chance of a random Elite. See the [Configuration Guide](configuration-guide.md#options) for all option names and examples.
