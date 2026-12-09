---
layout: post
title: "CTFhub10｜SVN泄露"
date: 2026-12-09 22:40:00 +0800
categories: CTFhub
tags:
  - Web
  - writeup
  - 信息泄露
  - SVN泄露
  - 旧版本还原
---

| layout | post |
| :--- | :--- |
| **title** | CTFhub10｜SVN泄露 |
| **date** | 2026-12-09 |
| **categories** | CTFhub |
| **tags** | Web \| writeup \| 信息泄露 \| SVN泄露 \| 旧版本还原 |

## 一、题目简介

Web 信息泄露方向题，属于 SVN 版本控制目录泄露。首页标题为「信息泄露 - Subversion」，正文提示 Flag 在服务端旧版本的源代码中。考点是：线上目录遗留了 `.svn` 隐藏目录，被删除文件的旧版本对象仍保存在工作副本元数据中；需要下载 SVN 的 `wc.db` 数据库解析文件清单，再按哈希路径取回旧版本源码，从中找到 flag。

## 二、环境信息

靶场平台：https://www.ctfhub.com/

类型：Web 信息泄露 / `.svn` 目录泄露 / 旧版本还原

操作环境：浏览器探测 `.svn` 路径，下载 `wc.db` 后用 Python 的 sqlite3 模块解析文件清单与旧版本对象哈希。

## 三、复现步骤

1. 开启环境后访问根地址，页面显示「信息泄露 - Subversion」，提示 flag 在服务端旧版本源码中。
2. 探测 `.svn` 目录：访问 `/.svn/entries`，返回内容只有版本号 `12`（SVN 1.6+ 格式）；访问 `/.svn/` 与 `/.svn/text-base/` 目录均返回 403，不列出目录，但具体文件仍可直接请求。
3. 下载 SVN 工作副本数据库：访问 `/.svn/wc.db`，得到一个 SQLite 文件（约 120 KB）。
4. 用 Python sqlite3 解析 `wc.db`：
   - `NODES` 表登记两个文件：`index.html`（当前版本，revision 1）和 `flag_3002022348.txt`（revision 3，状态 `not-present`，即已从工作副本删除）；
   - `PRISTINE` 表保存未改动的旧版本文件对象，其中对应 txt 的对象为 33 字节，校验哈希为 `3bbe88c333a6e7bd83bbf956ca57725e2ca64322`。
5. 先尝试旧版 SVN 的 `text-base` 路径 `/.svn/text-base/flag_3002022348.txt.svn-base`，返回 404。判断为 SVN 1.7+ 的 pristine 存储结构：对象按哈希前两位分目录，文件名为去掉 `$sha1$` 前缀的完整哈希。
6. 按 pristine 路径访问：
   ```
   /.svn/pristine/3b/3bbe88c333a6e7bd83bbf956ca57725e2ca64322.svn-base
   ```
   取回 33 字节的旧版本文本，内容即为 flag：
   ```
   ctfhub{e7af37900e612b362d1c7b5e}
   ```
7. 复制该 flag 回到题目页面提交。

## 四、原理分析

**`.svn` 目录泄露的成因**：开发使用 Subversion 做版本控制，自动部署时如果把工作副本连同 `.svn` 一起发布到 Web 根目录，而 Web 服务器又没有拦截对 `.svn` 的访问，外部就能下载到版本控制的内部元数据与旧版本对象。

**SVN 1.7+ 的工作副本结构**：`wc.db` 是一个 SQLite 数据库，`NODES` 表记录每个文件的相对路径、版本号、存在状态（`normal` / `not-present`）和校验哈希；`PRISTINE` 表保存未被本地改动的文件旧版本，避免每次都从仓库取。被删文件虽然不在当前工作区，但只要其 pristine 对象仍留在 `.svn` 中，就可以被还原。

**pristine 存储布局**：旧版本对象存放在 `.svn/pristine/` 下，以 SHA1 哈希前两位作为分桶目录，文件名是完整哈希加 `.svn-base` 后缀；旧版 SVN（1.6 及以前）则放在 `.svn/text-base/` 下，以「文件名.svn-base」命名。两种路径需要结合返回状态判断。

**与 Git 泄露的对照**：Git 靠 `.git/objects` 对象库和提交历史回溯，SVN 靠 `.svn/wc.db` 清单和 `pristine` 旧版本对象；两者的共同点是版本控制元数据一旦随 Web 目录泄露，被删文件和旧版本内容都可能被还原。本题属于旧版本还原：先解析 `wc.db` 找到被删文件，再按 pristine 哈希路径取回其旧版本源码。

## 五、修复方案

1. 部署到线上的 Web 目录中不保留 `.svn`、`.git`、`.hg` 等版本控制目录，发布产物与开发工作副本分离。
2. 在 Web 服务器配置中拒绝访问以 `.svn`、`.git` 开头的隐藏目录及对象文件，避免版本库元数据被外部下载解析。
3. flag、密钥、数据库凭据等敏感信息不写入代码或版本控制文件，需要留存时放入服务端配置或环境变量并做访问控制。
4. 上线前梳理 Web 根目录，确认源码、备份包、版本控制目录均不可被外部直接访问。

常用工具：浏览器、Python（sqlite3 模块）、SQLite 解析工具、SVN 泄露提取脚本。
