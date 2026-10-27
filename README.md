# anti-slop-writing

**v4.2 · 27 Oktober 2026**

[English](README.en.md)

anti-slop-writing adalah panduan yang bisa dipakai ulang untuk membantu AI menulis dan menyunting dengan lebih jelas, spesifik, dan sesuai suara penulis.

Anda bisa memakai teksnya langsung di percakapan menulis, atau mengimpor paket `.skill` jika platform Anda mendukung impor skill.

## Unduh atau lihat versi Lite

Pilih bahasa dan ukuran. Untuk kebanyakan orang, pilih **Full** jika platform bisa mengimpor paket; pilih **Lite** untuk menyalin teks ke chat atau kolom instruksi.

| Paket | Bahasa Indonesia | English |
|---|---|---|
| Full | [Unduh `.skill`](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.2/downloads/anti-slop-writing-id.skill) · [Lihat SKILL.md](indonesian/SKILL.md) | [Download `.skill`](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.2/downloads/anti-slop-writing-en.skill) · [View SKILL.md](english/SKILL.md) |
| Lite | [Unduh `.skill`](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.2/downloads/anti-slop-writing-id-lite.skill) · [Lihat teks Lite](indonesian/SKILL-lite.md) | [Download `.skill`](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.2/downloads/anti-slop-writing-en-lite.skill) · [View Lite text](english/SKILL-lite.md) |

Lihat catatan perubahan dan semua paket di [rilis v4.2](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.2).

## Pilih Full atau Lite

| | Full | Lite |
|---|---|---|
| Isinya | Panduan lengkap dan referensi per bahasa | Inti panduan untuk pemakaian ringkas |
| Cocok untuk | Impor skill (Claude, Gemini, ChatGPT), proyek, atau instruksi yang mendukung berkas referensi | Ditempel di chat atau kolom instruksi yang lebih terbatas |
| Perlu diketahui | Lebih panjang; batas dan dukungan berkas bergantung platform | Tetap bisa melebihi batas kolom tertentu; pilih dan tempel bagian yang muat |

Tidak semua chat menerima berkas atau punya kolom instruksi khusus. Projects dan skills juga mengikuti batas serta fitur akun masing-masing. Bila ragu, salin teks Lite ke percakapan yang sedang dipakai.

## Mulai tanpa instalasi

1. Buka [teks Lite Bahasa Indonesia](indonesian/SKILL-lite.md) atau [Lite English](english/SKILL-lite.md).
2. Salin teks mulai dari judul utama `# Anti-Slop...`. Lewati blok metadata di bagian paling atas yang dimulai dan diakhiri dengan `---`.
3. Tempel di awal percakapan menulis, lalu sertakan draf atau permintaan Anda.

Contoh prompt:

> Pakai panduan menulis di atas untuk menyunting draf ini. Pertahankan fakta, maksud, tingkat kepastian, dan suara penulis. Ubah hanya bagian yang membuatnya kurang jelas atau alami.

Jika menggunakan Claude.ai, unduh paket dari tabel dan ikuti [petunjuk resmi untuk mengimpor skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude). Paket `.skill` adalah arsip ZIP; jika pengunggah hanya menerima `.zip`, ubah ekstensi file menjadi `.zip` tanpa mengekstrak atau mengemas ulang. Aplikasi Gemini dan ChatGPT (Business, Enterprise, Healthcare, Edu) kini juga menerima unggahan skill; langkahnya ada di [panduan instalasi](INSTALL.md). Platform lain mungkin punya cara impor berbeda atau tidak mendukung impor skill.

## Contoh suntingan

Contoh buatan untuk latihan editorial. Fakta sumber: hanya uji coba yang ditunda; peluncuran belum dibatalkan; tanggal baru belum ditentukan.

**Sebelum:** “Penundaan pelaksanaan uji coba telah dilakukan oleh tim, sementara pembatalan peluncuran belum dilakukan dan penentuan tanggal baru belum dilakukan.”

**Sesudah:** “Tim menunda uji coba. Peluncuran belum dibatalkan, dan tanggal baru belum ditentukan.”

Kata “belum” tetap dipertahankan. Mengubahnya menjadi “peluncuran tidak akan dibatalkan” akan menambahkan janji yang tidak ada di sumber.

## Perubahan v4.2

- Cakupan model diperbarui sampai 27 Oktober 2026: GPT-6.1 Sol dan Terra, GPT-6 untuk semua pengguna ChatGPT Chat, Claude Sonnet 5.5 dan Haiku 5.5, serta Gemini 4 Argon. Grok 4.7 masih rilis teks terbaru; dokumentasi xAI kini memakai nama SpaceXSI.
- Menambahkan pemicu tinjauan dari studi Graphite 2026 dan revisi Oktober 2026 panduan Wikipedia "Signs of AI writing": bingkai korektif ("should be treated as X rather than Y"), penanda pentingnya sesuatu ("matters because"), janji tanpa kompromi ("without sacrificing"), relasi samar ("associated with"), kata penilai, frasa klise, dan prosa bermanner.
- Aturan dash diganti: pilih tanda baca menurut fungsi. Model terbaru justru jarang memakai em dash, jadi menghapus semua dash tidak lagi membantu.
- Panduan instalasi untuk skills di aplikasi Gemini (pengganti Gems) dan di ChatGPT.
- Repo publik dan paket rilis kini ada di GitLab.

Perubahan versi sebelumnya tercatat di [tag rilis](https://gitlab.com/adenaufal/anti-slop-writing/-/tags) dan riwayat commit.

## Bagi pengguna teknis

### Pasang sebagai skill

Setiap skill memakai folder khusus dengan `SKILL.md` di dalamnya. Untuk memasang dari source:

1. Clone repo ke lokasi kerja, lalu pilih **satu folder bahasa**: `english/` atau `indonesian/`.
2. Salin `SKILL.md` untuk Full, atau salin `SKILL-lite.md` lalu beri nama `SKILL.md` untuk Lite. Sertakan folder `references/` dari bahasa yang sama.
3. Gunakan nama folder skill sesuai tabel berikut. Nama ini mengikuti nilai `name` di metadata file.

| Bahasa | Folder Full | Folder Lite |
|---|---|---|
| Bahasa Indonesia | `anti-slop-writing-id` | `anti-slop-writing-id-lite` |
| English | `anti-slop-writing` | `anti-slop-writing-lite` |

Claude Code membaca skill pribadi dari `~/.claude/skills/<nama-skill>/SKILL.md`, atau skill proyek dari `.claude/skills/<nama-skill>/SKILL.md`. Platform lain punya lokasi dan cara aktivasi masing-masing. Root repo ini adalah tempat source; file skill ada di dalam folder bahasa.

Untuk adapter `AGENTS.md`, `GEMINI.md`, dan `system-prompt.md`, ikuti [panduan instalasi per platform](INSTALL.md) dan sertakan `references/` dari bahasa yang sama. Gabungkan aturan dengan instruksi yang sudah Anda punya agar tetap terjaga.

### Peta sumber

- `english/` dan `indonesian/`: skill Full, Lite, adapter, dan referensi untuk tiap bahasa.
- `*/references/language-editing.md`: rute bahasa dan contoh suntingan.
- `*/references/model-coverage.md`: catatan rilis model bertanggal, sumbernya, dan ringkasan studi pola khas model.
- `evaluations/`: skenario sintetis dan output v4.1, serta catatan riset dan validasi v4.2.
- `scripts/build_skills.py`: validasi sumber serta build atau pemeriksaan empat paket.

Bangun paket dengan `python scripts/build_skills.py`. Periksa paket yang ada tanpa menulis ulang dengan `python scripts/build_skills.py --check`.

## Batas evaluasi

Catatan [v4.2](evaluations/v4.2.md) merangkum sumber riset dan pemeriksaan paket untuk rilis ini; tidak ada uji generasi model baru. Uji perilaku terakhir tetap [evaluasi v4.1](evaluations/v4.1.md): 8 skenario (4 per bahasa) dan 16 output Full/Lite dari `gpt-6-luna` pada reasoning medium. Ini pemeriksaan kecil atas instruksi, bukan benchmark semua provider atau semua model. Tidak ada jaminan tulisan akan lolos detektor AI atau bahwa detektor dapat menentukan penulisnya. Angka pola khas model di [referensi model](indonesian/references/model-coverage.md) berasal dari studi pihak ketiga atas artikel berbahasa Inggris.

## Sumber dan kredit

- Panduan bahasa: [Bahasa Indonesia](indonesian/references/language-editing.md) · [English](english/references/language-editing.md)
- Catatan model: [rilis, tanggal, sumber, dan studi pola khas](indonesian/references/model-coverage.md)
- [Wikipedia: Signs of AI Writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- Graphite (2026), [AI Tells](https://graphite.io/five-percent/research/ai-tells), dengan pembaruan [Opus 5.5](https://graphite.io/five-percent/research/ai-tells-opus-5-5-update) dan [Gemini 4 Argon](https://graphite.io/five-percent/research/ai-tells-gemini-4-argon-update)
- Anthropic, [Prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) (definisi *mannered prose*)
- Kobak et al. (2024), [Delving into LLM-assisted writing](https://arxiv.org/abs/2406.07016)
- [@mkbijaksana](https://x.com/mkbijaksana/status/2027714311330627877) · Wikipedia [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)

## Lisensi

MIT. Lihat [LICENSE](LICENSE).
