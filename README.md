<div align="center">

<img src="assets/parcel-counter-hero.png" alt="Parcel Counter MY — smartphone parcel barcode scanning" width="100%">

# 📦 Parcel Counter MY 🇲🇾

### Smart Barcode & QR Parcel Counting — Powered by Your Smartphone

**Scan faster. Prevent duplicate counts. Keep your parcel records organized.**

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Open_App-0EA5E9?style=for-the-badge)](https://bakwan477.github.io/Parcel-Tracking-Count-/)
[![License: MPL-2.0](https://img.shields.io/badge/License-MPL--2.0-64748B?style=for-the-badge)](LICENSE)
[![Mobile Friendly](https://img.shields.io/badge/Design-Mobile--First-10B981?style=for-the-badge)](#)

*A practical parcel-counting web app for courier workflows in Malaysia.*

</div>

---

## 🇬🇧 English

**Parcel Counter MY** is a mobile-friendly web application that helps users scan and count parcels using a smartphone camera. It supports barcode and QR scanning, detects repeated tracking numbers, identifies supported Malaysian couriers, and helps organize scan records for reporting.

## 🇮🇩 Bahasa Indonesia

**Parcel Counter MY** adalah aplikasi web ramah smartphone untuk membantu proses scan dan penghitungan paket menggunakan kamera HP. Aplikasi mendukung pemindaian barcode dan QR, mendeteksi nomor resi yang discan berulang, mengenali beberapa kurir Malaysia, serta membantu merapikan data hasil scan untuk laporan.

## 🚀 Live Demo

Open the app directly — no installation required:

**[https://bakwan477.github.io/Parcel-Tracking-Count-/](https://bakwan477.github.io/Parcel-Tracking-Count-/)**

Buka aplikasi langsung melalui browser HP atau komputer. Untuk pengalaman terbaik, gunakan Chrome atau Safari versi terbaru. Pada Android, Anda dapat memilih **Add to Home screen** dari menu browser untuk membuat shortcut.

> **Camera permission / Izin kamera:** Camera scanning requires browser camera permission and a secure context (HTTPS). Allow camera access when prompted.

---

## ✨ Key Features / Fitur Utama

| Feature | English | Bahasa Indonesia |
|---|---|---|
| 📱 Smartphone camera scanning | Scan parcel barcodes and QR codes with your phone camera. | Scan barcode dan QR paket langsung menggunakan kamera HP. |
| 🔁 Duplicate protection | Detect repeated tracking codes and prevent them from being counted again. Includes a 48-hour protection window. | Mendeteksi resi yang discan berulang dan mencegah hitungan ganda, dengan perlindungan selama 48 jam. |
| 🚚 Courier recognition | Automatically classifies supported Malaysian courier tracking formats. | Mengelompokkan format resi kurir Malaysia yang didukung secara otomatis. |
| 🟢🔴 LED status feedback | Green status for a new parcel and red status for a repeated scan. | Indikator hijau untuk paket baru dan merah untuk scan berulang. |
| 🔊 Sound & voice alerts | Audio feedback and optional voice counter help during scanning. | Notifikasi suara dan penghitung suara membantu proses scan. |
| 📋 Scan history | Review, search, and filter scanned parcel records. | Lihat, cari, dan filter daftar paket yang sudah discan. |
| 📊 Export & copy | Export reports and copy scan records for further use. | Ekspor laporan dan salin data hasil scan untuk digunakan kembali. |
| ☁️ Optional cloud sync | Optional 48-hour duplicate protection sync through a Google Sheets Apps Script endpoint. | Sinkronisasi perlindungan scan berulang 48 jam secara opsional melalui endpoint Google Sheets Apps Script. |

## 🚚 Supported Couriers / Kurir yang Didukung

| Courier / Kurir | Recognition examples / Contoh pengenalan |
|---|---|
| Shopee Xpress (SPXMY) | `SPXMY...` or `MY` followed by tracking digits |
| J&T Express | `JT...`, `JNT...`, and supported numeric formats |
| Pos Laju | `...MY` postal format and `PL...` |
| Ninja Van | `NVMY...`, `NVSG...`, `NV...` |
| Flash Express | `FMY...`, `FE...` |
| General / Other | Other readable barcode or QR tracking codes |

*Courier classification is based on the tracking-code patterns implemented in the app. Unrecognized formats are grouped under General / Other.*

## 🧭 How to Use / Cara Menggunakan

1. Open the **Live Demo** using your smartphone browser.
2. Allow camera access when the browser asks for permission.
3. Start scanning a parcel barcode or QR code.
4. Check the on-screen status and total counter.
5. If a tracking number is scanned again within the protection period, the app flags it as a repeat instead of adding another new parcel.
6. Review the scan history, search or filter records, then export or copy the results when needed.

**Tips:** Keep the barcode inside the camera frame, use adequate lighting, and hold the phone steady for a clearer scan.

## 🖥️ Tech Stack / Teknologi

- **HTML5** — application structure
- **Tailwind CSS** — responsive, mobile-first interface
- **Lucide** — interface icons
- **html5-qrcode** — camera-based barcode and QR scanning
- **SheetJS (xlsx)** — Excel workbook generation
- **jsPDF** and **jsPDF-AutoTable** — PDF report generation
- **Web Audio API** — scanner sound feedback
- **Web Speech API** — voice counter feedback
- **Local Storage** — saves app data in the browser
- **Google Sheets Apps Script (optional)** — online 48-hour duplicate-protection sync when configured

## 📱 Designed for Mobile Workflows

The interface is designed around a compact smartphone layout for parcel handling, packing tables, and warehouse workflows. The phone camera is the primary scanning experience.

Antarmuka dibuat dengan pendekatan mobile-first agar nyaman digunakan saat menangani paket, di meja packing, maupun di area gudang. Kamera smartphone menjadi pengalaman scan utama.

## 🛠️ Run Locally / Menjalankan Secara Lokal

This is a browser-based project. You can clone the repository and serve the project files locally:

```bash
git clone https://github.com/bakwan477/Parcel-Tracking-Count-.git
cd Parcel-Tracking-Count-
```

Then open `index.html` through a local development server. Camera access may not work when opening the file directly with a `file://` URL; use `localhost` or HTTPS.

## 📸 Screenshots / Tangkapan Layar

The banner above is a decorative project illustration. For authentic product screenshots, capture the actual app interface and add them to an `assets/` folder. Suggested screenshots:

- `assets/app-overview.png` — main interface and counters
- `assets/camera-scan.png` — smartphone camera scanning view
- `assets/duplicate-alert.png` — repeat-scan warning
- `assets/scan-history.png` — parcel history and export controls

Once those screenshots are added, you can display them here:

```markdown
<!-- Remove the comment markers after adding your real screenshots. -->

<!--
<p align="center">
  <img src="assets/app-overview.png" width="32%" alt="App overview">
  <img src="assets/camera-scan.png" width="32%" alt="Camera scanning">
  <img src="assets/duplicate-alert.png" width="32%" alt="Duplicate alert">
</p>
-->
```

## 📄 License

This project is licensed under the **Mozilla Public License 2.0 (MPL-2.0)**. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Parcel Counter MY 🇲🇾**

*Scan smart. Count accurately. Work efficiently.*

Made for simpler parcel-counting workflows.

</div>
