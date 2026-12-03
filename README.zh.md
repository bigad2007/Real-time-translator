<div align="center">

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **中文**

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SCREEN%20TRANSLATOR&fontSize=46&fontColor=00F5D4&desc=%E5%B1%8F%E5%B9%95%E5%85%B1%E4%BA%AB%20%C2%B7%20OCR%20%C2%B7%20%E6%82%AC%E6%B5%AE%E5%B1%82%20%C2%B7%20%E5%85%8D%E5%AE%89%E8%A3%85&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SCREEN TRANSLATOR" width="100%" />

# 🖥️ 屏幕翻译器

**游戏、视频、应用里复制不了的画面，共享一次窗口就能实时看到译文。**

<a href="https://bigad2007.github.io/Real-time-translator/"><img src="https://img.shields.io/badge/%E7%AB%8B%E5%8D%B3%E4%BD%BF%E7%94%A8-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Tesseract.js_5-00F5D4?style=for-the-badge&logo=tesseract&logoColor=000000" alt="Tesseract.js" />
<img src="https://img.shields.io/badge/%E5%85%8D%E5%AE%89%E8%A3%85-9B5DE5?style=for-the-badge&labelColor=000000" alt="No install" />

</div>

---

## ✨ 主要功能

| 功能 | 说明 |
|---|---|
| 🖥️ 只靠屏幕共享就能用 | 通过浏览器的 `getDisplayMedia` 接收屏幕（或窗口、标签页） |
| 🔍 屏幕 OCR | Tesseract.js 从每帧里读出文字（语言数据只加载一次） |
| ⚡ 自动翻译 | 把识别出的文本发给 Google 翻译端点，结果贴在悬浮层上 |
| 🪟 悬浮 HUD | 右上角显示译文、方向、次数和时间。`Alt+H` 隐藏 |
| 🔁 变化检测 | 和上一帧文本相同就不再请求，省调用 |
| 🌐 多语言 | 原文 9 种（含自动检测）· 目标语言 8 种 |
| ⌨️ 快捷键 | `ESC` 停止，`Alt+H` 切换悬浮层 |

---

## 🧠 工作原理

```mermaid
flowchart TD
    A["点击开始翻译"] --> B["getDisplayMedia<br/>选择屏幕/窗口/标签页"]
    B --> C{"允许共享?"}
    C -->|"取消"| Z["停止 · 提示"]
    C -->|"允许"| D["把流接到 video 元素"]
    D --> E{"开启 OCR?"}
    E -->|"是"| F["创建 Tesseract worker<br/>加载原文语言 traineddata"]
    E -->|"否"| G["开始翻译循环"]
    F --> G
    G --> H["把帧复制到 canvas"]
    H --> I["OCR 提取文本"]
    I --> J{"长度够吗?<br/>和上次文本不同吗?"}
    J -->|"否"| K["等待，进入下一轮"]
    J -->|"是"| L["请求 Google 翻译<br/>sl=原文 · tl=目标"]
    L --> M["更新悬浮层<br/>译文 · 次数 · 时间"]
    M --> K
    K --> N{"还在运行?"}
    N -->|"是"| H
    N -->|"否"| O["停止流 · 隐藏悬浮层"]
```

### 设计要点

1. **没有服务器。** 截图、OCR、翻译全在浏览器里完成。画面视频不会发到任何地方，只有 OCR 抽出来的**文本**会去翻译端点。
2. **同一屏不会翻两次。** 和 `lastRaw` 比较，没变化就跳过请求，静止画面开很久也不会堆积调用。
3. **间隔由自己安排。** 每轮用 `setTimeout` 预约下一次，OCR 处理久了也不会请求重叠。
4. **太短的文字会过滤掉。** 开启过滤后，少于 5 个字符的不翻译，减少字幕闪烁之类的噪声。
5. **共享断开会自己停。** 监听 `getVideoTracks()[0]` 的 `ended` 事件，用户点浏览器的"停止共享"时循环也一起清理。

---

## 🗂️ 目录结构

```text
Real-time-translator/
├── index.html   # 界面 · 屏幕捕获 · OCR · 翻译循环 · 悬浮层（全部逻辑）
└── README.md
```

---

## 🚀 用法

1. 打开 <https://bigad2007.github.io/Real-time-translator/>（无需安装）。
2. 选择原文语言和目标语言，不确定就选**自动检测**。
3. 按 **开始翻译**，在浏览器的选择框里挑要翻译的**窗口或标签页**。
4. 第一次开 OCR 要下载语言数据，会花几秒，状态栏有进度。
5. 译文出现在悬浮层上。`Alt+H` 隐藏，`ESC` 停止。

> 共享整个屏幕的话，浏览器窗口本身也会被 OCR。只选要翻译的那个窗口更准确。

---

## ⚠️ 注意事项

- OCR 只读**屏幕上看得见的字**。字小、对比度低、画面模糊时识别率会明显下降。
- 翻译用的是 Google 公开翻译端点。响应格式变化或被限流时会失败。
- OCR 语言数据从 CDN 下载，**只在第一次**。网络被挡时 OCR 用不了。
- 出于浏览器安全策略，屏幕共享必须**由用户自己选择**，不能自动开始。
- YouTube 等部分网站因 DRM 保护，共享时会显示黑屏。
- 译文只显示在屏幕上，不会被保存。

---

## 📄 许可与免责

- 著作权归 **Bigad**。禁止未授权复制与再分发。
- 个人学习与研究用工具，不保证翻译准确度，也不对使用结果负责。

---

<div align="center">

### 🔗 制作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b></sub>

</div>
