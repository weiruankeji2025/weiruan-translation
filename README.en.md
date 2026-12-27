> 🌐 [中文](README.md) | **English**

# WeiRuan Tech — Smart Translator

> 🚀 A multi-engine translation tool, available as a userscript and as a Chrome extension

![Version](https://img.shields.io/badge/version-1.1.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Userscript](https://img.shields.io/badge/Userscript-Tampermonkey-orange)
![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-green)

## 📦 Two versions

|  | 🔧 Userscript | 🚀 Chrome extension |
|---|---|---|
| File | `weiruan-translator.user.js` | `chrome-extension/` |
| Browsers | All browsers | Chromium-based |
| Install | Needs Tampermonkey | Load directly, no Tampermonkey |
| Highlights | Simple to install, code easy to tweak; good for technical users | Better performance and stability, full settings UI; good for general users |

**Which to choose:** Chrome/Edge → Chrome extension; Firefox/Safari, or Tampermonkey already installed → userscript; don't want extra tools → Chrome extension.

## 🆚 Version comparison

| Feature | Userscript | Chrome extension |
|------|-----------|-------------|
| Selection translation | ✅ | ✅ |
| Multi-engine comparison | ✅ | ✅ |
| Keyboard shortcut | ✅ | ✅ (customizable) |
| Subtitle translation | ✅ | ✅ |
| Tech-style UI | ✅ | ✅ |
| Context menu | ❌ | ✅ |
| Dedicated settings page | ❌ | ✅ |
| Settings sync | ❌ | ✅ |
| Usage statistics | ❌ | ✅ |
| Installation | Needs Tampermonkey | Direct |
| Browser support | All | Chromium-based |
| Performance | Good | Better |

## ✨ Features

### 🎯 Core
- **Selection translation** — select any text to translate; `Alt + Q` triggers it quickly
- **Multi-engine comparison** — Google Translate and MyMemory results shown side by side
- **Image OCR translation** — right-click an image to recognize and translate its text (in development)
- **Automatic subtitle translation** — real-time subtitle translation on video sites such as YouTube and Netflix
- **One-click copy** — click a result to copy it to the clipboard

### 🎨 Interface
- Tech-style UI: gradients, frosted glass, flowing-light animation
- Dark theme for night use
- Draggable panel that doesn't block content
- Responsive layout, mobile-friendly

### ⚡ Performance
- Completely free, using free APIs — no payment needed
- Parallel requests to multiple engines, results in about a second
- Smart caching of subtitle translations to cut repeat requests
- Lightweight: plain JavaScript, no external libraries

## 📦 Installation

### Userscript version

1. Install Tampermonkey for your browser: [Chrome/Edge](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) / [Firefox](https://addons.mozilla.org/firefox/addon/tampermonkey/) / [Safari](https://apps.apple.com/app/tampermonkey/id1482490089)
2. Open the script file `weiruan-translator.user.js`; Tampermonkey detects it and shows the install page
3. Click "Install"; the script then appears in Tampermonkey's list
4. On any web page: select text and the translation panel pops up; `Alt + Q` translates quickly; subtitle translation can be toggled from the Tampermonkey menu ("切换字幕自动翻译")

Userscript settings (Tampermonkey menu): "设置目标语言" (set target language), "切换字幕自动翻译" (toggle automatic subtitle translation), "关于翻译助手" (about).

### Chrome extension version

> Note: since v1.1.0 the extension ships with its icons (`chrome-extension/icons/icon16.png`, `icon48.png`, `icon128.png`), so no placeholder icons need to be prepared. For custom icons, see `chrome-extension/icons/ICON_GUIDE.md`.

1. Open `chrome://extensions/` in Chrome
2. Turn on "Developer mode" (top right)
3. Click "Load unpacked"
4. Select this project's `chrome-extension` folder
5. After installation: select text to translate; `Alt + Q` for quick translation (customizable at `chrome://extensions/shortcuts`); right-click selected text → "翻译选中文本" (Translate selected text); click the toolbar icon for quick settings; enable subtitle translation in the extension settings

Extension settings: quick settings via the toolbar icon; advanced settings via right-click icon → Options; custom shortcut at `chrome://extensions/shortcuts`; test page via the extension icon → "测试页面".

Full documentation: [Chrome extension guide](chrome-extension/README.md) · [Installation comparison guide](CHROME_EXTENSION_GUIDE.md)

### Usage (both versions)

1. **Selection**: select text on a page → the panel pops up with results from multiple engines → click a result to copy it
2. **Shortcut**: select text → press `Alt + Q` (customizable) → the panel appears immediately
3. **Context menu** (Chrome extension only): select text → right-click → "翻译选中文本"

## 🎮 Shortcuts

| Shortcut | Action | Userscript | Extension |
|-------|--------|--------|--------|
| `Alt + Q` | Translate selected text | ✅ | ✅ |
| Click a result | Copy to clipboard | ✅ | ✅ |
| Drag title bar | Move the panel | ✅ | ✅ |
| Click × | Close the panel | ✅ | ✅ |
| Context menu | Quick translate | ❌ | ✅ |

Customizing the shortcut: userscript — edit the `hotkey` config in the script; Chrome — `chrome://extensions/shortcuts`.

## ⚙️ Settings

**Userscript** (Tampermonkey menu): target language (Chinese, English, Japanese, Korean, French, German, Spanish, etc.), subtitle translation toggle, about/version.

**Chrome extension — quick settings** (toolbar icon): enable/disable translation, target language (10+ languages), subtitle translation toggle, usage tips.

**Chrome extension — advanced settings** (right-click icon → Options): target language (15 languages), subtitle translation, translation hints, shortcut guidance, theme colors (tech blue / violet / emerald), usage statistics (total / today / most-used engine), about/version, config export/import/reset.

## 🔧 Supported sites

In principle all websites, with particular attention to: news (BBC, CNN, NYTimes, etc.), technical docs (GitHub, StackOverflow, MDN, etc.), social media (Twitter, Reddit, Facebook, etc.), video sites (YouTube, Netflix, Bilibili, etc.) and e-commerce (Amazon, eBay, AliExpress, etc.).

## 🌐 Translation engines

| Engine | Description | Notes |
|------|------|------|
| 🌐 Google Translate | Google Translate API | High accuracy, most languages |
| 📚 MyMemory | MyMemory Translation | Free, with a daily quota (about 1,000 words/day anonymously); the panel clearly says so when the quota runs out |

> ⚠️ **The Bing engine was removed in v1.1.0**: the `www.bing.com/translator/api/translate/v1` endpoint it used now returns 404, and the old fallback to MyMemory produced duplicate results. LibreTranslate public instances were evaluated as a replacement, but no usable key-free instance could be verified, so no unverified endpoint was wired in; a third engine may return if a stable free endpoint is found.

Engines are queried in parallel for comparison; the source language is detected automatically; if one engine fails or its quota is exhausted, the panel says so explicitly without affecting the other results.

## 🛠️ Advanced configuration

Userscript: edit the `CONFIG` object in the script file:

```javascript
const CONFIG = {
    hotkey: 'altKey+KeyQ',              // Shortcut
    autoTranslateSubtitle: false,       // Auto-translate subtitles
    showTranslationCount: 2,            // Number of results shown
    targetLang: 'zh-CN',                // Target language
    theme: {                            // Theme colors
        primary: '#00d9ff',
        secondary: '#667eea',
        // ... more color options
    }
};
```

Shortcut values include `altKey+KeyQ` (Alt + Q), `ctrlKey+KeyT`, `shiftKey+KeyE`, `altKey+KeyA`.

Chrome extension: adjust everything visually in the Options page (saved and synced automatically); export/import the JSON config there; or edit `CONFIG` in `chrome-extension/scripts/content.js` and reload the extension at `chrome://extensions/`.

## 🔒 Privacy

- Runs locally, collects no user data
- Connects directly to the translation APIs, with no third-party server in between
- Does not upload browsing history or personal information
- Open source — audit it yourself

## 🐛 FAQ

**Q: The translation panel doesn't pop up?** Check that text is actually selected (longer than 1 character), refresh the page, and confirm the extension/script is enabled.

**Q: An engine shows "translation failed"?** Network issue or a temporary API limit; other engines still work. Retry later.

**Q: MyMemory says today's free quota is used up?** The anonymous free quota is about 1,000 words/day (per IP) and resets the next day; meanwhile, rely on the Google result.

**Q: How do I change the target language?** Userscript: Tampermonkey menu → set target language. Chrome: click the extension icon → choose the target language.

**Q: Subtitle translation doesn't work?** Userscript: Tampermonkey menu → toggle automatic subtitle translation. Chrome: enable automatic video-subtitle translation in the extension settings.

**Q: Can I add more engines?** Yes — add a method to the `TranslationEngine` class in the code.

**Q: The userscript won't install / conflicts?** Confirm Tampermonkey is installed and your browser is supported; temporarily disable other translation scripts to test for conflicts.

**Q: The extension won't load?** Check you selected the `chrome-extension` folder, that the icon files exist (`icon16/48/128.png`), and the error message / `manifest.json` format.

**Q: The shortcut doesn't work?** Check `chrome://extensions/shortcuts`; it may conflict with another extension — try a different shortcut.

**Q: Settings won't save?** Confirm `manifest.json` declares the `storage` permission and Chrome sync is enabled.

**Q: Translation API requests fail?** Check `host_permissions` in `manifest.json` and the background service worker logs.

**Q: Can both versions be used together?** They can both be installed, but enabling only one is recommended to avoid conflicts.

## 📝 Changelog

### v1.1.0 (2026-12-21)
- **Bing engine removed**: its endpoint returns 404 and the old MyMemory fallback duplicated results; now Google + MyMemory (LibreTranslate public instances could not be verified, so not integrated)
- **MyMemory quota notice**: quota exhaustion (responseStatus 429 / quotaFinished / warning text) is detected and shown clearly in the panel instead of displaying the English warning as a translation
- **Chrome extension icons completed**: added `chrome-extension/icons/icon16.png`, `icon48.png`, `icon128.png`
- Cleaned up unused declarations: removed bing/youdao `@connect` in the userscript and Bing `host_permissions` in the extension

### v1.0.0
First release, both versions together. Userscript: selection translation, Google/Bing/MyMemory engines, subtitle translation (YouTube, Netflix, etc.), tech-style UI, `Alt+Q` shortcut, draggable panel, one-click copy, caching, free with no API key, 600+ lines of plain JavaScript. Chrome extension: Manifest V3, service worker background, popup and full options page, context menu, native shortcuts, Chrome-account settings sync, usage statistics, theme colors, config export/import, 3,000+ lines, for Chrome/Edge and other Chromium browsers.

## 🤝 Contributing

Issues and Pull Requests are welcome: fork, create a feature branch, commit, push, open a PR. Userscript development: edit `weiruan-translator.user.js` and reload it in Tampermonkey. Extension development: edit `chrome-extension/`, reload at `chrome://extensions/`, follow the [Chrome extension docs](https://developer.chrome.com/docs/extensions/) and Manifest V3.

TODO highlights: image OCR via Tesseract.js, more free engines (DeepL, Baidu, Tencent, etc.), translation history, text-to-speech, vocabulary book, more subtitle sites, PDF translation; Chrome Web Store release, offline cache, multi-language UI.

## 📄 License

[MIT License](LICENSE)

## 📚 Documentation

- [This README](README.md) — overview and quick start
- [Chrome extension documentation](chrome-extension/README.md)
- [Installation comparison guide](CHROME_EXTENSION_GUIDE.md)
- [Icon guide](chrome-extension/icons/ICON_GUIDE.md) · [Test page](demo.html)
- External: [Chrome extension docs](https://developer.chrome.com/docs/extensions/) · [Tampermonkey docs](https://www.tampermonkey.net/documentation.php) · [Manifest V3 migration guide](https://developer.chrome.com/docs/extensions/mv3/intro/)

## 📊 Project structure

```
weiruan-translation/
├── weiruan-translator.user.js      # Userscript version
├── demo.html                       # Test page
├── README.md                       # This file
├── CHROME_EXTENSION_GUIDE.md       # Installation comparison guide
└── chrome-extension/               # Chrome extension version
    ├── manifest.json
    ├── README.md
    ├── demo.html
    ├── icons/                      # icon16/48/128.png, ICON_GUIDE.md
    ├── scripts/                    # background.js, content.js, content.css
    ├── popup/                      # popup.html/css/js
    └── options/                    # options.html/css/js
```

---

Made with ❤️ by **WeiRuan Tech** — pick the version that fits you and start translating.
