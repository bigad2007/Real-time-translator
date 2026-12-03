<div align="center">

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SCREEN%20TRANSLATOR&fontSize=46&fontColor=00F5D4&desc=Screen%20Share%20%C2%B7%20OCR%20%C2%B7%20Overlay%20%C2%B7%20No%20Install&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SCREEN TRANSLATOR" width="100%" />

# 🖥️ Screen Translator

**For game, video and app screens you cannot copy — share the window once and read it translated in real time.**

<a href="https://bigad2007.github.io/Real-time-translator/"><img src="https://img.shields.io/badge/Open_the_app-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Tesseract.js_5-00F5D4?style=for-the-badge&logo=tesseract&logoColor=000000" alt="Tesseract.js" />
<img src="https://img.shields.io/badge/No_install-9B5DE5?style=for-the-badge&labelColor=000000" alt="No install" />

</div>

---

## ✨ Features

| Feature | Detail |
|---|---|
| 🖥️ Works from screen share alone | Takes a screen, window or tab through the browser's `getDisplayMedia` |
| 🔍 On-screen OCR | Tesseract.js reads the text out of each frame (language data is loaded once) |
| ⚡ Automatic translation | Sends the recognized text to Google's translate endpoint and shows the result in an overlay |
| 🪟 Overlay HUD | Translation, direction, count and time in the top-right corner. `Alt+H` hides it |
| 🔁 Change detection | Skips the request when the text is identical to the previous frame |
| 🌐 Multi-language | 9 source languages (including auto-detect) · 8 target languages |
| ⌨️ Shortcuts | `ESC` stops, `Alt+H` toggles the overlay |

---

## 🧠 How it works

```mermaid
flowchart TD
    A["Start button"] --> B["getDisplayMedia<br/>choose screen/window/tab"]
    B --> C{"Share allowed?"}
    C -->|"cancelled"| Z["Stop · toast"]
    C -->|"allowed"| D["Attach stream to a video element"]
    D --> E{"OCR enabled?"}
    E -->|"yes"| F["Create the Tesseract worker<br/>load source language traineddata"]
    E -->|"no"| G["Start the translate loop"]
    F --> G
    G --> H["Copy the frame to canvas"]
    H --> I["Extract text with OCR"]
    I --> J{"Long enough?<br/>Different from last text?"}
    J -->|"no"| K["Wait, then next cycle"]
    J -->|"yes"| L["Google translate request<br/>sl=source · tl=target"]
    L --> M["Update overlay<br/>translation · count · time"]
    M --> K
    K --> N{"Still running?"}
    N -->|"yes"| H
    N -->|"no"| O["Stop the stream · hide overlay"]
```

### Design notes

1. **No server.** Capture, OCR and translation all happen in the browser. The screen video is never sent anywhere — only the **text** pulled out by OCR goes to the translate endpoint.
2. **The same screen is not translated twice.** It compares against `lastRaw` and skips the request when nothing changed, so leaving a static screen open does not pile up calls.
3. **The interval is scheduled, not fixed.** Each cycle is booked with `setTimeout`, so a slow OCR pass never overlaps the next request.
4. **Very short text is filtered out.** With the filter option on, anything under 5 characters is skipped, which cuts subtitle flicker and similar noise.
5. **It stops itself when sharing ends.** It listens for `ended` on `getVideoTracks()[0]`, so pressing the browser's "stop sharing" also tears the loop down.

---

## 🗂️ Structure

```text
Real-time-translator/
├── index.html   # UI · capture · OCR · translate loop · overlay (all logic)
└── README.md
```

---

## 🚀 Usage

1. Open <https://bigad2007.github.io/Real-time-translator/>. Nothing to install.
2. Pick the source and target language. Choose **auto-detect** if you are unsure.
3. Press **Start**, then choose the **window or tab** to translate in the browser's picker.
4. The first OCR run downloads the language data and takes a few seconds; progress shows in the status bar.
5. Translations appear in the overlay. `Alt+H` hides it, `ESC` stops.

> Sharing the whole screen means the browser window itself becomes OCR material. Picking just the window you want translated gives better results.

---

## ⚠️ Caveats

- OCR only reads **what is on screen**. Small type, low contrast and blurry video drop recognition rates sharply.
- Translation uses Google's public translate endpoint. If the response format changes or calls are throttled, it will fail.
- OCR language data is downloaded **once** from a CDN. With no network, OCR will not work.
- Browser security requires the user to **pick the share target**. It cannot start automatically.
- Some sites (YouTube and others) share as a black frame because of DRM.
- Translations are displayed only and never saved.

---

## 📄 License & disclaimer

- Copyright belongs to **Bigad**. Unauthorized copying and redistribution are not permitted.
- A personal study and research tool. No guarantee is given for translation accuracy or for the results of using it.

---

<div align="center">

### 🔗 Made by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b></sub>

</div>
