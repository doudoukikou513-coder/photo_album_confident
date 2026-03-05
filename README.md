# 📷 Photo Album — A4 PDF

> Create beautiful photo albums directly in your browser and export them as A4 PDF files.  
> Chrome extension · 13 languages · 100% local · No account required

---

## ✨ Features

- **Drag & drop** photos into customizable page layouts
- **6 grid options** per page: 1, 2, 3, 4, 6 or 9 photos
- **Resizable cells** — drag the separators between slots to adjust proportions freely
- **Image editor** — crop, rotate and resize each photo individually
- **16 page frame styles** — Classic, Elegant, Vintage, Modern, Cinema, Luxury, Watercolor, Zigzag, Dots, Flowers, Hearts, Stars, Polaroid, Kraft, Festive, Nature
- **21 image frame styles** — White, Brown, Gold, Silver, Neon, Film, Polaroid, Lace, Washi tape, Scrapbook, Ornate, Sepia, Shadow, Rounded, Gradient…
- **Custom colors** for page background and image background
- **Undo / Redo** (Ctrl+Z / Ctrl+Y)
- **Drag to reorder** photos within a page
- **Move pages** up and down
- **Export to A4 PDF** — fully generated in the browser, no server involved
- **Contact / Feedback** form powered by Web3Forms
- **13 languages** — FR, EN, ES, PT, DE, IT, NO, RU, UK, ID, HI, ZH, AR

---

## 🌐 Supported Languages

| Flag | Language | Code |
|------|----------|------|
| 🇫🇷 | Français | `fr` |
| 🇬🇧 | English | `en` |
| 🇪🇸 | Español | `es` |
| 🇧🇷 | Português | `pt` |
| 🇩🇪 | Deutsch | `de` |
| 🇮🇹 | Italiano | `it` |
| 🇳🇴 | Norsk | `no` |
| 🇷🇺 | Русский | `ru` |
| 🇺🇦 | Українська | `uk` |
| 🇮🇩 | Indonesia | `id` |
| 🇮🇳 | हिन्दी | `hi` |
| 🇨🇳 | 中文 | `zh` |
| 🇸🇦 | العربية | `ar` |

---

## 🚀 Installation (Development)

1. Download or clone this repository
2. Open Chrome and navigate to `chrome://extensions`
3. Enable **Developer mode** (toggle in the top-right corner)
4. Click **Load unpacked**
5. Select the `album2/` folder
6. The extension opens automatically on the next Chrome launch

---

## 🗂 Project Structure

```
album2/
├── manifest.json          # Manifest V3 — extension configuration
├── background.js          # Service worker — opens app on install/startup
├── newtab.html            # Main app HTML shell
├── css/
│   └── app.css            # All styles
├── js/
│   └── app.js             # All logic (translations, frames, state, PDF, editor)
├── icons/
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
└── _locales/              # Chrome i18n (name + description per language)
    ├── fr/messages.json
    ├── en/messages.json
    ├── es/messages.json
    ├── pt_BR/messages.json
    ├── de/messages.json
    ├── it/messages.json
    ├── no/messages.json
    ├── ru/messages.json
    ├── uk/messages.json
    ├── id/messages.json
    ├── hi/messages.json
    ├── zh_CN/messages.json
    └── ar/messages.json
```

---

## 🏗 Architecture

The entire application is a **single-file JavaScript module** (`js/app.js`) with no external dependencies.

### Key modules inside `app.js`

| Module | Description |
|--------|-------------|
| `STR` | All translated strings (13 languages × ~50 keys) |
| `PGF` | Page frame definitions (16 styles) |
| `IMF` | Image frame definitions (21 styles) |
| `drawPF()` | Canvas renderer for page frames |
| `drawIF_bg()` | Canvas renderer — frame background (drawn *before* image) |
| `drawIF()` | Canvas renderer — frame overlay (drawn *after* image) |
| `renderPage()` | Full page renderer using HTML5 Canvas |
| `drawImgInCell()` | Draws a transformed image (crop + resize + rotate) clipped to a cell |
| `openEditor()` | Image editor modal (crop, rotate, resize) |
| `exportPDF()` | Pure-JS A4 PDF generator (no library) |
| `sendContact()` | Sends feedback via Web3Forms fetch API |
| `maybeShowRating()` | Non-intrusive rating nudge logic |

### PDF generation

The PDF is built from scratch using raw binary in JavaScript:
- Pages are rendered to `<canvas>` at 2.5× scale (≈ 595 × 841 pt at screen DPI)
- Each canvas is exported as JPEG (quality 0.9) via `toDataURL`
- A valid PDF 1.4 binary is assembled manually (xref table, stream objects, DCTDecode JPEG images)
- The result is downloaded as a `Blob` — **no server, no library**

### State management

```js
A = {
  lang,        // current language code
  pages,       // Array<Array<imageId|null>> — slots per page
  grids,       // Array<number> — slot count per page (1/2/3/4/6/9)
  pgF,         // Array<number> — page frame index per page
  imF,         // Array<number> — image frame index per page
  pgCol,       // Array<string> — page background color per page
  cellCol,     // Array<string> — cell background color per page
  cellSizes,   // Array<{col:[], row:[]}|null> — custom cell ratios per page
  tr,          // Object — image transforms keyed "pageIdx,slotIdx"
  cur,         // number — currently selected page index
}
```

Undo/redo uses a **deep-copy snapshot stack** (max 30 entries).

---

## 🔒 Privacy

- **No data collection** — all processing happens locally in the browser
- **No analytics**, no advertising, no third-party cookies
- **localStorage** is used only for language preference and anonymous usage counters (rating reminder)
- The contact form uses [Web3Forms](https://web3forms.com) — only triggered by explicit user action

→ See full [Privacy Policy](privacy-policy.html)

---

## 🛠 Configuration

### Rating reminder

In `js/app.js`, adjust the constants near the top of the rating section:

```js
const STORE_URL        = 'https://chromewebstore.google.com/detail/your-extension-id/';
const EXPORT_THRESHOLD = 3;   // show after N exports
const OPEN_THRESHOLD   = 6;   // or after N opens
const LATER_DAYS       = 7;   // re-show after N days if "Later" clicked
```

### Contact form

The Web3Forms access key is set directly in `sendContact()`:

```js
access_key: '85f23034-8af3-446b-9bdd-2a6d63eb97a3'
```

Replace with your own key from [web3forms.com](https://web3forms.com).

---

## 📦 Build & Package

No build step required. To create a ZIP for Chrome Web Store submission:

```bash
zip -r photo-album-extension.zip album2/
```

Make sure the ZIP contains the `album2/` folder at root level (not its contents directly).

---

## 📋 Permissions

| Permission | Reason |
|------------|--------|
| `chrome_url_overrides.newtab` | *(removed)* — app opens via toolbar icon / startup only |
| `host_permissions: api.web3forms.com` | Optional contact form submission |

No `tabs`, `storage`, `history`, `cookies` or any sensitive permissions are requested.

---

## 🧩 Browser Compatibility

| Browser | Status |
|---------|--------|
| Chrome 109+ | ✅ Fully supported |
| Edge (Chromium) | ✅ Compatible |
| Brave | ✅ Compatible |
| Firefox | ❌ Not supported (Manifest V3 differences) |
| Safari | ❌ Not supported |

---

## 📄 License

MIT — free to use, modify and distribute.

---

*Made with ❤️ · Photo Album — A4 PDF · 2025*
