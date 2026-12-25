# Gaya Visual — Catatan AI dan Informatika Nate

Nada: **modern, terang, akademik**. Tujuan: nyaman dibaca siswa/guru, terlihat rapi, tidak ramai.

## 1. Prinsip

- Terang dan bersih, bukan putih menyilaukan.
- Satu aksen utama; warna lain hanya pendukung.
- Hirarki jelas: judul > ringkasan > isi > metadata.
- Mobile-first; desktop tetap lega.
- Aksesibel: kontras cukup, fokus keyboard terlihat, target sentuh cukup besar.

## 2. Token warna (rekomendasi)

```css
:root {
  --color-bg: #f8fafc;          /* slate-50 */
  --color-surface: #ffffff;
  --color-surface-alt: #f1f5f9; /* slate-100 */
  --color-text: #0f172a;        /* slate-900 */
  --color-text-muted: #475569;  /* slate-600 */
  --color-border: #e2e8f0;      /* slate-200 */
  --color-accent: #0f766e;      /* teal-700, akademik/tenang */
  --color-accent-soft: #ccfbf1; /* teal-100 */
  --color-focus: #0ea5a4;
}
```

Mode gelap opsional (fase lanjut). Default terang.

## 3. Tipografi

- Sans UI/isi: font sans modern yang bersih (mis. Plus Jakarta Sans / Source Sans 3 / Inter, pilih satu yang konsisten).
- Monospace: untuk kode/command (mis. JetBrains Mono).
- Ukuran isi nyaman (16–18px), line-height 1.7 untuk artikel.
- Heading tegas, tidak dekoratif berlebihan.

## 4. Komponen UI

- **Header**: logo/teks situs "Catatan AI dan Informatika Nate", nav sederhana.
- **Header HP (≤640px)**: dua baris — baris 1 brand; baris 2 alat (Cari ikon-saja, toggle bahasa ID/EN, pemilih tema) sejajar dengan tombol hamburger di kanan (`.nav-right` `flex-direction: row-reverse`, `align-items: center`, `gap: 0.5rem`). `.nav-tools` menyusut sesuai konten (`width: auto; flex: 0 1 auto; flex-wrap: nowrap`), pemisah `.nav-tools-sep` disembunyikan, `.theme-select` dipadatkan (`max-width: 110px`), `.nav` padding `0.6rem 0` + gap `0.5rem` agar tinggi header hemat. Tombol cari ikon-saja wajib `aria-label` (Cari/Search) dan target sentuh ≥40px. Desktop/tablet (>640px) tidak berubah.
- **Hamburger drawer (mobile ≤640px)**: tombol hamburger di ujung kanan baris alat HP; klik buka panel slide-in dari kanan yang menutupi seluruh layar (on top, tidak terpanggi header). Drawer berisi semua link navigasi; search, pengbahasa ID/EN, dan pemilih tema tetap di baris alat header. Tutup via tombol X, klik di luar drawer (overlay), atau tombol ESC. Menggunakan token warna tema agar konsisten di semua tema. Aksesibilitas: `aria-expanded`, `aria-hidden`, `aria-controls`, `aria-label`, dan mencegah scroll body saat drawer terbuka.
- **Hero beranda**: nama situs + tagline + 2 CTA (Baca Artikel, Lihat Kegiatan).
- **Kartu posting**: judul, deskripsi, tanggal, badge jenis/kelas/topik.
- **Badge kelas**:
  - X: hijau lembut
  - XI: biru lembut
  - XII: amber lembut
  - Umum: slate lembut
  - AI: teal/ungu lembut (konsisten, pilih satu)
- **Callout**: Tujuan belajar, Catatan penting, Perlu verifikasi, Latihan.
- **Blok kode**: kontras baik, tombol salin (opsional).
- **TOC**: untuk artikel panjang.
- **Footer**: deskripsi singkat, tautan, RSS, GitHub.

## 5. Gambar & media

### Tiga jenis gambar

| Jenis | Dipakai untuk | Format | Aturan |
|---|---|---|---|
| **SVG orisinal** | Diagram konsep, alur, perbandingan | `.svg` | Default untuk materi penjelasan; warna mengikuti palet situs |
| **Foto/ilustrasi unduhan** | Berita, kegiatan, profil, produk | `.webp` (atau `.png`/`.jpg` bila perlu) | Hanya dari sumber resmi, CC/public domain, atau press kit; simpan lokal |
| **Screenshot** | Tutorial, UI, dokumentasi alat | `.png`/`.webp` | Dari halaman publik atau karya sendiri; potong relevan; tanpa data pribadi |

- Utamakan **SVG orisinal** untuk diagram. Foto dan screenshot dipakai bila menambah bukti/konteks yang tidak bisa digantikan diagram.
- Jangan **hotlink** ke situs lain. Unduh, simpan di `public/images/<koleksi>/<slug>/`, catat sumbernya.
- Nama file deskriptif: `lampu-ai.svg`, bukan `image1.png`.

### Ukuran & performa

- Raster: lebar maksimal ~1600px, WebP kualitas ~80, ukuran file wajar (target < 300 KB per gambar).
- Sertakan `alt` bermakna dan `width/height` (atau aspect-ratio) untuk menghindari layout shift.
- Cover opsional; jangan wajib jika tidak menambah nilai.

### Caption & kredit (wajib untuk gambar non-orisinal)

Bedakan:

- **Alt text** = deskripsi untuk aksesibilitas: apa yang terlihat.
- **Caption** = konteks + asal-usul: dari mana, kapan, lisensi apa.

Contoh:

```md
![Diagram alur verifikasi empat langkah](/images/artikel/slug/alur-verifikasi.svg)
*Gambar: [Nama sumber](https://contoh.com/halaman) · diakses 2026-12-22 · lisensi: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
```

```md
*Tangkapan layar: [Halaman dokumentasi](https://contoh.com) pada 2026-12-22. Tampilan dapat berubah.*
```

```md
*Foto: Daniarsyah, 2026-12-22.*
```

### Batas penggunaan

- Hanya gambar milik sendiri, berlisensi jelas, press kit resmi, atau kutipan screenshot pendek untuk ulasan edukatif.
- Lisensi tidak jelas → **tautkan saja**, jangan disimpan di repo.
- Jangan memakai foto orang sebagai "bukti" peristiwa yang berbeda.
- Blur data pribadi (nama siswa, NIK, nilai, wajah anak) sebelum menyimpan screenshot.
- Jangan mengubah logo atau mengklaim karya orang lain sebagai milik sendiri.

## 6. Aksesibilitas & perilaku

- Kontras teks memenuhi praktik WCAG yang baik.
- Fokus keyboard jelas (`:focus-visible`).
- Navigasi bisa dipakai keyboard.
- Hormati `prefers-reduced-motion`.
- Link eksternal jelas; sumber terbuka normal (bukan tab baru paksa kecuali perlu).

## 7. Hal yang dihindari

- Warna neon/kontras berlebihan.
- Terlalu banyak font/warna.
- Animasi dekoratif berat.
- Meniru identitas visual omarchy/brand lain.
- Menampilkan data pribadi sensitif di halaman publik.

## 8. Sistem Tema (Terintegrasi)

Situs mendukung 5 tema yang dapat diganti pengguna via dropdown header atau menekan tombol `T`:
1. **Terang** (Default, slate/teal bersih)
2. **Kertas** (Warm paper, aksen amber)
3. **Laut** (Soft blue, aksen blue)
4. **Hutan** (Soft green, aksen green)
5. **Gelap** (Dark slate, aksen teal)

Pilihan tema disimpan otomatis di `localStorage` kunci `site-theme`.

## 9. Responsivitas HP & Tablet

- **Mobile-first & Fluid**: Ukuran font memakai `clamp()`, kontainer fleksibel, padding menyesuaikan layar kecil.
- **Header & Navigasi**: Di HP (≤640px) header 2 baris: brand di atas; baris alat berisi Cari (ikon-saja, `aria-label`), ID/EN, Tema sejajar dengan tombol hamburger di kanan. Hamburger membuka drawer slide-in dari kanan berisi link navigasi (on top, tutup via X / klik di luar / ESC). Tinggi header dihemat lewat padding/gap rapat dan kontrol ringkas.
- **Media & Tabel**: Gambar, blok kode (`pre`), dan tabel otomatis mendukung *scroll* horizontal tanpa merusak layout halaman.
- **Sentuhan**: Tombol dan elemen interaktif dirancang ramah sentuh (tinggi minimum ~40–44px).
