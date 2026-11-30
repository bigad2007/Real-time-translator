<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SCREEN%20TRANSLATOR&fontSize=46&fontColor=00F5D4&desc=Screen%20Share%20%C2%B7%20OCR%20%C2%B7%20Overlay%20%C2%B7%20No%20Install&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SCREEN TRANSLATOR" width="100%" />

# 🖥️ 화면 번역기

**번역이 안 되는 게임·영상·앱 화면을, 화면 공유 한 번으로 실시간 번역합니다.**

<a href="https://bigad2007.github.io/Real-time-translator/"><img src="https://img.shields.io/badge/바로_사용하기-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Tesseract.js_5-00F5D4?style=for-the-badge&logo=tesseract&logoColor=000000" alt="Tesseract.js" />
<img src="https://img.shields.io/badge/설치-불필요-9B5DE5?style=for-the-badge&labelColor=000000" alt="No install" />

</div>

---

## ✨ 핵심 기능

| 기능 | 설명 |
|---|---|
| 🖥️ 화면 공유만으로 동작 | 브라우저의 `getDisplayMedia`로 화면(또는 창·탭)을 받아 처리합니다 |
| 🔍 화면 OCR | Tesseract.js가 프레임에서 글자를 읽어냅니다 (최초 1회 언어 데이터 로딩) |
| ⚡ 자동 번역 | 읽은 텍스트를 Google 번역 엔드포인트로 보내 결과를 오버레이에 표시 |
| 🪟 오버레이 HUD | 화면 오른쪽 위에 번역문·방향·횟수·시각을 띄웁니다. `Alt+H`로 숨김/표시 |
| 🔁 변화 감지 | 직전 텍스트와 같으면 다시 번역하지 않아 호출을 아낍니다 |
| 🌐 다국어 | 원문 9종(자동 감지 포함) · 대상 언어 8종 |
| ⌨️ 단축키 | `ESC` 중지, `Alt+H` 오버레이 토글 |

---

## 🧠 작동 원리

```mermaid
flowchart TD
    A["번역 시작 버튼"] --> B["getDisplayMedia<br/>화면/창/탭 선택"]
    B --> C{"공유 허용?"}
    C -->|"취소"| Z["중지 · 안내 토스트"]
    C -->|"허용"| D["video 엘리먼트에 스트림 연결"]
    D --> E{"OCR 사용 켜짐?"}
    E -->|"예"| F["Tesseract 워커 생성<br/>원문 언어 traineddata 로드"]
    E -->|"아니오"| G["번역 루프 시작"]
    F --> G
    G --> H["프레임을 canvas 에 복사"]
    H --> I["OCR 로 텍스트 추출"]
    I --> J{"길이 ≥ 기준값?<br/>직전 텍스트와 다른가?"}
    J -->|"아니오"| K["대기 후 다음 주기"]
    J -->|"예"| L["Google 번역 요청<br/>sl=원문 · tl=대상"]
    L --> M["오버레이 갱신<br/>번역문 · 횟수 · 시각"]
    M --> K
    K --> N{"실행 중인가?"}
    N -->|"예"| H
    N -->|"아니오"| O["스트림 정지 · 오버레이 숨김"]
```

### 설계 포인트

1. **서버가 없습니다.** 화면 캡처도, OCR도, 번역도 모두 브라우저 안에서 일어납니다. 화면 영상은 어디로도 전송되지 않고, OCR로 뽑은 **텍스트만** 번역 엔드포인트로 갑니다.
2. **같은 화면을 두 번 번역하지 않습니다.** `lastRaw`와 비교해 변화가 없으면 요청을 건너뜁니다. 정지 화면을 오래 켜두어도 호출이 쌓이지 않습니다.
3. **간격을 직접 정합니다.** 루프는 `setTimeout`으로 다음 주기를 예약하는 방식이라, OCR 처리 시간이 길어져도 요청이 겹치지 않습니다.
4. **짧은 글자는 걸러냅니다.** 필터 옵션이 켜져 있으면 5자 미만 텍스트는 번역하지 않아 자막 깜빡임 같은 잡음을 줄입니다.
5. **공유가 끊기면 스스로 멈춥니다.** `getVideoTracks()[0]`의 `ended` 이벤트를 듣고 있어, 사용자가 브라우저의 "공유 중지"를 누르면 루프도 함께 정리됩니다.

---

## 🗂️ 구조

```text
Real-time-translator/
├── index.html   # UI · 화면 캡처 · OCR · 번역 루프 · 오버레이 (전체 로직)
└── README.md
```

---

## 🚀 사용법

1. <https://bigad2007.github.io/Real-time-translator/> 에 접속합니다. (설치 없음)
2. 원문 언어와 대상 언어를 고릅니다. 모르면 **자동 감지**를 선택하세요.
3. **번역 시작** → 브라우저가 묻는 화면 선택 창에서 번역할 **창 또는 탭**을 고릅니다.
4. 처음 OCR을 켜면 언어 데이터를 내려받느라 몇 초 걸립니다. 상태 표시줄에서 진행률을 볼 수 있습니다.
5. 오버레이에 번역문이 뜹니다. `Alt+H`로 숨기고, `ESC`로 중지합니다.

> 화면 전체를 공유하면 브라우저 창 자체도 OCR 대상이 됩니다. 번역할 창만 골라 공유하는 편이 정확합니다.

---

## ⚠️ 알아둘 점

- OCR은 **화면에 보이는 글자**만 읽습니다. 작은 글씨, 낮은 대비, 흐린 영상은 인식률이 크게 떨어집니다.
- 번역은 Google의 공개 번역 엔드포인트를 사용합니다. 응답 형식이 바뀌거나 호출이 제한되면 실패할 수 있습니다.
- OCR 언어 데이터는 CDN에서 **최초 1회** 내려받습니다. 네트워크가 막혀 있으면 OCR이 동작하지 않습니다.
- 브라우저 보안 정책상 화면 공유는 **사용자가 직접 선택**해야 합니다. 자동으로 시작할 수 없습니다.
- YouTube 등 일부 사이트는 화면 공유 시 검은 화면으로 나올 수 있습니다(DRM 보호).
- 번역 결과는 화면에만 표시되고 저장되지 않습니다.

---

## 📄 라이선스 & 면책

- 저작권은 **비가드(Bigad)** 에게 있습니다. 무단 복제·재배포를 금합니다.
- 개인 학습·연구용 도구입니다. 번역 정확도와 사용 결과에 대해 보증하지 않습니다.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>

<details>
<summary><b>🇺🇸 English summary</b></summary>

### Screen Translator

Translate anything you can see but can't copy — a game UI, a video, an app window — by sharing that window with the browser.

**How it works** — `getDisplayMedia` captures the chosen window into a `<video>`. Every interval the frame is drawn to a canvas and read by **Tesseract.js** (language data downloaded once). If the extracted text is long enough and differs from the previous frame, it goes to Google's public translate endpoint and the result appears in a floating overlay. Nothing but the recognized text leaves the browser; the screen capture stays local.

**Use** — open the page, pick source/target language, press start, choose the window to share. `ESC` stops, `Alt+H` hides the overlay.

**Caveats** — OCR struggles with small, low-contrast, or blurry text; DRM-protected players (e.g. some YouTube content) share as a black frame.

</details>
