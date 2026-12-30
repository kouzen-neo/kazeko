<div align="center">
  <img src="docs/assets/app_icon.png" width="100" alt="Kazeko Logo" />
  <h1>Kazeko</h1>

  <p>
    <a href="https://github.com/kouzen-neo/kazeko/releases"><img src="https://img.shields.io/github/v/release/kouzen-neo/kazeko?style=for-the-badge&color=teal" alt="Latest Release"></a>
    <a href="https://developer.android.com"><img src="https://img.shields.io/badge/Android-API%2026%2B-3DDC84.svg?style=for-the-badge&logo=android&logoColor=white" alt="Android SDK"></a>
    <a href="https://ai.google.dev/edge/litert"><img src="https://img.shields.io/badge/Google_LiteRT-GPU_Accelerated-4285F4.svg?style=for-the-badge&logo=google&logoColor=white" alt="LiteRT"></a>
    <a href="https://opencv.org/"><img src="https://img.shields.io/badge/OpenCV-v4.10.0-5C3EE8.svg?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV"></a>
  </p>

  <p>
    <a href="README.md"><img src="https://img.shields.io/badge/EN-0078D4.svg?style=for-the-badge" alt="English"></a>
    <a href="README.id.md"><img src="https://img.shields.io/badge/ID-6e7681.svg?style=for-the-badge" alt="Bahasa Indonesia"></a>
  </p>
</div>

Kazeko is a native Android application for automatic manga and comic translation. It detects speech bubbles on-page using on-device AI, translates text using your preferred LLM provider (or 100% offline via LiteRT on-device GPU models), erases original Japanese/Korean/Chinese text strokes, and renders natural, styled translations directly onto the page.

<div align="center">
  <table>
    <tr>
      <td align="center" width="20%"><b>Translate</b></td>
      <td align="center" width="20%"><b>Editor</b></td>
      <td align="center" width="20%"><b>Library</b></td>
      <td align="center" width="20%"><b>History</b></td>
      <td align="center" width="20%"><b>Settings</b></td>
    </tr>
    <tr>
      <td align="center" width="20%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/translate-dark.webp"><img src="docs/screenshots/translate.webp" width="100%" alt="Translate"></picture></td>
      <td align="center" width="20%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/editor-dark.webp"><img src="docs/screenshots/editor.webp" width="100%" alt="Editor"></picture></td>
      <td align="center" width="20%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/library-dark.webp"><img src="docs/screenshots/library.webp" width="100%" alt="Library"></picture></td>
      <td align="center" width="20%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/history-dark.webp"><img src="docs/screenshots/history.webp" width="100%" alt="History"></picture></td>
      <td align="center" width="20%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/settings-dark.webp"><img src="docs/screenshots/settings.webp" width="100%" alt="Settings"></picture></td>
    </tr>
  </table>
  <sub>Comic pages in the screenshots: Blue Archive © NEXON Games &amp; Yostar, shown only to demonstrate the app. Kazeko is not affiliated with them.</sub>
</div>

---

## Highlights & Features

- **Wide Input Formats**: Translate single images, whole folders, multi-image selections, archives (ZIP / CBZ / EPUB), and PDF documents — with **PDF in → translated PDF out**.
- **100% Offline On-Device AI (Google LiteRT)**: Translate without internet or API keys using native Qualcomm Adreno OpenCL GPU acceleration (Gemma 4, Qwen 3, Gemma 3).
- **Multi-Cloud LLM Support**: Google Gemini, Anthropic (Claude), OpenAI (GPT), OpenRouter, Zen, OpenCode Go, or any custom OpenAI-compatible endpoint (Ollama, LM Studio, LocalAI, vLLM).
- **Google Translate, Bing, Yandex, and DeepL (no key)**: on-device OCR, then machine translation; they back each other up, then any provider with a key. Fast, but without the story's context. The welcome tour offers Google Gemini first and Google Translate as the choice without a key (less accurate). These are free web endpoints, not official APIs.
- **Google Translate offline (ML Kit)**: download the target language once (35-50 MB each, plus the comic's language unless it is English) in Settings > Translation. It needs no internet, key or limit and takes over when no other translator answers. The stiffest choice: every line goes through English on its own.
- **On-Device Bubble and Text Detection**: Kazeru Fast (in the app) or Kazeru Accurate (18 MB download) finds speech bubbles and text outside them in one pass, on the phone. The earlier YOLO detector, Kazeru Old, is an optional 52 MB download.
- **Multi-Script Local OCR**: ML Kit text recognition for Japanese, Latin, Korean, and Chinese with free-text region detection. Pages in other scripts (Cyrillic, Arabic, Thai) are detected after the run and a notice suggests Vision mode.
- **English and Indonesian Interface**: follows the language of the phone, or pick one in Settings > Appearance.
- **Intelligent Typography & Inpainting**: Hayai (in the app) or LaMa (optional download) on artwork and multi-core OpenCV inpainting on flat bubbles, with diamond-shaped elliptical text wrapping, optical vertical centering, and syllable hyphenation.
- **In-App Reader & Touch-up Editor**: View translated results in single-page or continuous webtoon mode, and tap any bubble to edit text directly.
- **Touch-up Editor for Phones**: Six tools (Select, Brush, Inpaint, Text, Bubble, Picture) with compact panels that scroll. Inpaint or restore the original with a brush, or restore the whole page at once; draw speech bubbles with a draggable tail; add pictures and crop, rotate, fade or reorder them against the text (PRO).
- **Manual Pages**: Letter pages by hand without translating: pick images from Gallery or Files, or a PDF, CBZ, ZIP or EPUB, and move between the pages with arrows that save as you go.
- **Boxes to Check**: a finished chapter lists the boxes with text that does not fit, is missing or came out very small; a tap opens the editor on that box.
- **Export**: pages as ZIP, CBZ for comic readers, or PDF, with a choice of quality and page width.
- **Project Files**: export pages from History or the Library as one `.kz` project and go on editing them in Kazeru on a computer, or open a project from Kazeru here (Manual > Files, or "Open with"; `.kzrs` files from older versions too). Text boxes, bubbles and pictures stay editable; what only Kazeru can show, such as text effects, is kept for the way back.
- **Fonts**: 22 bundled comic fonts (OFL or Apache licensed, Dekko by default). Pick the lettering font from the Font chip on the Translate screen (it applies to single files and batches) with a live preview, or per bubble in the editor. Import `.ttf`, `.otf`, `.ttc` or `.woff` fonts, or a ZIP bundle of them (folders and ZIPs inside are searched).
- **Library**: translated chapters filed by title as a grid of covers. Chapters sent from Kazetsumi keep their manga title, chapter name and cover; other runs are filed by the name you give them in History. Any cover can be replaced with a picture of your own. Long-press a title to select titles, then export them as one ZIP, PDF or project, or delete them. In History, runs from Kazetsumi show the manga title (or the chapter when no title was sent), and other runs show "Batch" and their time; a single page shows its file name. Chapters from Kazetsumi are saved in Download/KZKT under "Series - Chapter" instead of the date.
- **Instant PDF Reader**: Lazy-loaded page-by-page rendering for large translated PDF documents. Translated PDF pages can be edited from the reader and the PDF is rebuilt.
- **Glossary & Translation Memory**: Custom terminology dictionary to enforce character names and recurring terms.
- **Background Worker & Auto-Updater**: Translations continue in the background via WorkManager, with built-in auto-update checking for new GitHub releases.

---

## Download & Installation

Grab the latest APK directly from **[GitHub Releases](https://github.com/kouzen-neo/kazeko/releases/latest)**.

### Which APK should I download?

| APK Variant | Recommended Device |
|---|---|
| **`KZKT-arm64-v8a-*.apk`** | **Recommended for modern phones** (Snapdragon, Dimensity, Tensor, Exynos 64-bit). Smallest file size (~125 MB). |
| **`KZKT-armeabi-v7a-*.apk`** | Older 32-bit Android phones. |
| **`KZKT-x86_64-*.apk`** | 64-bit Android emulators (LDPlayer, BlueStacks, Waydroid) / ChromeOS. |
| **`KZKT-universal-*.apk`** | Compatible with all Android devices (larger file size). |

---

## Translation Pipeline

```text
[ Input image / manga page / PDF ]
           │
           ▼
[ 1. Kazeru Fast / Accurate (ONNX) ] ──> Finds bubbles and free text on-device
           │
           ▼
[ 2. Multi-Script OCR (ML Kit) ]    ──> Extracts text (Japanese, Korean, Chinese, Latin)
           │
           ▼
[ 3. LLM Translation ]              ──> LiteRT (Offline GPU) / Gemini / Claude / GPT
           │
           ▼
[ 4. OpenCV Inpainting & Masking ]  ──> Erases original text strokes cleanly
           │
           ▼
[ 5. Dynamic Diamond Text Render ]  ──> Renders styled, wrapped translation
           │
           ▼
[ Output in /Download/KZKT/ ]       ──> Saved to gallery & history instantly
```

---

## Privacy & Security

- **Encrypted Credentials**: All API keys and tokens are encrypted on-device using Android Keystore and hardware-backed AES-GCM encryption.
- **Local AI Privacy**: When using the LiteRT provider, on-device detection, and ML Kit OCR, all processing occurs 100% on your device with zero network traffic.

---

## Open-Source Acknowledgments

Kazeko is made possible by open-source technologies and community projects:

- [Google AI Edge LiteRT](https://ai.google.dev/edge/litert) for on-device LLM acceleration.
- [OpenCV Android SDK](https://opencv.org/) for computer vision and inpainting.
- [ONNX Runtime](https://onnxruntime.ai/) for the detectors, Hayai and LaMa.
- [Google ML Kit](https://developers.google.com/ml-kit) for text recognition.

---

## Community

Questions, bugs and ideas: [Discord](https://discord.gg/ghD2aAU6nM) or [Facebook](https://www.facebook.com/yannkiniku).

---

## Support

<a href="https://ko-fi.com/kouzenakashi"><img src="https://ko-fi.com/img/githubbutton_sm.svg" height="36" alt="Support me on Ko-fi"></a>
<a href="https://github.com/kouzen-neo/kouzen-neo/blob/main/images/qris.png"><img src="https://raw.githubusercontent.com/kouzen-neo/kouzen-neo/main/images/qris-button.png" height="36" alt="Support with QRIS (Indonesia)"></a>

Donations do not include a Pro code; Pro is sold on the [website](https://kazeko.kouzen.my.id/supporter/).
