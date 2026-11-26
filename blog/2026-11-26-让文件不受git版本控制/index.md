---
slug: Keep_the_file_out_of_git_version_control
title: 让指定文件不受 git 版本控制
authors: 半个水果
tags: [git]
description: 让文件不受 git 版本控制，解决出现不想记录的文件依然被记录。
hide_table_of_contents: false
date: 2026-11-26T21:52
last_update:
  date: 2026-11-26T21:52
unlisted: false
hide_comment: false
---

如果一个文件已经被 Git 记录（Tracked）过，那么即使你后来把它的文件名加到了 .gitignore 中，Git 依然会继续跟踪该文件的所有修改。

也有再次跟踪的方法。

{/* truncate */}

## 脱离跟踪

要解决这个问题，需要从 Git 的暂存区（Index）中删除该文件，但保留本地物理文件，然后再提交一次。

可以一次指定多个。

```bash
git rm --cached <你的文件1> <你的文件2>
```

如果是文件夹：

```bash
git rm --cached -r <你的文件夹1> <你的文件夹2>
```

确保 .gitignore 有该文件或目录，提交本次变更。

## 再次跟踪

确保 .gitignore 没有该文件或目录。

```bash
git add <你的文件1> <你的文件2> <你的文件夹1> <你的文件夹2>
```

提交本次变更。