# Infusion

Infusion grants a weapon or piece of armor an extra affix without using a main affix slot. Common and [Mirrored items](currency-workflow.md#mirror) cannot be infused.

When you kill a monster, the weapon that dealt the killing blow and the eligible armor you are wearing gain Infusion Value.

## Reaching 100%

- **First Infusion** — The item automatically gains an Infusion Affix and progress resets to zero.
- **Later Infusions** — Progress stops at 100%. Craft the item with an Infusion Gem to replace its Infusion Affix and reset progress.

## Infusion Gems

| Gem | Effect |
| --- | --- |
| Infusion Gem | Adds 25–100 Infusion Value below full progress. Replaces an existing affix at 100% |
| Celestial Infusion Gem | Grants or replaces an Infusion Affix at any progress and favors higher values |

Cursed items, including Alien equipment, can only be infused once. [Nature Rune-Cursed Weapons](rune-cursed-weapons.md) are the exception. You can use an Infusion Gem to gain or replace their affix at any time, without building up progress.

## Infusion Capacity

| Material | First Infusion (weapon) | First Infusion (armor) |
| --- | ---: | ---: |
| Wood, Stone | 100 | — |
| Leather, Chainmail | — | 50 |
| Gold | 100 | 50 |
| Copper, Iron | 200 | 100 |
| Diamond, Netherite | 400 | 200 |
| Other materials | 200 | 100 |

Cursed weapons need half the listed points for their first Infusion. On items that allow repeated Infusions, each subsequent Infusion costs half as many points as the first.

## How much progress does a kill give?

The killing weapon gets a full share. Eligible equipped armor pieces split a second share evenly. Higher monster levels and more Elite Affixes increase the amount.

`Base Value = (1 + Monster Level × 0.02) × (1 + Elite Affix count)`

Each item's gain varies from 50% to 150% of its share. Where the monster came from also affects the result.

| Monster source | Multiplier |
| --- | ---: |
| Normal spawn | 100% |
| Spawner | 25% |
| Split medium Slime or duplicated Shulker | 25% |
| Split small Slime, Vex, Endermite, or Silverfish | 5% |
| Summoning Aura reinforcement | 0% |

## Weapon Infusion Affixes

The weapon type and its existing affixes determine which Infusion Affixes are available.

| Group | Candidates |
| --- | --- |
| Damage | Physical, Fire, Frost, Lightning, Holy |
| General attack | Attack Speed, Critical Strike Chance, Elemental Resistance Penetration, Armor Penetration |
| Melee special | Leap Attack Damage, Dash Attack Damage, Weapon Skill Damage, Extra Sweep |
| Ranged | Ammo Conservation, Bow Draw Speed, Crossbow Charge Speed, Multishot, Long-Range Damage |
| Slayer | Undead Slayer, Human Slayer, Giant Slayer |
| Blessing | Blessing of the Sun, Blessing of Shadows, Blessing of Storms, Blessing of Otherworlds |

If the weapon already has elemental flat or compound damage, elemental infusion selects only the element with the highest existing flat total. With no elemental damage, all four elements are candidates. Greatswords may receive Attack Speed through Infusion.

After a [Charged Lapis Lazuli](infused-gems.md) modification, every regular affix available to the weapon has an equal chance to become its Infusion Affix.

## Armor Infusion Affixes

- Max Health, Armor, Armor Toughness
- Melee, Projectile, Explosion, and Fire Damage Reduction
- Shelter of the Sun, Shelter of Shadows, Shelter of Storms, Shelter of Otherworlds
- Knockback Resistance
