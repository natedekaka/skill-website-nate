# Arsitektur Website — Catatan AI dan Informatika Nate

Dokumen ini mengunci keputusan teknis. Untuk langkah scaffold/deploy detail, ikuti `make-website-git`.

## 1. Keputusan utama

| Aspek | Keputusan |
|---|---|
| Jenis | Website statis (SSG) |
| Stack default | Astro 4 + Tailwind CSS v4 + TypeScript |
| Output | HTML statis di `dist/` |
| Hosting | GitHub Pages |
| CI/CD | GitHub Actions (`.github/workflows/pages.yml`) |
| Repo | `natedekaka.github.io` (default, user site) |
| URL awal | `https://natedekaka.github.io/` |
| Domain kustom | Belum. Nanti opsional via Cloudflare DNS |
| Base path | Tidak dipakai (`base` kosong) karena user site disajikan di root |

### Catatan base path
Karena repo bernama `<username>.github.io`, GitHub Pages menyajikannya langsung di `https://natedekaka.github.io/`. Helper `withBase()` di `src/lib/i18n.ts` tetap ada dan otomatis tidak menambah prefix saat `base` kosong; bila kelak pindah ke project site/subpath, cukup set `base` di `astro.config.mjs`.
| Bahasa | Indonesia (`lang="id"`) |
| Konten | Markdown + frontmatter di `content/` |

## 2. Struktur folder proyek (target)

```text
natedekaka.github.io/
├── .github/workflows/pages.yml
├── content/
│   ├── kegiatan/YYYY/MM/<slug>.md
│   └── artikel/YYYY/MM/<slug>.md
├── public/
│   ├── favicon.svg
│   ├── og-default.png
│   └── images/
├── src/
│   ├── components/
│   ├── layouts/
│   ├── pages/
│   │   ├── index.astro
│   │   ├── tentang.astro
│   │   ├── kegiatan/index.astro
│   │   ├── kegiatan/[...slug].astro
│   │   ├── artikel/index.astro
│   │   ├── artikel/[...slug].astro
│   │   ├── kelas/x.astro
│   │   ├── kelas/xi.astro
│   │   ├── kelas/xii.astro
│   │   ├── topik/[topik].astro
│   │   ├── rss.xml.ts
│   │   └── 404.astro
│   ├── styles/
│   │   ├── global.css
│   │   └── tokens.css
│   └── lib/
├── astro.config.mjs
├── package.json
└── README.md
```

Catatan: gambar per posting boleh disimpan satu folder dengan Markdown-nya.

## 3. Rute & perilaku

- `/` Beranda: profil singkat Nate, pintasan Kelas X/XI/XII, pintasan topik AI, daftar posting terbaru.
- `/tentang/`: bio profesional utama; personal singkat opsional.
- `/kegiatan/`: daftar semua kegiatan, terbaru dulu.
- `/artikel/`: daftar semua artikel, terbaru dulu.
- `/kelas/x|xi|xii/`: filter `kelas`.
- `/topik/ai/`: filter topik/tag `ai`.
- `/topik/<topik>/`: filter topik lain.
- `/rss.xml`: feed posting terbaru.
- 404: ramah, ada tautan balik ke beranda.

## 4. Koleksi konten

Dua koleksi: `kegiatan` dan `artikel`.
- Slug dibentuk dari path file (`YYYY/MM/slug`).
- `draft: true` tidak ditampilkan di listing/production build (sesuai konfigurasi koleksi).
- Listing di-generate dari koleksi, bukan ditulis manual.

## 5. Navigasi

Header: Beranda, Artikel, Kelas (X/XI/XII), AI, Kegiatan, Tentang.
Footer: nama situs, deskripsi singkat, RSS, GitHub, hak cipta.

- **Drawer mobile diletakkan di luar `<header>`**: overlay dan panel drawer adalah sibling langsung setelah `</header>`, bukan di dalam header. Alasan: `.site-header` menggunakan `backdrop-filter` yang menciptakan containing block baru, sehingga `position: fixed` pada elemen di dalam header akan relatif terhadap header, bukan viewport. Dengan diletakkan di luar header, drawer tampil on top sepenuh layar dan tidak terpengaruh sticky/overflow header.
- **Header HP dua baris**: pada ≤640px, `.nav-right` menjadi satu baris `row-reverse` berisi `.nav-tools` (Cari ikon-saja, ID/EN, Tema) di kiri dan `.nav-toggle` di kanan; `.nav-right > nav` disembunyikan di HP (link pindah ke drawer). Pencarian ikon-saja tetap punya `aria-label` dan target ≥40px. Hanya berlaku di media query HP; desktop/tablet tidak berubah.

## 6. SEO & metadata

- `title` unik per halaman.
- `description` dari frontmatter.
- Open Graph/Twitter card dasar.
- Canonical URL.
- Sitemap.
- `lang="id"`.
- Gambar OG default; artikel boleh punya `image`.

## 7. Deployment

- Push ke branch utama memicu GitHub Actions build + deploy Pages.
- PR hanya build/check (tanpa deploy).
- Domain belum disetel. Saat domain dibeli nanti: set custom domain di GitHub Pages + CNAME di Cloudflare DNS (DNS only dulu), aktifkan HTTPS.

## 8. Batas

- Tidak ada: login, database, komentar server, form backend, dashboard admin.
- Fitur interaktif dibatasi pada kebutuhan UX statis (tema/nav/TOC/pencarian client-side opsional).
- Bila butuh fitur dinamis, pindah/pecah ke proyek Laravel (`laravel-webapp`).

## 9. Fitur Tema & Responsif (Standar Baru)

- **Sistem Tema**: 5 pilihan tema (Terang, Kertas, Laut, Hutan, Gelap) dengan mekanisme token CSS (`--color-*`), tersimpan di `localStorage` (`site-theme`), tombol siklus `T` (klik atau shortcut keyboard `T`), dan script anti-flash di `<head>`.
- **Responsivitas**: Desain mobile-first dengan breakpoint teruji untuk Tablet (`<=980px`) dan HP (`<=640px` dan `<=420px`), navigasi HP memakai hamburger drawer + header 2 baris (tools sejajar hamburger), serta elemen gambar/tabel/kode yang aman dan tidak overflow.
