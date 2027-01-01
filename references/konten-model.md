# Model Konten — Catatan AI dan Informatika Nate

## 1. Jenis konten

| Jenis | Koleksi | Path | Tujuan |
|---|---|---|---|
| Kegiatan | `kegiatan` | `content/kegiatan/YYYY/MM/<slug>.md` | Dokumentasi kegiatan mengajar/sekolah atau catatan personal |
| Artikel | `artikel` | `content/artikel/YYYY/MM/<slug>.md` | Materi Informatika SMA (X/XI/XII) dan materi AI (SMA + Umum) |
| Kegiatan (EN) | `kegiatanEn` | `content/en/kegiatan/YYYY/MM/<slug>.md` | Terjemahan Inggris, path & slug sama, `lang: en` |
| Artikel (EN) | `artikelEn` | `content/en/artikel/YYYY/MM/<slug>.md` | Terjemahan Inggris, path & slug sama, `lang: en` |

## 2. Frontmatter Kegiatan

```yaml
---
title: "Judul kegiatan"
date: 2026-12-20
publishedAt: "2026-12-20T12:00:00Z" # opsional; wajib unik bila beberapa posting berbagi date sama
description: "Ringkasan 1-2 kalimat yang jelas."
jenis: "kegiatan" # kegiatan | mengajar | refleksi | dokumentasi | personal
tags: ["kegiatan-guru", "informatika"]
image: "/images/kegiatan/<slug>/cover.webp" # opsional; path dari public/
draft: false
---
```

### Aturan
- `jenis` wajib salah satu dari nilai yang disepakati.
- `description` wajib (untuk SEO dan kartu listing).
- `image` opsional; path dari `public/` (mis. `/images/kegiatan/<slug>/cover.webp`); jika ada, sertakan alt text saat dipakai di konten.
- `publishedAt` opsional; wajib diisi dan unik (ISO UTC) bila beberapa posting berbagi `date` yang sama — dicek `npm run check:order` (bagian dari `npm run build`).
- Posting ID tidak perlu menulis `lang` (default `id`); versi EN wajib `lang: en`.

## 3. Frontmatter Artikel

```yaml
---
title: "Judul materi"
date: 2026-12-20
publishedAt: "2026-12-20T12:00:00Z" # opsional; wajib unik bila beberapa posting berbagi date sama
description: "Ringkasan 1-2 kalimat yang jelas."
kelas: "X" # X | XI | XII | Umum
elemen: "BK" # BK | TIK | SK | JKI | AD | AP | DSI | PLB | AI-Umum | Lainnya
topik: ["ai", "literasi-ai"]
tags: ["informatika-sma", "ai"]
seri: # opsional, untuk seri berurutan
  id: "python-dasar-pemula" # stabil, sama ID/EN
  judul: "Dasar Pemrograman Python untuk Pemula" # diterjemahkan di EN
  bagian: 1
  total: 7
sumber:
  - nama: "Kemendikdasmen - ..."
    url: "https://..."
    catatan: "dokumen resmi; cek tahun/versi"
  - nama: "Dokumentasi resmi/primer - ..."
    url: "https://..."
    catatan: "akses 2026-12-20; versi dapat berubah"
image: "/images/artikel/<slug>/cover.svg" # opsional; path dari public/
draft: false
---
```

### Aturan artikel
- `kelas` wajib: `X`, `XI`, `XII`, atau `Umum`.
- `elemen`: pilih kode mapel yang relevan (`BK | TIK | SK | JKI | AD | AP | DSI | PLB`) atau `Lainnya`; khusus artikel AI Umum (`kelas: "Umum"`) gunakan `AI-Umum`. Jangan memakai kode `"AI"` (tidak ada di daftar elemen).
- `topik` minimal 1 item; artikel AI wajib menyertakan `ai`.
- `seri` opsional (untuk artikel berurutan): `{ id, judul, bagian, total }`. `id` stabil dan sama di ID/EN; `judul` diterjemahkan; `bagian`/`total` integer positif. Bila dipakai, tampilkan konteks seri di halaman artikel (navigasi "Bagian X dari Y").
- `sumber` wajib minimal 1 untuk artikel (kecuali catatan refleksi yang tidak mengklaim fakta kurikulum — tetap disarankan). Setiap item wajib punya `nama` dan `url` valid.
- **Referensi dirender otomatis** oleh halaman detail dari frontmatter `sumber` (heading `Referensi`/`References`). Jangan menulis `## Referensi`/`## References` atau daftar referensi manual di body Markdown — akan menghasilkan heading ganda.
- `publishedAt` opsional; wajib diisi dan unik (ISO UTC, mis. `"2026-12-24T12:00:00Z"`) bila beberapa posting berbagi `date` yang sama — dicek `npm run check:order` (bagian dari `npm run build`).
- Posting ID tidak perlu menulis `lang` (default `id`); versi EN wajib `lang: en`.
- Untuk materi kurikulum SMA: prioritaskan sumber resmi Kemendikdasmen.
- Jika situs resmi tidak dapat diakses saat penyusunan, tetap boleh dicantumkan dengan catatan jujur (`situs tidak dapat diakses saat penyusunan (YYYY-MM-DD), verifikasi ke dokumen resmi`) — jangan mengarang isi dokumen.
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

### Artikel (materi)
```md
## Tujuan belajar
## Konsep inti
## Contoh
## Video pembelajaran
## Latihan singkat
## Ringkasan
```

Bagian opsional artikel materi: Prasyarat, Langkah praktik, Kesalahan umum, Perlu verifikasi.

### Artikel (tutorial langkah-demi-langkah)
```md
## Tujuan
## Prasyarat
## Alat & bahan
## Estimasi waktu & tingkat kesulitan
## Konsep singkat
## Langkah-langkah
### Langkah 1 — ...
**Lakukan:** ...
**Hasil yang diharapkan:** ...
## Verifikasi hasil
## Troubleshooting / kesalahan umum
## Tantangan lanjutan
## Ringkasan
```

Aturan tutorial:
- Tetap koleksi `artikel` (frontmatter dasar sama). `format` opsional (`materi|tutorial`) boleh ditambah nanti bila schema situs mendukung.
- Langkah bernomor, berurutan, atomik (1 aksi utama per langkah).
- Tiap langkah penting punya **hasil yang diharapkan/checkpoint**.
- Sertakan verifikasi akhir dan troubleshooting (gejala → penyebab → solusi).
- Perintah/kode di blok kode; sebut versi alat bila relevan.
- Untuk topik nyata: screenshot/foto real berlisensi/karya sendiri sebagai bukti langkah.

Referensi **tidak ditulis di body** — dirender otomatis dari frontmatter `sumber` setelah isi artikel (heading `Referensi` untuk ID, `References` untuk EN).

## 4.1 Gambar & caption

- `image` di frontmatter = gambar cover (opsional), path dari `public/`, mis. `/images/artikel/<slug>/cover.svg`.
- Gambar di body: `![alt bermakna](/images/artikel/<slug>/<nama>.<ext>)` lalu baris caption miring.
- **Artikel topik objek/proses/perangkat nyata**: wajib minimal 1 foto real berlisensi jelas/karya sendiri (selain SVG diagram) sebagai bukti/konteks empiris. Topik abstrak/tidak ada foto layak → `Perlu verifikasi: foto real belum ditambahkan` + alasan + konfirmasi pengguna sebelum publish.
- Caption wajib untuk gambar non-orisinal: penulis/sumber, URL, lisensi/izin, tanggal akses (dan catatan crop/resize bila ada).
- Simpan gambar di `public/images/<koleksi>/<slug>/`; SVG untuk diagram, WebP/JPG/PNG untuk foto/screenshot.
- Nama deskriptif: `diagram-...svg`, `foto-<subjek>-<konteks>.jpg`/`.webp` (mis. `foto-cpu-intel-core-i7-2600k.jpg`).
- Jangan hotlink; jangan simpan gambar yang lisensinya tidak jelas.
- Detail format dan contoh: `references/gaya-visual.md` bagian 5.

## 4.2 Video YouTube (artikel)

- **Wajib dicari untuk setiap artikel:** minimal 1 video YouTube yang relevan dan kredibel sebagai pelengkap (bukan pengganti isi).
- Pakai **link YouTube biasa** pada baris sendiri (Markdown link), bukan iframe manual. Plugin `src/plugins/youtube-embed.mjs` akan merender menjadi player `youtube-nocookie`.
- Tambahkan catatan akses: tanggal diperiksa + domain privasi `youtube-nocookie` + keterangan bisa berubah.
- Pilih video yang sesuai topik/kelas; prioritaskan Bahasa Indonesia/kanal edukasi-resmi; cek judul, kanal, ketersediaan.
- Jika tidak ada video yang persis sesuai jenjang/kelas, boleh pakai video yang **konsepnya cocok** dengan catatan transparan (contoh: label kelas berbeda, konsep relevan sebagai pengantar).
- Jangan tambah klaim baru dari video. Jika tidak ada video layak, beri `Perlu verifikasi: video belum ditambahkan` dan minta keputusan pengguna sebelum publish.
- Kegiatan: video opsional.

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
publishedAt: "2026-12-20T12:00:00Z"
description: "Konsep dasar AI, contoh penggunaan, dan batasannya untuk siswa SMA."
kelas: "X"
elemen: "BK" # pilih elemen mapel paling relevan: BK|TIK|SK|JKI|AD|AP|DSI|PLB|Lainnya (bukan "AI")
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
publishedAt: "2026-12-20T12:00:00Z"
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
