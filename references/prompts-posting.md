# Prompt Siap Pakai untuk Posting Artikel per Menu

Dipakai bersama skill `skill-website-nate` (dan `skill-agent-guru-informatika-sma`
untuk materi SMA). Salin satu prompt, ganti bagian `[...]`, lalu kirim ke agent.

## Aturan umum (berlaku di semua prompt)

- Path artikel ID: `content/artikel/YYYY/MM/<slug>.md`
  (EN: `content/en/artikel/YYYY/MM/<slug>.md`, isi `lang: en`).
- Agent wajib menampilkan **rencana singkat** dulu (judul, slug, kelas, topik, sumber, rencana gambar/foto real),
  lalu menulis setelah disetujui.
- Default draft: `draft: false` (siap publish) kecuali pengguna meminta
  `draft: false` untuk naskah mentah yang mau ditinjau.
- Urutan terbaru: bila beberapa posting berbagi `date` yang sama, isi
  `publishedAt` unik (ISO UTC, mis. `"2026-12-24T12:00:00Z"`); `npm run build`
  menjalankan `npm run check:order` dan gagal bila ada tie.
- Wajib jalankan `npm run build` setelah menulis file.
- Referensi artikel cukup ditulis di frontmatter `sumber` (dirender otomatis
  sebagai heading Referensi/References); **jangan** menulis `## Referensi`
  atau daftar referensi manual di body Markdown.
- **Jangan push/deploy tanpa persetujuan eksplisit.**
- Sumber: prioritaskan dokumen resmi Kemendikdasmen/Kemendikbudristek;
  sumber luar harus kredibel dan diberi atribusi + tanggal akses.
- Gambar: SVG orisinal untuk diagram. Untuk **artikel topik objek/proses/perangkat nyata**, wajib sertakan minimal 1 **foto real** berlisensi jelas/karya sendiri (selain SVG) dengan caption atribusi lengkap (penulis/sumber, URL, lisensi, tanggal akses); simpan lokal, jangan hotlink. Jika tidak ada yang layak/aman atau topik murni abstrak: tulis `Perlu verifikasi: foto real belum ditambahkan` + alasan dan minta keputusan pengguna sebelum publish.
- Bilingual: setiap posting baru/berubah wajib disertai versi EN di
  `content/en/...` (path & slug sama, `lang: en`; posting ID tidak perlu
  `lang`), lalu jalankan `npm run check:i18n -- --strict`.

## Template dasar yang selalu disisipkan agent

```text
Gunakan skill skill-website-nate (+ skill-agent-guru-informatika-sma untuk materi SMA).
Buat satu artikel pembelajaran Informatika SMA untuk menu [MENU].
Topik: [TOPIK]
Path: content/artikel/YYYY/MM/<slug>.md
Frontmatter: title, date (YYYY-MM-DD), publishedAt (opsional; wajib unik bila date sama), description, kelas: "[X|XI|XII|Umum]",
  elemen: "[kode]", topik: [...], tags: [...], sumber: [...], draft: false
Struktur isi: Tujuan belajar, Konsep inti, Contoh, Latihan singkat, Ringkasan.
Referensi: cukup di frontmatter sumber (dirender otomatis; jangan tulis ## Referensi di body).
Gambar: buat SVG orisinal untuk diagram; jika topik objek/proses/perangkat nyata, tambahkan juga minimal 1 foto real berlisensi jelas/karya sendiri (caption atribusi lengkap, simpan lokal). Jika tidak ada foto layak: tulis "Perlu verifikasi: foto real belum ditambahkan" + alasan dan minta keputusan.
Bahasa Indonesia; istilah teknis tetap Inggris bila lazim.
Jangan mengarang sumber/fakta; tandai "Perlu verifikasi" bila belum pasti.
Tampilkan rencana dulu (judul, slug, kelas, topik, sumber, rencana gambar/foto real) sebelum menulis file.
Setelah disetujui: tulis file, jalankan npm run build, laporkan hasil. Jangan push/deploy.
```

## 1. Menu Kelas X

```text
Gunakan skill skill-website-nate dan skill-agent-guru-informatika-sma.

Buat satu artikel pembelajaran Informatika SMA untuk menu Kelas X.
Topik: [mis. berpikir komputasional / algoritma & pemrograman / sistem komputer / jaringan dasar / analisis data]
Path: content/artikel/YYYY/MM/<slug>.md
Frontmatter wajib:
- kelas: "X"
- elemen: "[BK|TIK|SK|JKI|AD|AP|DSI|PLB]"
- topik: ["[topik]"]
- tags: ["informatika-sma", "kelas-x", "[topik]"]
- sumber: minimal 1 (prioritas dokumen resmi Kemendikdasmen; sumber luar kredibel + catatan akses)
- publishedAt: "YYYY-MM-DDTHH:MM:SSZ" (opsional; wajib unik bila beberapa posting berbagi date sama)
- draft: false
Struktur isi: Tujuan belajar, Konsep inti, Contoh, Latihan singkat, Ringkasan.
Referensi: cukup di frontmatter sumber (dirender otomatis; jangan tulis ## Referensi di body).
Gaya: bahasa sederhana untuk siswa kelas X, contoh dekat dengan kehidupan sehari-hari.
Sebelum menulis, tampilkan rencana (judul, slug, elemen, topik, sumber).
Setelah disetujui: tulis file, jalankan npm run build. Jangan push/deploy.
```

## 2. Menu Kelas XI

```text
Gunakan skill skill-website-nate dan skill-agent-guru-informatika-sma.

Buat satu artikel pembelajaran Informatika SMA untuk menu Kelas XI.
Topik: [mis. pemrograman lanjutan / basis data / jaringan komputer / keamanan dasar]
Path: content/artikel/YYYY/MM/<slug>.md
Frontmatter wajib:
- kelas: "XI"
- elemen: "[BK|TIK|SK|JKI|AD|AP|DSI|PLB]"
- topik: ["[topik]"]
- tags: ["informatika-sma", "kelas-xi", "[topik]"]
- sumber: minimal 1 (prioritas dokumen resmi Kemendikdasmen; sumber luar kredibel + catatan akses)
- publishedAt: "YYYY-MM-DDTHH:MM:SSZ" (opsional; wajib unik bila beberapa posting berbagi date sama)
- draft: false
Struktur isi: Tujuan belajar, Konsep inti, Contoh, Latihan singkat, Ringkasan.
Referensi: cukup di frontmatter sumber (dirender otomatis; jangan tulis ## Referensi di body).
Gaya: kelas XI, boleh sedikit lebih teknis dari kelas X; sertakan contoh kode/tabel bila relevan.
Sebelum menulis, tampilkan rencana (judul, slug, elemen, topik, sumber).
Setelah disetujui: tulis file, jalankan npm run build. Jangan push/deploy.
```

## 3. Menu Kelas XII

```text
Gunakan skill skill-website-nate dan skill-agent-guru-informatika-sma.

Buat satu artikel pembelajaran Informatika SMA untuk menu Kelas XII.
Topik: [mis. proyek perangkat lunak / kecerdasan artifisial / dampak sosial informatika / sistem informasi]
Path: content/artikel/YYYY/MM/<slug>.md
Frontmatter wajib:
- kelas: "XII"
- elemen: "[BK|TIK|SK|JKI|AD|AP|DSI|PLB]"
- topik: ["[topik]"]
- tags: ["informatika-sma", "kelas-xii", "[topik]"]
- sumber: minimal 1 (prioritas dokumen resmi Kemendikdasmen; sumber luar kredibel + catatan akses)
- publishedAt: "YYYY-MM-DDTHH:MM:SSZ" (opsional; wajib unik bila beberapa posting berbagi date sama)
- draft: false
Struktur isi: Tujuan belajar, Konsep inti, Contoh, Latihan singkat, Ringkasan.
Referensi: cukup di frontmatter sumber (dirender otomatis; jangan tulis ## Referensi di body).
Gaya: kelas XII, siap untuk persiapan ujian/proyek akhir; tambahkan studi kasus.
Sebelum menulis, tampilkan rencana (judul, slug, elemen, topik, sumber).
Setelah disetujui: tulis file, jalankan npm run build. Jangan push/deploy.
```

## 4. Menu AI (untuk SMA)

```text
Gunakan skill skill-website-nate dan skill-agent-guru-informatika-sma.

Buat satu artikel AI untuk siswa SMA.
Topik: [mis. cara kerja AI generatif / literasi AI / etika AI / prompt dasar]
Path: content/artikel/YYYY/MM/<slug>.md
Frontmatter wajib:
- kelas: "[X|XI|XII]"
- elemen: pilih elemen mapel paling relevan (BK|TIK|SK|JKI|AD|AP|DSI|PLB) atau "Lainnya" (jangan pakai "AI"; "AI-Umum" khusus artikel AI Umum kelas "Umum")
- topik: ["ai", "[subtopik]"]
- tags: ["informatika-sma", "ai", "kelas-[x|xi|xii]"]
- sumber: minimal 1 dokumen resmi Kemendikdasmen bila ada; untuk klaim teknis tambahkan sumber primer/kredibel + tanggal akses/versi
- publishedAt: "YYYY-MM-DDTHH:MM:SSZ" (opsional; wajib unik bila beberapa posting berbagi date sama)
- draft: false
Struktur isi: Tujuan belajar, Konsep inti, Contoh, Latihan singkat, Ringkasan.
Referensi: cukup di frontmatter sumber (dirender otomatis; jangan tulis ## Referensi di body).
Aturan AI: bedakan fakta vs kemungkinan; sebutkan keterbatasan AI (bisa salah/halusinasi);
jangan menyajikan spekulasi sebagai fakta; cantumkan "diakses pada YYYY-MM-DD" untuk sumber cepat berubah.
Sebelum menulis, tampilkan rencana (judul, slug, kelas, topik, sumber).
Setelah disetujui: tulis file, jalankan npm run build. Jangan push/deploy.
```

## 5. Menu AI Umum (bukan materi kelas)

```text
Gunakan skill skill-website-nate.

Buat satu artikel AI umum (bukan materi kurikulum kelas) untuk pembaca Indonesia.
Topik: [mis. menilai jawaban AI secara kritis / privasi saat memakai chatbot / AI untuk guru]
Path: content/artikel/YYYY/MM/<slug>.md
Frontmatter wajib:
- kelas: "Umum"
- elemen: "AI-Umum"
- topik: ["ai", "literasi-ai"]
- tags: ["ai", "literasi-digital"]
- sumber: minimal 1 sumber primer/kredibel + catatan "akses YYYY-MM-DD" atau versi
- publishedAt: "YYYY-MM-DDTHH:MM:SSZ" (opsional; wajib unik bila beberapa posting berbagi date sama)
- draft: false
Struktur isi: Tujuan belajar, Konsep inti, Contoh, Latihan singkat, Ringkasan, Glosarium kecil (opsional).
Referensi: cukup di frontmatter sumber (dirender otomatis; jangan tulis ## Referensi di body).
Aturan: hindari klaim angka/statistik yang tidak bersumber; bedakan fakta dan opini.
Sebelum menulis, tampilkan rencana. Setelah disetujui: tulis file, jalankan npm run build.
Jangan push/deploy.
```

## 6. Menu Lainnya (topik lain / Umum)

```text
Gunakan skill skill-website-nate.

Buat satu artikel dengan topik "[TOPIK]" untuk situs Catatan AI dan Informatika Nate.
Path: content/artikel/YYYY/MM/<slug>.md
Frontmatter wajib:
- kelas: "[X|XI|XII|Umum]" (pilih yang paling tepat)
- elemen: "[kode]"
- topik: ["[topik]"]
- tags: ["informatika-sma", "[topik]"]
- sumber: minimal 1, dengan atribusi + catatan akses
- publishedAt: "YYYY-MM-DDTHH:MM:SSZ" (opsional; wajib unik bila beberapa posting berbagi date sama)
- draft: false
Struktur isi: Tujuan belajar, Konsep inti, Contoh, Latihan singkat, Ringkasan.
Referensi: cukup di frontmatter sumber (dirender otomatis; jangan tulis ## Referensi di body).
Sebelum menulis, tampilkan rencana. Setelah disetujui: tulis file, jalankan npm run build.
Jangan push/deploy.
```

## 7. Tutorial langkah-demi-langkah (artikel format tutorial)

```text
Gunakan skill skill-website-nate.

Buat satu artikel TUTORIAL langkah-demi-langkah untuk situs Catatan AI dan Informatika Nate.
Topik: [mis. instalasi tool / praktik jaringan / konfigurasi / proyek kecil]
Path: content/artikel/YYYY/MM/<slug>.md (EN: content/en/artikel/YYYY/MM/<slug>.md, lang: en)
Frontmatter wajib:
- kelas: "[X|XI|XII|Umum]"
- elemen: "[BK|TIK|SK|JKI|AD|AP|DSI|PLB|AI-Umum|Lainnya]"
- topik: ["[topik]", "tutorial"]
- tags: ["informatika-sma", "kelas-[...]", "tutorial", "[topik]"]
- sumber: minimal 1 (dokumentasi resmi/primer + catatan akses/versi)
- publishedAt: "YYYY-MM-DDTHH:MM:SSZ" (opsional; wajib unik bila date sama)
- draft: false
Struktur wajib: Tujuan, Prasyarat, Alat & bahan, Estimasi waktu & tingkat, Konsep singkat, Langkah-langkah (bernomor; tiap langkah: aksi + hasil yang diharapkan/checkpoint), Verifikasi hasil, Troubleshooting/kesalahan umum (gejala→penyebab→solusi), Tantangan lanjutan, Ringkasan.
Gambar: SVG orisinal untuk diagram; jika topik objek/proses/perangkat nyata sertakan minimal 1 foto real/screenshot berlisensi/karya sendiri dengan caption atribusi lengkap (simpan lokal). Jika tidak ada foto layak: "Perlu verifikasi: foto real belum ditambahkan" + alasan.
Video: minimal 1 YouTube relevan/kredibel (link baris sendiri) + catatan akses.
Keamanan: beri peringatan untuk langkah berisiko (backup/sandbox/lab/VM).
Tampilkan rencana dulu (judul, slug, kelas, topik, sumber, prasyarat/alat, rencana langkah utama, rencana gambar/foto). Setelah disetujui: tulis file, jalankan npm run build. Jangan push/deploy.
```

## 8. Posting Kegiatan (bukan artikel)

```text
Gunakan skill skill-website-nate.

Buat satu posting kegiatan untuk situs Catatan AI dan Informatika Nate.
Jenis: [kegiatan|mengajar|refleksi|dokumentasi|personal]
Judul: [judul]
Path: content/kegiatan/YYYY/MM/<slug>.md
Frontmatter: title, date, publishedAt (opsional; wajib unik bila date sama), description, jenis, tags: ["kegiatan-guru", ...], draft: false
Struktur isi: Konteks, Apa yang dilakukan, Hasil/dokumentasi, Refleksi.
Aturan: tanpa data pribadi sensitif; foto opsional dengan alt text.
Tampilkan rencana dulu. Setelah disetujui: tulis file, jalankan npm run build.
Jangan push/deploy.
```

## 9. Versi Inggris (wajib menyertai setiap posting baru/berubah)

```text
Gunakan skill skill-website-nate.

Terjemahkan artikel content/artikel/[PATH].md ke Bahasa Inggris.
Path hasil: content/en/artikel/[PATH SAMA].md (slug dan struktur folder harus sama).
Frontmatter wajib: lang: en, publishedAt sama dengan versi ID, field lain mengikuti versi ID (title/description diterjemahkan,
kelas/topik/tags tetap, sumber dipertahankan dengan catatan akses versi EN bila perlu).
Aturan: terjemahkan judul, deskripsi, isi, tabel, caption, dan alt text gambar;
pertahankan istilah teknis, kode, dan nama sumber; jangan menambah klaim/contoh/sumber baru;
jangan menulis ## References manual di body (referensi dirender otomatis dari sumber).
Setelah ditulis, jalankan npm run check:i18n -- --strict lalu npm run build. Jangan push/deploy.
```

## 10. Revisi / perbaikan artikel yang sudah ada

```text
Gunakan skill skill-website-nate.

Revisi artikel content/artikel/[PATH].md:
- Perbaiki: [typo / struktur / sumber / judul / contoh]
- Jangan ubah slug dan frontmatter kelas/topik kecuali diminta.
- Tambahkan sumber bila ada klaim baru; tandai "Perlu verifikasi" bila belum pasti.
- Jangan menulis ## Referensi/## References manual di body; referensi dari frontmatter sumber.
Setelah selesai, jalankan npm run check:i18n -- --strict dan npm run build, lalu tunjukkan ringkasan diff. Jangan push/deploy.
```

## Variasi cepat (one-liner)

```text
Dengan skill-website-nate: buat draft artikel Kelas X tentang [topik], sumber resmi Kemendikdasmen, draft: false, build, jangan push.
Dengan skill-website-nate: buat draft artikel AI Umum tentang [topik], kelas Umum, sumber primer + tanggal akses, build, jangan push.
Dengan skill-website-nate: buat posting kegiatan refleksi [judul], jenis refleksi, draft: false, build, jangan push.
Dengan skill-website-nate: buat draft artikel TUTORIAL [topik] (langkah berurutan + hasil yang diharapkan + verifikasi + troubleshooting), sumber primer, foto/screenshot bila nyata, build, jangan push.
Dengan skill-website-nate: terjemahkan artikel [PATH] ke EN di content/en/artikel, build, jangan push.
```
