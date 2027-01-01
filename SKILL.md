---
name: skill-website-nate
description: >
  Profil proyek & SOP untuk website statis "Catatan AI dan Informatika Nate" (natedekaka.github.io, Astro 7+Tailwind v4 SSG, GitHub Pages). Mengunci struktur halaman, konten (artikel/kegiatan, ID+EN /en/), frontmatter, tema, responsif, dan aturan posting AI/Informatika SMA. Gunakan untuk desain/update/posting/terjemahan konten di situs ini. Statis saja (tanpa backend/login/DB/CMS); jangan publish/push tanpa persetujuan. Trigger: website nate, catatan nate, posting artikel/kegiatan.

---

# Skill: skill-website-nate

Skill ini adalah **profil proyek + SOP** untuk website pribadi Nate.
Tujuannya: setiap pekerjaan desain → tulis → posting berjalan konsisten,
tanpa menebak arsitektur, gaya, atau aturan sumber.

## Identitas proyek (terkunci)

- **Nama tampil situs:** Catatan AI dan Informatika Nate
- **Tagline:** Catatan AI, Informatika SMA, dan kegiatan mengajar.
- **Pemilik:** Daniarsyah (Nate), Guru Informatika
- **GitHub:** `natedekaka` (sudah terhubung di mesin ini)
- **Repo/URL default:** `natedekaka.github.io` → `https://natedekaka.github.io/` (user site, root). Ubah hanya jika pengguna meminta.
- **Domain:** belum dulu. Domain berbayar bisa ditambah nanti tanpa ubah konten.
- **Bahasa:** Indonesia (default).
- **Audiens:** siswa SMA, rekan guru, dan pembaca umum yang tertarik AI/Informatika.

## Cakupan konten

- **Kegiatan:** kegiatan mengajar/sekolah **dan** catatan personal lain (refleksi, dokumentasi, belajar).
- **Artikel (materi):** Informatika SMA **Kelas X, XI, XII** + **materi AI**.
- **Artikel (tutorial):** tutorial langkah-demi-langkah yang lengkap, teratur, sistematis (praktik/tool/konfigurasi/proyek kecil) untuk topik Informatika/AI; tetap masuk koleksi `artikel` (bukan koleksi baru).
- **Cakupan AI:** **AI SMA + Umum**.
  - *AI SMA*: dipetakan ke kelas X/XI/XII dan elemen yang relevan; sumber utama resmi Kemendikdasmen.
  - *AI Umum*: catatan AI kekinian/umum (`kelas: "Umum"`), sumber primer/kredibel, wajib tanggal akses/versi karena cepat berubah.

## Aturan keras

1. **Informasikan dulu, eksekusi kemudian.** Sebelum membuat/mengubah file proyek website, push, deploy, atau tindakan yang berdampak publik, sampaikan rencana singkat dan tunggu persetujuan eksplisit.
2. **Statis saja.** Tanpa backend runtime, database, login, komentar dinamis, atau CMS server. Konten = file Markdown di repo Git. Kebutuhan dinamis → arahkan ke `laravel-webapp`.
3. **Jangan menyalin merek/aset orang lain.** Boleh meniru pola layout/teknik (mis. omarchy.org) sebagai referensi, tapi identitas visual/teks/aset harus milik Nate.
4. **Verifikasi sebelum publish.** Build lokal lolos (`npm run build`, yang juga menjalankan `npm run check:order`), frontmatter valid, link/gambar dicek, sumber artikel dicantumkan. Bila beberapa posting berbagi `date` yang sama, setiap posting wajib punya `publishedAt` unik (ISO UTC). Situs yang belum lolos cek lokal tidak dipush untuk publish.
5. **Akurasi & sumber.** Jangan mengarang fakta, kutipan, atau kebijakan kurikulum.
   - Prioritas sumber materi SMA: **resmi Kemendikdasmen/Kemendikbudristek** (CP, buku teks, dokumen kurikulum/modul resmi). Cantumkan nama dokumen, versi/tahun, URL.
   - Jika situs resmi (kemdikdasmen/kemdikbud/buku.kemdikbud, dll.) tidak dapat diakses saat penyusunan, tetap boleh dicantumkan sebagai sumber resmi **dengan catatan jujur** (`situs tidak dapat diakses saat penyusunan (YYYY-MM-DD), verifikasi ke dokumen resmi`) — jangan mengarang isi dokumen.
   - Sumber pelengkap: sumber luar yang kompatibel dan kekinian (dokumentasi resmi teknologi, rilis primer, jurnal/artikel kredibel) dengan atribusi.
   - Untuk topik AI/teknologi cepat berubah: tulis **tanggal akses**, versi alat/model, dan batasi klaim pada yang bisa diverifikasi.
   - Hal yang belum pasti ditandai `Perlu verifikasi`.
6. **Bio & privasi.** Halaman Tentang: profesional utama (Guru Informatika). Personal singkat opsional (suami, ayah 3 anak) boleh ditampilkan sopan, tidak mendominasi. Jangan menampilkan data pribadi sensitif (alamat rumah, NIK, data anak, kontak privat) tanpa instruksi eksplisit.
7. **Bahasa Indonesia.** Istilah teknis boleh Inggris bila lazim (AI, prompt, dataset, repository, deploy, dll.).
8. **Bilingual ID/EN wajib.** Setiap posting baru/berubah di `content/artikel/` atau `content/kegiatan/` harus disertai versi Inggris di `content/en/...` dengan **path & slug sama**, `lang: en`, judul/deskripsi/isi/tabel/alt text diterjemahkan, tanpa menambah klaim baru. Posting ID tidak perlu menulis `lang` (default `id` di schema). Jalankan `npm run check:i18n` sebelum commit (default warning-only; `npm run check:i18n -- --strict` gagal bila ada posting ID yang belum diterjemahkan). Bila terjemahan belum ada, halaman `/en/` menampilkan posting itu dengan badge "English version coming soon" yang menaut ke halaman ID (bukan pengganti terjemahan).
9. **Gambar & atribusi (SVG + foto real).** Utamakan SVG orisinal untuk diagram/konsep. Untuk **artikel topik objek/proses/perangkat nyata** (mis. hardware, lab, antarmuka, kegiatan, benda/lingkungan nyata), **wajib sertakan minimal 1 foto real** yang relevan sebagai bukti/konteks empiris **selain** diagram SVG (foto harus menambah bukti, bukan dekorasi stok). Foto/ilustrasi/screenshot hanya dari karya sendiri atau sumber berlisensi jelas (mis. Wikimedia Commons CC/CC0, press kit/dokumentasi resmi yang mengizinkan reuse); simpan lokal (jangan hotlink), ukuran wajar, dan sertakan caption berisi penulis/sumber, URL, lisensi/izin, tanggal akses (serta catatan crop/resize bila diubah). Blur data pribadi/wajah tanpa izin. Lisensi tidak jelas → tautkan saja, jangan simpan. **Pengecualian (topik nyata tapi tidak ada foto layak, atau topik murni abstrak):** tulis `Perlu verifikasi: foto real belum ditambahkan` dengan alasan singkat, lalu **minta keputusan pengguna sebelum publish** (jangan pakai foto tidak relevan/berlisensi tidak jelas).
10. **File unduhan (opsional).** Tutorial/praktik boleh menyertakan file statis (worksheet, template prompt, rubrik, data dummy) di `public/files/<slug>/`. Hanya karya sendiri/berlisensi jelas; cantumkan nama, format, deskripsi, dan lisensi/sumber bila relevan.
10. **Video YouTube (wajib dicari untuk artikel).** Setiap artikel baru/berubah wajib menyertakan **minimal 1 video YouTube yang relevan dan kredibel** sebagai pelengkap pemahaman (bukan pengganti isi artikel). Gunakan link YouTube biasa pada baris sendiri (Markdown link), **bukan iframe manual** — plugin `src/plugins/youtube-embed.mjs` akan merender menjadi player `youtube-nocookie`. Prioritaskan video Bahasa Indonesia/kanal edukasi-resmi; cek judul, kanal, dan ketersediaan sebelum publish; tambahkan catatan akses singkat (`diperiksa YYYY-MM-DD`, domain privasi `youtube-nocookie`, bisa berubah). Video tidak boleh menambah klaim baru. Jika tidak ada video yang persis sesuai jenjang/kelas, boleh pakai video yang **konsepnya cocok** asalkan dicatat transparan di catatan akses (contoh: “label kelas di video berbeda, konsep relevan sebagai pengantar”). Jika benar-benar tidak ada video yang relevan/layak, tulis `Perlu verifikasi: video belum ditambahkan` di catatan penulis/ringkasan perubahan dan **minta keputusan pengguna sebelum publish** (jangan asal tempel video tidak relevan). Untuk kegiatan, video opsional. Default embed: YouTube; platform lain (mis. Loom) hanya sebagai tautan biasa bila perlu, bukan embed/skrip baru.

## Arsitektur terkunci

- **Stack:** Astro + Tailwind CSS (static site generation). Output HTML statis.
- **Hosting:** GitHub Pages gratis via GitHub Actions (`pages.yml`).
- **Repo:** `natedekaka.github.io` (default, user site di root).
- **Konten:** file Markdown dengan frontmatter.
- **Interaktivitas:** minimal (toggle tema, navigasi mobile, TOC) sebagai island seperlunya.
- **Fitur:** RSS, sitemap, arsip kelas/topik/tag, SEO meta/OG, gambar responsif, JSON-LD Schema.org (data nyata), tombol share statis, file unduhan statis (opsional), progres belajar lokal (localStorage, opsional).
- **SEO terstruktur:** boleh tambah JSON-LD (`WebSite`, `BreadcrumbList`, `BlogPosting`/`Article`/`LearningResource` sesuai konteks) dengan field yang benar-benar ada; jangan mengarang metadata.
- **Share/subscribe/komentar:** tombol share harus **statis** (intent URL/copy link) tanpa SDK/tracker pihak ketiga. Newsletter/subscribe hanya lewat link/kanal eksternal sederhana (tanpa backend sendiri) dan dengan catatan privasi. Komentar (mis. Giscus/Utterances) **bukan default**; hanya setelah keputusan eksplisit karena ada script eksternal/akun GitHub/moderasi/privasi.

Detail teknis: `references/arsitektur.md`. Untuk scaffold/deploy/QA umum pakai `make-website-git`.

## Struktur halaman

- `/` Beranda: hero ringkas (profil Nate + CTA utama “Mulai Belajar” ke `/mulai/`, CTA sekunder Artikel/Cari), section “Mulai dari Jalur Belajar” (4 jalur unggulan + link ke `/mulai/`), “Jelajah Cepat” (chip kelas/topik), artikel terbaru dibatasi (1 unggulan + 3), tentang singkat. Beranda adalah pintu arah, bukan feed panjang.
- `/mulai/` Panduan "Mulai di Sini": 6 jalur belajar berurutan (mis. Spreadsheet X, Python XI, IoT Wokwi XII, AI untuk belajar, Keamanan digital, Web dari nol). Tiap jalur punya estimasi, langkah 1–n dengan link artikel nyata, “Lanjutan (opsional)”, dan CTA “Mulai langkah 1”. Boleh ada checklist progres lokal (localStorage) yang non-invasif; tanpa akun/backend.
- `/tentang/` Profil Daniarsyah (Nate): alasan situs, prinsip penulisan, isi situs, catatan sumber; fokus profesional (personal singkat opsional).
- `/kegiatan/` daftar kegiatan; detail `/kegiatan/YYYY/MM/<slug>/`.
- `/artikel/` daftar artikel (paginasi, 24/halaman: `/artikel/`, `/artikel/2/`, dst.) dengan pintasan filter cepat; detail `/artikel/YYYY/MM/<slug>/`. **Jangan infinite scroll** (pertahankan paginasi).
- `/daftar-isi/` daftar isi artikel kompak, dikelompokkan per Kelas → Elemen; **dibangkitkan otomatis dari content collection** (setiap posting baru ikut muncul saat build, tanpa edit manual).
- `/kelas/x/`, `/kelas/xi/`, `/kelas/xii/`, `/kelas/umum/` arsip per kelas + ringkasan jumlah per elemen kurikulum.
- `/topik/` indeks semua topik; `/topik/ai/` dan `/topik/<topik>/` (topik/tag).
- `/cari/` pencarian client-side (judul, deskripsi, heading, kelas, topik, tags) dengan highlight + konteks heading + query `?q=`; `/en/cari/` versi Inggris. Header boleh menyediakan **form search global `GET` ke `/cari/?q=` di desktop/tablet**; **HP (≤640px) tetap ikon Cari saja + hamburger** (header 1 baris).
- Navigasi header: `Artikel` adalah link langsung ke `/artikel/`; `Kelas` memakai submenu (X/XI/XII/Umum). Daftar Isi tetap mudah diakses dari halaman Artikel dan footer.
- Semua halaman di atas tersedia dalam versi Inggris di `/en/...`.
- `/rss.xml`, sitemap, 404.

## Model konten

Gunakan template:
- `templates/kegiatan-template.md`
- `templates/artikel-template.md` (materi)
- `templates/tutorial-template.md` (tutorial langkah-demi-langkah)

Skema frontmatter dan contoh ada di `references/konten-model.md`.

Ringkas:
- **Kegiatan**: `title, date, publishedAt?, description, jenis, tags, image?, draft`
- **Artikel**: `title, date, publishedAt?, description, kelas (X|XI|XII|Umum), elemen, topik, tags, sumber[], image?, draft, seri?`
- `publishedAt` (opsional, ISO UTC mis. `"2026-12-24T12:00:00Z"`): **wajib unik** bila beberapa posting berbagi `date` yang sama; `npm run build` menjalankan `npm run check:order` dan gagal bila ada tie.
- `seri` (opsional, untuk seri berurutan): `id` (stabil, sama ID/EN), `judul` (diterjemahkan), `bagian`, `total`. Halaman artikel menampilkan kotak seri “Bagian X dari Y” bila ada.
- Referensi artikel **dirender otomatis** dari frontmatter `sumber` (heading `Referensi`/`References`); jangan menulis `## Referensi` di body Markdown.

## Gaya visual

Nada: **modern, terang, akademik**. Detail token/komponen: `references/gaya-visual.md`.
- Latar off-white/putih, teks slate gelap. Aksen utama **indigo akademik** (CTA/link/fokus) + teal sebagai pendukung identitas AI/info (jangan dua warna berebut CTA).
- Badge warna lembut per kelas (X/XI/XII/Umum/AI); makna warna kelas tetap stabil.
- Sans modern untuk UI/isi; monospace untuk kode.
- Mobile-first, kontras cukup, fokus keyboard jelas, hormati `prefers-reduced-motion`.
- **Tema**: sediakan pemilih tema berbasis token CSS (standar proyek Nate: **8 tema** — Terang, Kertas, Laut, Hutan, Ungu, Pink, Gelap, Bound) + opsi **Sistem** (ikut `prefers-color-scheme`) dengan penyimpanan `localStorage` dan shortcut `T`. Default awal: **Sistem**. Tema gelap (Gelap, Bound) wajib lolos audit kontras (termasuk teks di atas warna aksen/CTA).
- **Responsif**: wajib diuji di tablet (<=980px) dan HP (<=640px, <=420px); nav HP memakai hamburger drawer dengan header 1 baris (brand + Cari ikon-saja & hamburger bulat; ID/EN & Tema di drawer bagian Pengaturan); gambar/tabel/kode tidak overflow. Tabel lebar harus punya indikator geser. Chip filter/pager/link kartu harus mudah disentuh (target nyaman ~40px); pertahankan paginasi (bukan infinite scroll); tombol "Kembali ke atas" tetap di footer (jangan tambah floating button yang menutupi konten).
- **Logo/ikon**: favicon/brand mark sederhana, terbaca di 16–32px, orisinal (konsep “N + node”). Ikon kategori SVG orisinal, gaya konsisten, pakai `currentColor`.
- **Gambar**: SVG orisinal untuk diagram; untuk artikel topik nyata wajib tambah ≥1 foto real berlisensi/karya sendiri (empiris) + caption kredit; lisensi tidak jelas jangan disimpan (detail: `references/gaya-visual.md`).

## Workflow desain → posting

Ikuti `references/posting-sop.md`. Ringkas:
1. **Tentukan niat**: kegiatan, artikel materi, atau artikel tutorial? (artikel wajib: kelas/topik/sumber).
2. **Rencanakan**: judul, slug, ringkasan, sumber/gambar; untuk tutorial juga prasyarat, alat/bahan, dan rencana langkah utama. Sampaikan rencana bila diminta mengeksekusi.
3. **Draft dari template**: buat file Markdown di path yang benar (`artikel-template` atau `tutorial-template`).
4. **Tulis/rapikan**: isi konten. Untuk materi SMA gunakan `skill-agent-guru-informatika-sma` bila membantu; tetap verifikasi sumber. Untuk tutorial, tulis langkah berurutan (aksi + hasil yang diharapkan + verifikasi + troubleshooting). Untuk artikel, pilih minimal 1 video YouTube relevan/kredibel (lihat aturan video) dan, bila topik objek/proses/perangkat nyata, siapkan minimal 1 foto real berlisensi/karya sendiri (lihat aturan gambar).
5. **Terjemahkan EN**: buat/ubah versi Inggris di `content/en/...` (path & slug sama, `lang: en`), lalu `npm run check:i18n -- --strict`.
6. **Cek lokal**: frontmatter valid (termasuk `publishedAt` unik bila tanggal sama), tanggal/slug benar, gambar+alt+caption (termasuk foto real bila wajib), video embed (minimal 1 untuk artikel, relevan, bisa diputar), link, `npm run build` lolos (termasuk `check:order`).
7. **Gerbang publish**: tunjukkan ringkasan perubahan; minta persetujuan sebelum `git push`.
8. **Posting**: commit + push → GitHub Actions deploy.
9. **Verifikasi live**: buka URL, cek halaman/listing/RSS (ID dan EN); perbaiki dengan commit baru (rollback `git revert`).

## Kapan membaca referensi

- Butuh struktur teknis/route/deploy: `references/arsitektur.md` + skill `make-website-git`.
- Butuh format frontmatter/contoh: `references/konten-model.md` + `templates/`.
- Butuh keputusan visual/komponen: `references/gaya-visual.md`.
- Butuh langkah posting cepat/ceklist: `references/posting-sop.md`.
- Butuh prompt siap pakai per menu (Kelas X/XI/XII/AI/Umum/kegiatan/EN/revisi): `references/prompts-posting.md`.
- Butuh menulis/merapikan materi ajar SMA: skill `skill-agent-guru-informatika-sma`.

## Definisi selesai

- Arsitektur/konten/gaya sesuai skill ini.
- Draft punya frontmatter lengkap, sumber (untuk artikel) di frontmatter `sumber` (bukan `## Referensi` di body), `publishedAt` unik bila perlu, dan lolos cek lokal (`npm run build` termasuk `check:order`).
- Versi EN sudah ada di `content/en/...` (path & slug sama, `lang: en`) dan `npm run check:i18n -- --strict` bersih untuk konten terbit.
- Gambar punya alt text; gambar non-orisinal punya caption sumber, tanggal akses, dan lisensi.
- Artikel topik objek/proses/perangkat nyata punya minimal 1 foto real berlisensi/karya sendiri (empiris, selain SVG diagram) dengan caption atribusi lengkap; jika tidak ada yang layak/topik abstrak, ada label `Perlu verifikasi: foto real belum ditambahkan` dan sudah dikonfirmasi ke pengguna.
- Artikel punya minimal 1 video YouTube yang relevan/kredibel (link biasa, ter-embed `youtube-nocookie`) + catatan akses; jika tidak ada yang layak, ada label `Perlu verifikasi: video belum ditambahkan` dan sudah dikonfirmasi ke pengguna.
- Artikel/konten memiliki minimal 1–2 tautan internal ke artikel/kegiatan terkait yang sudah ada di situs (path relatif, relevan, bukan paksaan; jangan menambah klaim baru).
- Tutorial (format artikel) punya tujuan, prasyarat, alat/bahan, estimasi waktu, langkah berurutan bernomor (aksi + hasil yang diharapkan), verifikasi hasil, troubleshooting, dan tantangan lanjutan/ringkasan.
- Tidak ada klaim tak terverifikasi tanpa label.
- Tidak ada push/deploy tanpa persetujuan eksplisit pengguna.
