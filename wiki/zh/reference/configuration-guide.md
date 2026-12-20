# 配置指南

| 想做什么 | 去哪里改 |
| --- | --- |
| 只看自己的伤害、隐藏名条 | 打开 [个人显示](#display) |
| 改单人世界的难度、掉率或升级速度 | 在 Mod Menu 中改[房主设置](#host)，或使用[指令](#commands) |
| 修改多人服务器的全局规则 | 在服务器上用[配置指令](#commands)或[编辑配置文件](#files) |
| 只改下界、指定商人报价、禁用某个战技或精英词条 | 查看[服主自定义规则](server-customization.md) |

## 只改自己的画面 {#display}

安装 Mod Menu 后，打开模组列表，选择 **Runeforged → 配置 → 个人显示**。开启“仅显示自己造成的伤害”，点击“完成”。现在只会显示自己造成的伤害，包括箭矢和战技。

名条太挤时，可以缩短“怪物名条显示距离”，或把“精英名条词条详略”切到“仅数量”。点击“重置”会恢复当前页的默认值，点击“完成”保存。

加入他人的服务器后，只有“个人显示”能在本地修改。服务器关闭的显示项目会变灰。自己的偏好保存在客户端的 `config/runeforged-client.json` 中。

## 房主如何改规则？ {#host}

单人游戏和局域网房主可以在同一配置界面切换到其他页签。**同一游戏实例里的所有单人世界共用这套设置**，局域网访客也遵循房主的规则。

- **嫌随机精英太多**　在“怪物与精英”降低“随机精英基础概率”，页面会预览 50 级怪物的概率。要完全关闭随机精英，直接关掉“随机精英”。只把基础概率设成 0，仍有等级等加成。必定精英不受这个开关影响。
- **想让世界升级慢一点**　在“世界进度”把“每升一级所需天数”从 10 改为 20。点“完成”后重启游戏。天数带来的等级上限不变。

## 用指令修改并核对 {#commands}

单人房主可以使用全部配置指令。服务器上，查询、检查和重载需要 GameMaster 权限，写入设置需要 Admin 权限。没有安装 Mod Menu 也可以用指令。

**把怪物掉落符文石与宝石的概率调为两倍**　逐条输入下列指令，先查看原值，再改为 2 并核对。

```text
/rf config get loot.monster_currency.chance_multiplier
/rf config set loot.monster_currency.chance_multiplier 2
/rf config get loot.monster_currency.chance_multiplier
```

默认倍率为 1。设为 2 时，原本 0.1% 的掉率变为 0.2%。精英专属奖励另有设置。恢复默认值用 `/rf config set loot.monster_currency.chance_multiplier 1`。

**关闭宝箱额外武器**

```text
/rf config get loot.chests.extra_weapon_rewards_enabled
/rf config set loot.chests.extra_weapon_rewards_enabled false
/rf config get loot.chests.extra_weapon_rewards_enabled
```

设为 `false` 后，宝箱不再额外生成武器或护甲。把最后一个参数改成 `true` 再执行 `set` 即可重新开启。**用菜单或 `set` 修改后已经保存，无需再执行 `reload`。**

- `/rf config get <选项>` 查看当前值。如果修改要等重启，结果会同时显示当前值和重启后的值。
- `/rf config explain` 在想检查的维度执行。它会列出当地覆盖的开关、战技限制、交易状态、精英词条限制和符文宝石等物品的获取途径。显示的权重或基础倍率还会受实际掉落条件影响。

## 修改配置文件后怎么办？ {#files}

首次启动安装了模组的游戏或服务器后，在对应实例的 `config` 文件夹里找文件。专用服务器要改服务器上的文件。编辑前先复制一份原文件。

| 文件 | 用途 | 何时生效 |
| --- | --- | --- |
| `runeforged-general.json` | 全局开关、掉率、经验、世界进度和战斗规则 | 大部分可重载，例外见下文 |
| `runeforged-customization.json` | [维度、交易、怪物装备、精英词条、战技和分来源奖励](server-customization.md) | 可重载 |
| `runeforged-monsters.json` | 区域等级、怪物成长、掉落表和宝箱奖励 | 重启 |
| `runeforged-affixes.json` | 装备可获得的词条和各阶数值 | 重启 |
| `runeforged-compat.json` | 其他模组的兼容设置 | 重启 |

1. 用文本编辑器修改并保存文件。例如在总配置里搜 `"extra_weapon_rewards_enabled"`，将它的值改为 `false`。点号表示从外到内的层级，`loot.chests.extra_weapon_rewards_enabled` 对应 `loot` 下的 `chests` 中的这一项。
2. 执行 `/rf config check`。此步骤只检查文件。若报错，请按提示找到对应文件，修正后再检查。数组里的 `[0]` 表示第一项。
3. 检查通过后执行 `/rf config reload`。如果提示需要重启，本次重载中的所有修改都会等待重启。单人游戏完整退出后重新启动，专用服务器重启服务端。
4. 用 `get` 或在目标维度用 `explain` 核对。怪物生成规则要看新生成的怪物，交易规则要看新报价。需要回退时，放回之前备份的文件，再按相同步骤检查并应用。

总配置中需要重启的是世界进度 `monster_progression.world_progression`、死亡降级参数 `monster_progression.death_level_down`、基础钓鱼权重 `loot.fishing.weights` 和怪物伤害分段 `combat.monster_damage_soft_cap.segments`。单独开关死亡降级可以直接生效。

## 菜单与指令对照表 {#options}

在 `/rf config get` 或 `/rf config set` 后输入空格，按 Tab 可以补全下列选项名。开关填 `true` 或 `false`。百分比填数字，例如 `2` 表示 2%。倍率填 `1` 保持原值，`0.5` 减半。各项对游戏的影响见[默认配置参考](default-config.md)。

### 玩法规则

欢迎消息可填 `first_join_once`（每名玩家在每个世界首次加入）、`every_join`（每次加入）或 `disabled`（关闭）。允许显示的开关决定玩家能否打开对应的个人显示。

| 菜单名称 | 指令中的选项名 | 默认值 |
| --- | --- | ---: |
| 怪物等级 | `monster_progression.levels_enabled` | `true` |
| 死亡降级 | `monster_progression.death_level_down_enabled` | `true` |
| 武器战技 | `combat.weapon_skills_enabled` | `true` |
| 灌注系统 | `combat.infusion_enabled` | `true` |
| 欢迎消息 | `display.welcome_message_mode` | `first_join_once` |
| 允许伤害数字 | `display.damage_popups_enabled` | `true` |
| 允许普通怪名条 | `display.normal_monster_nameplates_enabled` | `true` |
| 允许精英怪名条 | `display.elite_monster_nameplates_enabled` | `true` |
| 允许精英首领条 | `display.elite_boss_bars_enabled` | `true` |

### 怪物与精英

生成规则影响之后生成的怪物。区块限制默认关闭，打开后才使用下表中的名额。

| 菜单名称 | 指令中的选项名 | 默认值 |
| --- | --- | ---: |
| 随机精英 | `elite.random_elites_enabled` | `true` |
| 随机精英基础概率 (%) | `elite.base_spawn_chance_percent` | `1` |
| 每级额外概率 (%) | `elite.spawn_chance_per_level_percent` | `0.02` |
| 限制区块随机精英数量 | `elite.random_elite_chunk_cap_enabled` | `false` |
| 每区块基础上限 | `elite.max_random_elites_per_chunk` | `1` |
| 常驻精英额外名额上限 | `elite.max_extra_persistent_elites_per_chunk` | `1` |
| 怪物武器 | `monster_equipment.weapon_upgrades_enabled` | `true` |
| 怪物护甲 | `monster_equipment.armor_upgrades_enabled` | `true` |

### 掉落与经济 {#loot}

#### 经验与原版战利品

| 用途 | 指令中的选项名 | 默认值 |
| --- | --- | ---: |
| 每级经验增幅 (%) | `monster_progression.experience_bonus_per_monster_level_percent` | `2` |
| 精英经验倍率 (×) | `elite.experience_multiplier` | `5` |
| 每只精英额外掉落几份原版战利品 | `elite.extra_base_loot_rolls` | `4` |

#### 怪物掉落的符文石与宝石

| 用途 | 指令中的选项名 | 默认值 |
| --- | --- | ---: |
| 怪物是否掉落符文石与宝石 | `loot.monster_currency.enabled` | `true` |
| 符文石与宝石的掉率倍率 | `loot.monster_currency.chance_multiplier` | `1` |
| 每条精英词条对应的符文石与宝石掉落判定次数 | `elite.currency_rolls_per_affix` | `5` |

#### 精英专属奖励

| 用途 | 指令中的选项名 | 默认值 |
| --- | --- | ---: |
| 精英额外掉落 | `loot.elite_bonus.enabled` | `true` |
| 精英专属奖励概率 (×) | `loot.elite_bonus.chance_multiplier` | `1` |
| 精英专属奖励数量 (×) | `loot.elite_bonus.count_multiplier` | `1` |

#### 宝箱与钓鱼

| 用途 | 指令中的选项名 | 默认值 |
| --- | --- | ---: |
| 宝箱奖励 | `loot.chests.enabled` | `true` |
| 宝箱追加概率 (×) | `loot.chests.extra_roll_chance_multiplier` | `1` |
| 宝箱奖励数量 (×) | `loot.chests.reward_count_multiplier` | `1` |
| 宝箱额外武器 | `loot.chests.extra_weapon_rewards_enabled` | `true` |
| 宝箱超稀有奖励 | `loot.chests.ultra_rare_rewards_enabled` | `true` |
| 钓鱼奖励 | `loot.fishing.enabled` | `true` |
| 钓鱼替换概率 (×) | `loot.fishing.replacement_chance_multiplier` | `1` |

#### 符文宝石、圣化宝石、命运预兆和天界之镜

填 `0` 关闭对应来源，填正数单独指定。钓鱼和两项宝箱设置填 `-1` 时，取升华石对应数值的一半。详见[各来源的默认设置](default-config.md#advanced-currency)。

| 用途 | 指令中的选项名 | 默认值 |
| --- | --- | ---: |
| 怪物常规掉落（相对升华石的倍率） | `loot.advanced_currency.monster_multiplier` | `0.5` |
| 精英额外掉落（相对精英额外升华石的倍率） | `loot.advanced_currency.elite_multiplier` | `0.5` |
| 钓鱼奖励权重 | `loot.advanced_currency.fishing_weight` | `-1` |
| T1 宝箱追加概率 (%) | `loot.advanced_currency.t1_extra_chance_percent` | `-1` |
| T1 宝箱超稀有奖励组内权重 | `loot.advanced_currency.t1_rare_weight` | `-1` |

权重只影响同组物品的相对概率。调高超稀有奖励中的权重，不会让宝箱更容易开出超稀有奖励。

T1 宝箱的追加奖励和超稀有奖励都可能开出这四类物品。想完全关闭，需要把追加概率和超稀有组内权重都设为 0。服务器为某档宝箱另设的奖励优先于对应的自动设置。

### 世界进度

本页签的数值都需要重启。填整数，每升一级所需天数、全局上限、死亡降级时间与每半天恢复等级至少为 1。天数加成上限填 0 可取消随天数增加的等级。

| 菜单名称 | 指令中的选项名 | 默认值 |
| --- | --- | ---: |
| 每升一级所需天数 | `monster_progression.world_progression.days_per_level` | `10` |
| 天数提供的等级上限 | `monster_progression.world_progression.day_level_cap` | `10` |
| 全局基础等级上限 | `monster_progression.world_progression.global_level_cap` | `100` |
| 屠龙后等级加成 | `monster_progression.world_progression.dragon_killed_level_bonus` | `10` |
| 死亡降级判定时间（秒） | `monster_progression.death_level_down.trigger_window_seconds` | `10` |
| 每半天恢复等级 | `monster_progression.death_level_down.recovery_levels_per_half_day` | `1` |
