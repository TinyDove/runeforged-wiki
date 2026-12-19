# Charged Gems & Gem Weapons

Charged Obsidian, Charged Amethyst, Charged Lapis Lazuli, Charged Ruby, and Charged Emerald can modify ordinary equipment or craft matching Charged Gem Weapons.

## Gem Modification

### Crafting and Use

Each Charged Gem uses a shaped `3×3` recipe. Place one ordinary Infusion Gem in the center and eight matching materials around it.

| Result | Outer material | Main-affix effect | Rare-or-higher main-affix limit |
| --- | --- | --- | ---: |
| Charged Obsidian | Obsidian | Main-affix effects `-10%` | 6 |
| Charged Amethyst | Amethyst Shard | Top main affix `+100%` | 4 |
| Charged Lapis Lazuli | Lapis Lazuli | Non-T0 main-affix maximum `+33%` | 4 |
| Charged Ruby | Redstone Dust | Main-affix flat damage and damage reduction `+75%`; only the flat part of compound damage is increased | 4 |
| Charged Emerald | Emerald | Blessing, Shelter, and Slayer main affixes `+75%` | 4 |

Combine an affixable Common or Magic weapon or armor piece with one Charged Gem in a crafting grid. Each item can carry one modification at a time. To switch gems, remove the old modification with a [Reforging Stone](currency-workflow.md#reforging-stone). [Gem Weapons](#gem-weapons) have inherent affixes and cannot receive this modification.

The limits in the table apply from Rare quality onward. Magic equipment is capped at three main affixes and becomes Rare upon reaching four.

### Value Rules

Charged Gems affect main affixes. Fixed, sealed, Infusion, and curse-area affixes are unaffected. Lapis Lazuli raises the maximum value while preserving the original Tier and roll. For example, a maximum roll of `100` becomes `133`, while a minimum roll stays unchanged.

Amethyst improves the top main affix. With no main affix present, it improves the independent Legendary Affix.

Masterwork multiplies the value after the gem modifier is resolved.

### Other Equipment Systems

- Applying a gem modification replaces an existing Weapon Transmutation.
- A modified weapon cannot be Transmuted or used as the base for a Rune-Cursed recipe while the modification remains.
- Ascension and Alienation remain available. New main affixes respect the modified capacity.
- Ordinary and Celestial Reforging remove the gem modification, after which another gem or Transmutation can be applied.
- Repair preserves the modification. Combining items for repair requires matching gems, or a gem modification on only one of the two items.
- A modified item uses the mineral's name prefix and color; special qualities keep their quality color.

### Obtaining

Charged Gems can come from monsters, chests, fishing, and Elite bonus rewards. Whenever a Charged Gem reward is selected, all five gems are equally likely. See [Monster Drops](../obtaining/monster-drops.md), [Chests & Trades](../obtaining/chests-and-trades.md), [Fishing](../obtaining/fishing.md), and [Elite Monsters](../monsters/elites.md) for source-specific chances and reward tables.

## Normal and Charged Gem Weapons { #gem-weapons }

Each of the five gems has a Sword, Axe, Spear, Dagger, Rapier, Greatsword, and Scythe in both Normal and Charged tiers, for 70 weapons in total. Both tiers retain their Weapon Family abilities and actions.

| Tier | Crafting material | [Base attack stats](../reference/weapon-base-stats.md) for the same family | Base durability |
| --- | --- | --- | --- |
| Normal | Obsidian, Block of Amethyst, Block of Lapis Lazuli, Block of Redstone, or Block of Emerald | Copper | Copper, or Diamond for Obsidian weapons |
| Charged | Matching Charged Gem | Diamond | Diamond, or twice Diamond for Obsidian weapons |

For example, craft a Ruby Sword with two Blocks of Redstone and one stick, or a Charged Ruby Sword with two Charged Rubies and one stick. Hold the weapon in your main hand and run [`/rf dps`](../reference/commands.md) to see its panel damage and rating.

| Gem | Native damage | Normal inherent affix | Charged inherent affix |
| --- | --- | --- | --- |
| Obsidian | Physical | Adds one T3 main affix when the normal main-affix area is full | Adds one T3 main affix when the normal main-affix area is full |
| Amethyst | Lightning | Top main affix `+10%` | Top main affix `+15%` |
| Lapis Lazuli | Frost | Non-T0 main-affix maximum `+3%` | Non-T0 main-affix maximum `+6%` |
| Ruby | Fire | Main-affix flat damage and damage reduction `+6%` | Main-affix flat damage and damage reduction `+12%` |
| Emerald | Holy | Blessing, Shelter, and Slayer `+6%` | Blessing, Shelter, and Slayer `+12%` |

Both tiers can use quality-forging currency such as Shaping, Reinforcement, Tempering, and Ascension Stones. Once they have main affixes, they can also be Reforged while preserving the inherent affix.

A Common, unenchanted blank Gem Weapon can serve as a Rune-Cursed Weapon base; the result preserves its inherent affix and native damage.

Gem Weapons follow their inherent progression route; Transmutation, another gem modification, and Material Upgrade do not apply.

An Obsidian weapon gains a sixth T3 main affix when its first five slots are full. It avoids the `-10%` penalty of a Charged Obsidian modification. As long as six main affixes remain, rerolls keep at least one main affix at exactly T3. The other four Gem Weapon materials keep five main-affix slots at Rare quality and above.

An elemental Gem Weapon's base damage uses the native element shown in the table and benefits from matching Elemental Damage, Elemental Resistance Penetration, and Elemental-to-Physical effects.
