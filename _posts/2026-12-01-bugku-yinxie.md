---
layout: post
title: "Bugku | 隐写"
date: 2026-12-01 21:45:00 +0800
categories: Bugku
tags:
  - Misc
  - writeup
  - 隐写
  - PNG
---

| layout | post |
| :--- | :--- |
| **title** | Bugku | 隐写 |
| **date** | 2026-12-01 |
| **categories** | Bugku |
| **tags** | Misc \| writeup \| 隐写 \| PNG |

## 一、题目简介

MISC 图片隐写题，题目描述给出 flag 格式 `BUGKU{xxxx}`，附件是一个 RAR 压缩包，解压后得到一张 PNG 图片。图片用系统默认方式打不开，或打开后显示异常，需要从文件结构层面分析并修复。

## 二、环境信息

靶场地址：https://ctf.bugku.com/

类型：Misc 图片隐写 / PNG 文件结构

操作环境：Windows 11，Python 3.15（zlib、struct 标准库），Windows 自带 `tar` 解压 RAR5。

## 三、复现步骤

1. 解压 `file.rar`（Windows 11 自带的 `tar -xf file.rar` 即可解 RAR5），得到 `2.png`。文件签名 `89 50 4E 47` 与结尾 `IEND` 都正常，但图片查看器无法渲染。
2. 用脚本逐块解析 PNG 结构，发现关键线索：
   - `IHDR` 块的 **CRC 校验失败**，其他块（`pHYs`、`iCCP`、`cHRM`、`IDAT`、`IEND`）的 CRC 全部正常——说明只有 `IHDR` 被篡改过。
   - `IHDR` 中声明的尺寸是 **500 × 420**，但 `IDAT` 解压后有 1,000,500 字节的像素数据，按宽 500、RGBA 四字节一行计算，可以铺满整整 **500 行**，远多于声明的 420 行。
3. 据此判断真实高度是 500，出题人把它改小了，让图片下半部分无法显示。修复思路：把 `IHDR` 高度字段改回 500，并重算该块的 CRC。
   ```python
   import struct, zlib

   data = bytearray(open("2.png", "rb").read())
   ihdr = 8                      # IHDR 块起始
   length = struct.unpack(">I", data[ihdr:ihdr+4])[0]
   body = ihdr + 8               # 数据区起始
   data[body+4:body+8] = struct.pack(">I", 500)        # 高度改为 500

   crc_start, crc_end = ihdr + 4, body + length        # CRC 覆盖 类型+数据
   new_crc = zlib.crc32(data[crc_start:crc_end]) & 0xFFFFFFFF
   data[crc_end:crc_end+4] = struct.pack(">I", new_crc)
   open("2_fixed.png", "wb").write(data)
   ```
4. 打开修复后的 `2_fixed.png`，图片完整显示，右下角写有答案，整理为 `BUGKU{}` 格式提交。

## 四、原理分析

PNG 文件由固定 8 字节签名加一串「块」组成，每个块结构为：长度（4 字节）+ 类型（4 字节）+ 数据 + CRC32（4 字节）。第一个块 `IHDR` 存放宽、高、位深、颜色类型等基本信息；`IDAT` 块存放经 zlib 压缩的像素数据。

本题利用的是「**声明尺寸与实际像素数据不一致**」：像素数据本身没动，只是把 `IHDR` 里的高度改小，渲染器就只画前 420 行，下面的内容被藏起来。这种手法有两个破绽：一是改了 `IHDR` 却没有重算 CRC，校验必然失败；二是 `IDAT` 解压后的数据量与声明尺寸对不上。只要任一破绽被发现，就能反推出真实高度。

PNG 的 CRC 只用于检测传输错误，不提供任何安全防护，因此在文件结构层面做篡改非常容易被识破。真正的完整性保护应依赖数字签名或哈希校验，而非文件格式自带的校验位。

## 五、安全小结

1. 图片「打不开」或「显示不全」时，不要急着判定文件损坏，先用脚本检查文件结构与各块 CRC，很可能是尺寸字段被篡改。
2. 修复文件结构时，记得同步重算对应块的 CRC，否则修复后的文件在严格的解析器中仍会报错。
3. 文件格式自带的 CRC 只是错误检测，不防篡改；真实场景中要用数字签名或哈希校验来保证文件完整性。

常用工具：Python（`struct`、`zlib`）、010 Editor（PNG 模板）、`pngcheck`、TweakPNG。
