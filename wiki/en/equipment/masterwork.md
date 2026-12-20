# Masterwork

Masterwork selects main affixes on an item and raises their effective values according to the item's Masterwork Quality. It does not add affixes or change their Tiers.

## Effect and Display

For Masterwork Quality `Q`, a masterworked affix uses:

```text
Effective value = original affix value × (1 + Q / 100)
```

At `20.0` Masterwork Quality, for example, each masterworked affix is `20%` stronger. One item can have at most `2` masterworked affixes. An [Exceptional Weapon](exceptional-weapons.md) that doubles Masterwork bonuses gains `40%` at the same quality.

- A masterworked affix displays `Tier+`, such as `T1+`.
- The tooltip displays Masterwork Quality to one decimal place.
- Damage, mitigation, Health, and Durability affixes use the same multiplier.

- Legendary, Infusion, Sealed, fixed Rune, and Curse Affixes cannot be masterworked.

## Eligible Equipment

Celestial Shaping Stones and Celestial Reinforcement Stones work on non-Cursed equipment with at least one main affix, including Magic, Rare, Legendary, and Mythic equipment.

They cannot be applied directly to Cursed equipment. A masterworked item may be Alienated afterward; Alienation preserves Masterwork and can push its quality beyond the normal limit.

## Celestial Shaping Stone

The Celestial Shaping Stone selects masterworked affixes:

- With none selected, it randomly selects up to `2` existing main affixes.
- With `1` selected, it randomly selects `1` other main affix.
- With `2` selected and other main affixes available, it deselects `1` at random and selects `1` unselected affix.
- It cannot be used when every main affix on the item is already selected.

Creating the first masterworked affix sets Masterwork Quality to `1.0`.

## Celestial Reinforcement Stone

A Celestial Reinforcement Stone adds 1.0–4.0 Masterwork Quality in steps of 0.1. You cannot use another once quality reaches 25.0.

- **Starting with this stone** — One random main affix becomes masterworked. Including the initial 1.0 point, quality reaches 2.0–5.0.
- **Existing Masterwork Quality** — If the item has lost all masterworked affixes, the stone selects one again at random.

## How Other Rune Stones Affect Masterwork

- **Edict Stones and Celestial Edict Stones** reroll only the values of affixes that have not been masterworked.
- **Stripping Stone and Celestial Stripping Stone:** can remove a masterworked affix. Its Masterwork selection is then removed.
- **Penance Stone and Celestial Penance Stone:** replacing a masterworked affix with a different affix removes its selection; it does not transfer automatically. A replacement with the same affix name can retain the selection.
- **Reforging Stones** clear Masterwork selections and keep accumulated Masterwork Quality.
- **Celestial Shaping Stone:** can later use that preserved quality when selecting affixes again.

Accumulated Masterwork Quality is preserved. It provides no stat bonus while no affix is selected and becomes effective again after new affixes are selected.

## Alienation

- Tier changes, within-Tier value rerolls, and highest-Tier distortion skip masterworked affixes.
- Replacing a masterworked affix transfers its Masterwork bonus to the new affix.
- If at least one affix is masterworked, Alienation can raise Masterwork Quality above the normal limit. See [Alien Gem](alien-orb.md).
