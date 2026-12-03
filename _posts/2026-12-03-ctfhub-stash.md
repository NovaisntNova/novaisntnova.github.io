---
layout: post
title: "CTFhub8｜Stash"
date: 2026-12-03 14:35:00 +0800
categories: CTFhub
tags:
  - Web
  - writeup
  - 信息泄露
  - Git泄露
  - Stash储藏
---

| layout | post |
| :--- | :--- |
| **title** | CTFhub8｜Stash |
| **date** | 2026-12-03 |
| **categories** | CTFhub |
| **tags** | Web \| writeup \| 信息泄露 \| Git泄露 \| Stash储藏 |

## 一、题目简介

Web 信息泄露方向题，属于 Git 泄露的子题（题目类型为从 git stash 储藏记录中取回改动）。启动环境后首页只显示一句 `Where is flag?`，当前页面源码里找不到 flag。考点是：线上目录遗留了 `.git` 版本控制目录，除普通提交外，开发者临时储藏（stash）的改动也一并暴露；flag 不在当前工作区，而是保存在一条 stash 记录里，需要还原版本库后查看储藏内容取出。

## 二、环境信息

靶场平台：https://www.ctfhub.com/

类型：Web 信息泄露 / `.git` 目录泄露 / Stash 储藏回溯

操作环境：Kali Linux，Python2 环境下使用 GitHack 还原泄露的 `.git`，再用本地 git 命令查看 stash 记录。

## 三、复现步骤

1. 开启环境后访问根地址，页面正文只有 `Where is flag?`，没有输入框或其他线索。
2. 验证 Git 泄露：在地址后拼接 `/.git/` 访问，确认目标存在 `.git` 目录暴露。
3. 在 Kali 中进入 GitHack 目录，用泄露地址还原源码（结尾保留 `.git/`）：
   ```bash
   python2 GitHack.py http://<环境地址>/.git/
   ```
   脚本解析 `.git/index`、commit 记录、stash 引用与 objects 对象，把工程还原到当前目录的 `dist/` 下对应域名文件夹中。
4. 进入还原目录，先查看全部提交历史：
   ```bash
   git log --oneline --all
   ```
   输出中可以看到普通分支的 `init`、`add flag`、`remove flag`，同时还列出了 `refs/stash` 指向的 WIP 提交和 index 提交。
5. 再列出 stash 储藏条目：
   ```bash
   git stash list
   ```
   返回一条储藏记录：
   ```
   stash@{0}: WIP on master: e19ebd7 add flag
   ```
6. 查看这条储藏相对原始提交的改动（大括号用引号包住，避免被 shell 展开）：
   ```bash
   git stash show -p 'stash@{0}'
   ```
   diff 显示文本文件 `111761103417658.txt` 被改动：原内容是占位的 `where is flag`，储藏中替换为真实 flag：
   ```
   ctfhub{c4802f6f7a8e201ec71b3bb8}
   ```
7. 复制该 flag 回到题目页面提交。

## 四、原理分析

**`.git` 目录泄露的成因**：开发使用 git 做版本控制，自动部署时如果把工作目录连同 `.git` 一起发布到 Web 根目录，而 Web 服务器又没有拦截对 `.git` 的访问，外部就能下载到版本控制的全部内部文件，包括 `config`、`index`、`refs`、`objects`、提交日志以及 stash 引用等。

**Stash 储藏的机制**：`git stash` 用于把当前尚未提交的改动临时收起来，让工作区回到干净状态，之后再恢复。储藏并不是普通分支提交，而是以特殊提交的形式保存在版本库里，由 `refs/stash` 指向；一条 stash 通常包含一个 WIP 提交和一个记录索引状态的 index 提交。这些对象同样存放在 `objects/` 中，`.git` 一旦泄露，储藏内容就能被还原查看。

**查看与恢复储藏的常用命令**：
- `git stash list`：列出所有储藏条目；
- `git stash show -p 'stash@{0}'`：查看某条储藏的完整 diff；
- `git stash apply 'stash@{0}'`：把储藏改动恢复到当前工作区；
- `git show <储藏对象哈希>`：直接查看储藏对象内容。

本题属于 Stash 分支：普通提交历史里虽有 `add flag` 记录作干扰，但真正的 flag 改动藏在 stash 储藏中。当前工作区和普通历史查不到线索时，应进一步检查 stash 记录。

## 五、修复方案

1. 部署到线上的 Web 目录中不保留 `.git`、`.svn`、`.hg` 等版本控制目录，发布产物与开发工作目录分离。
2. 在 Web 服务器配置中拒绝访问以 `.git` 开头的隐藏目录及对象文件，避免版本库（含提交历史与 stash 记录）被外部下载还原。
3. flag、密钥、数据库凭据等敏感信息不写入代码、提交历史或储藏记录，需要留存时放入服务端配置或环境变量并做访问控制。
4. 上线前梳理 Web 根目录，确认源码、备份包、版本控制目录均不可被外部直接访问。

常用工具：Kali 终端、GitHack、本地 git 命令（`git log`、`git stash list`、`git stash show`）、浏览器。
