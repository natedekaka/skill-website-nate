# Changelog — skill-website-nate

## 0.21.0 — 2027-01-01

- Kualitas konten: tambah aturan/ceklist **tautan internal** (minimal 1–2 link relatif ke artikel/kegiatan terkait yang sudah ada, relevan, tanpa menambah klaim) di `SKILL.md` (Definisi selesai) dan `references/posting-sop.md` (alur + checklist artikel).

## 0.20.0 — 2026-12-31

- Tambah tema **Bound** (dark teal-ink, aksen emas `#ffce00`, fokus cyan `#00e8d4`; palet terinspirasi tema Omarchy Bound). Standar tema menjadi 8: Terang, Kertas, Laut, Hutan, Ungu, Pink, Gelap, Bound.
- Tema gelap (Gelap, Bound) wajib lolos audit kontras (termasuk teks di atas warna aksen/CTA).

## 0.19.0 — 2026-12-31

- Hapus tema **Kuning** (terlalu mirip dengan Kertas); tema standar menjadi 7: Terang, Kertas, Laut, Hutan, Ungu, Pink, Gelap.

## 0.18.0 — 2026-12-31

- Roadmap `/mulai/`: boleh checklist progres lokal (localStorage) tanpa backend.
- Konten: pola berkas unduhan statis (`public/files/<slug>/`) untuk tutorial/praktik; video default YouTube (Loom hanya tautan biasa).
- Detail: related posts untuk kegiatan + pola section unduhan.

## 0.17.0 — 2026-12-31

- SEO: kunci penggunaan JSON-LD Schema.org (`WebSite` + `SearchAction`, `BreadcrumbList`, `BlogPosting`/`Article`) berbasis data nyata.
- Share: tombol share statis saja (copy link/intent URL), tanpa SDK/tracker pihak ketiga.
- Batas: newsletter hanya link eksternal; komentar pihak ketiga (Giscus/Utterances) bukan default dan butuh keputusan eksplisit.

## 0.16.0 — 2026-12-31

- Arah visual Varian A dikunci: default **Indigo akademik** (CTA/link/fokus) + teal sebagai pendukung identitas AI/info.
- `references/gaya-visual.md`: token Terang/Gelap spesifik, peran warna, aturan kontras (Gelap/Kuning), arah favicon/brand mark “N + node”, dan ikon kategori SVG.
- `SKILL.md`: ringkasan gaya visual diselaraskan (palet, logo/ikon, audit kontras).

## 0.15.0 — 2026-12-31

- Beranda: tambah pola section **Jalur Belajar / Learning Path** ringkas (tautan ke `/mulai/`, tidak duplikatif) di struktur halaman.
- Header search: desktop/tablet boleh memakai form global `GET` ke `/cari/?q=`; HP (≤640px) tetap ikon Cari saja + hamburger (header 1 baris).
- Listing artikel: tegaskan grid 2–3 kolom + paginasi; **tanpa infinite scroll**. Filter/pager harus nyaman disentuh (~40px), back-to-top tetap di footer.
- Sinkronisasi aturan di `SKILL.md`, `references/arsitektur.md`, dan `references/gaya-visual.md`.

## 0.14.0 — 2026-12-30

- Tambah halaman `/mulai/` (Start Here, ID/EN) sebagai panduan belajar kurasi; tautan dari beranda/footer/Tentang.
- Perkuat halaman Tentang: blok alasan situs, prinsip penulisan, dan isi/pembeda situs.
- Rute/UX diperbarui di referensi: filter cepat artikel, ringkasan elemen halaman kelas, pencarian `?q=` + highlight + konteks heading, OG fallback raster kontekstual per kelas/AI.

## 0.13.0 — 2026-12-29

- Struktur halaman diperbarui: tambah arsip `/kelas/umum/` dan indeks `/topik/` (plus pasangan `/en/...`); submenu Kelas mencakup Umum.
- `references/arsitektur.md`: rute/struktur selaras (kelas umum, topik index, daftar-isi, paginasi artikel) dan catatan detail artikel (TOC, tag, prev/next, terkait).
- `references/gaya-visual.md`: kartu posting mencatat badge `Tutorial`; TOC/detail artikel mencatat navigasi sebelumnya/berikutnya dan artikel terkait.

## 0.12.0 — 2026-12-27

- **Fitur artikel tutorial (opsi A)**: dukungan artikel tutorial langkah-demi-langkah yang lengkap, teratur, sistematis (tetap koleksi `artikel`, tanpa ubah schema situs).
- Tambah `templates/tutorial-template.md` (tujuan, prasyarat, alat/bahan, estimasi, konsep singkat, langkah bernomor dengan hasil yang diharapkan, verifikasi, troubleshooting, tantangan lanjutan, ringkasan).
- `SKILL.md`: cakupan + workflow + definisi selesai diperbarui untuk format tutorial.
- `references/konten-model.md`: struktur isi tutorial + aturan tutorial.
- `references/posting-sop.md`: checklist tutorial.
- `references/prompts-posting.md`: prompt tutorial + one-liner tutorial (penomoran section disesuaikan).
- `references/gaya-visual.md`: pola visual tutorial (callout prasyarat/hasil yang diharapkan/perhatian, langkah bernomor, screenshot bukti).
- `README.md`: daftar template/cakupan diperbarui.

## 0.11.0 — 2026-12-27

- **Aturan baru (foto real empiris)**: untuk artikel topik objek/proses/perangkat nyata, wajib sertakan minimal 1 foto real berlisensi jelas/karya sendiri **selain** SVG diagram; foto harus menambah bukti/konteks (bukan dekorasi). Pengecualian: topik abstrak/tidak ada foto layak → `Perlu verifikasi: foto real belum ditambahkan` + alasan + konfirmasi pengguna sebelum publish.
- `SKILL.md`: aturan 9 diperluas (SVG + foto real + lisensi/atribusi/privasi + pengecualian), workflow/desain selesai diperbarui.
- `references/gaya-visual.md`: prinsip “diagram menjelaskan, foto membuktikan”, kriteria foto real, format caption atribusi standar, batas CC BY-SA/privasi.
- `references/posting-sop.md`: langkah “pilih foto real” dan checklist foto real.
- `references/konten-model.md`, `references/prompts-posting.md`, `templates/artikel-template.md`: konvensi nama file foto, contoh caption, dan prompt/template diperbarui.

## 0.10.0 — 2026-12-25

- Tambah aturan **`publishedAt` unik** bila beberapa posting berbagi `date` sama + `npm run check:order` (dipanggil di `npm run build`) di `SKILL.md`, `references/konten-model.md`, `references/posting-sop.md`, `references/prompts-posting.md`, `references/arsitektur.md`, dan kedua template.
- Tegaskan **referensi dirender otomatis** dari frontmatter `sumber`; hapus `## Referensi` dari template/struktur/prompt dan tambah checklist anti-heading-ganda.
- Perjelas `elemen`: AI SMA pakai elemen mapel relevan (`BK|TIK|SK|JKI|AD|AP|DSI|PLB|Lainnya`), AI Umum pakai `AI-Umum`; kode `"AI"` tidak dipakai.
- Perjelas `check:i18n`: default warning-only, `npm run check:i18n -- --strict` untuk gagal; posting ID tanpa `lang`, EN wajib `lang: en`.
- Perbarui fakta repo: **8 tema** (tambah Ungu, Pink, Kuning), Astro 7.5.2 + Node >=22.23.4, empat koleksi ID/EN (`content/en/...`), rute `/cari/` & `/en/cari/` dengan indeks client-side, struktur folder `scripts/` + `src/content.config.ts`.
- Perbaiki path gambar template kegiatan ke `/images/kegiatan/<slug>/cover.webp`.

## 0.9.0 — 2026-12-25

- Header HP (≤640px) jadi **single-row**: brand kiri, kanan hanya Cari ikon-saja + hamburger bulat 40px (±58px); ID/EN dan pemilih tema pindah ke drawer bagian **Pengaturan** (`references/gaya-visual.md`).
- Catatan teknis `ThemePicker`: prop `id` untuk select unik (header & drawer), guard `window.__siteThemeInit` + sinkronisasi semua `.theme-select` dan shortcut `T` satu listener; drawer `padding-top` + tombol tutup bulat (`references/arsitektur.md`).
- Dokumentasikan upgrade footer: band surface, brand lockup + CTA Cari Artikel, kolom Halaman chip 2×2, pill RSS/GitHub, bottom bar copyright + `#top`.
- Perbarui checklist pra-publish: header HP single-row, Pengaturan di drawer, dan footer (`references/posting-sop.md`).
- Selaraskan `SKILL.md`, `references/arsitektur.md` §9, dan `references/gaya-visual.md` §9 dengan layout terbaru.

## 0.8.0 — 2026-12-25

- Dokumentasikan layout header HP dua baris: brand di atas, tools (Cari ikon-saja, ID/EN, Tema) sejajar dengan hamburger di kanan, tinggi header lebih ringkas (`references/gaya-visual.md`).
- Catatan teknis `.nav-right` `row-reverse` + `.nav-tools` ringkas di media query ≤640px (`references/arsitektur.md`).
- Perbarui checklist: header HP 2 baris & tombol cari ber-`aria-label` (`references/posting-sop.md`).
- Koreksi isi drawer: drawer hanya berisi link navigasi; tools tetap di header HP.
- Selaraskan `SKILL.md` dan `references/arsitektur.md` §9: navigasi HP hamburger drawer + header 2 baris (bukan horizontal scroll).

## 0.7.0 — 2026-12-25

- Tambah dokumentasi hamburger drawer navigasi mobile: tombol hamburger (≤640px), drawer slide-in dari kanan on top sepenuh layar, tutup via X / klik di luar / ESC, aksesibilitas `aria-*`, dan token warna tema (`references/gaya-visual.md`).
- Catatan teknis: drawer diletakkan di luar `<header>` agar `position: fixed` relatif viewport, bukan terkena efek `backdrop-filter` header (`references/arsitektur.md`).
- Perbarui checklist pra-publish: navigasi HP menggunakan hamburger drawer dan drawer di luar `<header>` (`references/posting-sop.md`).

## 0.6.0 — 2026-12-22

- Kebijakan gambar diperluas: selain SVG orisinal, foto/ilustrasi unduhan dan screenshot boleh dipakai dengan syarat sumber, tanggal akses, lisensi, dan caption.
- `SKILL.md`: aturan keras #9 (gambar & atribusi), catatan gaya visual, cek lokal, dan definisi selesai.
- `references/gaya-visual.md`: hierarki tiga jenis gambar, format file, ukuran, contoh caption, dan batas penggunaan.
- `references/konten-model.md`: path `image` dari `public/` + konvensi caption.
- `templates/artikel-template.md`: contoh gambar + caption.
- `references/posting-sop.md`: checklist gambar & media.

## 0.5.0 — 2026-12-22

- Dokumentasikan alur bilingual ID/EN yang diterapkan di repo website: versi EN **wajib** menyertai setiap posting baru/berubah (path & slug sama, `lang: en`), dicek dengan `npm run check:i18n`, plus fallback badge "English version coming soon" di halaman `/en/` yang menaut ke halaman ID.
- `SKILL.md`: aturan keras baru (#8 Bilingual), langkah workflow terjemahan EN, dan definisi selesai diperbarui.
- `references/posting-sop.md`: alur cepat + checklist "Bilingual ID/EN".
- `references/prompts-posting.md`: prompt versi Inggris berubah dari opsional menjadi wajib; aturan umum menambahkan kewajiban EN.


## 0.4.2 — 2026-12-20

- Tambah `README.md` repo: pemasangan skill, isi repo, cakupan proyek, contoh penggunaan, alur ringkas, batas, dan skill terkait.


## 0.4.1 — 2026-12-20

- Deskripsi skill dilengkapi: repo/URL live, bilingual ID/EN, 5 tema + shortcut T, responsif HP/tablet, prompt per menu, rute lengkap.


## 0.4.0 — 2026-12-20

- Tambah `references/prompts-posting.md`: prompt siap pakai per menu (Kelas X, XI, XII, AI SMA, AI Umum, topik lainnya, kegiatan, terjemahan EN, revisi) plus template dasar dan variasi one-liner.
- `SKILL.md` menautkan file prompt baru.


## 0.3.1 — 2026-12-20

- Repo/URL default dikembalikan ke `natedekaka.github.io` (user site) → `https://natedekaka.github.io/` karena nama organisasi `informatika` sudah dipakai pihak lain.
- Base path tidak dipakai lagi; helper `withBase()` tetap tersedia untuk kebutuhan project site di masa depan.


## 0.3.0 — 2026-12-20

- Repo/URL default diubah dari `natedekaka.github.io` (user site, root) menjadi `informatika.github.io` (project site) → `https://natedekaka.github.io/informatika.github.io/`.
- Tambah catatan base path: `base: '/informatika.github.io'` + helper `withBase()` untuk semua tautan internal (`references/arsitektur.md`, `SKILL.md`).


## 0.2.0 — 2026-12-20

- Dokumentasi standar baru dari proyek website: 5 tema pilihan (Terang, Kertas, Laut, Hutan, Gelap) + shortcut `T` + `localStorage` `site-theme` (`references/gaya-visual.md`, `references/arsitektur.md`).
- Checklist responsif: uji tablet/HP (<=980px, <=640px, <=420px), navigasi scroll horizontal, media/tabel/kode tidak overflow (`references/posting-sop.md`).
- Aturan visual di `SKILL.md` diperluas: wajib tema + uji responsif untuk proyek berikutnya.


## 0.1.0 — 2026-12-20

- Rilis awal skill profil proyek untuk website "Catatan AI dan Informatika Nate".
- Mengunci identitas: Daniarsyah (Nate), Guru Informatika, GitHub `natedekaka`.
- Arsitektur default: Astro + Tailwind SSG, Markdown di Git, GitHub Pages, repo `natedekaka.github.io`.
- Model konten: kegiatan (mengajar/sekolah/personal) dan artikel Informatika SMA kelas X/XI/XII.
- Cakupan AI: AI SMA + Umum (`kelas: Umum`) dengan aturan sumber/tanggal akses.
- Gaya visual: modern, terang, akademik.
- SOP posting: desain → draft → cek lokal → persetujuan → push/deploy → verifikasi live.
- Aturan sumber: prioritaskan Kemendikdasmen; sumber luar kredibel + atribusi; no publish tanpa persetujuan.
