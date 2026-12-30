<div align="center">

# QRCraft

**Zero-build, minimalist Thai-interface web tool to generate, customize, export (PNG/SVG), and scan QR codes across 15 payload formats.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2DD4BF?style=flat-square&logo=github&logoColor=white)](https://zhermos.github.io/QR/)
[![HTML5](https://img.shields.io/badge/HTML5-Zero_Build-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Formats](https://img.shields.io/badge/QR_Formats-15_Types-6366F1?style=flat-square)](#supported-qr-formats)
[![License](https://img.shields.io/badge/License-ISC-111827?style=flat-square)](https://opensource.org/licenses/ISC)

<p>
  <a href="https://zhermos.github.io/QR/">Live Demo</a> &middot;
  <a href="#overview">Overview</a> &middot;
  <a href="#architecture">Architecture</a> &middot;
  <a href="#quick-start">Quick Start</a> &middot;
  <a href="#deployment">Deployment</a> &middot;
  <a href="#testing">Testing</a> &middot;
  <a href="#limitations">Limitations</a> &middot;
  <a href="#references">References</a>
</p>

</div>

---

## Overview

**QRCraft** (`QRCraft.io`) is a lightweight, zero-build single-page web application with a clean Thai interface for creating, styling, exporting, and decoding QR codes directly in the browser. It supports **15 structured payload formats**—from URLs, Wi-Fi credentials, and vCards to PDFs, images, videos, calendar events, and GPS locations—using locally bundled `qrcode.min.js` and `lucide.min.js` libraries with no server-side build step required.

> **Live Demo:** [https://zhermos.github.io/QR/](https://zhermos.github.io/QR/)

### Key Features

- **15 Structured QR Payload Tabs:** Generates standards-compliant payloads for URL, PDF, Image, Video, Plain Text, Wi-Fi, vCard, Email, SMS, Phone (`tel`), WhatsApp, Social profiles, Crypto addresses, Calendar Event (`vCalendar`), and Geo Location (with browser Geolocation API lookup).
- **Rich Media & Cloud Helpers:** Includes drag-and-drop file dropzones (`setupDropzone`), Google Drive link normalization (`normalizeGoogleDriveUrl`), YouTube ID extraction and embedded video preview (`extractYouTubeId`, `updateVideoEmbedPreview`), and optional cloud upload helper (`uploadFileToCloud`).
- **Visual Customization:** Synchronized foreground/background color pickers (`syncColorPicker`), centered custom logo overlay composited onto canvas (`drawLogoOnCanvas`), and live payload statistics (`updateStats`).
- **Dual Export & Clipboard Actions:** Instant high-resolution **PNG** download (`btn-download-png`), vector **SVG** export (`generateSVGString`, `btn-download-svg`), and one-click clipboard copy (`btn-copy`).
- **Built-In QR Scanner & Decoder:** Modal scanner (`btn-open-scanner`) with `jsQR` fallback (`fallbackToJsQR`) supporting direct copy, link launch, or loading decoded content back into the editor.
- **Bundled Core Assets:** Local copies of `qrcode.min.js` and `lucide.min.js` reduce external CDN failure points for core QR rendering and icons.

---

## Table of Contents

- [Overview](#overview)
  - [Key Features](#key-features)
- [Architecture](#architecture)
  - [Supported QR Formats](#supported-qr-formats)
  - [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Deployment](#deployment)
- [Testing](#testing)
- [Security & Privacy Notes](#security--privacy-notes)
- [Limitations](#limitations)
- [References](#references)
- [Author](#author)

---

## Architecture

```mermaid
flowchart LR
    A["15 Payload Tabs / Dropzones / GPS"] --> B["Payload Formatter (getQRData)"]
    B --> C["QR Renderer (qrcode.min.js)"]
    S["Color Pickers & Logo Upload"] --> D["Canvas Compositor (drawLogoOnCanvas)"]
    C --> D
    C --> E["SVG Serializer (generateSVGString)"]
    D --> F["PNG Download / Clipboard Copy"]
    E --> G["SVG Download"]
    H["Scanner Modal (Camera / Image)"] --> I["Decoder (jsQR Fallback)"]
    I --> J["Copy / Open Link / Reuse Text"]
```

### Supported QR Formats

| Tab Key | Category | Encoder / Helper Highlights |
| :--- | :--- | :--- |
| `url` | Web Link | Standard HTTP/HTTPS URL payload |
| `pdf` | PDF Document | Dropzone upload helper, Google Drive link normalization (`normalizeGoogleDriveUrl`) |
| `image` | Image File | Drag-and-drop image dropzone or direct URL link |
| `video` | Video / Clip | YouTube ID extraction, embed preview (`updateVideoEmbedPreview`), dropzone helper |
| `text` | Plain Text | Arbitrary UTF-8 text |
| `wifi` | Wi-Fi Access | Special-character escaping (`escapeWifiString`) for `WIFI:` URI |
| `vcard` | Contact Card | Formatted vCard contact record |
| `email` | Email | `mailto:` payload formatting |
| `sms` | SMS Message | `sms:` / `SMSTO:` message formatting |
| `tel` | Telephone | `tel:` dial URI |
| `whatsapp` | WhatsApp | Pre-filled WhatsApp chat link |
| `social` | Social Profile | Social handle / URL formatting |
| `crypto` | Cryptocurrency | Wallet address / payment URI |
| `event` | Calendar Event | `vCalendar` timestamp formatting (`formatVCalendarDate`) |
| `location` | Geo Location | Latitude/longitude with browser Geolocation lookup (`btn-get-location`) |

### Project Structure

```text
.
├── index.html          # Main SPA markup (15 generator tabs, preview panel, scanner modal)
├── app.js              # Payload encoders, canvas/SVG rendering, logo compositor, scanner logic
├── styles.css          # Minimalist glassmorphic responsive styling
├── qrcode.min.js       # Bundled client-side QR Code generator library
├── lucide.min.js       # Bundled Lucide icon library
└── package.json        # Local dev server script (http-server) & ISC license metadata
```

---

## Quick Start

### Prerequisites

- Modern web browser (Chrome, Edge, Safari, or Firefox)
- Node.js / npm (optional, for the bundled local HTTP server)

### Run Locally

```bash
git clone https://github.com/Zhermos/QR.git
cd QR
npm install
npm start
```

Open `http://localhost:8080` in your browser (`npm start` runs `npx http-server -p 8080`).

> [!NOTE]
> You can open `index.html` directly for basic QR generation, but serving over `http://localhost:8080` (or HTTPS) is required for browser **Camera Scanner** permissions, **Clipboard API**, and **Geolocation API** features.

---

## Deployment

QRCraft is a pure static site with **zero build step** and deploys directly from the repository root:

- **GitHub Pages *(active)*:** Configured on `main` branch root — live at [https://zhermos.github.io/QR/](https://zhermos.github.io/QR/).
- **Vercel / Netlify / Cloudflare Pages:** Connect the GitHub repository, leave the build command empty, and set the publish directory to `.`.

---

## Testing

No automated test framework is configured in `package.json`. Use the following manual browser verification checklist after edits:

| Check | Expected Result |
| :--- | :--- |
| Payload generation across all 15 tabs | QR preview updates cleanly and passes `updateStats` length indicator |
| Color contrast & center logo overlay | Generated PNG scans reliably on a mobile camera app |
| Vector & raster exports | Both `btn-download-png` and `btn-download-svg` download valid, non-empty files |
| Special-character escaping | Wi-Fi SSID/password with `;`, `:`, or `\` escapes properly via `escapeWifiString` |
| Scanner modal (HTTPS / `localhost`) | Camera permission prompt opens, decodes valid QR images/frames, and routes copy/open/reuse actions |
| File dropzones & video URLs | PDF/Image/Video dropzones and YouTube/Drive normalizers update preview without console errors |

---

## Security & Privacy Notes

- **Client-Side Generation:** Standard QR payloads (`url`, `text`, `wifi`, `vcard`, `email`, `sms`, `tel`, `event`, `location`, etc.) are encoded directly in the browser.
- **File Uploads:** When using file-to-link helpers (`uploadFileToCloud`) for PDF/image/video tabs, uploaded files are sent to external cloud hosting to produce a scannable link — avoid uploading sensitive or confidential documents.

---

## Limitations

1. **External Fonts & Upload Availability:** While `qrcode.min.js` and `lucide.min.js` are bundled locally, Google Fonts (`Plus Jakarta Sans`, `Sarabun`) and optional cloud file-upload endpoints require internet access.
2. **Logo Occlusion vs. Scannability:** Oversized center logos or low-contrast color combinations can reduce QR decode reliability depending on camera error-correction tolerance.
3. **Browser Permission Requirements:** Live camera scanning and Geolocation lookup require a secure context (`https://` or `http://localhost`).

---

## References

1. ISO/IEC 18004:2024. *Information technology — Automatic identification and data capture techniques — QR Code bar code symbology specification.*
2. RFC 2426 / RFC 6350. *vCard MIME Directory Profile / vCard Format Specification.*
3. RFC 5545. *Internet Calendaring and Scheduling Core Object Specification (iCalendar / vCalendar).*
4. [`qrcode.js`](https://github.com/davidshimjs/qrcodejs) & [`jsQR`](https://github.com/cozmo/jsQR) open-source QR encoding/decoding libraries.
5. [Lucide Icons](https://lucide.dev/) — open-source SVG icon toolkit.

---

## Author

**Zhermos** — [github.com/Zhermos](https://github.com/Zhermos)
