# Elemental Enchantments

Runeforged adds Fire, Frost, Lightning, and Holy weapon Enchantments. Each adds matching Elemental Damage on hit and uses the same level progression.

## Levels and Damage

| Enchantment Level | Extra Elemental Damage |
| --- | ---: |
| I | `+1.0` |
| II | `+1.5` |
| III | `+2.0` |
| IV | `+2.5` |
| V | `+3.0` |

This damage scales with the strength of a partially charged attack. It is added after the main weapon multipliers, so it does not benefit from Physical/Elemental Damage %, Slayer Damage, Blessings, All Damage, Runeforged Critical Strikes, Single-Wield, Leap, or Dash Attack Damage.

Enchantment damage still passes through Elemental Armor and the matching Resistance, and contributes to the damage strength used by that Element's on-hit effect. See [Damage Calculation](damage-pipeline.md) for its exact position and [Elements, Resistances & Status Effects](elements-and-resistances.md) for Elemental effects.

## The Four Enchantments

| Enchantment | Added Damage | Matching On-Hit Effect |
| --- | --- | --- |
| Fire | Fire Damage | Stacks burning. Burning reduces Frost Resistance by 25% and causes the target to take 10% more Physical Damage. |
| Frost | Frost Damage | Builds [Chill](elements-and-resistances.md#chill), lowers Fire and Frost resistance, and triggers Frostbite at full freeze |
| Lightning | Lightning Damage | Can trigger an extra lightning strike. Affected targets have -15% to all Elemental Resistances and take 15% more Physical Damage. |
| Holy | Holy Damage | Can restore Health and briefly raise the attacker's all-Element Resistance |

See [Elements, Resistances & Status Effects](elements-and-resistances.md) for exact weaknesses, Resistances, durations, and proc chances.

## Eligibility and Sources

- Maximum level is V.
- They primarily target melee weapons; actual support is limited to weapons that accept sharp-weapon Enchantments.
- They can appear at the Enchanting Table, in random loot, from Villager trades, and on Enchanted Books. They are not Treasure Enchantments.
- The four Runeforged Elemental Enchantments are mutually exclusive; one weapon can carry only one of them.
- Cursed equipment cannot use the ordinary enchanting process.

## Which affixes block enchantments? {#conflicts}

If a weapon has an affix on the right, the Enchanting Table won't offer the corresponding enchantment on the left. An Anvil cannot apply it either.

| Enchantment to add | Conflicting affixes already on the weapon |
| --- | --- |
| Fire; vanilla Fire Aspect; vanilla Flame | Frost flat damage, Frost Compound Damage, Physical converted to Frost, Physical as extra Frost |
| Frost | Fire flat damage, Fire Compound Damage, Physical converted to Fire, Physical as extra Fire |
| Lightning | Holy flat damage, Holy Compound Damage, Physical converted to Holy, Physical as extra Holy |
| Holy | Lightning flat damage, Lightning Compound Damage, Physical converted to Lightning, Physical as extra Lightning |

Matching elements can coexist. For example, flat Fire Damage allows the Fire enchantment, while flat Frost Damage blocks it.
