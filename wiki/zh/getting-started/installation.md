# 安装与兼容性

## 支持环境

在 [Modrinth 版本列表](https://modrinth.com/mod/runeforged/versions)中按 Minecraft 版本选择对应的 Runeforged 文件。安装 Fabric Loader 后，将模组和匹配该版本的 Fabric API 放进实例的 `mods/` 文件夹。

下表中的 Fabric Loader 是最低可用版本，不要求使用当前最新版。Fabric API 只需选择与 Minecraft 版本完全对应的可用版本。

| Minecraft | Fabric Loader 最低版本 | Java 最低版本 |
| --- | --- | --- |
| 1.21.11 | 0.17.3 | 21 |
| 26.1、26.1.1、26.1.2 | 0.18.4 | 25 |
| 26.2 | 0.18.4 | 25 |
| 26.3 | 0.19.3 | 25 |
| 26.4、26.4.1 | 0.20.0 | 25 |

!!! warning "世界版本"
    不支持把已经由 Minecraft 26.x 打开或保存的世界直接降级到 1.21.11。切换 Minecraft 版本前请备份世界，并使用独立实例。

JEI 和 Mod Menu 是可选兼容模组。JEI 可用于查看配方；符文石能否作用于某件装备，取决于装备品质、词条数量和特殊状态。

## 客户端与服务器

Runeforged 的环境声明为客户端和服务端均需要。多人游戏中应确保服务端与所有玩家使用相同 Minecraft 专用构建的 Runeforged；默认配置由服务端规则决定。

## 调整显示和游戏规则

安装 Mod Menu 后，在模组列表中选中 Runeforged，打开设置。进入“个人显示”可以调整伤害数字、怪物名条和精英首领条。保存后只影响自己的画面。

查看[配置指南](../reference/configuration-guide.md)了解菜单、指令与文件位置。选项变灰时可查[常见问题](faq.md)。
