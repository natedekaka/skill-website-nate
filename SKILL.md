---
name: skill-website-nate
description: >
  Profil proyek & SOP desain-sampai-posting untuk website statis pribadi
  "Catatan AI dan Informatika Nate" milik Daniarsyah (Nate), Guru Informatika,
  di repo natedekaka.github.io (live: https://natedekaka.github.io/).
  Mengunci arsitektur (Astro 7 + Tailwind CSS v4 SSG, Markdown di Git, GitHub Actions
  → GitHub Pages), struktur halaman (beranda, tentang, artikel, kegiatan,
  daftar isi /daftar-isi/ otomatis, arsip Kelas X/XI/XII, topik termasuk AI,
  pencarian /cari/, RSS, sitemap, 404; semua halaman punya versi /en/...), model konten dua koleksi ID/EN
  (kegiatan & artikel) dengan skema frontmatter terverifikasi (termasuk
  publishedAt & urutan check:order; referensi dirender otomatis dari sumber),
  gaya visual modern-terang-akademik, 8 tema pilihan (Terang, Kertas, Laut,
  Hutan, Ungu, Pink, Kuning, Gelap; tersimpan di localStorage, shortcut T), layout responsif
  HP/tablet (<=980px, <=640px, <=420px), situs dwibahasa Indonesia/Inggris
  (/en/... dengan toggle ID|EN; versi EN wajib menyertai setiap posting
  baru/berubah, dicek dengan npm run check:i18n, plus fallback badge
  "English version coming soon" di halaman /en/), serta aturan sumber untuk artikel
  Informatika SMA kelas X-XII dan materi AI (AI SMA + AI Umum, kelas "Umum").
  Menyediakan template kegiatan/artikel dan prompt siap pakai per menu
  (Kelas X, XI, XII, AI SMA, AI Umum, topik lain, kegiatan, EN, revisi).
  Gunakan bila pengguna meminta: buat/kembangkan website Nate, desain
  halaman/struktur situs Catatan AI dan Informatika Nate, menulis atau
  memposting kegiatan/artikel ke website ini, menambah materi AI/Informatika
  SMA ke situs, menyiapkan konten siap publish (file Markdown + cek lokal +
  commit/push), menerjemahkan konten ke EN, atau mengubah tema/responsivitas
  situs. Rujuk make-website-git untuk scaffold/deploy/QA teknis, dan
  skill-agent-guru-informatika-sma untuk perapihan materi ajar SMA. Batas:
  situs statis saja (tanpa backend/DB/login/CMS runtime/komentar dinamis) —
  kebutuhan dinamis arahkan ke laravel-webapp. Jangan publish/push tanpa
  persetujuan eksplisit. Triggers: skill-website-nate, website nate, catatan
  ai dan informatika nate, posting kegiatan guru, artikel informatika sma,
  artikel ai, blog nate, update website nate, tema website, responsive
  website, versi inggris website.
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
- **Artikel:** Informatika SMA **Kelas X, XI, XII** + **materi AI**.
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
9. **Gambar & atribusi.** Utamakan SVG orisinal untuk diagram. Foto/ilustrasi unduhan dan screenshot hanya dari sumber berlisensi, press kit resmi, atau karya sendiri; simpan lokal (jangan hotlink) dan sertakan caption berisi sumber, URL, tanggal akses, serta lisensi/izin. Blur data pribadi. Lisensi tidak jelas → tautkan saja, jangan disimpan.
10. **Video YouTube (wajib dicari untuk artikel).** Setiap artikel baru/berubah wajib menyertakan **minimal 1 video YouTube yang relevan dan kredibel** sebagai pelengkap pemahaman (bukan pengganti isi artikel). Gunakan link YouTube biasa pada baris sendiri (Markdown link), **bukan iframe manual** — plugin `src/plugins/youtube-embed.mjs` akan merender menjadi player `youtube-nocookie`. Prioritaskan video Bahasa Indonesia/kanal edukasi-resmi; cek judul, kanal, dan ketersediaan sebelum publish; tambahkan catatan akses singkat (`diperiksa YYYY-MM-DD`, domain privasi `youtube-nocookie`, bisa berubah). Video tidak boleh menambah klaim baru. Jika tidak ada video yang persis sesuai jenjang/kelas, boleh pakai video yang **konsepnya cocok** asalkan dicatat transparan di catatan akses (contoh: “label kelas di video berbeda, konsep relevan sebagai pengantar”). Jika benar-benar tidak ada video yang relevan/layak, tulis `Perlu verifikasi: video belum ditambahkan` di catatan penulis/ringkasan perubahan dan **minta keputusan pengguna sebelum publish** (jangan asal tempel video tidak relevan). Untuk kegiatan, video opsional.

## Arsitektur terkunci

- **Stack:** Astro + Tailwind CSS (static site generation). Output HTML statis.
- **Hosting:** GitHub Pages gratis via GitHub Actions (`pages.yml`).
- **Repo:** `natedekaka.github.io` (default, user site di root).
- **Konten:** file Markdown dengan frontmatter.
- **Interaktivitas:** minimal (toggle tema, navigasi mobile, TOC) sebagai island seperlunya.
- **Fitur:** RSS, sitemap, arsip kelas/topik/tag, SEO meta/OG, gambar responsif.

Detail teknis: `references/arsitektur.md`. Untuk scaffold/deploy/QA umum pakai `make-website-git`.

## Struktur halaman

- `/` Beranda: hero singkat, pintasan Kelas X/XI/XII & topik AI, posting terbaru (kegiatan + artikel).
- `/tentang/` Profil Daniarsyah (Nate), fokus profesional; personal singkat opsional.
- `/kegiatan/` daftar kegiatan; detail `/kegiatan/YYYY/MM/<slug>/`.
- `/artikel/` daftar artikel (paginasi, 24/halaman: `/artikel/`, `/artikel/2/`, dst.); detail `/artikel/YYYY/MM/<slug>/`.
- `/daftar-isi/` daftar isi artikel kompak, dikelompokkan per Kelas → Elemen; **dibangkitkan otomatis dari content collection** (setiap posting baru ikut muncul saat build, tanpa edit manual).
- `/kelas/x/`, `/kelas/xi/`, `/kelas/xii/` arsip per kelas.
- `/topik/ai/` dan `/topik/<topik>/` (topik/tag).
- `/cari/` pencarian client-side (judul, deskripsi, heading, kelas, topik, tags); `/en/cari/` versi Inggris.
- Navigasi header: menu `Kelas` memakai submenu (X/XI/XII) agar header tetap lega.
- Semua halaman di atas tersedia dalam versi Inggris di `/en/...`.
- `/rss.xml`, sitemap, 404.

## Model konten

Gunakan template:
- `templates/kegiatan-template.md`
- `templates/artikel-template.md`

Skema frontmatter dan contoh ada di `references/konten-model.md`.

Ringkas:
- **Kegiatan**: `title, date, publishedAt?, description, jenis, tags, image?, draft`
- **Artikel**: `title, date, publishedAt?, description, kelas (X|XI|XII|Umum), elemen, topik, tags, sumber[], image?, draft`
- `publishedAt` (opsional, ISO UTC mis. `"2026-12-24T12:00:00Z"`): **wajib unik** bila beberapa posting berbagi `date` yang sama; `npm run build` menjalankan `npm run check:order` dan gagal bila ada tie.
- Referensi artikel **dirender otomatis** dari frontmatter `sumber` (heading `Referensi`/`References`); jangan menulis `## Referensi` di body Markdown.

## Gaya visual

Nada: **modern, terang, akademik**. Detail token/komponen: `references/gaya-visual.md`.
- Latar off-white/putih, teks slate gelap, aksen biru/teal akademik.
- Badge warna lembut per kelas (X/XI/XII/Umum/AI).
- Sans modern untuk UI/isi; monospace untuk kode.
- Mobile-first, kontras cukup, fokus keyboard jelas, hormati `prefers-reduced-motion`.
- **Tema**: sediakan pemilih tema berbasis token CSS (minimal terang + gelap; standar proyek Nate: **8 tema** — Terang, Kertas, Laut, Hutan, Ungu, Pink, Kuning, Gelap) dengan penyimpanan `localStorage` dan shortcut `T`.
- **Responsif**: wajib diuji di tablet (<=980px) dan HP (<=640px, <=420px); nav HP memakai hamburger drawer dengan header 1 baris (brand + Cari ikon-saja & hamburger bulat; ID/EN & Tema di drawer bagian Pengaturan); gambar/tabel/kode tidak overflow.
- **Gambar**: SVG orisinal untuk diagram; foto/screenshot dari sumber berlisensi dengan caption kredit (detail: `references/gaya-visual.md`).

## Workflow desain → posting

Ikuti `references/posting-sop.md`. Ringkas:
1. **Tentukan niat**: kegiatan atau artikel? (artikel wajib: kelas/topik/sumber).
2. **Rencanakan**: judul, slug, ringkasan, sumber/gambar. Sampaikan rencana bila diminta mengeksekusi.
3. **Draft dari template**: buat file Markdown di path yang benar.
4. **Tulis/rapikan**: isi konten. Untuk materi SMA gunakan `skill-agent-guru-informatika-sma` bila membantu; tetap verifikasi sumber. Untuk artikel, pilih minimal 1 video YouTube relevan/kredibel (lihat aturan video).
5. **Terjemahkan EN**: buat/ubah versi Inggris di `content/en/...` (path & slug sama, `lang: en`), lalu `npm run check:i18n -- --strict`.
6. **Cek lokal**: frontmatter valid (termasuk `publishedAt` unik bila tanggal sama), tanggal/slug benar, gambar+alt+caption, video embed (minimal 1 untuk artikel, relevan, bisa diputar), link, `npm run build` lolos (termasuk `check:order`).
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
- Artikel punya minimal 1 video YouTube yang relevan/kredibel (link biasa, ter-embed `youtube-nocookie`) + catatan akses; jika tidak ada yang layak, ada label `Perlu verifikasi: video belum ditambahkan` dan sudah dikonfirmasi ke pengguna.
- Tidak ada klaim tak terverifikasi tanpa label.
- Tidak ada push/deploy tanpa persetujuan eksplisit pengguna.
