# World & Combat

## Monster Levels

Monster Level combines area position, world time, dimension, boss progression, and random bonus levels. It raises health, damage, Armor, and resistance and also affects the quality of equipment drops, the chance of finding Rune Stones, and the Infusion Value you gain from kills.

`/rf level` displays the base Monster Level used at the current position. An individual monster may still have random or Elite bonus levels.

If nearby monsters become weaker after you die, use `/rf level restore` to clear your personal level penalty immediately.

GameMasters or the singleplayer owner can use `/rf level extra <1–100>` to add a world challenge level for monsters generated afterward. The command does not require Creative mode and raises the base-level cap by the same amount. See [Player Commands](../../reference/commands.md) for complete permissions and clearing.

## Elements

Weapons can deal Physical, Fire, Frost, Lightning, and Holy Damage at the same time. Each element has its own target weaknesses, environment changes, and on-hit effect:

- Fire sets targets ablaze, reducing their Frost Resistance and increasing the physical damage they take.
- Frost builds up freezing progress, slowing the target and triggering [Frostbite](../../combat/elements-and-resistances.md#chill) at full freeze.
- Lightning may cause an extra strike and resistance reduction.
- Holy may heal the attacker and grant temporary resistance.

Elemental damage passes through partial Armor before the matching resistance.

## Elite Monsters

An Elite has 1–4 Elite Affixes. These can change defense, movement, offense, healing, auras, or summoning. Affix count also raises level, health, and rewards.

## Full Documentation

- [Monster Levels](../../monsters/monster-levels.md)
- [Elements, Resistances & Status Effects](../../combat/elements-and-resistances.md)
- [Damage Calculation](../../combat/damage-pipeline.md)
- [Elite Monsters](../../monsters/elites.md)
- [Monster Drops](../../obtaining/monster-drops.md)
