# 服主自定义规则

想改全服掉率或经验倍率，直接用[配置指南](configuration-guide.md#options)里的菜单或指令。需要给某个维度、某类武器或某种奖励单独定规则时，再编辑 `config/runeforged-customization.json`。单人房主也能使用这份文件。

[分维度设置](#dimensions) · [商人交易](#trades) · [怪物装备](#equipment) · [精英词条](#affixes) · [战技](#skills) · [钓鱼与宝箱奖励](#pools) · [指定宝箱](#chests)

## 让修改生效 {#apply}

1. 在游戏实例或服务器的 `config` 文件夹里备份原文件。首次启动后，文件中已有默认设置。
2. 在 `runeforged-customization.json` 中找到对应字段，修改原值或补上缺少的项目。同名字段只写一次。最后的 [T2 宝箱示例](#chests)需要改另一份文件，改完重启。
3. 保存后执行 `/rf config check`，通过后执行 `/rf config reload`。如果其他文件同时有[需要重启的更改](configuration-guide.md#files)，本次修改要等到重启。
4. 进入目标维度执行 `/rf config explain`，查看哪些开关覆盖了全局设置、哪些战技已关闭，以及交易和掉落来源的实际设置。

!!! warning "保留其他自定义内容"
    在 `runeforged-customization.json` 中，省略的项目按默认规则处理。写入一个列表会替换原来的整个列表。只改一笔交易时，请在现有列表中找到对应的一行修改。把整个文件改为 `{}` 会清除本文件的所有自定义设置。

## 只在下界关闭随机精英 {#dimensions}

`runeforged-customization.json` · 修改或添加 `dimensions.minecraft:the_nether` 下的 `random_elites` · [检查并重载](#apply)

```json
{
  "dimensions": {
    "minecraft:the_nether": {
      "random_elites": false
    }
  }
}
```

检查时在下界执行 `/rf config explain`，应能看到 `minecraft:the_nether` 的 `random_elites` 为 `false`。主世界和末地仍使用全局规则。已生成的精英保留，必定精英仍可出现。

主世界用 `minecraft:overworld`，下界用 `minecraft:the_nether`，末地用 `minecraft:the_end`。同一维度可以同时设置下列开关。填 `true` 或 `false` 会覆盖对应的全局开关，删除该项即可恢复跟随全局。掉率、适用生物等其他条件仍然有效。

| 想控制的内容 | 维度内的字段 |
| --- | --- |
| 随机精英 | `random_elites` |
| 怪物武器、护甲强化 | `monster_weapons`、`monster_armor` |
| 怪物掉落的符文石与宝石、精英额外奖励 | `monster_currency`、`elite_bonus` |
| 宝箱、钓鱼奖励 | `chests`、`fishing` |
| 村民、流浪商人的模组交易 | `villager_trades`、`wandering_trades` |

## 调整村民和流浪商人 {#trades}

只想关闭流浪商人的模组交易，在 `trades` 里把 `wandering_enabled` 设为 `false`。这会保留村民的[默认报价](../obtaining/chests-and-trades.md)。

`runeforged-customization.json` · 修改 `trades` 下的开关 · [检查并重载](#apply)

```json
{
  "trades": {
    "wandering_enabled": false
  }
}
```

`villagers_enabled` 控制村民，`equipment_enabled` 控制新增装备报价的替换和品质。已有报价和待鉴定的装备标记会保留。想验证修改，请查看新生成的报价。

**只改价格**　例如把 1 级武器匠的塑形石从 2 颗绿宝石改为 3 颗。在现有 `trades.villagers` 中找到 `weaponsmith_1`，在它的 `pool.entries` 里找到 `"item": "shaping_stone"`，只把那一项的 `price` 改为 `3`。这样能保留强化石、重铸石及其他职业的报价。

**只保留一笔新增的村民交易**　下面的示例会替换所有额外的村民交易。1 级武器匠有 50% 概率以 3 颗绿宝石出售 1 颗塑形石。流浪商人的报价不受影响。

`runeforged-customization.json` · 替换整个 `trades.villagers` 列表 · [检查并重载](#apply)

```json
{
  "trades": {
    "villagers": [
      {
        "id": "weaponsmith_1",
        "profession": "minecraft:weaponsmith",
        "level": 1,
        "pool": {
          "chance_percent": 50,
          "entries": [
            {
              "item": "shaping_stone",
              "price": 3,
              "count": 1,
              "max_uses": 12,
              "xp": 1
            }
          ]
        }
      }
    ]
  }
}
```

| 项目 | 填法 |
| --- | --- |
| `id` | 交易组的唯一名称，1–64 个小写字母、数字或下划线。改名可能让同一村民再次获得报价 |
| `profession`、`level` | 职业完整 ID 和对应等级，等级填 1–5 |
| `chance_percent` | 这组报价的出现概率，填 0–100，默认 100 |
| `entries` | 每组最多提供一种物品。`weight` 越高越容易选中，默认 1，至少一项大于 0。商人已经出售该物品时跳过 |
| `item`、`price`、`count` | 填写物品的短 ID，如 `shaping_stone`。绿宝石价格和出售数量均为 1–64，数量默认 1 |
| `max_uses`、`xp` | 补货前可交易次数为正整数，默认 1。村民获得的经验为非负整数，默认 0 |

流浪商人用 `trades.wandering`，列表中每一项直接填写上例 `pool` 内的内容。空列表 `[]` 会清空对应的额外交易。

商人装备的诅咒概率由 `trades.cursed_chance_percent` 指定，默认 20%。剩下的装备按 `magic_weight`、`rare_weight`、`legendary_weight` 分配魔法、稀有和传说品质，默认权重为 50、27、3。至少保留一个正权重。

## 保留怪物装备品质，关闭常规词条 {#equipment}

`runeforged-customization.json` · 修改 `equipment` 下的两个开关 · [检查并重载](#apply)

```json
{
  "equipment": {
    "weapon_affixes": false,
    "armor_affixes": false
  }
}
```

这些设置影响之后生成的怪物装备。宝箱、商人和钓鱼的装备各用自己的规则。`equipment` 下的开关默认都为 `true`。常规词条依赖品质，卓越效果、符文武器和特殊词条有独立开关。

| 想控制的内容 | `equipment` 下的字段 |
| --- | --- |
| 替换武器 | `weapon_replacement` |
| 武器品质 | `weapon_quality` |
| 武器常规词条 | `weapon_affixes` |
| 武器变体 | `weapon_variants` |
| 卓越武器 | `exceptional_weapons` |
| 符文诅咒武器 | `rune_weapons` |
| 充能宝石改造 | `infused_gems` |
| 质变 | `transmutation` |
| 特殊词条 | `special_affixes` |
| 非精英护甲成长 | `armor_scaling` |
| 护甲品质 | `armor_quality` |
| 护甲常规词条 | `armor_affixes` |
| 为缺少武器的精英补充武器 | `elite_fallback_weapons` |
| 为缺少护甲的精英补充护甲 | `elite_fallback_armor` |
| 空手怪物额外掉落 | `unarmed_drops` |

## 禁用狂暴，只让骷髅获得急速 {#affixes}

`runeforged-customization.json` · 将 `berserk` 加入 `disabled_affixes` 列表，替换 `affix_allowlist` 下的 `haste` 名单 · [检查并重载](#apply)

```json
{
  "disabled_affixes": ["berserk"],
  "affix_allowlist": {
    "haste": ["minecraft:skeleton"]
  }
}
```

`disabled_affixes` 中的词条对所有生物禁用。`affix_allowlist` 用完整生物 ID 限制哪些生物有机会获得某条词条，空列表表示谁都不能获得。两处同时设置时，禁用优先。数据包排除和原有适用条件仍生效。如果没有可用词条，怪物无法成为精英。

已生成的精英保留现有词条。巨人单独生成，不能写进下面的[精英词条](../monsters/elites.md#elite-affixes)限制列表。

| 精英词条 | ID | 精英词条 | ID |
| --- | --- | --- | --- |
| 物理抗性 | `heavy` | 重甲 | `heavy_armor` |
| 火焰抗性 | `molten` | 冰霜抗性 | `crystallized` |
| 闪电抗性 | `insulated` | 神圣抗性 | `corrupted` |
| 元素抗性 | `elemental_resistance` | 复苏 | `revival` |
| 吸血 | `leech` | 急速 | `haste` |
| 狂暴 | `berserk` | 粉碎 | `shatter` |
| 闪电脉冲 | `conductive` | 火焰脉冲 | `burning` |
| 迟缓光环 | `slowing` | 禁疗光环 | `tyrant` |
| 指挥光环 | `domination` | 召唤光环 | `vanguard` |
| 伤害转移 | `cluster` | — | — |

## 只关掉匕首战技 {#skills}

`runeforged-customization.json` · 修改 `weapon_skills` 下的 `dagger` · [检查并重载](#apply)

```json
{
  "weapon_skills": { "dagger": false }
}
```

可填匕首 `dagger`、刺剑 `rapier`、镰刀 `scythe`、剑 `sword`、斧 `axe`、巨剑 `greatsword` 和矛 `spear`。变体借用其他战技时，仍按手上武器的类别控制。原版矛的操作保留。如果全局“武器战技”关闭，单独开启某类武器也不会生效。

## 调整钓鱼、宝箱与怪物掉落的物品 {#pools}

下例让钓鱼不再获得充能宝石和天界之镜，宝箱不再开出自然符文宝石。其他来源不变。

`runeforged-customization.json` · 修改 `infused_gem_weight` 和 `source_pools` 中对应的权重 · [检查并重载](#apply)

```json
{
  "infused_gem_weight": 0,
  "source_pools": {
    "fishing": { "celestial_mirror": 0 },
    "chest": {
      "rune_weights": { "rune_gem_nature": 0 }
    }
  }
}
```

- **充能宝石**　`infused_gem_weight` 只管钓鱼。默认 `-1` 跟随注灵宝石的钓鱼权重，`0` 关闭充能宝石，正数单独指定。注灵宝石本身不受影响。
- **调整获得奖励的概率**　在[掉落与经济](configuration-guide.md#loot)中把 `loot.advanced_currency.fishing_weight` 设为 `0`，就不能再钓到符文宝石、圣化宝石、命运预兆和天界之镜。
- **指定各个来源能获得的物品**　在 `source_pools` 里改。`monster` 是怪物常规掉落，包含精英的常规掉落。`elite` 只管精英额外奖励。`chest` 管各档宝箱，`fishing` 管钓鱼。

这四类物品的默认权重为符文宝石 `rune_gems` 75、圣化宝石 `sanctification_gem` 14、命运预兆 `omen_of_fate` 10、天界之镜 `celestial_mirror` 1。想同时修改所有来源，在 `runeforged-general.json` 中编辑 `loot.advanced_currency.pool`。单独来源中省略的字段沿用这张共用表。

`rune_weights` 决定拿到符文宝石时是哪一种，每种默认权重 1。权重填非负整数，同一组至少保留一项正权重。若把基石调到 3，其余七种各为 1，得到符文宝石时有 30% 的机会拿到基石。

| 符文宝石 | ID | 符文宝石 | ID |
| --- | --- | --- | --- |
| 基石符文宝石 | `rune_gem_foundation` | 军武符文宝石 | `rune_gem_military` |
| 熔火符文宝石 | `rune_gem_molten` | 涤罪符文宝石 | `rune_gem_purification` |
| 共鸣符文宝石 | `rune_gem_resonance` | 嗜血符文宝石 | `rune_gem_bloodthirst` |
| 远古符文宝石 | `rune_gem_ancient` | 自然符文宝石 | `rune_gem_nature` |

## 让 T2 宝箱也能开出符文宝石、圣化宝石、命运预兆和天界之镜 {#chests}

在 **`config/runeforged-monsters.json`** 的 `chest_tier_rewards` 中找到 `"tier_id": "t2"`，在原有的 `extra_rolls` 列表末尾追加下面的对象，用逗号与前一项隔开。保存并检查后**重启游戏或服务器**。默认倍率下，每个适用的 T2 宝箱有 2% 的机会额外开出上述物品中的 1–2 件。

```json
{
  "chance_percent": 2,
  "entry": {
    "item_id": "runeforged:advanced_currency_pool",
    "min_count": 1,
    "max_count": 2,
    "weight": 1
  }
}
```

若为 T1 宝箱添加同一组奖励，手动填写的条目会覆盖对应的自动设置。追加奖励和超稀有奖励分别设置。
