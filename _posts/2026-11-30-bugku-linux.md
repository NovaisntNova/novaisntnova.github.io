---
layout: post
title: "Bugku | Linux 镜像"
date: 2026-11-30 23:30:00 +0800
categories: Bugku
tags:
  - Misc
  - writeup
  - strings
  - 磁盘镜像
---

| layout | post |
| :--- | :--- |
| **title** | Bugku | Linux 镜像 |
| **date** | 2026-11-30 |
| **categories** | Bugku |
| **tags** | Misc \| writeup \| strings \| 磁盘镜像 |

## 一、题目简介
Misc 入门题，下载附件并逐层解压后，得到一个名为 `flag` 的文件。直接用文本编辑器打开会显示大量乱码，无法直接阅读，需要判断文件类型并从中提取隐藏的答案字符串。

## 二、环境信息
靶场地址：https://ctf.bugku.com/

类型：Misc 磁盘镜像 / 二进制字符串提取

操作环境：Windows 11，原生 PowerShell 5.1，未额外安装十六进制编辑器或虚拟机工具。

## 三、复现步骤
1. 下载压缩包并逐层解压，在 `test` 目录下得到目标文件 `flag`。先尝试用记事本等文本编辑器打开，内容基本是乱码，判断它不是普通文本文件，而更接近二进制或文件系统镜像。
2. 原本计划在 Kali 虚拟机中用 `strings` 命令处理，但实际操作中遇到两个问题：一是 VMware 主机与虚拟机之间的文件拖拽失效，文件无法顺利传进虚拟机；二是附件路径包含中文，在终端里输入中文路径容易乱码，操作受阻。
3. 于是改为在 Windows 本地处理。先把 `flag` 文件复制到一个纯英文、无空格的目录 `C:\ctf\test`，规避中文路径带来的异常。
4. 最初照搬网上的 PowerShell 命令，其中用到了 `Join-String`，运行后直接报错；排查后确认该命令属于 PowerShell 7，而本机是 PowerShell 5.1，版本不兼容。
5. 改用与 `strings` 等价的思路：以字节方式读取文件，只保留 ASCII 码在 32～126 之间的可打印字符，拼接成字符串后再检索包含 `key{` 的内容：
   ```powershell
   $bytes = Get-Content .\flag -Encoding Byte -Raw
   $sb = [System.Text.StringBuilder]::new()
   foreach ($b in $bytes) { if ($b -ge 32 -and $b -le 126) { $sb.Append([char]$b) | Out-Null } }
   $sb.ToString() | Select-String 'key{'
   ```
6. 运行后在输出中定位到标准 `key{}` 格式的答案，整理后提交。

## 四、原理分析
这个 `flag` 文件本质上是一个 Linux 文件系统（ext2/ext3）磁盘镜像，镜像内部按文件系统结构组织数据，而不是以纯文本形式存放，所以直接打开会看到乱码。

`strings` 一类工具的核心思想是遍历二进制文件，把连续出现的可打印 ASCII 字符识别为字符串提取出来。对于镜像、可执行文件、固件这类二进制对象，很多时候不需要先挂载或解析文件系统结构，直接扫描可读字符串就能找到答案线索，这是 Misc 中非常基础也常用的思路。

在 Linux 环境下对应的标准写法是：
```bash
strings flag | grep key
```
Windows 本地用 PowerShell 复现时，等价做法就是逐字节过滤可打印字符，再做关键词匹配。

## 五、安全小结
1. 处理 CTF 文件时，路径尽量使用英文、数字，避免中文和空格，否则容易在终端、脚本和工具之间引发编码或找不到文件的问题。
2. 注意 PowerShell 版本差异：5.1 与 7 的内置命令并不完全通用，复制网上命令前应先确认本机版本，报错信息要对应到具体命令再排查。
3. 遇到镜像类文件，可以先尝试字符串扫描这一轻量思路；挂载镜像、解析文件系统属于后续备选方案。
4. 虚拟机的拖拽与共享文件夹在不同环境下稳定性不一，提前准备好本地脚本处理的备选方案，可以减少环境问题带来的卡顿。

常用工具：`strings`、`grep`、十六进制编辑器（如 010 Editor、HxD）；镜像进一步分析可使用 `binwalk`、文件挂载与文件系统恢复工具。
