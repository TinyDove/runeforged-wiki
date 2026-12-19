# 常见问题

## 支持哪些 Minecraft 版本？

Minecraft 26.3 和 26.4 快照 3、4 使用 Runeforged 0.2.4。1.21.11、26.1 至 26.1.2、26.2 和 26.4 快照 1、2 使用 0.2.3。请按[安装表](installation.md)选择下载包。26.4 的快照包没有标注支持 26.4 或 26.4.1 正式版。

## Fabric Loader 和 Fabric API 必须使用最新版吗？

不需要。Minecraft 1.21.11 的最低 Fabric Loader 是 0.17.3；26.1 与 26.2 的最低版本是 0.18.4；26.3 与 26.4 的最低版本是 0.19.3。Fabric API 只需使用与 Minecraft 版本对应的兼容包。

## 客户端和服务器都需要安装吗？

需要。多人游戏中，服务端与所有玩家应安装相同 Minecraft 专用构建的 Runeforged，并使用相互兼容的 Minecraft、Fabric Loader 和 Fabric API。

## 可以把 26.x 世界直接降级到 1.21.11 吗？

不支持。不同 Minecraft 版本应使用独立实例；切换版本前请备份世界，不要用 1.21.11 直接打开已经由 26.x 保存的世界。

## 为什么 Wiki 数值与服务器不同？

Wiki 展示默认配置。服务器或整合包可以修改 `runeforged-general.json`、`runeforged-affixes.json`、`runeforged-monsters.json` 和 `runeforged-compat.json`。
