# Elite Monsters

Elites have extra levels and affixes and drop more loot than ordinary monsters of the same type. See [extra rewards](#bonus-drops) or the [affix list](#elite-affixes).

## Generation Chance

`P = min(100%, 1% + Base Monster Level × 0.02% + Ender Dragon bonus)`

- Defeating the Ender Dragon adds `0.5` percentage points. At base level 50, the chance is 2% before defeating the Ender Dragon and 2.5% afterward.
- Giant variants double the chance.
- The random Elite chunk cap is disabled by default. If a server enables it, the base cap is `1` random Elite per chunk, with up to `1` extra slot for persistent random Elites; guaranteed Elites do not use this cap.

- Summoning Aura reinforcements cannot become Elite.

## Guaranteed And Boss-Tier Elites

Ender Dragons, Withers, Elder Guardians, Wardens, Ravagers, Evokers, Piglin Brutes, and Wither Skeletons are always Elite by default. They remain Elite when random Elites are disabled and do not count toward the random Elite chunk cap.

For guaranteed non-boss Elites, use a level 10 below their base level in the affix count table. Subtract another 10 in the Nether or End, down to a minimum of 0.

Ender Dragons, Withers, and Wardens are boss-tier Elites. They always have exactly `3` affixes, one of which is Elemental Resistance. They cannot roll Revival, Command Aura, Summoning Aura, or Damage Transfer, and they do not use the normal out-of-combat Elite regeneration.

## Affix count

Elites normally have 1–4 affixes. Higher base levels and defeating the Ender Dragon both make multiple affixes more likely.

**Before defeating the Ender Dragon** (the default base level cap is 50, with higher levels shown for worlds with an adjusted cap)

| Base level | 1 | 2 | 3 | 4 |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 71.43% | 21.43% | 7.14% | 0% |
| 25 | 60.61% | 24.24% | 12.12% | 3.03% |
| 50 | 50.00% | 33.33% | 13.33% | 3.33% |
| 75 | 35.40% | 42.48% | 17.70% | 4.42% |
| 100 | 18.87% | 52.83% | 22.64% | 5.66% |

**After defeating the Ender Dragon**

| Base level | 1 | 2 | 3 | 4 |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 66.67% | 25.00% | 8.33% | 0% |
| 25 | 54.05% | 27.03% | 13.51% | 5.41% |
| 50 | 43.48% | 36.23% | 14.49% | 5.80% |
| 75 | 29.63% | 44.44% | 18.52% | 7.41% |
| 100 | 15.15% | 53.03% | 22.73% | 9.09% |

## Level and Trait Conflicts

- Eligible affixes have equal chances. The same affix cannot appear twice.
- Giant is a variant and takes no Elite Affix slot.
- Neutral mobs eligible for Elite status cannot draw Summoning Aura, Command Aura, or Slowing Aura.
- A candidate is skipped if the size increase from the resulting affix set would not fit in the mob's space.
- A random Elite gains `+10` levels per affix; a guaranteed Elite gains `+5` per affix.
- Giant variants gain another `+5` levels.
- Elemental Resistance and the four single-element Resistance affixes are mutually exclusive.
- Haste conflicts with Berserk; Lightning Pulse conflicts with Fire Pulse.

## Despawn Rules

Within 32 blocks of the nearest player, despawn timers reset. A random Elite that has never fought a player waits 45 seconds while 32–128 blocks away before vanilla distance-despawn checks; one that has fought waits 10 minutes. Beyond 128 blocks, the final waits are 5 seconds and 5 minutes respectively. Forced, guaranteed, or persistent Elites do not use these timers.

## Stat Scaling and Regeneration

- Each Elite Affix adds 50% Max Health. A monster with 40 health before Elite bonuses has 80 with two affixes.
- Each survival-category affix adds `+15%` size.
- Every Elite Affix adds `+0.5` Armor Toughness.
- Physical Resistance grants `50%` Physical Damage reduction.
- Heavy Armor grants `+10` Armor and `+10` Armor Toughness and doubles Armor Penetration and Armor reduction against it.
- Haste grants `+25%` Movement Speed and `+100%` Knockback Resistance.
- Berserk grants `+20%` Movement Speed and `+20%` Attack Speed.

A non-boss Elite that has taken no damage for 10 seconds heals `1%` of final Max Health each second.

Revival restores 2% of Max Health each second, excluding health added by Elite Affixes. This restores 1–4 health per second. After 5 seconds without damage, Revival restores another 4% of the same base each second. The extra healing has no 1–4 limit.

## Loot and Experience

Elite drops use the lower of the [world base level cap](monster-levels.md) and the server's Elite drop cap. By default, drops are capped at level 50 before defeating the Ender Dragon and 100 afterward. The separate Elite drop cap does not limit experience or Infusion.

- Elites drop five times as much base loot on average as normal monsters of the same type.
- Elites with more affixes are more likely to drop Rune Stones and gems. They can drop several of the same kind.
- Elites grant five times as much experience as normal monsters of the same type and level.
- Elites that can wield weapons always drop the weapon in their main hand. See [Weapon Drops](../obtaining/monster-drops.md#weapon-drops) for unarmed Elites and Exceptional weapons.
- An Elite that can wear armor can drop at most one worn piece. Higher material takes priority, then quality. Ties favor the chestplate, leggings, helmet, then boots.

| Elite affixes | 1 | 2 | 3 | 4 |
| --- | ---: | ---: | ---: | ---: |
| Chance to drop the selected armor piece | 10% | 15% | 20% | 25% |

### Extra Elite Rewards {#bonus-drops}

In addition to [regular loot](../obtaining/monster-drops.md), every Elite drops 1–4 Shaping, Reinforcement, or Reforging Stones in total. The same stone can drop more than once. Other rewards depend on the Elite's affixes.

| Extra reward | 1 affix | 2 affixes | 3 affixes | 4+ affixes |
| --- | ---: | ---: | ---: | ---: |
| Tempering Stones | — | 1–2 | 2–4 | 2–4 |
| Stripping Stones | — | — | 1–2 | 1–2 |
| Random bundle of 2 Shaping Stones, 2 Reinforcement Stones, 1 Tempering Stone, 1 Stripping Stone, 1 Reforging Stone, or 1 Alien Gem (equal chances) | — | 0–2 bundles | 0–5 bundles | 3–10 bundles |
| Penance Stone, Edict Stone, Sealed Gem, Infusion Gem, or [Charged Gem](../equipment/infused-gems.md) | — | — | 25% chance of 1 | 1–3 |
| Celestial Fragment | 1% | 2% | 5% | 15% |
| Ascension Stone | 0.1% | 0.2% | 1% | 5% |
| [Rune Gem, Sanctification Gem, Omen of Fate, or Celestial Mirror](../obtaining/monster-drops.md#currency-drops) (drop level 30+) | 0.05% | 0.1% | 0.5% | 2.5% |

- Items in the same row share the listed quantity or chance. Different rows can drop together. The chances exclude Looting and Giant bonuses.

## Complete Elite Affix List {#elite-affixes}

| Affix | Effect |
| --- | --- |
| Physical Resistance | 50% less Physical Damage taken |
| Heavy Armor | +10 Armor, +10 Armor Toughness; Armor Penetration and reduction are twice as effective |
| Fire Resistance | Fire +80%, other elements +20%; Fire base minimum 75%; Fire penetration doubled |
| Frost Resistance | Frost +80%, other elements +20%; Frost base minimum 75%; Frost penetration doubled |
| Lightning Resistance | Lightning +80%, other elements +20%; Lightning base minimum 75%; Lightning penetration doubled |
| Holy Resistance | Holy +80%, other elements +20%; Holy base minimum 75%; Holy penetration doubled |
| Elemental Resistance | +40% all elemental resistance; base minimum 40% |
| Revival | Heals 2% of base Max Health per second (1–4 health), plus another 4% per second after 5 seconds without damage |
| Leech | Heals for 50% of total damage dealt |
| Haste | +25% Movement Speed, +100% Knockback Resistance |
| Berserk | +20% Movement Speed and Attack Speed |
| Shatter | +25% all attack damage, stronger knockback, and interrupts shields |
| Lightning Pulse | Every 4 seconds, warns then strikes; +50% Lightning Resistance |
| Fire Pulse | Every 4 seconds, warns then erupts and ignites; +50% Fire Resistance |
| Slowing Aura | Applies Slowness I each second to hostile targets within 8 blocks |
| Healing Denial Aura | Prevents hostile targets within 8 blocks from healing |
| Command Aura | Increases speed, damage, Knockback Resistance, and healing for the Elite and allies within 8 blocks |
| Summoning Aura | In combat, attempts one reinforcement every 8 seconds; maximum four within 16 blocks |
| Damage Transfer | Transfers 80% of incoming damage to other monsters within 4 blocks |

Giant is a separate monster variant, not an Elite Affix: +5 levels, +20 base health, +50% size, +25% Movement Speed, double Elite chance, ×1.5 Runeforged drop chance, ×2 experience, and one extra base-loot roll.

## Detailed Aura and Pulse Rules

- **Damage Transfer:** splits 80% among other monsters within 4 blocks; the Elite takes 20%. With no valid target, it does not activate.
- **Healing Denial Aura** prevents you from healing within 8 blocks of the Elite. The Elite and its allies are unaffected.
- Even if you stand outside the aura, hitting a target inside it prevents healing from Holy Damage and Purification’s on-kill effect.
- **Command Aura:** each second grants self and allied monsters within 8 blocks +10% Movement Speed, +10% Attack Damage, +50% Knockback Resistance, and 0.5% base Max Health healing per second. Attribute buffs last 2 seconds and refresh in range.
- **Summoning Aura** calls for reinforcements every 8 seconds in combat. Up to four can be within 16 blocks at once. They inherit the summoner's base level and cannot become Elites.
- **Slowing Aura:** applies Slowness I for 2 seconds, once per second, within 8 blocks.
- **Pulses:** every 4 seconds with a 2-second warning, centered within one block of the target. They hit players and other non-monster-faction targets, never the Elite itself. Lightning Pulse has a 1.5-block radius and deals the greater of 2 or `Attack Damage × 0.75`. Fire Pulse has a 1.75-block radius and deals the greater of 1.5 or `Attack Damage × 0.5`, igniting for 4 seconds.

See [Elements, Resistances & Status Effects](../combat/elements-and-resistances.md) for resistance order.
