# 安装与兼容性

## 支持环境

按 Minecraft 版本选择下表中的 Modrinth 下载链接。安装对应版本的 Fabric Loader，再将 Runeforged 和匹配该 Minecraft 版本的 Fabric API 放入实例的 `mods/` 文件夹。

| Minecraft | Runeforged 下载 | Fabric Loader 最低版本 | Java |
| --- | --- | --- | --- |
| 26.3 | [0.2.4](https://modrinth.com/mod/runeforged/version/r4nr7lFy) | 0.19.3 | 25 或更高 |
| 26.4 快照 3、4 | [0.2.4](https://modrinth.com/mod/runeforged/version/UMH2Wd3c) | 0.19.3 | 25 或更高 |
| 26.4 快照 1、2 | [0.2.3](https://modrinth.com/mod/runeforged/version/sIJTQbym) | 0.19.3 | 25 或更高 |
| 26.2 | [0.2.3](https://modrinth.com/mod/runeforged/version/dOI0y6qq) | 0.18.4 | 25 或更高 |
| 26.1、26.1.1、26.1.2 | [0.2.3](https://modrinth.com/mod/runeforged/version/5jNA0y1G) | 0.18.4 | 25 或更高 |
| 1.21.11 | [0.2.3](https://modrinth.com/mod/runeforged/version/aXBsDEPu) | 0.17.3 | 21 或更高 |

!!! note "26.4 快照与正式版"
    文件名中的 `26.4` 表示版本系列。上表中的两个 26.4 包仅列出对应快照。使用 26.4 或 26.4.1 正式版时，请先在 [Modrinth 版本列表](https://modrinth.com/mod/runeforged/versions)确认有对应的正式版构建。

!!! warning "世界版本"
    不支持把已经由 Minecraft 26.x 打开或保存的世界直接降级到 1.21.11。切换 Minecraft 版本前请备份世界，并使用独立实例。

Mod Menu 和 JEI 均为可选模组。26.4 快照包未启用 JEI 集成。其他版本可通过 JEI 查看配方，符文石能否作用于某件装备取决于装备品质、词条数量和特殊状态。

## 客户端与服务器

Runeforged 的环境声明为客户端和服务端均需要。多人游戏中应确保服务端与所有玩家使用相同 Minecraft 专用构建的 Runeforged；默认配置由服务端规则决定。

## 配置文件

首次运行后会在实例的 `config/` 下生成：

- `runeforged-general.json`
- `runeforged-affixes.json`
- `runeforged-monsters.json`
- `runeforged-compat.json`

服务器数值与 Wiki 不一致时，先检查这些文件。
