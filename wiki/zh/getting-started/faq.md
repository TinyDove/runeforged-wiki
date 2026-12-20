# 常见问题

## 支持哪些 Minecraft 版本？

Runeforged 0.2.5 支持 Minecraft 1.21.11、26.1 至 26.1.2、26.2、26.3、26.4 和 26.4.1。下载时应选择文件名与 Minecraft 版本完全对应的 Runeforged JAR 和 Fabric API。

## Fabric Loader 和 Fabric API 必须使用最新版吗？

不需要。只需达到[安装表](installation.md)中的最低 Fabric Loader 版本，并使用与 Minecraft 版本匹配的 Fabric API。

## 客户端和服务器都需要安装吗？

需要。多人游戏中，服务端与所有玩家应安装相同 Minecraft 专用构建的 Runeforged，并使用相互兼容的 Minecraft、Fabric Loader 和 Fabric API。

## 可以把 26.x 世界直接降级到 1.21.11 吗？

不支持。不同 Minecraft 版本应使用独立实例；切换版本前请备份世界，不要用 1.21.11 直接打开已经由 26.x 保存的世界。

## 怎么只看自己打出的伤害？

安装 Mod Menu 后，打开 Runeforged 设置，在“个人显示”里勾选“仅显示自己造成的伤害”。自己的箭矢、战技、燃烧和冰冻伤害也会显示。

## 怪物头顶的文字挡住视线怎么办？

在“个人显示”里缩短名条显示距离或停留时间。精英名条可以只显示词条数量，或只保留等级和名称。关闭精英首领条后，末影龙和凋灵仍有原版血条。

## 联机时为什么有些选项是灰色的？

服务器决定哪些显示可以开启。在规则同步完成前或服务器禁用某项显示时，这一项暂时不可用。个人偏好会保留。

## 为什么 Wiki 数值与服务器不同？

Wiki 列的是[默认设置](../reference/default-config.md)。服务器可以调整世界进度、精英、掉落和词条数值。加入服务器后可在设置里查看已同步的规则。

## 怎么修改配置，改完为什么没有生效？

个人显示、房主菜单和指令用法见[配置指南](../reference/configuration-guide.md)。手动修改文件后，先运行 `/rf config check`，再按[文件生效方式](../reference/configuration-guide.md#files)执行 `/rf config reload` 或重启。管理员可以在目标维度执行 `/rf config explain`，确认有没有[单独设置维度规则](../reference/server-customization.md#dimensions)。
