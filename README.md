# skill-website-nate

Skill agent (format `SKILL.md`, kompatibel OpenCode/Claude/Codex) untuk
mengelola **Catatan AI dan Informatika Nate** — website statis pribadi milik
Daniarsyah (Nate), Guru Informatika SMA.

- Situs live: https://natedekaka.github.io/
- Repo situs: https://github.com/natedekaka/natedekaka.github.io

Skill ini mengunci profil proyek + SOP **desain → tulis → posting** agar setiap
pekerjaan di website berjalan konsisten: arsitektur, struktur halaman, model
konten, gaya visual, tema, responsivitas, dan aturan sumber.

## Memasang skill

Global di `~/.agents/skills/`:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/natedekaka/skill-website-nate.git ~/.agents/skills/skill-website-nate
```

Mulai sesi agent baru, lalu minta misalnya: *"buat draft artikel Kelas X
tentang berpikir komputasional untuk website Nate"*.

## Isi repo

| Berkas | Fungsi |
|---|---|
| `SKILL.md` | Aturan utama, identitas proyek, cakupan konten, workflow desain → posting |
| `references/arsitektur.md` | Stack, rute, struktur folder, tema & responsif, batas situs |
| `references/konten-model.md` | Skema frontmatter kegiatan & artikel (ID/EN) + contoh |
| `references/gaya-visual.md` | Nada visual modern-terang-akademik, token warna, komponen, 8 tema, responsif |
| `references/posting-sop.md` | Alur cepat, checklist pra-publish, aturan sumber, git & rollback |
| `references/prompts-posting.md` | Prompt siap pakai per menu: Kelas X/XI/XII, AI SMA, AI Umum, topik lain, tutorial, kegiatan, terjemahan EN, revisi |
| `templates/artikel-template.md` | Kerangka satu artikel pembelajaran (materi) |
| `templates/tutorial-template.md` | Kerangka satu artikel tutorial langkah-demi-langkah |
| `templates/kegiatan-template.md` | Kerangka satu posting kegiatan |
| `CHANGELOG.md` | Riwayat versi skill |

## Cakupan proyek yang diatur

- **Konten**: kegiatan mengajar/sekolah + catatan personal; artikel Informatika
  SMA Kelas X, XI, XII; AI (SMA + Umum); serta tutorial langkah-demi-langkah yang sistematis.
- **Situs**: Astro 7 + Tailwind CSS v4 (SSG), Markdown di Git, deploy GitHub
  Actions → GitHub Pages.
- **UI**: dwibahasa Indonesia/Inggris (`/en/...`, toggle `ID | EN`), pencarian
  client-side `/cari/` & `/en/cari/`, 8 tema (Terang, Kertas, Laut, Hutan,
  Ungu, Pink, Kuning, Gelap; shortcut `T`), responsif HP/tablet.
- **Sumber**: prioritas resmi Kemendikdasmen/Kemendikbudristek; sumber luar
  kredibel wajib atribusi; topik AI cepat berubah wajib tanggal akses/versi.

## Contoh penggunaan

```text
Dengan skill-website-nate: buat draft artikel Kelas XI tentang basis data,
sumber resmi Kemendikdasmen, draft: false, build, jangan push.
```

```text
Dengan skill-website-nate: terjemahkan artikel content/artikel/2026/12/xxx.md
ke EN di content/en/artikel, build, jangan push.
```

Prompt lengkap per menu ada di `references/prompts-posting.md`.

## Alur ringkas

1. Tentukan tipe: kegiatan atau artikel (artikel wajib kelas/topik/sumber).
2. Buat draft dari template di path yang benar.
3. Tulis/rapikan isi (materi SMA boleh dibantu `skill-agent-guru-informatika-sma`).
4. Cek lokal: frontmatter (termasuk `publishedAt` unik bila tanggal sama), gambar/alt, link, `npm run build` (termasuk `check:order`), `npm run check:i18n -- --strict`.
5. Minta persetujuan sebelum commit/push/deploy.
6. Push → GitHub Actions deploy → verifikasi URL live.

## Batas

- Situs statis saja: tanpa backend, database, login, komentar dinamis, atau CMS
  runtime. Kebutuhan dinamis diarahkan ke skill `laravel-webapp`.
- Tidak publish/push tanpa persetujuan eksplisit pemilik.

## Skill terkait

- `make-website-git` — scaffold/deploy/QA teknis website statis di GitHub.
- `skill-agent-guru-informatika-sma` — perapihan materi ajar Informatika SMA.

## Lisensi

Belum ditetapkan. Konten situs dan aset milik pemilik; aset pihak ketiga
mengikuti lisensi masing-masing.
