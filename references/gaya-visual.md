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

- Gunakan gambar relevan, ringan (WebP bila cocok).
- Selalu pakai `alt` bermakna.
- Beri `width/height` atau aspect-ratio untuk hindari layout shift.
- Gambar cover opsional; jangan wajib jika tidak menambah nilai.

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
- **Header & Navigasi**: Menu navigasi di HP dapat digeser secara horizontal (`overflow-x: auto`) agar tidak patah/turun berantakan.
- **Media & Tabel**: Gambar, blok kode (`pre`), dan tabel otomatis mendukung *scroll* horizontal tanpa merusak layout halaman.
- **Sentuhan**: Tombol dan elemen interaktif dirancang ramah sentuh (tinggi minimum ~40–44px).
