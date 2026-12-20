# Elements, Resistances & Status Effects

Weapons can gain Elemental Damage from main affixes, Physical conversion, or [Elemental Enchantments](elemental-enchantments.md). Ruby, Lapis Lazuli, Amethyst, and Emerald [Gem Weapons](../equipment/infused-gems.md#gem-weapons) deal Fire, Frost, Lightning, and Holy base damage respectively.

Positive resistance reduces incoming damage. Negative resistance indicates a weakness. For example, a target with −50% Fire Resistance takes 50% more Fire Damage.

## Base Resistances

A monster without a specific rule has 0% Fire resistance and 10% each for Frost, Lightning, and Holy. The latter three gain 5% every 25 levels. A specific resistance below replaces the default for that element.

### Fire

- Arthropods `-50%`
- Slimes `-50%`
- Snow/Frost mobs `-100%`
- Nether mobs `+50%`
- Witches `-100%`
- Bogged `+50%`
- Silverfish `-50%`
- Other ordinary monsters `0%`, with no level scaling

### Frost

- Nether mobs `-50%`
- Snow/Frost mobs `+50%`
- Creepers `-50%`
- Endermen `-50%`
- Other ordinary monsters `10% + level bonus`

### Lightning

- Aquatic mobs `-50%`
- Metal mobs `-100%`
- Entities wearing conductive armor `-50%`
- Creepers `+50%`
- Witches `+50%`
- Phantoms `-50%`
- Endermen use default resistance

### Holy

- Undead `-50%`
- Illagers `-50%`
- End mobs `+50%`, except the Ender Dragon uses default resistance
- Villagers `+75%`
- Iron Golems `+75%`
- Witches `+75%`
- Endermen `+50%`

## Status and Environment Modifiers

- In water: Fire `+25%`, Frost `-25%`, Lightning `-25%`.
- Exposed to rain: Lightning `-25%`; this is the same environment weakness as water and does not stack with it.
- Burning reduces Frost Resistance by 25% and causes the target to take 10% more Physical Damage. Burning targets cannot build up [Chill](#chill). See [burning and damage cooldowns](damage-pipeline.md#damage-cooldown).
- Chill lowers Fire resistance by 25% and Frost resistance by 10%.
- Targets struck by lightning have `-15%` to all Elemental Resistances and take `15%` more Physical Damage.
- Holy defensive buff: all elemental resistances `+15%`.

## Elemental Effects

| Damage type | On-hit effect |
| --- | --- |
| Physical | 4-second Armor Break: raw Physical Damage of 5/10/40 adds 5%/10%/25%, stacking to 50% |
| Fire | Burns for 1–4 damage per second for 1–4 seconds. Burns can stack. Burning targets are more vulnerable to Frost but cannot build up Chill |
| Frost | Builds up freezing and causes Frostbite at full freeze. Chill blocks Enderman teleportation. Hits also interrupt Creeper explosions and Blaze charging |
| Lightning | A 5%–20% chance to strike for extra Lightning Damage equal to 50% of the hit’s total damage. The target’s Elemental Resistances drop by 15%, and it takes 15% more Physical Damage. The chance doubles during thunderstorms. |
| Holy | 20%–100% chance to heal the attacker for 1 and grant +15% all elemental resistance for 4 seconds |

Burning, lightning strikes, and Holy healing scale with their corresponding damage, reaching maximum strength or chance at 40 damage.

### Chill and Frostbite {#chill}

Frost hits build up freezing according to the health actually lost. Movement slows as the meter fills. Each damaging Frost hit holds the meter for 2 seconds before thawing resumes. Chill lowers Fire resistance by 25% and Frost resistance by 10%.

- The damage needed to freeze is `20% of standard health at this level + 10% of the target’s maximum health`. Standard health uses a base of 20 and [monster level scaling](../monsters/monster-levels.md).
- Reaching full freeze triggers Frostbite immediately. While held at full freeze, it can trigger at most once every 2 seconds.
- Base Frostbite damage is 20% of the damage needed to freeze the target.
- The damage cap is 75% of the last hit’s Frost damage before mitigation. The cap ranges from 7.5 to 30.
- Damage-over-time bonuses apply before Armor and Frost resistance. Vanilla freezing damage pauses during the hold.

For example, if standard and maximum health are both 20, freezing takes 6 damage. A Frost hit that removes 3 health fills half the meter. Base Frostbite damage at full freeze is 1.2.

Burning targets, targets wearing freeze-immune gear, snow and ice mobs, and the Wither cannot be Chilled this way. Other undead can be Chilled.

## Elite Affix Resistance

### Elemental Resistance

All four elemental resistances gain 40% and reach at least 40% before status effects and penetration. Either can reduce the result below 40%.

### Single-Element Resistance

Fire, Frost, Lightning, or Holy Resistance adds 80% to that element and 20% to each of the others. The main resistance is at least 75% before status effects. Penetration against that element is doubled.

For example, 20% Fire penetration counts as 40% against an Elite with Fire Resistance. Penetration for other elements stays the same.

### Pulse Resistance

Fire Pulse adds `+50%` Fire Resistance; Lightning Pulse adds `+50%` Lightning Resistance.

## Resistance Order

Elemental damage first passes through `75%` Armor and `75%` Armor Toughness, then resistance:

1. Start with the target’s base resistance, using its species-specific value where applicable.
2. Add Elite Affix resistance.
3. Apply the base-stage minimum from Elemental or single-element Resistance.
4. Add status and environment modifiers.
5. Clamp to `-100%–95%`.
6. Subtract Elemental Resistance Penetration. This can take resistance below −100%.

`Final damage = max(0, post-Armor damage × (1 - effective resistance / 100))`

For example, suppose 100 Fire Damage remains after Armor. A target with 30% Fire Resistance against 10% Fire penetration has 20% effective resistance and takes 80 Fire Damage.
