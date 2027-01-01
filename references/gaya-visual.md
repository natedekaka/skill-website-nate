# Gaya Visual — Catatan AI dan Informatika Nate

Nada: **modern, terang, akademik**. Tujuan: nyaman dibaca siswa/guru, terlihat rapi, tidak ramai.

## 1. Prinsip

- Terang dan bersih, bukan putih menyilaukan.
- Satu aksen utama; warna lain hanya pendukung.
- Hirarki jelas: judul > ringkasan > isi > metadata.
- Mobile-first; desktop tetap lega.
- Aksesibel: kontras cukup, fokus keyboard terlihat, target sentuh cukup besar. Kontras teks di atas warna aksen/CTA (termasuk tema Gelap) wajib lolos audit.

## 2. Token warna (Varian A — Indigo akademik + Teal pendukung)

Peran warna:
- **Indigo** = brand/CTA/link/fokus utama (tepercaya, pendidikan).
- **Teal** = pendukung identitas AI/info (badge/ikon/highlight), bukan CTA utama.
- Badge kelas mempertahankan makna warna stabil.

Token utama (tema `terang` / Indigo Akademik, default preferensi: **Sistem**):

```css
:root,
[data-theme="terang"] {
  --color-bg: #f7f8fc;
  --color-surface: #ffffff;
  --color-surface-alt: #eef2f8;
  --color-text: #111827;
  --color-text-muted: #4b5568;
  --color-border: #dbe3ee;
  --color-accent: #3730a3;       /* indigo utama */
  --color-accent-strong: #312e81;
  --color-accent-soft: #e0e7ff;
  --color-focus: #4f46e5;
  --color-hero-glow: rgba(55, 48, 163, 0.10);
  --color-on-accent: #ffffff;    /* teks/ikon di atas accent/CTA */
}
```

Token `gelap` (wajib audit kontras):

```css
[data-theme="gelap"] {
  --color-bg: #0b1220;
  --color-surface: #121a2b;
  --color-surface-alt: #182235;
  --color-text: #edf2fb;
  --color-text-muted: #b3c0d6;
  --color-border: #2a3852;
  --color-accent: #818cf8;
  --color-accent-strong: #a5b4fc;
  --color-accent-soft: #1e2342;
  --color-focus: #a5b4fc;
  --color-hero-glow: rgba(129, 140, 248, 0.14);
  --color-on-accent: #0b1220;    /* teks gelap di atas accent terang */
}
```

Tema lain (Kertas/Laut/Hutan/Ungu/Pink) tetap identitasnya, tetapi harus memakai peran token yang sama dan lolos cek kontras. Sumber kebenaran: `src/styles/tokens.css`.

## 3. Tipografi

- Sans UI/isi: font sans modern yang bersih (mis. Plus Jakarta Sans / Source Sans 3 / Inter, pilih satu yang konsisten).
- Monospace: untuk kode/command (mis. JetBrains Mono).
- Ukuran isi nyaman (16–18px), line-height 1.7 untuk artikel.
- Heading tegas, tidak dekoratif berlebihan (H1/H2 punya bobot jelas, mis. 700+).

## 4. Komponen UI

- **Header**: logo/teks situs "Catatan AI dan Informatika Nate", nav sederhana.
- **Header HP (≤640px)**: **satu baris** — brand di kiri; di kanan hanya dua tombol bulat 40px: Cari ikon-saja (`aria-label` Cari/Search) dan hamburger. `.nav-right` `flex: 0 0 auto; flex-basis: auto; flex-direction: row-reverse; align-items: center; gap: 0.5rem`; `.nav` `flex-wrap: nowrap; align-items: center; padding: 0.55rem 0` (saat scrolled `0.4rem 0`). `.nav-tools` dibuat transparan tanpa border/padding di HP; `.nav-tools-sep`, `.nav-tools .lang-switch`, dan `.nav-tools .theme-picker` disembunyikan (`display: none`) — toggle bahasa ID/EN dan pemilih tema pindah ke drawer. Tinggi header ±58px. Desktop/tablet (>640px) tidak berubah (search + ID/EN + tema tetap di header).
- **Search global header**: desktop/tablet boleh menampilkan form pencarian ringkas (`form method="get" action="/cari/?q="`) dengan input `name="q"` dan tombol submit ikon/label; submit mengarah ke halaman `/cari/` (client-side). Di HP (≤640px) form input disembunyikan dan diganti ikon Cari saja (link ke `/cari/`) agar header tetap 1 baris. Placeholder/label harus bilingual (ID/EN).
- **Hamburger drawer (mobile ≤640px)**: tombol hamburger bulat di ujung kanan header HP; klik buka panel slide-in dari kanan yang menutupi seluruh layar (on top, tidak terpotong header). Drawer berisi semua link navigasi + section **Pengaturan** di bawah (toggle bahasa ID/EN dan pemilih tema), dipisah garis. Drawer punya `padding-top: 3.25rem` dan tombol tutup bulat 40px agar tidak menimpa link pertama. Tutup via tombol X, klik di luar drawer (overlay), atau tombol ESC. Menggunakan token warna tema agar konsisten di semua tema. Aksesibilitas: `aria-expanded`, `aria-hidden`, `aria-controls`, `aria-label`, dan mencegah scroll body saat drawer terbuka.
- **Hero beranda**: nama situs + tagline + 2 CTA (Baca Artikel, Lihat Kegiatan) + satu blok pintasan Kelas X/XI/XII/AI (jumlah + topik unggulan). Jangan ulangi blok pintasan yang sama di section terpisah; ringkasan situs cukup 1 kalimat/panel ringkas.
- **Tombol/CTA**: warna latar pakai `--color-accent`; warna teks/ikon pakai `--color-on-accent` (bukan putih hardcoded) agar kontras aman di semua tema.
- **Kartu posting**: judul, deskripsi, tanggal, badge jenis/kelas/topik; artikel tutorial menampilkan badge `Tutorial`. Kartu listing kegiatan boleh memakai layout horizontal di desktop (gambar kiri, teks kanan) atau thumbnail dengan tinggi terbatas agar gambar portrait/sertifikat tidak mendominasi; di mobile tetap stack.
- **Badge kelas**:
  - X: hijau lembut
  - XI: biru lembut
  - XII: amber lembut
  - Umum: slate lembut
  - AI: teal/ungu lembut (konsisten, pilih satu)
- **Callout**: Tujuan belajar, Catatan penting, Perlu verifikasi, Latihan.
- **Tutorial**: gunakan callout/label jelas untuk Prasyarat, Alat & bahan, Hasil yang diharapkan, Perhatian/keamanan; langkah bernomor (`### Langkah N — ...`), blok kode untuk perintah, screenshot/foto bukti langkah dengan caption atribusi.
- **Blok kode**: kontras baik, tombol salin (opsional).
- **TOC**: untuk artikel panjang (h2/h3, `<details>`, default tertutup agar tidak mendorong konten; boleh dibuka). Halaman detail artikel juga menampilkan tag, navigasi artikel sebelumnya/berikutnya, dan artikel terkait (maks. 3).
- **Footer**: band `var(--color-surface)` + glow `--color-hero-glow`, border atas aksen + garis gradien tipis. Grid 3 kolom: brand lockup (`.brand-mark` + nama + sub) + deskripsi + CTA pill "Cari Artikel →" (`/cari/`); kolom **Halaman/Pages** (Beranda, Artikel, Kegiatan, Tentang) berupa grid 2×2 chip hover `--color-accent-soft` + panah (1 kolom di HP); kolom **Tautan/Links** berupa pill RSS & GitHub dengan ikon SVG inline. Bottom bar: `© {tahun} {siteName}` otomatis (kiri) + tombol pill "Kembali ke atas ↑" ke `#top` (kanan), menumpuk vertikal di HP. Semua teks footer di `i18n.ts`.
- **Filter/listing**: chip filter dan pager harus nyaman disentuh (tinggi target ~40px, gap cukup). Listing artikel pakai grid responsif 2–3 kolom + paginasi; jangan infinite scroll. Back-to-top tetap di footer (hindari floating button yang menutupi konten).
- **Tabel**: tabel lebar boleh scroll horizontal, tetapi harus ada indikator visual bahwa tabel bisa digeser (mis. label “Geser →”/“Scroll →” atau shadow tepi).
- **Share/detail**: halaman detail artikel/kegiatan boleh punya tombol share statis (Salin tautan, WhatsApp, Telegram, X) tanpa SDK/tracker pihak ketiga. Tombol harus jelas, bisa keyboard, target sentuh nyaman, dan menggunakan URL kanonik saat ini.
- **Roadmap/unduhan/progres**: halaman `/mulai/` dapat memakai checklist progres lokal (localStorage) dengan label jelas dan tombol reset; tanpa akun. Artikel tutorial boleh menampilkan section “Berkas unduhan” (nama, format, deskripsi, lisensi). Related posts tampil di artikel; kegiatan boleh menampilkan related sederhana.

## 5. Logo, favicon, dan ikon

- **Logo/favikon**: orisinal, sederhana, terbaca di 16–32px. Arah Varian A: konsep “N + node” (huruf N geometris + aksen node kecil).
- **Warna logo**: bg indigo `#3730a3`, mark putih, aksen node teal `#5EEAD4` (atau indigo muda) — konsisten dengan token.
- **Aset**: `public/favicon.svg` (utama) + `public/favicon.png` (fallback) + `public/brand/logo-nate.png` (mask brand mark header). Sinkronkan saat desain berubah.
- **Ikon kategori**: SVG orisinal, gaya konsisten (stroke/outline seragam), `currentColor`, 24x24. Kategori: Kelas X/XI/XII, AI, Tutorial, Kegiatan.
- Jangan meniru identitas brand lain; jangan pakai ilustrasi dekoratif berat.

## 6. Gambar & media

Prinsip: **diagram menjelaskan, foto membuktikan**. SVG menjelaskan konsep/alur; foto real menunjukkan objek/proses nyata agar artikel lebih empiris.

### Tiga jenis gambar

| Jenis | Dipakai untuk | Format | Aturan |
|---|---|---|---|
| **SVG orisinal** | Diagram konsep, alur, perbandingan | `.svg` | Default untuk materi penjelasan; warna mengikuti palet situs |
| **Foto real (karya sendiri / berlisensi)** | Objek/perangkat/proses nyata, kegiatan, bukti visual | `.webp` (utama) / `.jpg`/`.png` bila perlu | Untuk **artikel topik nyata wajib minimal 1** (selain SVG). Hanya karya sendiri atau sumber berlisensi jelas (CC/CC0/press kit resmi yang mengizinkan reuse); simpan lokal |
| **Screenshot** | Tutorial, UI, dokumentasi alat | `.png`/`.webp` | Dari halaman publik atau karya sendiri; potong relevan; tanpa data pribadi |

- Utamakan **SVG orisinal** untuk diagram. Tambahkan **foto real** bila topik membahas objek/perangkat/proses nyata (contoh: CPU/RAM/SSD/motherboard = SVG alur + foto komponen nyata).
- Foto real harus relevan dan menambah bukti/konteks (bukan dekorasi stok). Topik murni abstrak atau tidak ada foto layak/aman/berlisensi jelas → beri `Perlu verifikasi: foto real belum ditambahkan` dan minta keputusan pengguna sebelum publish.
- Jangan **hotlink** ke situs lain. Unduh, simpan di `public/images/<koleksi>/<slug>/`, catat sumbernya.
- Nama file deskriptif: `diagram-cpu-ram-ssd.svg`, `foto-ram-so-dimm-ddr4.jpg` (bukan `image1.png`).

### Kualitas SVG (wajib sebelum commit)

- **XML valid**: escape karakter khusus di teks/atribut (`&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`). `&` tanpa escape membuat browser menolak merender SVG (error XML; gambar/thumbnail tampak tidak muncul).
- **Validasi cepat**: `python3 -c "import xml.etree.ElementTree as ET,glob; [ET.parse(p) for p in glob.glob('public/images/**/*.svg')]"` atau buka URL SVG langsung di browser (`/images/.../*.svg`) dan pastikan tidak ada error XML.
- **Robust**: pakai font stack umum (`'Segoe UI',Inter,Arial,sans-serif`), pastikan `width/height/viewBox` ada, dan hindari fitur CSS yang rapuh pada konteks `<img>` (contoh: `marker-end` di class CSS — lebih aman sebagai atribut pada elemen `<path>`).
- **Cek tampil nyata**: jangan hanya cek file ada/HTTP 200; buka halaman artikel/listing dan pastikan gambar/thumbnail benar-benar tampil.

### Ukuran & performa

- Raster: lebar maksimal ~1600px, WebP kualitas ~80, ukuran file wajar (target < 300 KB per gambar).
- Sertakan `alt` bermakna dan `width/height` (atau aspect-ratio) untuk menghindari layout shift.
- Cover opsional; jangan wajib jika tidak menambah nilai.

### Caption & kredit (wajib untuk gambar non-orisinal)

Bedakan:

- **Alt text** = deskripsi untuk aksesibilitas: apa yang terlihat.
- **Caption** = konteks + asal-usul: dari mana, kapan, lisensi apa.

Format caption foto real (disarankan):
`*Foto: <penulis/sumber> · [<judul/halaman sumber>](URL) · lisensi: [<nama lisensi>](URL lisensi) · akses YYYY-MM-DD. (diubah: crop/resize, bila ada).*`

Contoh:

```md
![Diagram alur verifikasi empat langkah](/images/artikel/slug/alur-verifikasi.svg)
*Gambar: diagram orisinal Catatan AI dan Informatika Nate.*
```

```md
![Modul RAM laptop SO-DIMM DDR4](/images/artikel/slug/foto-ram-so-dimm-ddr4.jpg)
*Foto: D-Kuru/Wikimedia Commons · [DDR 4 RAM SO-DIMM 8GB](https://commons.wikimedia.org/wiki/File:DDR_4_RAM_SO-DIMM_8GB_by_Samsung-top_front_PNr%C2%B00838.jpg) · lisensi: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) · akses 2026-12-27.*
```

```md
*Tangkapan layar: [Halaman dokumentasi](https://contoh.com) pada 2026-12-22. Tampilan dapat berubah.*
```

```md
*Foto: Daniarsyah, 2026-12-22 (karya sendiri).*
```

### Batas penggunaan

- Hanya gambar milik sendiri, berlisensi jelas, press kit resmi, atau kutipan screenshot pendek untuk ulasan edukatif.
- Lisensi tidak jelas → **tautkan saja**, jangan disimpan di repo.
- Jangan memakai foto orang sebagai "bukti" peristiwa yang berbeda.
- Blur data pribadi (nama siswa, NIK, nilai, wajah anak) sebelum menyimpan screenshot/foto.
- Jangan mengubah logo atau mengklaim karya orang lain sebagai milik sendiri.
- Untuk foto CC BY-SA: berikan atribusi; perubahan hanya crop/resize sederhana dan dicatat bila dilakukan.

## 7. Aksesibilitas & perilaku

- Kontras teks memenuhi praktik WCAG yang baik.
- Fokus keyboard jelas (`:focus-visible`).
- Navigasi bisa dipakai keyboard.
- Hormati `prefers-reduced-motion`.
- Link eksternal jelas; sumber terbuka normal (bukan tab baru paksa kecuali perlu).

## 8. Hal yang dihindari

- Warna neon/kontras berlebihan.
- Terlalu banyak font/warna.
- Animasi dekoratif berat.
- Meniru identitas visual omarchy/brand lain.
- Menampilkan data pribadi sensitif di halaman publik.

## 9. Sistem Tema (Terintegrasi)

Situs mendukung **8 tema** yang dapat diganti pengguna via dropdown di header (desktop), drawer bagian **Pengaturan** (HP ≤640px), atau menekan tombol `T`:
1. **Terang** (Default, indigo akademik)
2. **Kertas** (Warm paper, aksen amber)
3. **Laut** (Soft blue, aksen blue)
4. **Hutan** (Soft green, aksen green)
5. **Ungu** (Aksen ungu)
6. **Pink** (Aksen pink)
7. **Gelap** (Dark slate, aksen indigo terang)
8. **Bound** (Dark teal-ink, aksen emas `#ffce00` + cyan fokus; terinspirasi palet Omarchy Bound)

Pilihan tema disimpan otomatis di `localStorage` kunci `site-theme`.

## 10. Responsivitas HP & Tablet

- **Mobile-first & Fluid**: Ukuran font memakai `clamp()`, kontainer fleksibel, padding menyesuaikan layar kecil.
- **Header & Navigasi**: Di HP (≤640px) header **1 baris** (±58px): brand di kiri; kanan hanya Cari ikon-saja (`aria-label`) dan hamburger, keduanya tombol bulat 40px. Hamburger membuka drawer slide-in dari kanan berisi link navigasi + section **Pengaturan** (Bahasa ID/EN & Tema) di bawah; on top, tutup via X bulat / klik di luar / ESC. Tinggi header dihemat lewat padding rapat dan kontrol ringkas.
- **Footer**: band surface dengan brand lockup, CTA Cari Artikel, kolom Halaman (chip 2×2) dan Tautan (pill ikon), plus bottom bar copyright + Kembali ke atas (`#top`). Di tablet 2 kolom (brand span penuh), di HP brand penuh + 2 kolom tautan dan bottom bar menumpuk.
- **Media & Tabel**: Gambar, blok kode (`pre`), dan tabel otomatis mendukung *scroll* horizontal tanpa merusak layout halaman.
- **Sentuhan**: Tombol dan elemen interaktif dirancang ramah sentuh (tinggi minimum ~40–44px).
