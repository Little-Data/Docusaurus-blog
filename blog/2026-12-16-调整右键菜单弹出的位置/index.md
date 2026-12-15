---
slug: Adjust_the_position_where_the_right-click_menu_pops_up
title: 调整右键菜单弹出的位置
authors: 半个水果
tags: [注册表,Windows,教程]
description: 调整右键菜单弹出的位置，一般情况下是向右弹出的。
hide_table_of_contents: false
date: 2026-12-16T00:23
last_update:
  date: 2026-12-16T00:23
unlisted: false
hide_comment: false
---

调整右键菜单弹出的位置，一般情况下是向右弹出的。

{/* truncate */}

是否遇到下面的情况：

![01](01.jpg)

有时会莫名奇妙右键菜单出现在左边，用起来不习惯。

现在教你怎么更改弹出位置。

:::warning
只针对系统原生菜单且范围有限，我已知的作用范围是编辑文字时的右键菜单。
:::

按 <kbd>Win</kbd>+<kbd>r</kbd> 打开运行，输入 `regedit`

定位到：

```
HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Windows
```

![02](02.jpg)

没有 `MenuDropAlignment` 时：默认向右弹出。

`MenuDropAlignment` 为 0 时：向右弹出。

`MenuDropAlignment` 为 1 时：向左弹出。

更改后注销或重启生效。