# SOP Desain → Posting — Catatan AI dan Informatika Nate

## A. Alur cepat

1. **Pilih tipe**: `kegiatan` atau `artikel`.
2. **Tentukan metadata**:
   - Kegiatan: judul, tanggal, jenis, ringkasan.
   - Artikel: judul, tanggal, kelas (X/XI/XII/Umum), elemen, topik, ringkasan, sumber.
   - Bila beberapa posting berbagi `date` yang sama: tentukan `publishedAt` unik (ISO UTC).
3. **Siapkan path file**:
   - `content/kegiatan/YYYY/MM/<slug>.md`
   - `content/artikel/YYYY/MM/<slug>.md`
4. **Salin template** dari `templates/`.
5. **Tulis isi** dengan struktur yang disarankan (referensi artikel cukup di frontmatter `sumber`, jangan tulis `## Referensi` di body). Sisipkan minimal 1–2 tautan internal ke artikel/kegiatan terkait yang sudah ada (path relatif, relevan; jangan menambah klaim baru).
6. **Pilih video (artikel)**: sematkan minimal 1 video YouTube yang relevan/kredibel (link biasa baris sendiri, embed otomatis `youtube-nocookie`) + catatan akses; jika tidak ada yang layak, beri `Perlu verifikasi: video belum ditambahkan` dan minta keputusan pengguna.
7. **Pilih foto real (artikel topik nyata)**: selain SVG diagram, sertakan minimal 1 foto real berlisensi jelas/karya sendiri yang relevan (bukti/konteks empiris). Simpan lokal, beri caption atribusi lengkap (penulis/sumber, URL, lisensi, tanggal akses). Jika tidak ada yang layak/aman atau topik murni abstrak, beri `Perlu verifikasi: foto real belum ditambahkan` + alasan dan minta keputusan pengguna sebelum publish.
8. **Terjemahkan EN**: versi Inggris di `content/en/...` (path & slug sama, `lang: en`), lalu `npm run check:i18n -- --strict`.
9. **Verifikasi** (lihat checklist).
10. **Minta persetujuan** sebelum commit/push/deploy.
11. **Push** ke branch utama → GitHub Actions deploy.
12. **Cek live** (ID dan EN) dan catat perbaikan bila perlu.

Catatan: `/daftar-isi/` dan paginasi `/artikel/` dibangkitkan otomatis dari content collection saat build — **tidak perlu edit manual** saat ada posting baru.

## B. Checklist sebelum publish

### Konten
- [ ] Judul jelas dan tidak clickbait.
- [ ] `description` ringkas dan jujur.
- [ ] Tanggal benar (ISO `YYYY-MM-DD`).
- [ ] Bila beberapa posting berbagi `date` yang sama: setiap posting punya `publishedAt` unik (ISO UTC) dan `npm run check:order` lolos.
- [ ] Slug/path rapi.
- [ ] Isi sesuai struktur minimal.
- [ ] Tidak ada data pribadi sensitif.

### Artikel (tambahan)
- [ ] `kelas` benar (`X/XI/XII/Umum`).
- [ ] `elemen` valid (`BK|TIK|SK|JKI|AD|AP|DSI|PLB|AI-Umum|Lainnya`); AI SMA pakai elemen mapel relevan, AI Umum pakai `AI-Umum` (bukan `"AI"`).
- [ ] `topik` berisi `ai` bila artikel AI.
- [ ] Sumber dicantumkan di frontmatter `sumber` (nama + URL valid + catatan).
- [ ] Tidak ada `## Referensi`/`## References` manual di body (referensi dirender otomatis dari `sumber`; cek tidak ada heading ganda di build).
- [ ] Ada minimal 1–2 tautan internal ke artikel/kegiatan terkait yang sudah ada (path relatif, relevan; jangan menambah klaim baru).
- [ ] Bila artikel bagian dari seri berurutan: isi frontmatter `seri` (`id` stabil sama ID/EN, `judul` diterjemahkan, `bagian`, `total`) agar kotak "Bagian X dari Y" tampil.
- [ ] Sumber resmi Kemendikdasmen diprioritaskan untuk materi kurikulum SMA.
- [ ] Sumber AI/kekinian mencantumkan tanggal akses/versi bila relevan.
- [ ] Klaim yang belum pasti diberi label `Perlu verifikasi`.

### Tutorial (tambahan, bila format tutorial)
- [ ] Ada Tujuan, Prasyarat, Alat & bahan, Estimasi waktu/tingkat.
- [ ] Langkah berurutan dan bernomor; tiap langkah punya aksi jelas + hasil yang diharapkan/checkpoint.
- [ ] Ada Verifikasi hasil (kriteria berhasil) dan Troubleshooting/kesalahan umum (gejala→penyebab→solusi).
- [ ] Ada Tantangan lanjutan dan Ringkasan.
- [ ] Perintah/kode/UI path akurat; versi alat/sumber relevan dicatat.
- [ ] Langkah berisiko punya peringatan aman (backup/sandbox/lab/VM; jangan merusak data/sistem).

### Bilingual ID/EN
- [ ] Versi EN ada di `content/en/...` dengan path & slug sama dan `lang: en`.
- [ ] Judul, deskripsi, isi, tabel, caption, dan alt text gambar sudah diterjemahkan; kode/nama sumber tidak diubah.
- [ ] Tidak ada klaim/contoh/sumber baru yang ditambahkan di versi EN.
- [ ] `npm run check:i18n -- --strict` bersih untuk konten terbit (tanpa `--strict`, script hanya memberi peringatan dan exit 0).
- [ ] Posting ID tidak perlu `lang` (default `id`); versi EN wajib `lang: en` dan `publishedAt` sama dengan versi ID.
- [ ] Halaman `/en/` menampilkan badge "English version coming soon" untuk posting yang belum diterjemahkan (jika ada).

### Gambar & media
- [ ] Diagram memakai SVG orisinal bila memungkinkan.
- [ ] **SVG valid XML**: `&` di-escape (`&amp;`), tidak ada error saat dibuka langsung di browser; validasi cepat: `python3 -c "import xml.etree.ElementTree as ET,glob; [ET.parse(p) for p in glob.glob('public/images/**/*.svg')]"`.
- [ ] **Artikel topik objek/proses/perangkat nyata** punya minimal 1 foto real relevan (selain SVG) yang menambah bukti/konteks empiris.
- [ ] Foto/screenshot berasal dari sumber berlisensi jelas atau karya sendiri; disimpan lokal, bukan hotlink.
- [ ] Alt text bermakna (bukan sekadar "gambar").
- [ ] Caption non-orisinal memuat penulis/sumber, URL, lisensi/izin, dan tanggal akses (serta catatan crop/resize bila ada).
- [ ] File di `public/images/<koleksi>/<slug>/` dengan nama deskriptif (mis. `foto-ram-so-dimm-ddr4.jpg`).
- [ ] Ukuran wajar (WebP/JPG/PNG, lebar <= ~1600px) dan tidak overflow.
- [ ] Tidak ada data pribadi, wajah tanpa izin, atau dokumen rahasia.
- [ ] Gambar/thumbnail benar-benar tampil di halaman artikel/listing (bukan hanya file ada/HTTP 200).
- [ ] Jika topik abstrak/tidak ada foto layak: ada label `Perlu verifikasi: foto real belum ditambahkan` + alasan, dan sudah dikonfirmasi ke pengguna sebelum publish.

### Video (artikel, wajib dicari)
- [ ] Minimal 1 video YouTube relevan/kredibel tersemat (link YouTube baris sendiri; bukan iframe manual).
- [ ] Video benar-benar mendukung pemahaman materi (bukan sekadar pengisi).
- [ ] Judul/kanal/ketersediaan dicek; catatan akses dicantumkan (`diperiksa YYYY-MM-DD`, `youtube-nocookie`, bisa berubah).
- [ ] Video tidak menambah klaim baru.
- [ ] Jika tidak ada yang layak: ada label `Perlu verifikasi: video belum ditambahkan` dan sudah dikonfirmasi ke pengguna sebelum publish.

### Teknis
- [ ] Frontmatter YAML valid (termasuk `sumber[].url` valid dan `publishedAt` unik bila perlu).
- [ ] Gambar ada, path benar (`/images/<koleksi>/<slug>/...`), alt text bermakna.
- [ ] Link tidak rusak (spot check).
- [ ] Build lokal lolos (`npm run build`, sekaligus menjalankan `npm run check:order`).
- [ ] Tampilan dicek desktop + tablet + HP (breakpoint <=980px, <=640px, <=420px), termasuk halaman `/cari/` dan `/en/cari/`.
- [ ] Navigasi di HP menggunakan hamburger drawer (tombol buka/tutup, slide dari kanan, on top sepenuh layar), tidak overflow header, tutup via X / klik di luar / ESC.
- [ ] Drawer diletakkan di luar `<header>` agar `position: fixed` relatif viewport.
- [ ] Header HP (≤640px) 1 baris: brand kiri; kanan Cari ikon-saja + hamburger, keduanya tombol bulat 40px; tinggi ±58px; tidak overflow di layar ≤360px; tombol cari punya `aria-label`.
- [ ] Drawer HP memuat link navigasi + section Pengaturan (Bahasa ID/EN & Tema); ganti tema dari drawer menyinkronkan select header; shortcut `T` tetap satu siklus; tombol tutup tidak menimpa link.
- [ ] Footer: kolom Halaman 2×2 (1 kolom di HP), pill RSS/GitHub, CTA Cari Artikel, bottom bar copyright + Kembali ke atas (`#top`) berfungsi.
- [ ] Gambar/tabel/kode tidak overflow di layar kecil.
- [ ] Semua 7 tema (Terang, Kertas, Laut, Hutan, Ungu, Pink, Gelap) tetap terbaca (kontras cukup) dan pilihan tersimpan setelah refresh (`localStorage` key `site-theme`).
- [ ] Shortcut `T` tidak mengganggu saat mengetik di input/textarea.

## C. Aturan sumber

- **Resmi dulu**: Kemendikdasmen/Kemendikbudristek untuk CP/buku/modul kurikulum.
- **Situs resmi tidak dapat diakses**: tetap boleh dicantumkan dengan catatan jujur (`situs tidak dapat diakses saat penyusunan (YYYY-MM-DD), verifikasi ke dokumen resmi`) — jangan mengarang isi dokumen.
- **Pelengkap kredibel**: dokumentasi resmi vendor/standar, jurnal, artikel tepercaya.
- **AI cepat berubah**: catat "diakses pada" dan versi/fitur yang dicek.
- **Tidak boleh**: mengarang sumber, mengutip fiktif, menyatakan rumor sebagai fakta.
- **Gambar**: cantumkan sumber, URL, tanggal akses, dan lisensi di caption; jangan mengandalkan `alt` saja.

Format referensi di frontmatter (bukan heading `## Referensi` di body):
```yaml
sumber:
  - nama: "Nama dokumen/sumber"
    url: "https://..."
    catatan: "resmi/akses YYYY-MM-DD/versi"
```
Halaman detail merender daftar ini otomatis di bawah isi artikel dengan heading `Referensi` (ID) / `References` (EN).

## D. Git & publish

Perintah contoh (setelah disetujui pengguna):
```bash
git add content/...
git commit -m "content: tambah artikel ..."
git push origin main
```

- Jangan push tanpa persetujuan eksplisit.
- Setelah push, cek Actions hijau dan URL live.
- Jika ada salah: perbaiki lalu commit baru; untuk rollback pakai `git revert`.

## E. Peran skill terkait

- `make-website-git`: scaffold proyek, struktur Astro, workflow Pages, QA teknis.
- `skill-agent-guru-informatika-sma`: membantu menyusun materi/soal/LKPD Informatika SMA dengan standar kurikulum.
- `skill-website-nate`: mengunci profil proyek ini (nama, gaya, struktur, aturan posting).
