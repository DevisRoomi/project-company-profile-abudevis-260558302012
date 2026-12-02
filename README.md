# RUMIVERSE — Company Profile Studio Rekayasa Perangkat Lunak, Autonomous AI & Applied Eco-Systems

**Tugas Proyek Semester 1 — TRPL (Teknologi Rekayasa Perangkat Lunak)**  
**Nama Mahasiswa:** Abu Devis Jalaluddin Rumi  
**NIM:** 260558302012  
**Repository:** `project-company-profile-abudevis-260558302012`  
**Live Demo:** [https://rumiverse.devisrumi.my.id/](https://rumiverse.devisrumi.my.id/)

---

## Deskripsi Singkat

**RUMIVERSE** (*Boutique Precision Systems Studio*) adalah aplikasi web company profile berbasis **React 19**, **TypeScript**, **Tailwind CSS v4**, dan **Vite 8** yang menyajikan identitas studio, dokumentasi tiga pilar rekayasa, cetak biru *Living Lab Lumajang*, serta simulasi interaktif estimasi efisiensi operasional.

Website ini dirancang dengan pendekatan estetika minimalis editorial (*Warm Paper* `#F4F3EF`, *Obsidian Ink* `#121311`, dan aksen *Forest Green* `#1B3B2B`), tipografi presisi (`Syne`, `Plus Jakarta Sans`, `JetBrains Mono`), serta optimasi performa modern menggunakan *code-splitting* (`React.lazy`), aset terkompresi `.webp`, dan metadata SEO/Open Graph lengkap.

## Fitur & Bagian Utama

- **Navigasi & Preloader Editorial (`Preloader`, `TopBar`)**: Animasi pembuka halus dan navigasi responsif dengan akses cepat ke formulir konsultasi.
- **Hero & Profil Studio (`HeroSection`, `AboutSection`)**: Visual utama berprioritas tinggi, indikator telemetri studio, dan narasi kapabilitas inti.
- **Tiga Pilar Rekayasa & Jurnal Interaktif (`PillarsSection`, `Pillar1–3JournalModal`)**:
  1. **Pilar 01 · Full-Stack Digital Platforms (Web & Mobile)** — Sistem desain modular, dasbor pemantauan *real-time*, dan aplikasi pendamping.
  2. **Pilar 02 · Autonomous AI Workforce** — Orkestrasi multi-agen AI, ekstraksi dokumen, dan kendali *Human-in-the-Loop* (≥ 85%).
  3. **Pilar 03 · Cyber-Physical Systems (Applied IoT & Living Lab)** — Integrasi sensor lapangan, proteksi perangkat keras IP66, dan otomasi hidrolik.
- **Masterplan Living Lab Lumajang (`MasterplanSection`)**: Visualisasi cetak biru ekosistem *Smart Integrated Eco-Farm* bersiklus tertutup (*Zero Organic Waste*: Smart Coop → Biokonversi Maggot BSF → Akuakultur → Hidroponik & Mina Padi → Mikrogrid Mandiri).
- **Simulasi Sektor Interaktif (`SectorSimulationSection`)**: Kalkulator metrik lintas 3 vertikal sektor dengan kalkulasi dinamis yang teruji oleh *unit test* (`src/utils/ecosystemData.ts`).
- **Alur Kolaborasi, Keamanan & Profil Pendiri (`EngagementRoadmapSection`, `SecurityReliabilityBar`, `ExecutiveProfileSection`)**: Tahapan kerja proyek, standar keandalan sistem, dan profil arsitek utama.
- **Modal Konsultasi (`AppointmentModal`)**: Formulir pengajuan konsultasi dengan pilihan fokus layanan otomatis serta validasi input.

## Teknologi yang Digunakan

- **Frontend Framework**: React 19 (`^19.0.1`), TypeScript (`^7.0.2`)
- **Styling & Desain**: Tailwind CSS v4 (`^4.3.3`), Google Fonts (`Syne`, `Plus Jakarta Sans`, `JetBrains Mono`)
- **Animasi & Ikon**: Motion (`motion/react` `^12.23.24`), Lucide React (`^0.546.0`)
- **Bundler & Dev Server**: Vite 8 (`^8.3.0`), `esbuild`
- **Pengujian Otomatis**: Node Test Runner dengan `tsx` (`npm test` — 7/7 tests passed)
- **SEO & Deployment**: `vercel.json`, `netlify.toml`, `public/_redirects`, `robots.txt`, `sitemap.xml`, dan Open Graph card (`public/og-image.jpg`)

## Struktur Folder

```text
project-company-profile-abudevis-260558302012/
├── public/                     # Aset statis publik (favicon.svg, og-image.jpg, robots.txt, sitemap.xml)
├── scripts/                    # Skrip bantu generator banner Open Graph (generate_og_banner.py)
├── src/
│   ├── assets/                 # Font & gambar teroptimasi (.webp) per pilar & masterplan
│   ├── components/             # Komponen UI modular (Hero, Pillars, Masterplan, Simulation, Modals, dll.)
│   ├── hooks/                  # Custom React hooks (useBodyScrollLock, useReveal)
│   ├── utils/                  # Data ekosistem, validasi konsultasi & unit test (ecosystemData.test.ts)
│   ├── App.tsx                 # Root komponen aplikasi & lazy loading section
│   ├── index.css               # Konfigurasi Tailwind CSS v4 & utility styling
│   └── main.tsx                # Entry point React DOM
├── index.html                  # Template HTML utama & metadata SEO / Open Graph
├── netlify.toml                # Konfigurasi deployment Netlify
├── package.json                # Daftar dependensi & skrip npm
├── tsconfig.json               # Konfigurasi TypeScript
├── vercel.json                 # Konfigurasi deployment Vercel
├── vite.config.ts              # Konfigurasi Vite 8 & chunk splitting
├── CHANGELOG.md                # Catatan riwayat perubahan proyek
├── LICENSE                     # Lisensi MIT
└── README.md                   # Dokumentasi proyek
```

## Prasyarat Sistem

- **Node.js** `v18+` (direkomendasikan `v20+` atau `v22+`)
- **npm** `v9+`
- **Git**

## Langkah Menjalankan Project

1. **Clone repository**:
   ```bash
   git clone https://github.com/DevisRoomi/project-company-profile-abudevis-260558302012.git
   cd project-company-profile-abudevis-260558302012
   ```

2. **Install dependensi**:
   ```bash
   npm install
   ```

3. **Jalankan server pengembangan lokal**:
   ```bash
   npm run dev
   ```
   Buka di browser pada alamat: `http://localhost:3000/`

4. **Build untuk produksi & pratinjau hasil build**:
   ```bash
   npm run build
   npm run preview
   ```

5. **Verifikasi tipe TypeScript & pengujian otomatis**:
   ```bash
   npm run lint
   npm test
   ```

---

Lisensi: [MIT](LICENSE) — © 2026 Abu Devis Jalaluddin Rumi (RUMIVERSE)
