# Equipment Quality & Affixes

## Equipment Quality

| Quality | Color | Base main affixes | Regular currency use |
| --- | --- | ---: | --- |
| Common | White | 0 | Yes |
| Magic | Blue | 1–3 | Yes |
| Rare | Pink | 4–5 | Yes |
| Legendary | Orange | 5, plus a Legendary Affix | Yes, with restrictions on some currencies |
| Mythic | Red | 5, plus a maximum-value T0 Legendary Affix | Only explicitly supported special currencies |
| Cursed | Purple | Depends on source | Usually no |

Quality affects the chance of rolling a higher affix Tier, but does not guarantee the highest Tier.

Apply a [Charged Gem modification](infused-gems.md) while the item is Common or Magic. Once it reaches Rare quality or higher, Charged Obsidian raises main-affix capacity to `6`, while the other four gems reduce it to `4`. Common remains at `0` and Magic remains capped at `3`. Special affixes are counted separately.

Crafted [Gem Weapons](infused-gems.md#gem-weapons) have their own limits. At Rare quality or higher, Obsidian weapons can have up to `6` main affixes and other Gem Weapons can have up to `5`.

## Affix Tiers

Regular affixes are ordered from T4 to T1. Some affixes do not have all four Tiers. Affixes with the same name and Tier may also roll different values; rerolling values does not change their name or Tier.

### T0 Main Affixes

A main affix that supports T1 can rarely break through to T0. It keeps the original affix name, eligible equipment, and conflict rules, occupies one main-affix slot, and has a fixed value equal to `120%` of that affix's maximum T1 value.

T0 main affixes can appear on equipment from non-crafted sources such as monsters, chests, or fishing. They can also result when Alien distortion pushes a main affix beyond the T1 maximum. Celestial Tempering Stones and Celestial Penance Stones can produce T0 main affixes as well.

- [Weapon Affixes](../reference/weapon-affixes.md)
- [Armor Affixes](../reference/armor-affixes.md)

## Masterworked Affixes

Masterwork marks up to `2` existing main affixes and raises their effective values according to the item's Masterwork Quality. It keeps their original slots and Tiers, displaying them as `Tier+`, such as `T1+`.

See [Masterwork](masterwork.md) for the multiplier, Celestial Shaping and Reinforcement Stones, and currency interactions.

## Special Affixes

| Type | Main source | Details |
| --- | --- | --- |
| Legendary Affix | Ascension Stone or generated Legendary equipment | [Equipment Currency](currency-workflow.md) |
| Sealed fixed Affix | Generated weapons from non-crafting sources; Ancient Rune-Cursed Weapons | [Equipment Drops](../obtaining/monster-drops.md), [Rune-Cursed Weapons](rune-cursed-weapons.md) |
| Infusion Affix | Combat infusion or Infusion Gem | [Infusion](infusion.md) |
| Charged Gem modifier | Charged Obsidian, Amethyst, Lapis Lazuli, Ruby, or Emerald | [Charged Gems & Gem Weapons](infused-gems.md) |
| Inherent Gem Weapon affix | Normal or Charged Gem Weapons | [Charged Gems & Gem Weapons](infused-gems.md#gem-weapons) |
| Curse-area and negative affixes | Generated Cursed equipment or Sealed Gem | [Cursed Equipment](curses.md) |
| Alien T0 and distorted affixes | Alien Gem | [Alien Gem](alien-orb.md) |
| Rune fixed affixes | Rune-Cursed Weapons | [Rune-Cursed Weapons](rune-cursed-weapons.md) |

## Affix Conflicts

Some affixes cannot coexist. The three Slayer affixes conflict with one another, as do the four physical conversions and the four Blessings. Fire conflicts with certain Frost affixes, Lightning with certain Holy affixes, and armor reduction or Shelter affixes have their own conflict groups. Complete rules are listed in the weapon and armor affix tables.
