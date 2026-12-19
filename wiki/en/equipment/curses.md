# Cursed Equipment

Cursed is a separate equipment quality. Cursed equipment generally contains main affixes, curse-area affixes, and one negative curse; Alien and Rune-Cursed equipment use their own structures.

## Core Rules

- Cursed equipment cannot use ordinary forging currency to add or remove affixes.
- It cannot be enchanted or repaired.
- It can hold up to `8` regular and curse-area affixes. Negative curses, Sealed fixed Affixes, Alien fixed Affixes, Infusion Affixes, and Alien T0 affixes are displayed separately.

## Generated Cursed Equipment

Generated monster weapons have a default `20%` chance to become Cursed. Chests, fishing, and merchants can also produce Cursed equipment.

A generated Cursed item normally has:

- `3–4` base main affixes;
- `2–3` curse-area affixes: `75%` for two, `25%` for three;
- curse-area Tiers from T4 through T1;
- one compatible negative curse;
- `0–75%` initial Infusion Value.

## Cursed Variants

| Variant | Main source | Structure and follow-up rules |
| --- | --- | --- |
| Cursed equipment | Monsters, chests, fishing, trades, or a Sealed Gem on Rare equipment | Usually has main affixes, 2–3 curse-area affixes, and one negative curse. A Sealed Gem preserves existing main affixes and creates T3–T1 curse-area affixes; a Celestial Sealed Gem can reshape the curse area and negative curse |
| Alien equipment | Monsters, chests, fishing, or an Alien Gem | 1–5 random changes that may preserve, strengthen, or weaken the current affix state, or produce T0, an extra maximum-value T2 fixed Affix, or distortion; see [Alien Gem](alien-orb.md) |
| Rune-Cursed | Blank weapon plus specified currency | Fixed archetype affixes and additional random affixes; see [Rune-Cursed Weapons](rune-cursed-weapons.md) |

## Weapon Negative Curses

| Negative curse | Range | Eligible equipment |
| --- | ---: | --- |
| Max Durability | `-75%–0%` | All equipment |
| Attack Range | `-1–0` | Eligible melee weapons |
| Attack Speed | `-25%–0%` | Eligible melee weapons |
| Knockback Distance | `-100%–0%` | Eligible melee weapons |
| Physical Damage | `-50%–0%` | Weapons |
| Elemental Damage | `-75%–0%` | Weapons |
| Projectile Speed | `-50%–0%` | Ranged weapons |
| Bow Draw Speed | `-25%–0%` | Bows |
| Crossbow Charge Speed | `-25%–0%` | Crossbows |

## Armor and General Negative Curses

| Negative curse | Range | Effect |
| --- | ---: | --- |
| Max Health | `-4–0` | Reduces maximum health |
| Armor | `-20%–0%` | Percentage reduction to total Armor |
| Armor Toughness | `-50%–0%` | Percentage reduction to total Armor Toughness |
| Movement Speed | `-12%–0%` | Reduces Movement Speed |
| Elemental Damage Taken | `0%–+40%` | Increases incoming elemental damage |
| Debuff Duration | `0%–+40%` | Extends negative status effects |
| Gluttony | `0–0.5` each time | Consumes food when the weapon hits or the armor wearer takes damage; fractional values trigger probabilistically |
| Natural Regeneration | `-50%–0%` | Reduces natural healing, including Peaceful food and saturation recovery |

Only compatible negative curses can appear. A bow cannot receive melee Attack Range, and armor cannot receive weapon damage penalties.

## Infusion

Cursed and Alien equipment can gain its first Infusion Affix but cannot reroll afterward. Nature Rune-Cursed Weapons use the complete repeatable cycle. See [Infusion](infusion.md).
