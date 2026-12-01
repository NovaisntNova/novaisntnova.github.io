---
layout: post
title: "Bugku | telnet"
date: 2026-12-01 21:45:00 +0800
categories: Bugku
tags:
  - Misc
  - writeup
  - 流量分析
  - pcap
  - telnet
---

| layout | post |
| :--- | :--- |
| **title** | Bugku | telnet |
| **date** | 2026-12-01 |
| **categories** | Bugku |
| **tags** | Misc \| writeup \| 流量分析 \| pcap \| telnet |

## 一、题目简介

MISC 入门流量分析题，题面只给了 key 格式 `flag{...}`，需要下载附件。附件解压后是一个网络抓包文件（`.pcap`）。题目名指向 telnet：这类协议在传输时是**明文**的，登录信息和后续操作都会留在流量载荷里，解题重点是把会话内容还原出来并定位 flag。

## 二、环境信息

靶场地址：https://ctf.bugku.com/

类型：Misc 流量分析 / telnet 会话抓包

操作环境：Windows 11；未安装 Wireshark 时可用 Python 脚本提取可读字符串；也可用 Wireshark 的 Follow TCP Stream 图形化查看。

## 三、复现步骤

1. **解压附件**：下载的压缩包解压后得到 `networking.pcap` 抓包文件。
2. **识别协议**：查看文件头为标准 pcap；报文里能看到 TCP 三次握手，目的端口 `00 17`（十进制 23），对应 telnet 服务端口，可判断这是一段 telnet 会话。
3. **还原会话文本**，两种方式任选：
   - **图形界面（Wireshark）**：打开 pcap → 选中任意报文 → 右键 `Follow（跟随）→ TCP Stream（TCP 流）`，右侧即可看到完整会话文本；
   - **命令行 / 脚本**：直接扫描文件，过滤出 ASCII 32–126 的可打印字符串，把可疑行单独标出。

   ```python
   import re

   with open(r"networking.pcap", "rb") as f:
       data = f.read()

   for t in re.findall(rb"[\x20-\x7e]{2,}", data):
        line = t.decode("utf-8", errors="replace")
        if any(k in line for k in ("flag", "login", "Password")):
            print(">>>", line)
        else:
            print("    ", line)
   ```
4. **在载荷中定位 flag**：会话里依次出现系统欢迎信息、`login:`、`Password:` 等登录提示；在后续的明文载荷中即可读到 flag 串，按题面格式整理后提交。

## 四、原理分析

telnet 是一种早期的远程登录协议，和 FTP 一样，**不在传输层做加密**：用户输入的账号、密码、命令以及服务器回显都会以明文形式出现在网络报文中。因此在流量分析题里，这类协议不需要破解，只要把对应 TCP 会话的载荷按顺序还原，就能直接读到内容。

分析抓包的一般思路：先看文件类型和协议端口，判断属于哪类服务；再还原会话流（Wireshark 的 Follow TCP Stream 或脚本逐字节扫描）；最后在文本载荷里搜索 `flag{`、`Password`、`login` 等关键字定位目标。

## 五、安全小结

1. telnet、FTP 等老协议为明文传输，抓包后优先还原 TCP 流，不要当成加密报文去破解。
2. 没有图形工具时，用脚本过滤可打印 ASCII 字符串，也能快速捞出可读内容做交叉核对。
3. 定位到登录、密码等提示后，重点看紧随其后的报文载荷；flag 常出现在登录成功后的会话内容里。
4. 实际环境中 telnet 明文传输存在泄露风险，远程管理应改用 SSH 等加密协议。

常用工具：Wireshark（Follow TCP Stream）；Python 正则扫描可读字符串。
