---
slug: Win11_reverts_to_the_classic_right-click_menu
title: Win11恢复经典右键菜单
authors: 半个水果
tags: [Windows, 注册表, 教程]
description: Win11恢复经典右键菜单
hide_table_of_contents: false
date: 2025-11-09T01:43
last_update:
  date: 2026-11-18T15:27
unlisted: false
---

**此操作会重启资源管理器，注意保存工作！**

{/* truncate */}

按 <kbd>Win</kbd>+<kbd>r</kbd> 打开运行，输入 `cmd`

按顺序执行：

```batch
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve
```

```batch
reg add "HKCU\Software\Classes\CLSID\{51668040-5e31-4023-bbe3-149163bd80f1}\InprocServer32" /f /ve
```

```batch
taskkill /f /im explorer.exe & start explorer.exe
```

恢复新右键菜单：

```batch
reg delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}" /f
```

```batch
reg delete "HKCU\Software\Classes\CLSID\{51668040-5e31-4023-bbe3-149163bd80f1} /f
```

```batch
taskkill /f /im explorer.exe & start explorer.exe
```

如果想尝试一些新的右键菜单样式，可以尝试下面的软件：

[Breeze Shell](https://github.com/std-microblock/breeze-shell)

[Nilesoft Shell](https://nilesoft.org)

:::info[更新]

早期只有一条注册表，在 2026 年 10 月更新后无法恢复到旧版右键菜单，本次更新补充了有效方法。

来源：[How to Revert to Windows 11’s Old Right-Click Menu (November 2026 Fix)](https://offtheclocklabs.com/blog/windows-11-old-right-click-menu/)

:::