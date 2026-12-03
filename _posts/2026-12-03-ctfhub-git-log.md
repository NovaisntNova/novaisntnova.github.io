---
layout: post
title: "CTFhub7｜Git泄露 Log"
date: 2026-12-03 14:15:00 +0800
categories: CTFhub
tags:
  - Web
  - writeup
  - 信息泄露
  - Git泄露
  - 提交历史
---

| layout | post |
| :--- | :--- |
| **title** | CTFhub7｜Git泄露 Log |
| **date** | 2026-12-03 |
| **categories** | CTFhub |
| **tags** | Web \| writeup \| 信息泄露 \| Git泄露 \| 提交历史 |

## 一、题目简介

Web 信息泄露方向题，属于 Git 泄露的子题（题目类型为通过提交历史回溯源码）。启动环境后首页只显示一句 `Where is flag?`，当前页面源码里找不到 flag。考点是：线上目录遗留了 `.git` 版本控制目录，完整提交历史随之一并暴露；flag 曾在某个早期提交中加入，之后又被删除，需要还原版本库后回溯历史记录取出。

## 二、环境信息

靶场平台：https://www.ctfhub.com/

类型：Web 信息泄露 / `.git` 目录泄露 / 提交历史回溯

操作环境：Kali Linux，Python2 环境下使用 GitHack 还原泄露的 `.git`，再用本地 git 命令查看历史提交。

## 三、复现步骤

1. 开启环境后访问根地址，页面正文只有 `<h1>Where is flag?</h1>`，没有输入框或其他线索。
2. 验证 Git 泄露：在地址后拼接 `/.git/` 访问，确认目标存在 `.git` 目录暴露。
3. 在 Kali 中进入 GitHack 目录，用泄露地址还原源码（结尾保留 `.git/`）：
   ```bash
   python2 GitHack.py http://<环境地址>/.git/
   ```
   脚本解析 `.git/index`、commit 记录与 objects 对象，把工程还原到当前目录的 `dist/` 下对应域名文件夹中。
4. 进入还原目录查看文件，只有 `index.html` 和 `50x.html`；`index.html` 仍是 `Where is flag?`，`50x.html` 是 nginx 默认错误页，当前工作区版本里没有 flag。
5. 还原目录中保留了 `.git` 版本库，直接查看全部提交记录：
   ```bash
   git log --oneline --all
   ```
   输出三个提交：
   ```
   82b4a92 (HEAD -> master) remove flag
   9350ea3 add flag
   4d28f7a init
   ```
6. 提交历史显示 flag 是在 `9350ea3`（add flag）中加入、又在 `82b4a92`（remove flag）中删除。查看 `9350ea3` 这个提交的完整改动：
   ```bash
   git show 9350ea3
   ```
   diff 显示该提交新增了一个文本文件，文件内容即为 flag：
   ```
   ctfhub{18c8ac8ec329b458754bc9ec}
   ```
7. 复制该 flag 回到题目页面提交。

## 四、原理分析

**`.git` 目录泄露的成因**：开发使用 git 做版本控制，自动部署时如果把工作目录连同 `.git` 一起发布到 Web 根目录，而 Web 服务器又没有拦截对 `.git` 的访问，外部就能下载到版本控制的全部内部文件，包括 `config`、`index`、`refs`、`objects`、提交日志等。

**提交历史不会随删除消失**：Git 把每次提交以对象形式存放在 `objects/` 中。即使当前工作区把含 flag 的文件删掉、提交一个「remove flag」，旧提交对象仍然完整保留在版本库里。只要 `.git` 目录可被还原，就能通过 `git log` 列出全部历史，再用 `git show <提交>:<文件>` 或查看提交 diff 取回旧版本内容。本题的 flag 就藏在 `add flag` 提交新增的文本文件中。

**Git 泄露的常见分支**：
- Index：从当前索引还原工作区文件；
- Log：flag 在历史提交中，需要回溯某个旧版本；
- Stash：改动被储藏在 stash 记录里，需要从储藏中恢复。

本题属于 Log 分支：当前版本查不到线索时，优先翻提交历史，而不是只看还原出的工作区文件。

## 五、修复方案

1. 部署到线上的 Web 目录中不保留 `.git`、`.svn`、`.hg` 等版本控制目录，发布产物与开发工作目录分离。
2. 在 Web 服务器配置中拒绝访问以 `.git` 开头的隐藏目录及对象文件，避免版本库被外部下载还原。
3. flag、密钥、数据库凭据等敏感信息不写入代码或提交历史，需要留存时放入服务端配置或环境变量并做访问控制。
4. 上线前梳理 Web 根目录，确认源码、备份包、版本控制目录均不可被外部直接访问。

常用工具：Kali 终端、GitHack、本地 git 命令（`git log`、`git show`）、浏览器。
