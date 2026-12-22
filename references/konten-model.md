# Model Konten — Catatan AI dan Informatika Nate

## 1. Jenis konten

| Jenis | Koleksi | Path | Tujuan |
|---|---|---|---|
| Kegiatan | `kegiatan` | `content/kegiatan/YYYY/MM/<slug>.md` | Dokumentasi kegiatan mengajar/sekolah atau catatan personal |
| Artikel | `artikel` | `content/artikel/YYYY/MM/<slug>.md` | Materi Informatika SMA (X/XI/XII) dan materi AI (SMA + Umum) |

## 2. Frontmatter Kegiatan

```yaml
---
title: "Judul kegiatan"
date: 2026-12-20
description: "Ringkasan 1-2 kalimat yang jelas."
jenis: "kegiatan" # kegiatan | mengajar | refleksi | dokumentasi | personal
tags: ["kegiatan-guru", "informatika"]
image: "/images/<koleksi>/<slug>/cover.svg" # opsional; path dari public/
draft: false
---
```

### Aturan
- `jenis` wajib salah satu dari nilai yang disepakati.
- `description` wajib (untuk SEO dan kartu listing).
- `image` opsional; jika ada, sertakan alt text saat dipakai di konten.

## 3. Frontmatter Artikel

```yaml
---
title: "Judul materi"
date: 2026-12-20
description: "Ringkasan 1-2 kalimat yang jelas."
kelas: "X" # X | XI | XII | Umum
elemen: "BK" # BK | TIK | SK | JKI | AD | AP | DSI | PLB | AI-Umum | Lainnya
topik: ["ai", "literasi-ai"]
tags: ["informatika-sma", "ai"]
sumber:
  - nama: "Kemendikdasmen - ..."
    url: "https://..."
    catatan: "dokumen resmi; cek tahun/versi"
  - nama: "Dokumentasi resmi/primer - ..."
    url: "https://..."
    catatan: "akses 2026-12-20; versi dapat berubah"
image: "/images/<koleksi>/<slug>/cover.svg" # opsional; path dari public/
draft: false
---
```

### Aturan artikel
- `kelas` wajib: `X`, `XI`, `XII`, atau `Umum`.
- `topik` minimal 1 item; artikel AI wajib menyertakan `ai`.
- `sumber` wajib minimal 1 untuk artikel (kecuali catatan refleksi yang tidak mengklaim fakta kurikulum — tetap disarankan).
- Untuk materi kurikulum SMA: prioritaskan sumber resmi Kemendikdasmen.
- Untuk materi AI/teknologi cepat berubah: cantumkan tanggal akses/versi.
- Jangan mengisi `sumber` palsu. Jika belum ada sumber, tandai draft dan `Perlu verifikasi`.

## 4. Struktur isi yang disarankan

### Kegiatan
```md
## Konteks
## Apa yang dilakukan
## Hasil / dokumentasi
## Refleksi
```

### Artikel
```md
## Tujuan belajar
## Konsep inti
## Contoh
## Latihan singkat
## Ringkasan
## Referensi
```

Bagian opsional artikel: Prasyarat, Langkah praktik, Kesalahan umum, Perlu verifikasi.

## 4.1 Gambar & caption

- `image` di frontmatter = gambar cover (opsional), path dari `public/`, mis. `/images/artikel/<slug>/cover.svg`.
- Gambar di body: `![alt bermakna](/images/artikel/<slug>/<nama>.<ext>)` lalu baris caption miring.
- Caption wajib untuk gambar non-orisinal: sumber, URL, tanggal akses, lisensi/izin.
- Simpan gambar di `public/images/<koleksi>/<slug>/`; SVG untuk diagram, WebP/PNG untuk foto/screenshot.
- Jangan hotlink; jangan simpan gambar yang lisensinya tidak jelas.
- Detail format dan contoh: `references/gaya-visual.md` bagian 5.

## 5. Konvensi penamaan

- Slug: huruf kecil, strip, tanpa spasi/karakter aneh. Contoh: `pengenalan-ai-kelas-x`.
- Path: `content/artikel/2026/12/pengenalan-ai-kelas-x.md`.
- Gambar: nama deskriptif, format WebP/PNG/JPG sesuai kebutuhan; sertakan alt text bermakna.
- Hindari mengubah slug yang sudah dipublish tanpa kebutuhan (bisa memutus tautan).

## 6. Contoh singkat

### Kegiatan
```yaml
---
title: "Refleksi penggunaan AI untuk umpan balik tugas"
date: 2026-12-20
description: "Catatan singkat pemakaian AI untuk membantu umpan balik tugas Informatika."
jenis: "refleksi"
tags: ["kegiatan-guru", "ai"]
draft: false
---
```

### Artikel AI SMA
```yaml
---
title: "Pengenalan Kecerdasan Artifisial untuk Kelas X"
date: 2026-12-20
description: "Konsep dasar AI, contoh penggunaan, dan batasannya untuk siswa SMA."
kelas: "X"
elemen: "BK"
topik: ["ai", "literasi-digital"]
tags: ["informatika-sma", "ai", "kelas-x"]
sumber:
  - nama: "Kemendikdasmen - dokumen kurikulum Informatika SMA (cek versi terbaru)"
    url: "https://..."
    catatan: "resmi; verifikasi versi"
draft: false
---
```

### Artikel AI Umum
```yaml
---
title: "Cara menilai jawaban AI dengan kritis"
date: 2026-12-20
description: "Panduan singkat memeriksa akurasi jawaban AI untuk guru dan siswa."
kelas: "Umum"
elemen: "AI-Umum"
topik: ["ai", "literasi-ai"]
tags: ["ai", "literasi-digital"]
sumber:
  - nama: "Sumber primer/kredibel terkait"
    url: "https://..."
    catatan: "akses 2026-12-20"
draft: false
---
```
