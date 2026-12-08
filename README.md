# Halo, saya Yazid

Berfokus pada **Automation & Full-Stack Web Development** menggunakan Node.js dan Python. Saya membangun sistem otomasi proses bisnis, integrasi webhook/API, dan aplikasi web operasional yang langsung bisa dipakai sehari-hari.

## Fokus Utama

- Otomasi alur kerja bisnis (webhook idempoten, pemrosesan transaksi, penjadwalan laporan)
- Pengembangan backend REST API & database relasional (Node.js, Express, SQLite, Python)
- Pembuatan laporan dokumen otomatis (PDF invoice & workbook Excel berformat)
- Antarmuka web operasional yang responsif dan aksesibel

## Proyek Pilihan

### 1. [Kedai Harian Automation](https://github.com/yazidsalatin/kedai-harian-automation)
Sistem otomasi operasional end-to-end untuk studi kasus UMKM F&B berbasis Node.js, Express, SQLite, PDFKit, dan ExcelJS.
- Menerima pesanan multi-kanal melalui webhook idempoten (`POST /api/webhooks/order`)
- Memotong stok dalam transaksi database atomik dengan proteksi rollback saat stok kurang
- Menghasilkan invoice PDF A5 otomatis, peringatan stok menipis, dan simulasi kotak keluar WhatsApp/Email
- Menyediakan ekspor CSV terstruktur (`sep=;`) serta laporan Excel (`.xlsx`) 3 sheet dengan rumus otomatis (`SUM`, `AVERAGE`, `COUNTIF`, `SUMIF`)

### 2. [Clip-Forge](https://github.com/yazidsalatin/Clip-Forge)
Alat berbasis Python untuk memotong video panjang menjadi klip pendek secara otomatis.

## Teknologi yang Digunakan

- **Bahasa**: JavaScript (Node.js), Python, HTML5, CSS3, SQL
- **Backend & Otomasi**: Express.js, SQLite, REST API, Webhook, Scheduler, PDFKit, ExcelJS
- **Pengujian & Alur Kerja**: Node Test Runner (`node:test`), Git, GitHub Actions
