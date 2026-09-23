# ⏱️ GrowTimer Pro — Growtopia Boost & Farm Timer Suite

<p align="center">
  <img src="https://img.shields.io/badge/Growtopia-Utility-blue?style=for-the-badge" alt="Growtopia Utility" />
  <img src="https://img.shields.io/badge/TailwindCSS-v3-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Storage-LocalStorage-F59E0B?style=for-the-badge" alt="LocalStorage" />
  <img src="https://img.shields.io/badge/Audio-Web_Audio_API-10B981?style=for-the-badge" alt="Web Audio" />
  <img src="https://img.shields.io/badge/Deploy-GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="GitHub Pages" />
  <img src="https://img.shields.io/badge/Author-Olyx-10B981?style=for-the-badge&logo=github&logoColor=white" alt="Author" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" />
</p>

<p align="center">
  🌐 <strong>Live Playable Website:</strong><br>
  👉 <a href="https://olyxmintabansos-byte.github.io/timer-gt/" target="_blank"><strong>https://olyxmintabansos-byte.github.io/timer-gt/</strong></a>
</p>

---

> **Aplikasi Timer Multitasking & Pengingat Panen Pertanian Growtopia Bebas Iklan — Pantau Durasi Buff Potion, Jadwal Panen Pohon, Serta Dilengkapi Alarm Audio Web Audio API dan Penyimpanan Otomatis.**

Dalam rutinitas farming dan trading di Growtopia, lupa waktu panen pohon atau kehilangan durasi aktif potion berharga (*Arroz con Pollo, Clover, Coffee*) dapat menurunkan efisiensi bermain. **GrowTimer Pro** menyediakan suite timer multi-slot yang terus berjalan di latar belakang bahkan saat tab ditutup.

---

## 📑 Daftar Isi

- [Fitur Utama](#-fitur-utama)
- [Preset Bawaan](#-preset-bawaan)
- [Struktur Folder](#-struktur-folder)
- [Cara Menjalankan Secara Lokal](#-cara-menjalankan-secara-lokal)
- [Lisensi & Atribusi](#-lisensi--atribusi)

---

## ✨ Fitur Utama

- 🌾 **Preset Potion & Buff Populer:** Sekali klik untuk mengaktifkan timer durasi Arroz con Pollo (12 jam), Lucky Clover (30 menit), Coffee (30 menit), Songpyeon (30 menit), Spooky Potion (60 menit), dan Fish Fry (60 menit).
- 🌱 **Preset Panen Pohon (*Tree Harvest*):** Hitung mundur otomatis untuk Pepper Tree, Laser Grid, Chandelier, Fish Tank, Pinball, dan Venus Guytrap.
- ⏱️ **Multi-Timer Simultan:** Jalankan belasan timer secara bersamaan dengan progress bar animasi visual dan sisa waktu presisi detik.
- 💾 **Persistensi LocalStorage:** Timer tidak akan hilang atau ter-reset jika halaman di-refresh atau peramban ditutup.
- 🔔 **Sintesis Alarm Audio Mandiri:** Menghasilkan nada lonceng notifikasi merdu via Web Audio API tanpa membutuhkan file MP3 eksternal.
- 📱 **Desain Gelap Responsif:** Dibangun dengan Tailwind CSS dan Lucide Icons, nyaman digunakan pada ponsel saat bermain game di PC.

---

## 🕒 Preset Bawaan

| Kategori | Item / Preset | Durasi Standar |
|---|---|:---:|
| **Buff / Potion** | Arroz con Pollo | 12 Jam |
| **Buff / Potion** | Lucky Clover | 30 Menit |
| **Buff / Potion** | Coffee Buff | 30 Menit |
| **Buff / Potion** | Spooky Potion | 60 Menit |
| **Pohon Farmable** | Pepper Tree | 1 Hari 8 Jam |
| **Pohon Farmable** | Laser Grid | 3 Hari 2 Jam |
| **Pohon Farmable** | Chandelier | 7 Hari 4 Jam |

---

## 📁 Struktur Folder

```text
timer-gt/
├── index.html          # Shell antarmuka multi-timer & preset cards
├── script.js           # Engine hitung mundur, persistensi localStorage & audio chime
├── style.css           # Styling kustom & tema gelap
└── README.md           # Dokumentasi resmi
```

---

## 🚀 Cara Menjalankan Secara Lokal

1. **Clone repositori:**
   ```bash
   git clone https://github.com/olyxmintabansos-byte/timer-gt.git
   cd timer-gt
   ```
2. **Buka di Browser:**
   Buka file `index.html` langsung di browser Anda.

---

## 📄 Lisensi & Atribusi Hak Cipta

<p align="center">
  <img src="https://img.shields.io/badge/Made%20with%20%E2%9D%A4%EF%B8%8F%20by-Olyx-10B981?style=for-the-badge&logo=github" alt="Made by Olyx" />
  <img src="https://img.shields.io/badge/%C2%A9%202026-Olyx-blue?style=for-the-badge" alt="Copyright 2026 Olyx" />
</p>

<p align="center">
  Crafted with passion & precision by <strong><a href="https://github.com/olyxmintabansos-byte">Olyx</a></strong><br>
  <strong>© 2026 by Olyx (@olyxmintabansos-byte)</strong>. All rights reserved.<br>
  Dilisensikan di bawah naungan <a href="https://opensource.org/licenses/MIT">MIT License</a>.
</p>
