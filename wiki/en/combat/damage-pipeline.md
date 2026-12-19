# Damage Calculation

A weapon hit can contain Physical, Fire, Frost, Lightning, and Holy Damage. Elemental flat damage and Physical conversion enter the full weapon-damage process; vanilla enchantment damage is added near the end and does not benefit from most weapon multipliers.

## Weapon Damage Composition

### Physical Base

Physical flat-damage Affixes and the flat portion of Physical Compound Damage first use the weapon's final flat-damage coefficient. Fixed Physical Damage supplied directly by a Variant does not use that coefficient:

`Total Physical = [Base weapon Physical + (Physical flat Affixes + Physical Compound flat) × final Physical coefficient + Variant fixed Physical flat] × (1 + Physical Damage %)`

The final coefficient is determined by the Weapon Family and Special Weapon Variant. See [Weapon Base Stats](../reference/weapon-base-stats.md#flat-damage-coefficients) and [Special Weapon Variants](../equipment/special-weapon-variants.md#flat-damage-coefficients) for the complete data.

Gem Weapon base damage uses its native type: Ruby is Fire, Lapis Lazuli is Frost, Amethyst is Lightning, Emerald is Holy, and Obsidian is Physical. Added Physical flat damage still follows this section.

### Physical Conversion

Physical-to-element conversion uses the Physical total above and does not include vanilla enchantment damage.

Static Physical-to-element conversion creates Elemental Damage at its full percentage, which can exceed `100%` in total. Only the combined percentage deducted from remaining Physical Damage is capped at `100%`, so Physical Damage cannot fall below `0`. Random conversion uses only the share below `100%` not already occupied by static conversion and has no effect once static conversion reaches or exceeds `100%`. For example, `100` Physical Damage with `120%` Physical-to-Fire results in `120` Fire Damage and `0` Physical Damage.

### Elemental Damage

Each element is calculated separately:

`Element = [Native Element Base + (Element flat Affixes + Element Compound flat) × final Elemental coefficient + converted Physical] × (1 + Elemental Damage % + element-specific bonus)`

Elemental-to-Physical conversion occurs after Elemental Damage % is applied. The converted Physical then receives Physical Damage %, so this route benefits from both Elemental Damage % and Physical Damage %.

Some Transmutations randomly convert total damage into an element after this stage. Matching Elemental Resistance Penetration applies to the converted damage, while Elemental Damage % is resolved from the pre-conversion damage type.

## Weapon Damage Multipliers

The Physical Damage left after conversion and all four elemental damage types then share the following multipliers:

| Multiplier | Rule |
| --- | --- |
| Slayer and Blessing | The highest applicable regular Slayer is added to all active Blessings |
| Giant-variant Slayer | Independent multiplier against Giant variants: Giant Slayer `×2.0`; matching Undead and Human Slayer each `×1.5` |
| All Damage | Ordinary All Damage values add together into one multiplier |
| Legendary All Damage | Fixed Legendary weapon bonus is independent |
| Unique All Damage | Unique All Damage is independent |
| Runeforged Critical Strike | Randomly triggered by Critical Strike Chance; base bonus is `50%` plus Critical Strike Damage |
| Single-Wield Damage | Active with an empty offhand |
| Leap Attack Damage | Active when the hit meets vanilla falling-critical conditions |
| Dash Attack Damage | Active on a sprint attack |
| Vanilla critical | Damage `×1.5` when vanilla falling-critical conditions are met |

These rows multiply one another. Slayer/Blessing `40%`, All Damage `20%`, and a Runeforged Critical Strike `50%` produce `1.40 × 1.20 × 1.50`, not one additive `110%` bonus.

Runeforged Critical Strikes and vanilla falling criticals are independent. Leap Attack Damage checks the vanilla falling critical and does not activate from Critical Strike Chance.

## Curses and Enchantment Damage

Cursed Physical and Elemental Damage penalties multiply their matching buckets after the weapon multipliers above.

Vanilla enchantment damage and enchantment-style elemental additions are then added as flat damage. They do not benefit from Physical/Elemental %, Slayer, Blessing, All Damage, Runeforged Critical Strike, Single-Wield, Leap, or Dash multipliers.

See [Elemental Enchantments](elemental-enchantments.md) for levels, eligibility, and Affix conflicts of the four Runeforged Elemental Enchantments.

## Defense

### Physical Damage

1. Full target Armor and Armor Toughness are applied; Armor Penetration lowers the Armor used for this hit.
2. Enchantment protection and other magic protection are applied.
3. Armor-affix percentage reductions and Legendary All Damage Reduction are applied.

Armor is capped at `50`. The first `30` points use the Armor and Armor Toughness formula, while points above 30 provide additional reduction. The actual percentage depends on hit size and Armor Toughness.

### Elemental Damage

1. `75%` of target Armor and `75%` of Armor Toughness are applied; Armor Penetration also lowers this Armor.
2. The matching elemental resistance is applied. Resistance before penetration is clamped to `-100%–95%`, then Elemental Resistance Penetration is subtracted.
3. Applicable armor-affix reductions are applied.

Positive resistance reduces damage; negative resistance increases it. See [Elements, Resistances & Status Effects](elements-and-resistances.md).

### Armor-Affix Reduction

Applicable ordinary reductions add together: All Damage Reduction, Melee/Projectile/Explosion/Fire reduction, chestplate Physical/Elemental reduction, and one active Shelter. Legendary fixed All Damage Reduction is an independent multiplier:

`Combined reduction = 1 - (1 - additive reduction) × (1 - Legendary reduction)`

Legendary reduction itself is capped at `80%`, and the entire armor-affix stage can remove at most `80%` of the damage entering that stage. See [Armor Affixes](../reference/armor-affixes.md).

## On-Hit Elemental Effects and Armor Break

Fire, Frost, Lightning, Holy effects and Physical armor-break thresholds use the corresponding raw damage bucket before Armor and resistance.

Physical hits apply 4-second Armor Break. Raw Physical Damage of `5 / 10 / 40` adds `5% / 10% / 25%`, stacking up to `50%`. It acts alongside Slice's Armor reduction. Monster-sourced Physical Armor Break does not affect players.

## Damage Cooldowns in 0.2.4 {#damage-cooldown}

When a target takes damage, a short cooldown can block a second hit of equal or lower damage. Version 0.2.4 fixes four cases.

- **Burning** deals damage independently and preserves the target's previous cooldown. For example, a 6-damage burn tick no longer cancels a 4-damage attack that follows it.
- **Multi-element hits** apply the physical and elemental parts of a single attack separately. Earlier damage no longer limits a later element to the difference between the two amounts. Armor and resistances still apply as usual.
- **Lava** no longer interferes with a player's next melee attack. If the last damage came from lava, the attack clears that cooldown. Cooldowns from other sources still apply.
- **Daggers** allow another hit of equal damage to land in full `4 ticks` (about `0.2 seconds` at normal speed) after a basic dagger hit or Slice. Attack charge and [Weapon Skill cooldowns](weapon-skills-and-offhand.md) are separate.

These rules preserve the target's absolute invulnerability.
