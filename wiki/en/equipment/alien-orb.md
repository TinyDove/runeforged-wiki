# Alien Gem

An Alien Gem makes an item Cursed, adds the Alien prefix to its name, and fully restores its durability.

## Using an Alien Gem

Combine an Alien Gem with an item that has not been Alienated. Cursed items and Rune-Cursed weapons qualify. Mirrored items cannot be Alienated.

A Bloodthirst weapon can be Alienated twice. The tooltip shows how many uses remain.

## Random Changes

A regular Alien Gem applies one change. A Celestial Alien Gem applies two changes in succession and uses only one of a Bloodthirst weapon’s two Alienations.

Each available change is equally likely.

| Change | Result |
| --- | --- |
| Affixes unchanged | Keeps the current affixes and their values |
| Replace affix | Removes one random main affix and rolls a compatible replacement |
| Add or remove a negative curse | Adds a compatible negative curse if none is present, or removes the existing one |
| Add main affixes | Adds 1–5 compatible main affixes, subject to available slots and affix conflicts |
| Change Tier | Changes one main affix to a different Tier between T4 and T1 |
| Reroll value | Rerolls one main affix inside its existing Tier |
| Add T0 | Adds one eligible Alien T0 if the item has no Alien T0 |
| Add maximum T2 | Adds one fixed T2 affix at its maximum value, at most once per Alienation |
| Distort highest Tier | Multiplies one highest-Tier main affix by `0.8–1.5` |
| Empower Infusion | Multiplies an existing Infusion Affix by `1.2–1.5` |
| Break the Masterwork limit | Raises Masterwork Quality above its normal cap if the item has a masterworked affix. Can occur once per Alienation. |

Distortion can reduce the selected affix to `80%` of its former value. If the distorted main affix crosses beyond the T1 maximum into T0, its value is normalized to that affix's fixed T0 value.

Change Tier, Reroll Value, and Distort Highest Tier select from non-masterworked affixes. If Replace Affix selects a masterworked affix, its Masterwork selection transfers to the replacement.

### Breaking the Masterwork limit

The maximum result is 50. For each point of Masterwork Quality between 5 and 25 before Alienation, the minimum result increases by 0.5.

| Masterwork Quality before Alienation | Quality after breaking the limit |
| --- | --- |
| 5 or less | 30–50 |
| 15 | 35–50 |
| 25 or more | 40–50 |

## Affix Count

Main and curse-area affixes together have a limit of 8, or 7 if the item keeps a separate Legendary affix.

## Weapon T0 Affixes

| Affix | Effect | Requirement |
| --- | --- | --- |
| Unbreakable | No durability loss | None |
| All Damage | +25% All Damage | None |
| Lightning on Hit | Additional lightning strike on hit | Existing Lightning affix |
| Explosion on Hit | Fire explosion on hit | Existing Fire affix |
| Ignore Armor | Physical attacks use an ignore-armor calculation | None |
| Keep on Death | The item is retained on player death | None |

An [Exceptional Weapon](exceptional-weapons.md) that already grants Keep on Death, Explosion on Hit, or Lightning on Hit cannot roll the matching Alien effect.

## Armor T0 Affixes

| Affix | Effect |
| --- | --- |
| Unbreakable | No durability loss |
| All Damage Reduction | 20% less incoming damage |
| Regeneration per 5s | Restores 1 health every 5 seconds |
| Keep on Death | The item is retained on player death |

## Negative Curses

Negative-curse ranges are listed under [Cursed Equipment](curses.md).
