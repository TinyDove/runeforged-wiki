# Weapon Transmutation

Transmutation can change a weapon’s damage type, Attack Speed, or Critical Strike effects. A weapon can have one Transmutation at a time. It takes no main affix slot.

## Eligible weapons

| Action | Weapons |
| --- | --- |
| Add, change, or remove | Regular weapons that can have affixes, [Exceptional Weapons](exceptional-weapons.md), ordinary Cursed weapons, and weapons cursed with a Sealed Gem |
| Remove only | Alien weapons with an existing Transmutation |
| No changes | Rune-Cursed Weapons, [Gem Weapons and weapons modified with Charged Gems](infused-gems.md), and [Mirrored weapons](currency-workflow.md#mirror) |

## Smithing Table Recipes

### Apply a Transmutation

| Template slot | Base slot | Addition slot | Result |
| --- | --- | --- | --- |
| Shaping Stone | Weapon | Reforging Stone | Heavy |
| Reinforcement Stone | Weapon | Reforging Stone | Sharp |
| Stripping Stone | Weapon | Reforging Stone | Pure |
| Tempering Stone | Weapon | Reforging Stone | Order |
| Alien Gem | Weapon | Reforging Stone | Mystery |
| Sealed Gem | Weapon | Reforging Stone | Origin |
| Infusion Gem | Weapon | Reforging Stone | Triad |

Applying the same Transmutation produces no result. A different Transmutation replaces the current one.

### Remove a Transmutation

| Template slot | Base slot | Addition slot | Result |
| --- | --- | --- | --- |
| Reforging Stone | Transmuted weapon | Reforging Stone | Remove Transmutation |

The weapon keeps its quality and main affixes.

## Effects

| Transmutation | Selection item | Fixed effect |
| --- | --- | --- |
| Heavy | Shaping Stone | `+25%` Physical Damage; `-50%` Elemental Damage; `-10%` Attack Speed |
| Sharp | Reinforcement Stone | `-40%` base Physical Damage; `+50%` Physical Damage |
| Pure | Stripping Stone | `50%` Physical converted to Holy; `-25%` Physical Damage; `-75%` Fire/Frost/Lightning Damage |
| Order | Tempering Stone | If a hit deals multiple damage types, the next hit deals `25%` less of the strongest type and `50%` more of the weakest |
| Mystery | Alien Gem | `+25%` Critical Strike Chance; non-critical hits `-20%` Elemental Damage; critical hits `-20%` Physical Damage |
| Origin | Sealed Gem | The element that deals the most damage on a hit deals `20%` more damage. All other damage is reduced by `40%` |
| Triad | Infusion Gem | `-50%` Physical Damage; rotating Fire–Frost / Frost–Lightning / Lightning–Fire pair gains `+25%` |

## Order and Triad

Order changes the damage of your next hit based on the previous hit. For example, an Order weapon hits for 30 Physical, 20 Fire, and 10 Frost. On the next hit, multiply Physical damage by 0.75 and Frost damage by 1.5. Fire damage stays unchanged.

Triad starts with Fire and Frost. Each hit advances the pair from Fire–Frost to Frost–Lightning to Lightning–Fire and back to Fire–Frost. Changing or removing the Transmutation resets both Order and Triad.

## Finding Transmuted Weapons

Eligible weapons from monsters and chests have a `5%` chance to come with a Transmutation.

## Related Pages

- [Rune Stones and Equipment Forging](currency-workflow.md)
- [Special Weapon Variants](special-weapon-variants.md)
- [Weapon Affixes](../reference/weapon-affixes.md)
