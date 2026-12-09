---
layout: post
title: "CTFhub9｜Index"
date: 2026-12-09 22:28:00 +0800
categories: CTFhub
tags:
  - Web
  - writeup
  - 信息泄露
  - Git泄露
  - Index索引
---

| layout | post |
| :--- | :--- |
| **title** | CTFhub9｜Index |
| **date** | 2026-12-09 |
| **categories** | CTFhub |
| **tags** | Web \| writeup \| 信息泄露 \| Git泄露 \| Index索引 |

## 一、题目简介

Web 信息泄露方向题，属于 Git 泄露的子题（题目类型为通过 `.git/index` 索引还原当前工作区文件）。启动环境后首页只显示一句 `Where is flag?`，当前页面源码里找不到 flag。考点是：线上目录遗留了 `.git` 版本控制目录，索引文件记录了工程中的文件名与对应 git 对象哈希；不需要回溯提交历史或查看储藏，直接按索引把登记的文件对象还原出来，即可在其中找到 flag。

## 二、环境信息

靶场平台：https://www.ctfhub.com/

类型：Web 信息泄露 / `.git` 目录泄露 / Index 索引还原

操作环境：Kali Linux，Python2 环境下使用 GitHack 还原泄露的 `.git`，再用本地 git 命令核对索引登记的文件。

## 三、复现步骤

1. 开启环境后访问根地址，页面正文只有 `Where is flag?`，没有输入框或其他线索。
2. 验证 Git 泄露：在地址后拼接 `/.git/` 访问，确认目标存在 `.git` 目录暴露。
3. 在 Kali 中进入 GitHack 目录，用泄露地址还原源码（结尾保留 `.git/`）：
   ```bash
   python2 GitHack.py http://<环境地址>/.git/
   ```
   脚本解析 `.git/index` 索引、commit 记录与 objects 对象，把工程还原到当前目录的 `dist/` 下对应域名文件夹中。
4. 进入还原目录，对比磁盘实际文件与索引登记文件：
   ```bash
   ls -la
   git ls-files
   ```
   两边一致，共三个文件：`30257634218682.txt`、`50x.html`、`index.html`。
5. 查看编号文本文件内容：
   ```bash
   cat 30257634218682.txt
   ```
   文件内容即为 flag：
   ```
   ctfhub{0a79bac4153ff893b00a2675}
   ```
6. `index.html` 仍是占位的 `Where is flag?`，`50x.html` 为 nginx 默认错误页；复制 txt 中的 flag 回到题目页面提交。

## 四、原理分析

**`.git` 目录泄露的成因**：开发使用 git 做版本控制，自动部署时如果把工作目录连同 `.git` 一起发布到 Web 根目录，而 Web 服务器又没有拦截对 `.git` 的访问，外部就能下载到版本控制的全部内部文件，包括 `config`、`index`、`refs`、`objects`、提交日志等。

**Index 索引的作用**：`.git/index` 是暂存区索引文件，记录当前纳入版本控制的每个文件的路径、权限模式、对应 git 对象哈希（sha1）等信息。GitHack 正是先解析 `index`，拿到文件名与对象哈希，再去 `objects/` 下载对应对象、zlib 解压，按原始目录结构写出源码。只要索引里登记过的文件，即使当前页面看不到，其对象仍可能被还原。

**Git 泄露的三个分支对比**：
- Index：flag 在当前索引记录的文件对象中，直接还原工作区即可；
- Log：flag 在某个历史提交里，需要 `git log` 回溯旧版本；
- Stash：改动被储藏在 stash 记录里，需要查看储藏 diff 或恢复。

本题属于 Index 分支：先核对索引登记与磁盘文件，再逐个查看还原出的源码和文本文件，flag 直接存放在编号 txt 中。

## 五、修复方案

1. 部署到线上的 Web 目录中不保留 `.git`、`.svn`、`.hg` 等版本控制目录，发布产物与开发工作目录分离。
2. 在 Web 服务器配置中拒绝访问以 `.git` 开头的隐藏目录及对象文件，避免版本库被外部下载还原。
3. flag、密钥、数据库凭据等敏感信息不写入代码或版本控制文件，需要留存时放入服务端配置或环境变量并做访问控制。
4. 上线前梳理 Web 根目录，确认源码、备份包、版本控制目录均不可被外部直接访问。

常用工具：Kali 终端、GitHack、本地 git 命令（`git ls-files`、`git log`）、浏览器。
