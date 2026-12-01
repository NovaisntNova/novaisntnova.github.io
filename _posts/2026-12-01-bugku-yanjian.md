---
layout: post
title: "Bugku | 眼见非实"
date: 2026-12-01 22:35:00 +0800
categories: Bugku
tags:
  - Misc
  - writeup
  - 隐写
  - docx
  - Office
---

| 项目 | 内容 |
| :--- | :--- |
| **title** | Bugku | 眼见非实 |
| **date** | 2026-12-01 |
| **categories** | Bugku |
| **tags** | Misc \| writeup \| 隐写 \| docx \| Office |

## 一、题目简介

MISC 题，描述只有 `flag{}`，附件解压后是一个 Word 文档 `眼见非实.docx`。用 Word 正常打开只能看到一行「Flag 在这里呦！」，没有任何别的内容。题目名「眼见非实」是提示：文档里显示出来的，并不是文档的全部。

## 二、环境信息

靶场地址：https://ctf.bugku.com/

类型：Misc / Office 文档隐写

操作环境：Windows 11，Python 3；也可以不用任何工具，直接改后缀解压。

## 三、复现步骤

1. **打开文档确认现象**：Word 中只有一行提示文字，页面其余部分空白。
2. **理解 docx 的本质**：`.docx` 是 Office Open XML 格式，文件本身就是一个 zip 压缩包，里面装着一组 XML 文件。正文内容存在 `word/document.xml` 中，样式在 `word/styles.xml`，作者、创建时间等元数据在 `docProps/core.xml`。
3. **解包文档**：把后缀改成 `.zip` 解压，或用 Python 直接读取：
   ```python
   import zipfile
   z = zipfile.ZipFile("眼见非实.docx")
   print(z.namelist())          # 列出内部文件
   xml = z.read("眼见非实/word/document.xml").decode("utf-8")
   ```
4. **定位隐藏内容**：在 `document.xml` 中搜索 `flag`，会发现一个带 `<w:vanish/>` 属性的文本段：
   ```xml
   <w:r><w:rPr><w:vanish/></w:rPr><w:t>flag{...}</w:t></w:r>
   ```
   这里的 `<w:vanish/>` 就是 Word 的「隐藏文字」属性。把 `<w:t>` 里的文本取出来，按题面格式整理后提交。

   不用改后缀也可以在 Word 里直接查看：文件 → 选项 → 显示 → 勾选「隐藏文字」，被隐藏的段落会以带虚线下划线的形式显示出来。

## 四、原理分析

Word 的「隐藏文字」是字体属性之一（字体对话框里的「隐藏」复选框），标记了该属性的文字在普通视图和打印时都不显示，但数据仍然完整保存在文档里。这和「把字改成白色」「把字号缩成 1」属于同一类思路——不是删除信息，只是让信息不被渲染出来。所以在 CTF 里，凡是用眼睛看不到内容的文档，都应该从数据层面重新读一遍。

这类题的通用分析路径：

- 先把 Office 文件当 zip 解开，逐个检查 XML（重点 `document.xml`、`core.xml`、`app.xml`），不放过任何属性；
- 关注 `<w:vanish/>`（隐藏文字）、`<w:color w:val="FFFFFF"/>`（白色文字）、极小字号 `<w:sz w:val="2"/>`、`<w:webHidden/>`（Web 视图隐藏）等标记；
- 除了正文，页眉页脚（`header*.xml`、`footer*.xml`）、批注（`comments.xml`）、自定义 XML（`customXml/`）也是常见藏点。

本题还有一个细节：这个 docx 的内部路径不是标准的 `word/`、`docProps/`，而是多套了一层 `眼见非实/` 前缀，说明出题人把解包后的文件夹重新压缩过。按标准路径读取会报 `KeyError`，先 `namelist()` 看一眼实际结构就能避免。

## 五、安全小结

1. 「隐藏」不等于「删除」：Word 的隐藏文字、白色文字、批注等信息在分发前要真正清除，而不是靠视觉隐藏。
2. 对外发布文档前，建议用「文档检查器」或解包后审阅 XML，确认没有残留敏感信息。
3. 对分析者而言，Office 文件应一律视为 zip + XML，用数据视角而不是渲染视角去读。

常用工具：Python `zipfile`、记事本 / VS Code 看 XML、Word「显示隐藏文字」选项。
