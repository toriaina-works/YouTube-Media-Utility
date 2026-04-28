# YouTube Media Utility

A multi-functional YouTube utility for creators.
Convert URLs, fetch thumbnails, generate QR codes, and more — all directly in your browser.

---

## 🚀 Overview

YouTube Media Utility is a client-side web application that allows you to perform various media-related operations from a single interface.

* No server required (fully client-side)
* Lightweight and fast
* Designed for creators and developers

---

## ✨ Features

### URL Processing

* Convert between standard (watch) and Shorts URLs
* Generate short URLs (youtu.be)

### Video Information

* Fetch title, channel name, and thumbnail
* Uses YouTube oEmbed API and noembed API (fallback)

### Thumbnail Extraction

* SD / MQ / HQ / MaxRes formats
* Preview and download supported

### QR Code Generator

* Supports standard / Shorts / short URLs

### Timestamp URL

* Generate URLs that start at a specific time

### Bulk Processing

* Convert multiple URLs at once
* Export as CSV

### Embed Generator

* Generate iframe embed codes
* Supports standard / Shorts / privacy-enhanced (nocookie)

### Video Preview

* Preview videos directly in the browser

### Additional Features

* History management (LocalStorage, up to 30 entries)
* Theme switching (Vaporwave / Mono / High Contrast)

---

## 🛠 Usage

1. Paste a YouTube URL into the input field
   (Supports watch / Shorts / youtu.be / video ID)

2. Select a tool from the sidebar

3. Execute the desired operation

4. Copy or download the result as needed

---

## ⚙️ Tech Stack

* HTML / CSS / JavaScript (Vanilla)
* QRCode.js

### External APIs

* YouTube oEmbed API
* noembed API (fallback)

### Storage

* LocalStorage (history, theme settings)

---

## 🔗 Supported URL Formats

```
https://www.youtube.com/watch?v=XXXXXXXXXXX
https://youtube.com/shorts/XXXXXXXXXXX
https://youtu.be/XXXXXXXXXXX
XXXXXXXXXXX (Video ID)
```

---

## ⚠️ Notes

* Private or deleted videos may not return data
* API requests may fail due to CORS restrictions
* Functionality may change if YouTube updates its specifications
* This tool does not use an official YouTube API key

---

## 📄 License

This project is licensed under the MIT License.

Copyright (c) 2026 Kotaro Kanno / TORIAINA WORKS

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## 👤 Author

Kotaro Kanno - from TORIAINA WORKS
