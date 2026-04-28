# YouTube Media Utility

A multi-functional YouTube utility for creators.
You can convert URLs, fetch thumbnails, generate QR codes, and more — all in your browser.

---

## 🚀 Overview

本アプリケーションは、YouTube動画URLを入力することで、
各種メディア操作（URL変換・サムネイル取得・QR生成等）を
統合的に実行できるクライアントサイド型ユーティリティです。

* サーバー不要（完全クライアントサイド）
* 軽量・即時動作
* クリエイター向けツール群を統合

---

## ✨ Features

### URL Processing

* 通常URL（watch）⇄ Shorts URL
* 短縮URL（youtu.be）生成

### Video Info

* タイトル / チャンネル名 / サムネイル取得
* oEmbed API / noembed API 使用

### Thumbnail

* SD / MQ / HQ / MaxRes 対応
* プレビュー＆ダウンロード

### QR Code

* 通常URL / Shorts / 短縮URLに対応

### Timestamp URL

* 任意の時間から再生するURL生成

### Bulk Processing

* 複数URLを一括変換
* CSV形式でコピー可能

### Embed Generator

* iframeコード生成
* 通常 / Shorts / nocookie対応

### Preview

* 動画のブラウザ内プレビュー

### Other

* 履歴管理（LocalStorage）
* テーマ切替（Vaporwave / Mono / High Contrast）

---

## 🛠 Usage

1. URL入力欄にYouTubeのURLを貼り付け
   （Shorts / watch / youtu.be / ID対応）

2. 左側メニューから機能を選択

3. ボタンを押して処理実行

4. 必要に応じてコピー・ダウンロード

---

## ⚙️ Tech Stack

* HTML / CSS / JavaScript（Vanilla）
* QRCode.js

### External APIs

* YouTube oEmbed API
* noembed API（fallback）

### Storage

* LocalStorage（履歴・テーマ）

---

## 🔗 Supported URL Formats

```
https://www.youtube.com/watch?v=XXXXXXXXXXX
https://youtube.com/shorts/XXXXXXXXXXX
https://youtu.be/XXXXXXXXXXX
XXXXXXXXXXX（Video ID）
```

---

## ⚠️ Notes

* 非公開動画や削除済み動画は取得できない場合があります
* CORS制限によりAPI取得が失敗する場合があります
* YouTubeの仕様変更により動作が変わる可能性があります
* 本ツールは公式APIキーを使用していません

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