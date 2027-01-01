# Arsitektur Website — Catatan AI dan Informatika Nate

Dokumen ini mengunci keputusan teknis. Untuk langkah scaffold/deploy detail, ikuti `make-website-git`.

## 1. Keputusan utama

| Aspek | Keputusan |
|---|---|
| Jenis | Website statis (SSG) |
| Stack default | Astro 7.5.2 + Tailwind CSS v4 + TypeScript (Node >=22.23.4) |
| Output | HTML statis di `dist/` |
| Hosting | GitHub Pages |
| CI/CD | GitHub Actions (`.github/workflows/pages.yml`) |
| Repo | `natedekaka.github.io` (default, user site) |
| URL awal | `https://natedekaka.github.io/` |
| Domain kustom | Belum. Nanti opsional via Cloudflare DNS |
| Base path | Tidak dipakai (`base` kosong) karena user site disajikan di root |
| Bahasa | Indonesia (`lang="id"`) + Inggris (`/en/...`, `lang="en"`) |
| Konten | Markdown + frontmatter di `content/` (ID) dan `content/en/` (EN) |

### Catatan base path
Karena repo bernama `<username>.github.io`, GitHub Pages menyajikannya langsung di `https://natedekaka.github.io/`. Helper `withBase()` di `src/lib/i18n.ts` tetap ada dan otomatis tidak menambah prefix saat `base` kosong; bila kelak pindah ke project site/subpath, cukup set `base` di `astro.config.mjs`.

## 2. Struktur folder proyek (target)

```text
natedekaka.github.io/
├── .github/workflows/pages.yml
├── content/
│   ├── kegiatan/YYYY/MM/<slug>.md
│   ├── artikel/YYYY/MM/<slug>.md
│   └── en/
│       ├── kegiatan/YYYY/MM/<slug>.md
│       └── artikel/YYYY/MM/<slug>.md
├── public/
│   ├── favicon.svg
│   ├── og-default.png
│   └── images/
├── scripts/
│   ├── check-i18n.mjs
│   └── check-order.mjs
├── src/
│   ├── components/
│   ├── content.config.ts
│   ├── layouts/
│   ├── pages/
│   │   ├── index.astro
│   │   ├── mulai.astro
│   │   ├── tentang.astro
│   │   ├── cari.astro
│   │   ├── kegiatan/index.astro
│   │   ├── kegiatan/[...slug].astro
│   │   ├── artikel/[...page].astro
│   │   ├── artikel/[...slug].astro
│   │   ├── daftar-isi.astro
│   │   ├── kelas/x.astro
│   │   ├── kelas/xi.astro
│   │   ├── kelas/xii.astro
│   │   ├── kelas/umum.astro
│   │   ├── topik/index.astro
│   │   ├── topik/[topik].astro
│   │   ├── rss.xml.ts
│   │   ├── search-id.json.ts
│   │   ├── search-en.json.ts
│   │   ├── en/ (mirror semua rute di atas)
│   │   └── 404.astro
│   ├── styles/
│   │   ├── global.css
│   │   └── tokens.css
│   └── lib/
├── astro.config.mjs
├── package.json
└── README.md
```

Catatan: gambar per posting disimpan di `public/images/<koleksi>/<slug>/`, bukan satu folder dengan Markdown.

## 3. Rute & perilaku

- `/` Beranda: hero ringkas (profil Nate + CTA utama "Mulai Belajar" ke `/mulai/`), section jalur belajar unggulan (4 kartu, link ke `/mulai/`), "Jelajah Cepat" (chip kelas/topik), artikel terbaru dibatasi (1+3), tentang singkat. Beranda adalah pintu arah, bukan feed panjang.
- `/mulai/`: panduan jalur belajar berurutan (6 jalur: Spreadsheet X, Python XI, IoT Wokwi XII, AI untuk belajar, Keamanan digital, Web dari nol). Tiap jalur punya estimasi, langkah 1–n dengan link artikel nyata, "Lanjutan (opsional)", dan CTA "Mulai langkah 1". Boleh ada checklist progres lokal (localStorage) tanpa backend.
- `/tentang/`: bio profesional utama + alasan/prinsip/isi situs; personal singkat opsional.
- `/kegiatan/`: daftar semua kegiatan, terbaru dulu.
- `/artikel/`: daftar semua artikel, terbaru dulu (paginasi 24/halaman) + pintasan filter cepat (kelas/AI/tutorial/topik). Pertahankan paginasi; jangan infinite scroll.
- `/daftar-isi/`: daftar isi artikel kompak per Kelas → Elemen (dibangkitkan otomatis dari content collection).
- `/kelas/x|xi|xii|umum/`: filter `kelas` + ringkasan jumlah artikel/tutorial/elemen.
- `/topik/`: indeks semua topik.
- `/topik/ai/`: filter topik/tag `ai`.
- `/topik/<topik>/`: filter topik lain.
- `/cari/`: pencarian client-side (indeks `search-id.json.ts`; judul, deskripsi, heading H2/H3, kelas, topik, tags) dengan highlight, konteks heading, dan query URL `?q=`; `/en/cari/` memakai `search-en.json.ts`. Header boleh menyediakan form search global `GET` ke `/cari/?q=` di desktop/tablet; HP (≤640px) tetap ikon Cari saja.
- Semua rute punya pasangan `/en/...` (bahasa Inggris).
- Detail artikel/kegiatan: `/artikel/YYYY/MM/<slug>/`, `/kegiatan/YYYY/MM/<slug>/` (+ `/en/...`). Referensi artikel dirender otomatis dari frontmatter `sumber` (heading `Referensi`/`References`); halaman artikel menampilkan breadcrumb (`Beranda / Artikel / Kelas`), kotak seri "Bagian X dari Y" bila frontmatter `seri` ada, TOC (h2/h3, default tertutup/mobile-first), tag, navigasi artikel sebelumnya/berikutnya, artikel terkait, dan tombol share statis. Halaman kegiatan menampilkan posting terkait sederhana. Berkas unduhan (opsional) ditautkan dari konten ke `public/files/<slug>/...`.
- `/rss.xml`: feed posting terbaru.
- 404: ramah, ada tautan balik ke beranda.

## 4. Koleksi konten

Empat koleksi: `kegiatan`, `artikel`, `kegiatanEn`, `artikelEn` (didefinisikan di `src/content.config.ts`; pasangan EN memakai schema yang sama).
- Slug dibentuk dari path file (`YYYY/MM/slug`).
- `draft: true` tidak ditampilkan di listing/production build.
- Listing di-generate dari koleksi, bukan ditulis manual.
- Urutan terbaru dulu memakai `publishedAt` bila ada, lalu `date`, lalu `id` (`src/lib/content.ts`); `npm run check:order` (dipanggil di `npm run build`) gagal bila ada posting dengan `date` sama tanpa `publishedAt` unik.
- `npm run check:i18n` melaporkan posting ID tanpa versi EN (warning-only; `-- --strict` untuk gagal).

## 5. Navigasi

Header: Beranda, Artikel (link langsung), Kelas (submenu X/XI/XII/Umum), AI, Kegiatan, Tentang. Daftar Isi mudah diakses dari halaman Artikel dan footer.
Footer: nama situs, deskripsi singkat, pintasan halaman/topik/kelas, RSS, GitHub, hak cipta.

- **Drawer mobile diletakkan di luar `<header>`**: overlay dan panel drawer adalah sibling langsung setelah `</header>`, bukan di dalam header. Alasan: `.site-header` menggunakan `backdrop-filter` yang menciptakan containing block baru, sehingga `position: fixed` pada elemen di dalam header akan relatif terhadap header, bukan viewport. Dengan diletakkan di luar header, drawer tampil on top sepenuh layar dan tidak terpengaruh sticky/overflow header.
- **Header HP single-row**: pada ≤640px, `.nav` menjadi satu baris (`flex-wrap: nowrap; align-items: center; padding: 0.55rem 0`), brand di kiri, `.nav-right` `flex: 0 0 auto; flex-basis: auto; row-reverse` berisi `.nav-tools` (hanya Cari ikon-saja; lang-switch & theme-picker header disembunyikan) dan `.nav-toggle` bulat 40px di kanan. `.nav-right > nav` dan `.nav-links` disembunyikan di HP (link pindah ke drawer). Pencarian ikon-saja tetap punya `aria-label` dan target ≥40px. Desktop/tablet boleh menampilkan form search global (`GET` ke `/cari/?q=`) di header; input ini disembunyikan di HP agar header tetap 1 baris.
- **Pengaturan di drawer + sinkronisasi tema**: drawer memuat link navigasi lalu `.drawer-settings` (Bahasa + `ThemePicker` dengan prop `id="theme-select-drawer"`). `ThemePicker` menerima prop `id` agar ID select unik, dan script inisialisasinya memakai guard global `window.__siteThemeInit` + inisialisasi `DOMContentLoaded`: satu listener `T`, `querySelectorAll('.theme-select')` disinkronkan saat tema berubah. Drawer memakai `padding-top: 3.25rem` + tombol tutup bulat agar tidak menimpa link pertama.
- **Footer**: grid 3 kolom (brand 1.7fr + Halaman 1fr + Tautan 1fr); `#top` dipasang di `<body>`; teks footer (Halaman/Tautan/CTA/Back to top/Pengaturan) di `i18n.ts`; animasi hover dimatikan pada `prefers-reduced-motion`.

## 6. SEO & metadata

- `title` unik per halaman.
- `description` dari frontmatter.
- Open Graph/Twitter card dasar.
- Canonical URL.
- Sitemap.
- `lang="id"` / `lang="en"`.
- Gambar OG: cover raster artikel dipakai bila ada; cover SVG/tanpa image memakai fallback OG raster kontekstual (default/kelas X/XI/XII/Umum/AI) agar preview sosial konsisten.
- JSON-LD Schema.org (data nyata saja): `WebSite` (+ `SearchAction` ke `/cari/?q=`) di layout, `BreadcrumbList` untuk halaman bertingkat, `BlogPosting`/`Article` untuk detail artikel/kegiatan. Jangan mengarang author/dateModified/rating.
- Tombol share di halaman detail harus statis (copy link + intent URL WhatsApp/Telegram/X) tanpa SDK/tracker pihak ketiga.

## 7. Deployment

- Push ke branch utama memicu GitHub Actions build + deploy Pages.
- PR hanya build/check (tanpa deploy).
- Domain belum disetel. Saat domain dibeli nanti: set custom domain di GitHub Pages + CNAME di Cloudflare DNS (DNS only dulu), aktifkan HTTPS.

## 8. Batas

- Tidak ada: login, database, komentar server, form backend, dashboard admin.
- Fitur interaktif dibatasi pada kebutuhan UX statis (tema/nav/TOC/pencarian client-side/JSON-LD statis/share link/copy-link lokal).
- Komentar pihak ketiga (Giscus/Utterances) bukan default; butuh keputusan eksplisit (privasi, moderasi, script eksternal, ketergantungan akun GitHub).
- Newsletter/subscribe hanya link/kanal eksternal sederhana; tanpa form backend sendiri.
- Bila butuh fitur dinamis, pindah/pecah ke proyek Laravel (`laravel-webapp`).

## 9. Fitur Tema & Responsif (Standar Baru)

- **Sistem Tema**: 8 tema (Terang, Kertas, Laut, Hutan, Ungu, Pink, Gelap, Bound) dengan token CSS (`--color-*` di `src/styles/tokens.css`), tersimpan di `localStorage` (`site-theme`), pemilih dropdown di header (desktop) / drawer bagian Pengaturan (HP), tombol siklus `T`, dan script anti-flash di `<head>`.
- **Responsivitas**: Desain mobile-first dengan breakpoint teruji untuk Tablet (`<=980px`) dan HP (`<=640px` dan `<=420px`), navigasi HP memakai hamburger drawer + header 1 baris (brand + Cari & hamburger bulat; ID/EN & tema di drawer bagian Pengaturan), footer responsif (3→2→2 kolom), serta elemen gambar/tabel/kode yang aman dan tidak overflow.
