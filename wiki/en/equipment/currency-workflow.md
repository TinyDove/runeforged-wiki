# Rune Stones and Equipment Forging

Rune Stones and gems can add or change affixes and improve equipment quality. Place the equipment and the appropriate stone or gem anywhere in the crafting grid.

Random affixes are normally determined when you take the item. An [Omen of Fate](#fate) lets you preview the result.

## Basic Rune Stone and Gem Recipes

These recipes use a crafting table. Counts are totals for the complete recipe. Cobblestone in Shaping Stone, Reinforcement Stone, and Edict Stone recipes can also be replaced with Blackstone or Cobbled Deepslate.

| Item | Required materials |
| --- | --- |
| Shaping Stone | 6 Cobblestone, 3 Copper Ingots |
| Reinforcement Stone | 6 Cobblestone, 2 Copper Ingots, 1 Iron Ingot |
| Tempering Stone | 6 Lapis Lazuli, 3 Gold Ingots |
| Reforging Stone | 6 Glass, 2 Iron Ingots, 1 Gold Ingot |
| Stripping Stone | 6 Redstone Dust, 3 Gold Ingots |
| Alien Gem | 6 Redstone Dust, 2 Gold Ingots, 1 Eye of Ender |
| Penance Stone | 6 Amethyst Shards, 2 Lapis Lazuli, 1 Diamond |
| Edict Stone | 6 Cobblestone, 2 Gold Ingots, 1 Diamond |
| Sealed Gem | 6 Redstone Dust, 2 Diamonds, 1 Eye of Ender |
| Infusion Gem | 6 Lapis Lazuli, 2 Gold Ingots, 1 Diamond |
| Ascension Stone | 4 Gold Ingots, 4 Diamonds, 1 Netherite Ingot |

Five [Charged Gems](infused-gems.md) are also craftable. Each uses one ordinary Infusion Gem in the center and eight matching materials in the outer ring.

## Quality and Main-Affix Count

| Quality | Main affixes |
| --- | ---: |
| Common | 0 |
| Magic | 1–3 |
| Rare | 4–5 |
| Legendary | Up to 5, plus a Legendary Affix |
| Mythic | Up to 5, plus a maximum-value T0 Legendary Affix |

## Shaping Stone

Turns Common equipment with no main affixes into Magic equipment and adds one random main affix.

**Celestial Shaping Stones** [masterwork](masterwork.md) existing main affixes. If two affixes are already masterworked, you can switch one of the bonuses to a different affix.

## Reinforcement Stone

Adds one random main affix to Magic equipment with 1–2 main affixes, up to three. Quality remains Magic.

**Celestial version:** a Celestial Reinforcement Stone establishes or raises Masterwork Quality; see [Masterwork](masterwork.md).

## Tempering Stone

Adds one random main affix to non-Cursed equipment below its main-affix limit. At four affixes the item becomes Rare; the limit is five.

When a weapon first becomes Rare and still has no direct damage affix, the newly added affix is selected from weapon damage affixes.

**Celestial Tempering Stone** adds a main affix of at least T1. If a T0 affix is available, there is a 10% chance to get one.

## Reforging Stone {#reforging}

**Eligible items** include Common, Magic, and Rare gear with properties such as affixes or a Transmutation to clear. Exceptional weapons and weapons modified with Charged Gems cannot be reforged.

Reforging clears main affixes, enchantments, Infusion, and Transmutation. Sealed fixed affixes and inherent Gem Weapon effects remain. The result is Magic if any main affixes remain and Common otherwise.

**Celestial Reforging Stone** also keeps one main affix of the highest Tier. Ties are random. The selected affix keeps its Tier and value.

Both versions repair durability based on the number of main affixes actually removed. Removing none restores no durability.

| Removed main affixes | Maximum durability repaired |
| ---: | ---: |
| 1 | 15% |
| 2 | 30% |
| 3 | 45% |
| 4 | 75% |
| 5 or more | 100% |

At the smithing table, [Material Upgrades](material-upgrade.md) and [Weapon Transmutation](weapon-transmutation.md) also use Reforging Stones. Both keep the main affixes and skip the repair above.

## Stripping Stone

Removes one random main affix from a non-Cursed item with at least one removable main affix.

- Rare equipment becomes Magic if fewer than four main affixes remain.
- Magic equipment becomes Common when it loses its last main affix. It also loses Infusion and Transmutation but keeps its Sealed fixed affixes.
- Legendary and Mythic items keep their quality and Legendary Affix.

**Celestial version:** a Celestial Stripping Stone removes the bottom main affix in the tooltip.

## Penance Stone

Replaces one lowest-Tier main affix. If several share the lowest Tier, one is selected randomly.

**Celestial Penance Stone** replaces the topmost main affix among those tied for the lowest Tier. If a T0 affix is available, there is a 5% chance to get one.

## Edict Stone

Rerolls the values of all main affixes that have not been masterworked. Each affix keeps its name and Tier. Masterworked, Legendary, and other special affixes keep their values.

**Celestial version:** a Celestial Edict Stone rerolls only the non-masterworked main affix with the lowest relative value inside its Tier.

## Ascension Stone

Turns Common, Magic, or Rare equipment Legendary, fills it to five main affixes, and adds one T1 Legendary Affix. A Legendary weapon gains the fixed `10%` All Damage affix; Legendary armor gains fixed `10%` All Damage Reduction.

The target cannot carry a Sealed fixed Affix.

**Celestial version:** a Celestial Ascension Stone is used only on Legendary equipment. It turns the item Mythic and raises its preserved Legendary Affix to fixed maximum-value T0.

## Celestial Fragment

A Celestial Fragment replaces the Legendary Affix on Legendary or Mythic equipment. The item keeps its quality, fixed bonuses, and other affixes. The new Legendary Affix on a Mythic item is still a maximum-value T0.

## Sealed Gem

Turns Rare equipment into Cursed equipment.

**Eligible equipment:** Rare equipment with at least one main affix.

Results:

- a Rare item becomes Cursed and preserves its main affixes;
- the curse area gains 2–3 T3–T1 affixes: `75%` for two, `25%` for three;
- one negative curse is added.

**Celestial Sealed Gems** work on eligible Rare items and can reshape ordinary Cursed items or those made with Sealed Gems. They keep the main affixes and generate three curse-area affixes, including at least one T1, and one negative curse. Alienated and Rune-Cursed items cannot be reshaped.

## Infusion Gem

Common and Mirrored items cannot be infused.

- Each Infusion Gem adds 25–100 Infusion Value while progress is below 100%. The first time you reach 100%, you gain an Infusion Affix automatically.
- When progress reaches 100% again, use an Infusion Gem to replace the affix and reset progress.
- Cursed items keep their first Infusion Affix. Nature Rune-Cursed Weapons are the exception. You can replace their affix at any time.

**Celestial Infusion Gem** grants or replaces an Infusion Affix without waiting for full progress. See [Infusion](infusion.md).

## Alien Gem

Alienation makes equipment Cursed and restores its durability. An Alien Gem applies one random change and a Celestial Alien Gem applies two in succession. Affixes can get stronger, get weaker, or stay the same. See [Alien Gem](alien-orb.md).

## Rune Gems {#rune-gems}

Combine one Rune Gem with an eligible Rare weapon. It becomes Cursed, keeps its existing properties, and gains the corresponding Rune affix. See [Rune-Cursed Weapons](rune-cursed-weapons.md#families) for the eight gems, their effects, and weapon families.

## Sanctification Gem {#sanctification}

**Eligible equipment** must be non-Cursed and have at least one main affix that can reach T0 but is still below it. Each item can be Sanctified once.

**Effect** The gem raises one random eligible main affix to T0 and sets its base value to 120% of its T1 maximum. The chosen affix gains the Sanctified label and stays on the item permanently. Other affixes with the same name are unaffected.

**Crafting after Sanctification**

- Stripping, Penance, and Edict Stones affect only other affixes. This also applies to their Celestial versions.
- Reforging keeps the Sanctified affix. Celestial Reforging also keeps one main affix with the highest Tier among the remaining affixes.
- Masterwork and Sanctification can apply together.
- Sealed, Alien, and Rune Gems can no longer turn the item Cursed.

## Omen of Fate {#fate}

An Omen of Fate lets you preview a forging result before spending materials. For example, you can check which affix a Penance Stone would give a Rare sword.

1. Combine the sword with an Omen of Fate and take the sword with the omen attached.
2. Place the sword and a Penance Stone in the crafting grid to see which affix would change and what would replace it. Swap in an Edict Stone to preview new values for the existing affixes. Switch back to the Penance Stone to see the same result as before.
3. Choose the material you want to use. Taking the forged sword consumes the omen.

Changing enchantments, upgrading the material, applying a Transmutation, or modifying the weapon with a Charged Gem also ends the omen.

## Celestial Mirror {#mirror}

A Celestial Mirror can copy a weapon or piece of armor unless it is Cursed or already Mirrored. If a crossbow is loaded with an arrow or a firework rocket, fire it before copying it.

Place the mirror and the equipment in the crafting grid. The copy is marked “Mirrored.” The original stays in the grid and can still be forged. Copying consumes any active Omen of Fate on the original.

You can rename the copy and repair it with materials at an anvil. Its properties are fixed. It cannot be forged, infused, enchanted, combined for repair, or copied again.

## Rune Gem, Sanctification Gem, and Omen Recipes {#gem-recipes}

Use ordinary Rune Stones and gems. For eight surrounding items, fill the outer ring. For four, place one above, below, left, and right of the center, leaving the corners empty.

| Result | Center of crafting table | Surrounding items |
| --- | --- | --- |
| Foundation Rune Gem | Ascension Stone | Shaping Stone × 8 |
| Military Rune Gem | Ascension Stone | Reinforcement Stone × 8 |
| Molten Rune Gem | Ascension Stone | Reforging Stone × 8 |
| Purification Rune Gem | Ascension Stone | Stripping Stone × 8 |
| Resonance Rune Gem | Ascension Stone | Tempering Stone × 8 |
| Bloodthirst Rune Gem | Ascension Stone | Alien Gem × 4 |
| Ancient Rune Gem | Ascension Stone | Sealed Gem × 4 |
| Nature Rune Gem | Ascension Stone | Infusion Gem × 4 |
| Sanctification Gem | Alien Gem | Ascension Stone × 4 |
| Omen of Fate | Recovery Compass | Ascension Stone × 4 |

## Advanced and Sealed Rune Stones {#special-stones}

Shaping, Reinforcement, and Tempering Stones have Advanced and Sealed versions. An Advanced stone adds the affix shown in its tooltip. A Sealed stone also fixes that affix’s Tier.

Combine four ordinary stones of the same kind to make one Advanced stone of that kind.

## Celestial Rune Stones and Gems

| Item | Difference from the base version |
| --- | --- |
| Celestial Shaping Stone | Randomly masterworks up to two main affixes. With two already selected, it replaces one selection |
| Celestial Reinforcement Stone | Adds `1.0–4.0` Masterwork Quality up to the normal `25.0` cap; randomly masterworks one affix if none is selected |
| Celestial Tempering Stone | Adds a main affix of at least T1, with a 10% chance of T0 if available |
| Celestial Reforging Stone | Keeps one main affix of the highest Tier. Ties are random |
| Celestial Stripping Stone | Removes the bottom main affix in the displayed list |
| Celestial Alien Gem | Applies two random changes in succession |
| Celestial Sealed Gem | Gives Rare gear three curse-area affixes (at least one T1) and one negative curse. Rerolls the curse-area affixes and negative curse on ordinary Cursed gear and gear cursed with a Sealed Gem |
| Celestial Infusion Gem | Grants or replaces an Infusion Affix without waiting for full progress |
| Celestial Penance Stone | Replaces the topmost main affix tied for the lowest Tier, with a 5% chance of T0 if available |
| Celestial Edict Stone | Rerolls the non-masterworked main affix with the lowest relative value within its Tier |
| Celestial Ascension Stone | Turns Legendary equipment Mythic and raises its preserved Legendary Affix to fixed maximum-value T0 |

## Dismantling Equipment

Place at least two items with affixes in a 2×2 or 3×3 crafting grid. Mirrored items, Legendary weapons, and Mythic weapons cannot be dismantled.

Each main affix and each curse-area affix yields one Rune Fragment. The items must have at least one such affix between them. Negative curses, Infusion Affixes, and fixed affixes do not yield fragments.

## Rune Fragment Recipes

| Recipe | Output |
| --- | --- |
| 4 Rune Fragments + 1 Copper Ingot | 3 Shaping Stones |
| 4 Rune Fragments + 1 Iron Ingot | 3 Reinforcement Stones |
| 4 Rune Fragments + 1 Gold Ingot | 3 Reforging Stones |
| 8 Rune Fragments + 1 Redstone | 2 Stripping Stones |
| 8 Rune Fragments + 1 Lapis Lazuli | 2 Tempering Stones |

## Celestial Recipes {#celestial-recipes}

| Input | Output |
| --- | --- |
| 1 Ascension Stone | 4 Celestial Fragments |
| 4 Celestial Fragments | 1 Ascension Stone |
| 1 Celestial Fragment + 1 Amethyst Shard | 2 Penance Stones |
| 1 Celestial Fragment + 1 Cobblestone, Blackstone, or Cobbled Deepslate | 2 Edict Stones |
| 1 Celestial Fragment + 1 Shaping Stone | 1 Celestial Shaping Stone |
| 1 Celestial Fragment + 1 Reinforcement Stone | 1 Celestial Reinforcement Stone |
| 1 Celestial Fragment + 1 Tempering Stone | 1 Celestial Tempering Stone |
| 1 Celestial Fragment + 1 Reforging Stone | 1 Celestial Reforging Stone |
| 1 Celestial Fragment + 1 Stripping Stone | 1 Celestial Stripping Stone |
| 1 Celestial Fragment + 1 Penance Stone | 1 Celestial Penance Stone |
| 1 Celestial Fragment + 1 Edict Stone | 1 Celestial Edict Stone |
| 1 Celestial Fragment + 1 Alien Gem | 1 Celestial Alien Gem |
| 1 Celestial Fragment + 1 Sealed Gem | 1 Celestial Sealed Gem |
| 1 Celestial Fragment + 1 Infusion Gem | 1 Celestial Infusion Gem |
| 4 Ascension Stones | 1 Celestial Ascension Stone |
