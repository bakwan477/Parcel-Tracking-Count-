 <div align="center">

<img src="https://raw.githubusercontent.com/bakwan477/Parcel-Tracking-Count-/refs/heads/main/Pemindai%20Paket%20Pintar%20Malaysia.png" alt="Parcel Counter MY — Warehouse Illustration" width="100%">

# 📦 Parcel Counter MY 🇲🇾

### Smart Barcode & QR Parcel Counting System

**Scan Smarter. Count Faster. Stay Organized.**

[![License: MPL-2.0](https://img.shields.io/badge/License-MPL--2.0-blue.svg)](LICENSE)
[![Mobile First](https://img.shields.io/badge/Design-Mobile--First-0EA5E9.svg)](#)
[![Malaysia](https://img.shields.io/badge/Made%20for-Malaysia-red.svg)](#)

*A smartphone-based parcel scanning and counting application designed for Malaysian warehouse workflows.*

</div>

---

## 📦 About the Project

**Parcel Counter MY** is a mobile-friendly web application designed to simplify parcel scanning and counting operations.

Using a smartphone camera, the application scans parcel barcodes and QR codes, identifies supported Malaysian courier formats, detects duplicate tracking numbers, and organizes parcel records.

The application focuses on making parcel-counting workflows more efficient, organized, and reliable.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📱 **Smartphone Camera Scanning** | Scan parcel barcodes and QR codes directly using a smartphone camera. |
| 🔁 **Duplicate Protection** | Detect repeated tracking numbers and prevent duplicate counting, with a 48-hour protection window. |
| 🚚 **Courier Recognition** | Automatically recognize supported Malaysian courier tracking formats. |
| 🟢 **LED Status Indicator** | Visual feedback for successful scans and repeated tracking numbers. |
| 🔊 **Sound Notifications** | Audio feedback and voice counter notifications. |
| 📋 **Scan History** | View, search, and filter scanned parcel records. |
| 📊 **Report Export** | Export parcel records into Excel and PDF formats. |
| ☁️ **Optional Cloud Sync** | Optional synchronization for duplicate protection using a configured Google Sheets Apps Script endpoint. |

---

## 🚚 Supported Couriers

| Courier | Tracking Format Examples |
|---|---|
| Shopee Xpress (SPXMY) | `SPXMY...`, `MY...` |
| J&T Express | `JT...`, `JNT...`, supported numeric formats |
| Pos Laju | `...MY`, `PL...` |
| Ninja Van | `NVMY...`, `NVSG...`, `NV...` |
| Flash Express | `FMY...`, `FE...` |
| General / Other | Other readable barcode and QR tracking formats |

*Courier recognition depends on the tracking-number patterns implemented in the application. Unsupported formats are categorized as General / Other.*

---

## 🛠️ Tech Stack

Each technology name links directly to its official GitHub repository or developer resource.

| Technology | Purpose | Official Source |
|---|---|---|
| HTML5 | Core web structure | [WHATWG](https://github.com/whatwg/html) |
| Tailwind CSS | Utility-first styling framework | [Tailwind Labs](https://github.com/tailwindlabs/tailwindcss) |
| Lucide | Icon library | [Lucide Icons](https://github.com/lucide-icons/lucide) |
| html5-qrcode | QR code and barcode scanning | [mebjas](https://github.com/mebjas/html5-qrcode) |
| SheetJS (xlsx) | Excel export | [SheetJS](https://github.com/SheetJS/sheetjs) |
| jsPDF | PDF generation | [parallax](https://github.com/parallax/jsPDF) |
| jsPDF-AutoTable | PDF table generation | [Simon Bengtsson](https://github.com/simonbengtsson/jsPDF-AutoTable) |
| Web Audio API | Sound notifications | [MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) |
| Web Speech API | Voice counter and speech notifications | [MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) |
| Local Storage | Browser-based data storage | [MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) |
| Google Sheets Apps Script | Optional cloud synchronization | [Google Developers](https://developers.google.com/apps-script) |

---

## 📱 Mobile-First Design

Parcel Counter MY is designed around smartphone usage.

The interface prioritizes a compact layout, camera-based scanning, clear status indicators, and easy access to parcel records.

This design is intended for parcel-handling environments such as warehouses, packing areas, and courier operations.

---

## 📄 License

This project is licensed under the **Mozilla Public License 2.0 (MPL-2.0)**.

See the [LICENSE](LICENSE) file for more information.

---

<div align="center">

# 📦 Parcel Counter MY 🇲🇾

**Scan Smarter. Count Faster.**

*Making parcel counting simpler and more organized.*

</div>
