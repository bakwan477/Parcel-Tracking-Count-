<div align="center">

# 📦 Parcel Counter MY

**Universal QR, Barcode & Label OCR Parcel Counter untuk Kurier Malaysia**

[[https://img.shields.io/badge/Live%20Website-Buka%20Scanner-10B981?style=for-the-badge&logo=googlechrome&logoColor=white]](https://bakwan477.github.io/Parcel-Tracking-Count-/)
[[https://img.shields.io/badge/HTML5-Single%20File-E34F26?style=for-the-badge&logo=html5&logoColor=white]](https://developer.mozilla.org/en-US/docs/Web/HTML)
[[https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white]](https://tailwindcss.com/)
[[https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-181717?style=for-the-badge&logo=github&logoColor=white]](https://pages.github.com/)

*Alat hitung parcel berbasis web yang cepat dan ramah smartphone, lengkap dengan deteksi repeat otomatis, LED status, voice alert, serta export laporan Excel & PDF.*

</div>

---

## 🚀 Cara Menjalankan (*Live Access*)

Cukup buka link berikut langsung dari browser HP (**Chrome** / **Safari**) atau PC Anda:

👉 **[https://bakwan477.github.io/Parcel-Tracking-Count-/](https://bakwan477.github.io/Parcel-Tracking-Count-/)**

*(Tips Android: Ketuk ikon **⋮ → Add to Home screen** di Google Chrome untuk memasang shortcut di layar utama agar bisa dibuka seperti aplikasi.)*

---

## ✨ Fitur Utama (*Key Features*)

- **Universal Barcode & QR Scanner** — Mendukung berbagai format (Code 128, EAN-13, QR Code, PDF417, DataMatrix, dll) lewat kamera HP (`html5-qrcode`) maupun scanner USB/Bluetooth.
- **Anti-Partial & Anti-Repeat Protection** — Dilengkapi validasi **Strict Length** dan **2x Verify** agar resi yang terpotong tidak ikut terhitung, serta blokir otomatis untuk scan ganda (*repeat*).
- **Label OCR (`Tesseract.js`)** — Bisa membaca nomor resi langsung dari foto atau tangkapan kamera jika barcode/QR rusak atau terlipat.
- **Deteksi Kurier Malaysia Otomatis** — Mengelompokkan resi secara otomatis ke **SPXMY** (Shopee Express), **J&T Express (JNT)**, **Pos Laju**, **Ninja Van**, **Flash Express**, dan **General / Other**.
- **LED Status & Efek Suara** — Lampu indikator **LED Hijau (Success)** & **Merah (Repeat)** disertai bunyi bip scanner standar bervolume besar, penghitung suara bahasa Inggris, dan SFX *"Repeat"* bergaya *breathy*.
- **Export Laporan Instan** — Simpan rekap hasil scan ke file **Excel (`.xlsx`)** (berisi sheet *Summary* & *Scanned Parcels*), **PDF (`.pdf`)**, **CSV**, atau salin ke clipboard.
- **Smartphone-First Layout** — Tampilan ringkas satu kolom yang nyaman digunakan dengan satu tangan di gudang atau meja packing.

---

## 🚚 Format Resi yang Didukung

| Kurier | Contoh Format Resi | Deteksi |
| :--- | :--- | :--- |
| **Shopee Xpress (SPXMY)** | `SPXMY06626629639C`, `MY268365641789Y` | Otomatis |
| **J&T Express (JNT)** | `680063427358515`, `600084920174`, `JT...` | Otomatis |
| **Pos Laju** | `EC885794977MY`, `EC884352567MY` | Otomatis |
| **Ninja Van / Flash** | `NVMY882716492`, `FMY...` | Otomatis |
| **Kurier Lainnya** | Semua format barcode / QR (`>= 8` karakter) | Universal |

---

## 🛠️ Teknologi (*Tech Stack*)

- [Tailwind CSS](https://tailwindcss.com/) — Antarmuka responsif *mobile-first*
- [html5-qrcode](https://github.com/mebjas/html5-qrcode) — Pembaca barcode & QR lewat kamera
- [Tesseract.js](https://tesseract.projectnaptha.com/) — Mesin OCR langsung di browser
- [SheetJS (xlsx)](https://sheetjs.com/) — Generator file Excel `.xlsx`
- [jsPDF](https://github.com/parallax/jsPDF) & [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) — Generator laporan PDF siap cetak
- Web Audio API & Web Speech API — Efek suara scanner dan voice counter tanpa file audio eksternal
