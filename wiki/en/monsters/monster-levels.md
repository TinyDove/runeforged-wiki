# Monster Levels

A monster's final level combines area level, world progression, random bonus levels, and Elite modifiers. Level affects monster stats, equipment quality, Rune Stone and gem drops, and Infusion Value.

Use `/rf level` to see your current base level. A monster's nameplate can show a higher level because of random and Elite bonuses.

## How location affects level

Add five times the local difficulty to the horizontal distance, height or depth, and dimension bonuses. Round the sum down to get the area level.

- **Distance** — Every full 1,000 blocks horizontally from the Overworld spawn adds one level. The cap rises from 10 to 20 after the Ender Dragon is defeated.
- **Dimension** — The Nether and the End each add 10 levels.

In the Overworld, Depth contribution begins below `Y=50`. From Y=50 to Y=0, every full `10` blocks downward adds `1` level. Below Y=0, every further `5` blocks adds `1` level. Depth contribution is normally capped at `+15`. The Nether and End ignore Depth contribution.

Above Y=100, every full 20 blocks adds one level, up to 15. Defeating the Ender Dragon doubles the depth bonus and raises its cap to 30. The height bonus stays the same.

`/rf level` separates Local Difficulty, Distance, Depth, Height, Dimension, Time, boss progression, manual adjustment, and death level reduction.

## World Progression

| Rule | Default |
| --- | ---: |
| Days per +1 time level | 10 days |
| Time-level cap | 10 |
| Ender Dragon bonus | +10 |
| World base level cap | 50 before defeating the Ender Dragon, 100 afterward |
| Maximum random spawn bonus | 5 before defeating the Ender Dragon, 10 afterward |
| Extra experience per level | +2% |

Defeating the Wither does not raise the world cap. The random spawn bonus cannot take a monster past the next 25-level boundary. For example, a base level 22 monster can reach at most 24 through this bonus. Elite bonuses apply separately.

[Monster drops](../obtaining/monster-drops.md) use the world base level cap. Elite drops also have a separate cap of 100 by default. The lower cap applies.

## World-Level Management

Authorized players can lock or add world levels:

- `/rf level set <1–100>` locks the world base level and replaces area, time, and boss-progression calculation.
- `/rf level extra <1–100>` adds the specified amount to either the calculated or locked base level.
- `/rf level clear` clears both the base-level lock and the extra level.

[Command permissions](../reference/commands.md#world-level)

The extra level is persistent world data shared across dimensions. It also raises the current base-level cap by the same amount: if the ordinary cap is 100 and the extra level is `+25`, the effective cap is 125. When a lock and extra level coexist, the final base level is the locked level plus the extra level.

Setting or clearing the extra level does not recalculate monsters whose levels have already been generated and saved. The new value applies when a monster is first assigned a level afterward.

`/rf level` lists the lock and extra level separately. Per-mob random and Elite bonus levels are still added after the base level.

## Stat Scaling

| Stat | Per-level scaling |
| --- | ---: |
| Max Health | +5% |
| Attack Damage | +2% |
| Armor | Hostile monsters +0.1, through level 100 |

At levels 25, 50, 75, and 100, each reached step also grants +25% base Max Health, +1 Attack Damage, +2 Armor, and +2 Armor Toughness. Both health components use the monster's base Max Health.

Ordinary monsters begin with 10% Frost, Lightning, and Holy Resistance and gain another 5% at each 25-level step. Fire Resistance does not scale with level. Species-specific values are listed under [Elements, Resistances & Status Effects](../combat/elements-and-resistances.md).

## Temporary Death Level Reduction

If you die within 10 seconds of taking damage from a monster, monsters spawning near you temporarily start 2 levels lower. If you trigger the penalty again while 1–2 levels of reduction remain, the total reduction becomes 5. If more than 2 levels remain, it becomes 10. Deaths do not trigger this penalty while the world base level is locked.

You recover one level every half game day. Use `/rf level restore` to clear your penalty immediately. World progress and other players' penalties are unaffected.
