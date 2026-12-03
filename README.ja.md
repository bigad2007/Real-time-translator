<div align="center">

[English](README.md) · [한국어](README.ko.md) · **日本語** · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SCREEN%20TRANSLATOR&fontSize=46&fontColor=00F5D4&desc=%E7%94%BB%E9%9D%A2%E5%85%B1%E6%9C%89%20%C2%B7%20OCR%20%C2%B7%20%E3%82%AA%E3%83%BC%E3%83%90%E3%83%BC%E3%83%AC%E3%82%A4%20%C2%B7%20%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E4%B8%8D%E8%A6%81&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SCREEN TRANSLATOR" width="100%" />

# 🖥️ 画面翻訳ツール

**コピーできないゲーム・動画・アプリの画面を、画面共有一回でリアルタイムに翻訳します。**

<a href="https://bigad2007.github.io/Real-time-translator/"><img src="https://img.shields.io/badge/%E3%81%99%E3%81%90%E4%BD%BF%E3%81%86-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Tesseract.js_5-00F5D4?style=for-the-badge&logo=tesseract&logoColor=000000" alt="Tesseract.js" />
<img src="https://img.shields.io/badge/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E4%B8%8D%E8%A6%81-9B5DE5?style=for-the-badge&labelColor=000000" alt="No install" />

</div>

---

## ✨ 主な機能

| 機能 | 説明 |
|---|---|
| 🖥️ 画面共有だけで動く | ブラウザの `getDisplayMedia` で画面（またはウィンドウ・タブ）を受け取って処理 |
| 🔍 画面上の OCR | Tesseract.js がフレームから文字を読み取ります（言語データは初回のみ読み込み） |
| ⚡ 自動翻訳 | 読み取ったテキストを Google 翻訳エンドポイントへ送り、結果をオーバーレイに表示 |
| 🪟 オーバーレイ HUD | 画面右上に訳文・方向・回数・時刻を表示。`Alt+H` で表示切替 |
| 🔁 変化検出 | 直前のテキストと同じなら翻訳し直さず、呼び出しを節約 |
| 🌐 多言語 | 原文9言語（自動検出を含む）・翻訳先8言語 |
| ⌨️ ショートカット | `ESC` 停止、`Alt+H` オーバーレイ切替 |

---

## 🧠 仕組み

```mermaid
flowchart TD
    A["翻訳開始ボタン"] --> B["getDisplayMedia<br/>画面/ウィンドウ/タブを選択"]
    B --> C{"共有を許可?"}
    C -->|"キャンセル"| Z["停止・案内トースト"]
    C -->|"許可"| D["video 要素にストリームを接続"]
    D --> E{"OCR 使用中?"}
    E -->|"はい"| F["Tesseract ワーカー生成<br/>原文言語の traineddata を読み込み"]
    E -->|"いいえ"| G["翻訳ループ開始"]
    F --> G
    G --> H["フレームを canvas にコピー"]
    H --> I["OCR でテキスト抽出"]
    I --> J{"長さが基準以上?<br/>直前のテキストと違う?"}
    J -->|"いいえ"| K["待機して次の周期へ"]
    J -->|"はい"| L["Google 翻訳リクエスト<br/>sl=原文・tl=翻訳先"]
    L --> M["オーバーレイ更新<br/>訳文・回数・時刻"]
    M --> K
    K --> N{"実行中?"}
    N -->|"はい"| H
    N -->|"いいえ"| O["ストリーム停止・オーバーレイ非表示"]
```

### 設計のポイント

1. **サーバーがありません。** 画面キャプチャも OCR も翻訳も、すべてブラウザ内で起きます。画面映像はどこにも送られず、OCR で抜き出した**テキストだけ**が翻訳エンドポイントへ行きます。
2. **同じ画面を二度翻訳しません。** `lastRaw` と比べて変化がなければリクエストを飛ばします。静止画面を長く開いても呼び出しは溜まりません。
3. **間隔は自分で決めます。** ループは `setTimeout` で次の周期を予約する方式なので、OCR に時間がかかってもリクエストが重なりません。
4. **短い文字列は捨てます。** フィルターが有効なら5文字未満は翻訳せず、字幕のちらつきなどのノイズを減らします。
5. **共有が切れると自分で止まります。** `getVideoTracks()[0]` の `ended` イベントを監視しているので、ブラウザの「共有を停止」を押すとループも片付きます。

---

## 🗂️ 構成

```text
Real-time-translator/
├── index.html   # UI・画面キャプチャ・OCR・翻訳ループ・オーバーレイ（全ロジック）
└── README.md
```

---

## 🚀 使い方

1. <https://bigad2007.github.io/Real-time-translator/> を開きます（インストール不要）。
2. 原文言語と翻訳先言語を選びます。わからなければ**自動検出**を。
3. **翻訳開始** → ブラウザの選択画面で翻訳したい**ウィンドウまたはタブ**を選びます。
4. 初回の OCR は言語データのダウンロードで数秒かかります。ステータスバーに進捗が出ます。
5. オーバーレイに訳文が出ます。`Alt+H` で隠し、`ESC` で停止します。

> 画面全体を共有するとブラウザのウィンドウ自体も OCR の対象になります。翻訳したいウィンドウだけを選ぶほうが正確です。

---

## ⚠️ 注意点

- OCR は**画面に映っている文字**しか読みません。小さい文字、低いコントラスト、ぼやけた映像は認識率が大きく落ちます。
- 翻訳は Google の公開翻訳エンドポイントを使います。応答形式が変わったり呼び出しが制限されたりすると失敗します。
- OCR の言語データは CDN から**初回1回だけ**ダウンロードします。ネットワークが塞がれていると OCR は動きません。
- ブラウザのセキュリティ上、画面共有は**ユーザーが自分で選ぶ**必要があります。自動では始められません。
- YouTube など一部のサイトは DRM 保護のため、画面共有すると黒い画面になります。
- 翻訳結果は画面に表示されるだけで、保存はされません。

---

## 📄 ライセンス・免責

- 著作権は **Bigad** にあります。無断複製・再配布を禁じます。
- 個人の学習・研究用ツールです。翻訳の正確さや利用結果について保証しません。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b></sub>

</div>
