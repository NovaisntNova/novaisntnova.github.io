---
layout: post
title: "CTFhub2｜PHPINFO"
date: 2026-12-02 14:40:00 +0800
categories: CTFhub
tags:
  - Web
  - writeup
  - 信息泄露
  - PHPINFO
  - 环境变量
---

| layout | post |
| :--- | :--- |
| **title** | CTFhub2｜PHPINFO |
| **date** | 2026-12-02 |
| **categories** | CTFhub |
| **tags** | Web \| writeup \| 信息泄露 \| PHPINFO \| 环境变量 |

## 一、题目简介

Web 信息泄露方向题。启动环境后访问 `phpinfo.php`，页面直接输出一份完整的 `phpinfo()` 配置信息，涵盖 PHP 版本、编译参数、已加载扩展、环境变量和 PHP 内置变量。flag 被写进了一个环境变量里，藏在这一大段配置中，需要在 phpinfo 页面里定位到对应字段。

## 二、环境信息

靶场平台：https://www.ctfhub.com/

类型：Web 信息泄露 / PHPINFO 环境变量泄露

操作环境：浏览器直接访问页面，使用页面内搜索定位关键字段。

## 三、复现步骤

1. 开启环境后访问 `phpinfo.php`，页面顶部显示 PHP Version 7.3.14，向下是 System、Configure Command、已注册扩展等一长串配置项。
2. phpinfo 页面很长，不适合从头翻。在页面上按 `Ctrl + F` 打开浏览器搜索框，先搜关键字 `flag`。
3. 搜索结果共命中 3 处：前两处是 PHP 自带配置项（如 `filter.default_flags`、`zlib.output_handler`），值为 `no value`，与 flag 无关。
4. 继续定位到 **Environment（环境变量）** 区块，找到变量名为 `FLAG` 的一行，其值即为 flag：

```
ctfhub{73e57a8b8a5b89fc247b9f53}
```

5. 复制该值回到题目页面提交。

## 四、原理分析

`phpinfo()` 是 PHP 提供的调试函数，调用后会把当前运行环境的详细信息全部打印到页面上，包括：

- PHP 版本、编译时间、编译参数（Configure Command）；
- 已加载的扩展、扩展版本与支持的功能；
- php.ini 路径、各项配置的 Local Value 与 Master Value；
- **Environment** 段：Web 进程的系统环境变量；
- **PHP Variables** 段：`$_SERVER` 等内置变量，含请求头、客户端 IP、User-Agent 等。

本题把 flag 放在名为 `FLAG` 的环境变量中，phpinfo 的 Environment 段会原样列出所有环境变量，因此直接在该区块就能读到值。除了环境变量，实际排查中 flag 也可能藏在某个自定义配置项、额外扩展信息或 PHP 变量里，所以搜索时除了 `flag`，还应留意 `ctfhub`、`secret`、`key` 等关键字。

从安全角度看，phpinfo 是典型的**信息泄露面**：它对外暴露了软件版本、安装路径、启用的扩展和运行参数，攻击者可以据此判断存在哪些已知漏洞、选择对应的利用方式。即使页面上没有直接放 flag，一份公开的 phpinfo 也会显著降低后续攻击的门槛。

## 五、修复方案

1. 生产环境中不要部署任何调用 `phpinfo()` 的页面，调试完成后立即删除。
2. 敏感信息（密钥、口令、内部路径、环境标识）不要放进会被环境变量或配置页直接暴露的位置。
3. Web 服务器对敏感调试目录和文件做访问控制，限制仅内网或本机可访问。
4. 上线前做一次敏感页面与路径梳理，确认源码目录、备份文件、调试接口都不对外公开。

常用工具：浏览器页面内搜索、目录扫描工具、Burp Suite。
