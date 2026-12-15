# COSMOS EXPLORER - Platform Belajar Astronomi Interaktif

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-14.2+-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18.3+-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.5+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4+-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-9.0-F69220?style=for-the-badge&logo=pnpm&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-2.0+-EF4444?style=for-the-badge&logo=turborepo&logoColor=white)

*Situs belajar astronomi berbahasa Indonesia yang berbasis data dan sumber resmi NASA. Baca pelajaran singkat, kerjakan kuis, jelajahi tata surya secara interaktif, buka detail planet, dan bandingkan dua objek langit secara langsung.*

[🚀 Live Demo](https://cosmos-explorer-sable.vercel.app/) • [📖 Dokumentasi](#-api-documentation) • [🛠️ Panduan Setup](#-quick-start) • [🏗️ Arsitektur](#️-architecture)

> Cosmos Explorer bukan situs resmi NASA.

</div>

---

## 🖼️ Preview

![Homepage](docs/home.png)

![Tata Surya Interaktif](docs/explore.gif)

| Compare | Kuis |
|---------|------|
| ![Compare](docs/compare.png) | ![Kuis](docs/quiz.png) |

---

## 📋 Table of Contents

- [About The Project](#-about-the-project)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Tech Stack](#️-tech-stack)
- [Architecture](#️-architecture)
- [Features](#-features)
- [API Documentation](#-api-documentation)
- [Data & Content](#-data--content)
- [Available Scripts](#-available-scripts)
- [Development Roadmap](#-development-roadmap)
- [Contributing](#-contributing)
- [Support](#-support)
- [License](#-license)

---

## 🎯 About The Project

Cosmos Explorer adalah aplikasi web edukasi astronomi yang menggabungkan konten pembelajaran terstruktur dengan data NASA. Pengguna bisa belajar dari konsep dasar sampai sejarah eksplorasi luar angkasa, melihat tata surya bergerak di diagram interaktif, dan membandingkan planet satu sama lain dengan visual yang mudah dipahami.

Dibangun sebagai monorepo (pnpm + Turborepo) dengan Next.js App Router di sisi aplikasi, plus paket-paket kecil yang bisa dipakai ulang untuk tipe data, logika astronomi, klien NASA, dan komponen UI.

### 🌟 Key Highlights

- **📚 Belajar Terstruktur**: 4 kategori, 12 pelajaran, masing-masing dengan kuis dan penjelasan tiap jawaban
- **🪐 Tata Surya Interaktif**: Diagram SVG beranimasi, klik planet untuk info singkat
- **⚖️ Compare Tool**: Bandingkan dua objek lengkap dengan tabel dan visual ukuran
- **🛰️ Data NASA**: Astronomy Picture of the Day dari NASA Science APOD API (`science.nasa.gov`)
- **🔐 API Key Aman**: Semua panggilan NASA lewat server, key tidak pernah sampai ke browser
- **🧪 Type Safety**: Full TypeScript dengan tipe domain bersama antar paket
- **✅ Data Jujur**: Tidak ada data karangan. Field yang tidak tersedia tidak ditampilkan

### 🎪 Core Modules

- **Home** — Hero, topik pilihan, Astronomy of the Day, fakta "Tahukah kamu?"
- **Learn** — Kategori pelajaran, isi pelajaran, kuis interaktif
- **Explore** — Diagram tata surya interaktif dan halaman detail planet
- **Compare** — Perbandingan dua objek secara langsung
- **Missions** — Daftar dan detail misi dengan filter status
- **Asteroid Tracker** — Asteroid dekat Bumi hari ini dari NASA NeoWs
- **NASA Integration** — Klien APOD server-side dengan validasi, cache 6 jam, dan fallback jujur

---

## 🔧 Prerequisites

Pastikan sudah terpasang:

### Required Software

| Software | Version | Download Link | Notes |
|----------|---------|---------------|-------|
| **Node.js** | 18.18+ | [Download](https://nodejs.org/) | LTS direkomendasikan |
| **pnpm** | 9.0+ | [Install](https://pnpm.io/installation) | Package manager (wajib, ini workspace pnpm) |
| **Git** | 2.30+ | [Download](https://git-scm.com/) | Version control |
| **NASA API Key** | — | [api.nasa.gov](https://api.nasa.gov) | Dibutuhkan untuk Asteroid Tracker (NeoWs). APOD tidak butuh key |

### Development Environment

- **Code Editor**: VS Code (direkomendasikan) dengan extension:
  - Tailwind CSS IntelliSense
  - Prettier - Code formatter
  - ESLint

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/monndler/cosmos-explorer.git
cd cosmos-explorer
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Setup Environment (wajib untuk Asteroid Tracker)

```bash
cp apps/web/.env.local.example apps/web/.env.local
```

Edit `apps/web/.env.local`:
```env
# Hanya dipakai di server. JANGAN diberi prefix NEXT_PUBLIC_
NASA_API_KEY=your_key_here
```

> `NASA_API_KEY` dipakai oleh Asteroid Tracker (NeoWs). APOD memakai API baru NASA Science yang tidak butuh key. Jangan commit file `.env.local`. Opsional: isi `NEXT_PUBLIC_SITE_URL` setelah deploy supaya gambar pratinjau saat tautan dibagikan memakai domain yang benar.

### 4. Start Development Server

```bash
pnpm dev
```

### 5. Verify Installation

Buka `http://localhost:3000`. Seharusnya kamu melihat:

1. ✅ **Homepage** dengan hero, topik pilihan, dan Astronomy of the Day
2. ✅ **Learn** dengan 4 kategori pelajaran dan kuis
3. ✅ **Explore** dengan diagram tata surya beranimasi
4. ✅ **Detail Planet** (mis. `/explore/planets/mars`) dengan quick facts dan perbandingan dengan Bumi
5. ✅ **Compare** dengan tabel dan visual ukuran

---

## 🛠️ Tech Stack

### Web App

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| **Framework** | Next.js (App Router) | 14.2+ | Routing, SSR/SSG, Route Handlers |
| **UI Library** | React | 18.3+ | UI |
| **Language** | TypeScript | 5.5+ | Type safety |
| **Styling** | Tailwind CSS | 3.4+ | Utility-first CSS (preset bersama) |
| **Fonts** | Newsreader, Inter, IBM Plex Mono | — | Display, body, dan data |

### Tooling

| Tool | Purpose |
|------|---------|
| **pnpm workspaces** | Manajemen monorepo |
| **Turborepo** | Orkestrasi task (dev, build, lint, typecheck) |
| **Prettier** | Format kode |

---

## 🏗️ Architecture

### Project Structure

```
cosmos-explorer/
├── 📁 apps/
│   └── 📁 web/                       # Aplikasi Next.js
│       ├── 📁 src/
│       │   ├── 📁 app/               # Route (/, /learn, /explore, /compare, /missions, /api/apod, /api/neows)
│       │   ├── 📁 components/        # Dikelompokkan per halaman
│       │   │   ├── 📁 home/          # Hero, Featured, APOD, NasaDataHighlight
│       │   │   ├── 📁 learn/         # CategoryCard, Quiz
│       │   │   ├── 📁 explore/       # SolarSystemVisual
│       │   │   ├── 📁 asteroids/      # Daftar asteroid dekat Bumi
│       │   │   ├── 📁 compare/       # ComparisonTool, Table, SizeVisual
│       │   │   └── 📁 planet-detail/ # Header, QuickFacts, Overview, dll.
│       │   └── 📁 lib/               # Loader data planet, pelajaran, diagram tata surya
│       └── 📄 .env.local.example
│
├── 📁 packages/
│   ├── 📁 types/                     # Tipe domain bersama
│   ├── 📁 astronomy/                 # Fungsi murni: format satuan & rasio perbandingan
│   ├── 📁 nasa/                      # Klien NASA API (server-side saja)
│   ├── 📁 ui/                        # Button, Card, OrbitDivider
│   └── 📁 config/                    # tsconfig & Tailwind preset bersama
│
├── 📁 data/
│   ├── 📁 planets/                   # Satu JSON per planet / planet katai
│   ├── 📁 moons/                     # Data Bulan
│   ├── 📁 missions/                  # missions.json
│   └── 📁 lessons/                   # lessons.json (pelajaran + kuis)
│
├── 📄 turbo.json
├── 📄 pnpm-workspace.yaml
└── 📄 README.md
```

### Data Model

```
CelestialObject ──┬── PhysicalProperties
                  ├── OrbitalProperties
                  ├── RotationProperties
                  ├── missions[]  (ringkasan tampilan)
                  └── sources[]   (DataSource)

Lesson ── QuizQuestion ── QuizChoice

Mission          (dipakai halaman /missions)
NearEarthObject  (dipakai Asteroid Tracker)
APODEntry      (hasil normalisasi dari NASA APOD API)
```

### Request Flow

```
Browser
    ↓
Next.js (Server Components / Route Handlers)
    ├── data/*.json  →  lib/planets.ts, lib/lessons.ts   (data statis, tanpa fetch)
    └── @cosmos/nasa →  fetchAPOD()                      (cache 6 jam)
                            ↓
                        NASA Science APOD API (science.nasa.gov, tanpa key)
```

---

## ✨ Features

### 🏠 Homepage
- Hero dengan visual orbit SVG
- Sembilan topik pilihan untuk memulai belajar
- **Astronomy of the Day** dari NASA APOD. Jika entri terbaru bukan foto valid, foto APOD terakhir sebelumnya ditampilkan dengan catatan
- Fakta "Tahukah kamu?" dengan visual timeline

### 📚 Learn
- 4 kategori: Dasar Astronomi, Tata Surya, Deep Space, Eksplorasi
- 12 pelajaran, masing-masing 4 paragraf dan 2 soal kuis
- Kuis memberi penjelasan setelah menjawab, jawaban tidak bisa diubah, ada skor akhir dan tombol coba lagi
- Pelajaran tanpa isi otomatis tampil sebagai "Segera"

### 🪐 Explore
- Diagram tata surya SVG beranimasi (play/pause)
- Klik atau arahkan kursor ke planet untuk info singkat
- Disclaimer eksplisit bahwa diagram tidak berskala

### 🔭 Detail Planet
- Quick facts (diameter, massa, gravitasi, jarak, panjang hari/tahun, satelit, suhu)
- Overview, perbandingan dengan Bumi, Did You Know, NASA Missions
- Catatan sumber data dan tanggal pembaruan
- Tersedia untuk Matahari, 8 planet, Pluto, dan Bulan

### ⚖️ Compare
- Pilih dua objek, tukar posisi dengan satu klik
- Tabel perbandingan dan visual ukuran relatif

### 🔐 Keamanan & Integritas Data
- Semua panggilan NASA lewat server
- Gambar APOD divalidasi (host NASA yang diizinkan, bukan logo/placeholder) sebelum ditampilkan
- Fallback jujur kalau API gagal atau tidak ada foto valid (bukan data kosong/palsu)
- Setiap objek mencantumkan sumber dan tanggal verifikasi

---

## 📚 API Documentation

### APOD

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| `GET` | `/api/apod` | Foto APOD terbaru yang valid | Public |

Endpoint ini disiapkan untuk kebutuhan client-side di masa depan (mis. date picker). Homepage sendiri memanggil `fetchAPOD()` langsung dari Server Component.

**Sumber data:** `https://science.nasa.gov/wp-json/wp/v2/apod-basic` (tanpa API key). Endpoint lama `api.nasa.gov/planetary/apod` sudah dipindahkan oleh NASA dan akan diarsipkan 1 Desember 2026.

`fetchAPOD()` mengambil 14 entri terakhir, lalu memilih yang terbaru dan berupa foto valid (video, logo, dan judul generik "NASA Science" dilewati).

**Response sukses (200)**
```json
{
  "date": "YYYY-MM-DD",
  "title": "string",
  "explanation": "teks biasa",
  "url": "https://assets.science.nasa.gov/...jpg",
  "mediaType": "image",
  "alt": "string (opsional)",
  "credit": "string (opsional)",
  "permalink": "https://science.nasa.gov/... (opsional)",
  "isFallback": false
}
```

`isFallback: true` berarti entri terbaru dari NASA bukan foto valid, sehingga yang dikirim adalah foto valid sebelumnya.

**Error**

| Status | Penyebab |
|--------|----------|
| `502` | NASA gagal dihubungi, merespons error, atau tidak ada foto valid dalam 14 entri terakhir |

Respons di-cache 6 jam (`revalidate = 21600`).

### Route Halaman

| Route | Fungsi |
|-------|--------|
| `/` | Homepage |
| `/learn` | Daftar kategori pelajaran |
| `/learn/[category]` | Daftar pelajaran per kategori |
| `/learn/[category]/[lesson]` | Isi pelajaran + kuis |
| `/explore` | Diagram tata surya interaktif |
| `/explore/planets/[slug]` | Detail planet / planet katai / Bulan |
| `/compare` | Perbandingan dua objek |
| `/explore/asteroids` | Asteroid yang melintas dekat Bumi hari ini (NeoWs) |
| `/missions` | Daftar misi luar angkasa dengan filter status |
| `/missions/[slug]` | Detail misi: ringkasan, objek terkait, sumber |

---

## 🗂️ Data & Content

### Prinsip Data

- **Tidak mengarang data.** Field yang tidak tersedia tidak ditampilkan.
- **Sumber wajib dicantumkan** lewat `sources` dan `dataUpdatedAt`.
- **Diagram tata surya tidak berskala**, dan ini dinyatakan jelas di UI.
- **Data statis disimpan lokal** di folder `data/`, bukan di-fetch per request.

### Menambah Planet / Objek Baru

1. Buat `data/planets/<slug>.json` mengikuti tipe `CelestialObject` (`packages/types/src/index.ts`)
2. Import dan daftarkan di `apps/web/src/lib/planets.ts`
3. Halaman detail dan Compare otomatis ikut

### Menambah Pelajaran Baru

1. Tambahkan entri di `data/lessons/lessons.json` dengan `category` yang valid
2. Isi `content` (array paragraf) dan `quiz`. Tiap soal wajib punya `explanation`

### Isi Konten Saat Ini

| Kategori | Pelajaran |
|----------|-----------|
| Dasar Astronomi | Apa itu astronomi, skala alam semesta, alat bantu teleskop |
| Tata Surya | Delapan planet, Matahari sebagai bintang, Bulan dan satelit alami |
| Deep Space | Siklus hidup bintang, galaksi Bimasakti, black hole |
| Eksplorasi | Sejarah peluncuran roket, pendaratan di Bulan, rover di Mars |

---

## 📜 Available Scripts

Jalankan dari root repo.

| Command | Description | Use Case |
|---------|-------------|----------|
| `pnpm dev` | Jalankan dev server | Development harian |
| `pnpm build` | Build produksi | Deployment |
| `pnpm typecheck` | Cek tipe TypeScript | Sebelum commit |
| `pnpm lint` | Jalankan lint | ⚠️ Belum bisa, ESLint belum dikonfigurasi |
| `pnpm test` | Jalankan test | ⚠️ Belum ada test |
| `pnpm format` | Format semua file dengan Prettier | Merapikan kode |

---

## 📦 Development Roadmap

- [x] Phase 1 — Foundation (monorepo, tipe bersama, config)
- [x] Phase 2 — Design System (Tailwind preset, tipografi, komponen UI bersama)
- [x] Phase 3 — Core Experience (Home, Learn, Explore, Detail Planet, Compare)
- [x] Phase 4 — NASA Integration (APOD)
- [x] Phase 5 — Misi NASA (`/missions`) dan Near Earth Objects
- [ ] Phase 6 — Konten lanjutan (Matahari, lengkapi Bumi, objek Deep Space, gambar objek)
- [ ] Phase 7 — Quality: halaman not-found/error, favicon, metadata OG selesai; ESLint dan test belum
- [x] Phase 8 — Deployment

### Prioritas Berikutnya

- [x] Halaman `/missions` (14 misi, data di `data/missions/missions.json`)
- [x] Data Matahari (`data/planets/sun.json`) terdaftar di `planets.ts`
- [x] `earth.json` lengkap (overview, didYouKnow, missions)
- [x] Asteroid Tracker (`/explore/asteroids`, data NASA NeoWs). Perlu `NASA_API_KEY`; pantau jika NASA memindahkan API ini seperti APOD
- [ ] Tambah gambar objek dari sumber NASA yang lisensinya sudah diverifikasi
- [ ] Pasang ESLint dan mulai tulis test (mulai dari fungsi murni di `packages/astronomy`)

---

## 🤝 Contributing

### Development Setup

1. **Fork the repository**
2. **Create a feature branch**:
```bash
git checkout -b feature/amazing-feature
```
3. **Make your changes**
4. **Run quality checks**:
```bash
pnpm typecheck
pnpm build
pnpm format
```
5. **Commit your changes**:
```bash
git commit -m 'feat: add amazing feature'
```
6. **Push to your branch**:
```bash
git push origin feature/amazing-feature
```
7. **Open a Pull Request**

### Commit Convention

Mengikuti [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Description |
|--------|-------------|
| `feat:` | Fitur baru |
| `fix:` | Perbaikan bug |
| `docs:` | Perubahan dokumentasi |
| `style:` | Perubahan gaya kode |
| `refactor:` | Refactoring |
| `chore:` | Tugas maintenance |

---

## 📞 Support

### Known Issues

| # | Masalah | Dampak |
|---|---------|--------|
| 4 | Belum ada ESLint config | `pnpm lint` meminta setup interaktif |
| 5 | Belum ada test | `pnpm test` tidak menjalankan apa-apa |

### Common Issues

#### APOD menampilkan logo NASA / judul "NASA Science"
Itu tanda kode masih memakai endpoint lama `api.nasa.gov/planetary/apod`, yang sejak migrasi NASA (September 2026) mengembalikan logo untuk semua tanggal. Pastikan `packages/nasa/src/apod.ts` memakai `science.nasa.gov/wp-json/wp/v2/apod-basic`.

#### APOD tidak muncul
Cek koneksi internet server dev dan lihat pesan di kartu "Tidak tersedia saat ini". Coba endpoint langsung di browser: `https://science.nasa.gov/wp-json/wp/v2/apod-basic?per_page=3`.

#### Gambar APOD gagal dimuat
Hanya `assets.science.nasa.gov` dan `apod.nasa.gov` yang diizinkan di `next.config.js` (`images.remotePatterns`). Kalau NASA memindahkan hosting gambar lagi, tambahkan domain barunya di sana dan di `IMAGE_HOSTS` pada `packages/nasa/src/apod.ts`.

#### node_modules bermasalah
```bash
rm -rf node_modules apps/*/node_modules packages/*/node_modules
pnpm install
```

#### TypeScript error di editor
```
Ctrl+Shift+P > "TypeScript: Restart TS Server"
```

---

## 📄 License

Kode proyek ini dilisensikan di bawah **MIT License**. Lihat file [LICENSE](LICENSE).

Lisensi MIT hanya mencakup kode dan tulisan asli proyek ini. Data dan gambar dari sumber luar tunduk pada ketentuan pemiliknya masing-masing: konten NASA umumnya bebas hak cipta di AS namun sebagian gambar milik pihak ketiga, foto APOD sering dimiliki fotografernya (kredit ditampilkan di kartu APOD), dan konten ESA punya ketentuan sendiri. Detail sumber per objek ada di halaman masing-masing.

---

<div align="center">

**Dibangun dengan ❤️ oleh monndler**

*Cosmos Explorer — belajar astronomi dari data NASA.*

[⬆ Kembali ke Atas](#cosmos-explorer---platform-belajar-astronomi-interaktif)

</div>
