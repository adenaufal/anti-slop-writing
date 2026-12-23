# Cakupan model dan bukti (v4.3)

**Diperiksa:** 23 Desember 2026. **Pemeriksaan sebelumnya:** 27 Oktober 2026 (v4.2). Referensi ini mencatat model teks umum dan perubahan produk terkait dari Juli sampai Desember 2026, lalu merangkum pengukuran independen tentang cara model terbaru menulis. Ini catatan bertanggal; akses bisa berbeda menurut paket, wilayah, dan produk.

Baca file ini kalau permintaan menyebut model, menanyakan versi yang dicakup, atau membutuhkan bukti rilis maupun pola khas model. Untuk menulis biasa, aturan inti skill sudah cukup.

## Riwayat rilis terverifikasi

### ChatGPT / OpenAI

| Tanggal (2026) | Model atau pembaruan | Cakupan dan sumber |
|---|---|---|
| 9 Juli | GPT-5.6 Sol, Terra, Luna | Rilis umum di ChatGPT, Codex, dan API; akses berbeda menurut paket dan produk. [Pengumuman GPT-5.6](https://openai.com/index/gpt-5-6/) |
| 6 Agustus | Pembaruan GPT-5.6 Sol di ChatGPT; perluasan akses Luna | Pembaruan produk dalam generasi GPT-5.6. [Pembaruan ChatGPT](https://openai.com/index/improving-gpt-5-6-sol-in-chatgpt/) |
| 3 September | GPT-6 Astra | Rilis API dan rollout ChatGPT yang awalnya terbatas untuk organisasi. [Changelog API](https://developers.openai.com/api/docs/changelog), [Catatan rilis ChatGPT](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) |
| 22 September | GPT-6 Sol, Luna | Model API dengan output teks, juga tersedia di ChatGPT Work dan Codex. [Changelog API](https://developers.openai.com/api/docs/changelog), [Catatan rilis ChatGPT](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) |
| 29 September | GPT-6.1 Sol | Model API `gpt-6.1-sol`; ChatGPT Work dan Codex untuk Plus, Pro, Business, Enterprise, dan Edu. Saat rilis, OpenAI menyebutnya "not yet available in Chat". [Pengumuman](https://openai.com/index/introducing-gpt-6-1-sol/) |
| 7 Oktober | GPT-6 di ChatGPT Chat untuk semua pengguna | Chat memakai GPT-6 Sol untuk Plus, Pro, Business, dan Enterprise, serta GPT-6 Luna untuk Free dan Go. Rilis ini menambah Intelligent UI, yaitu jawaban yang bisa memuat grafik, formulir, dan elemen interaktif lain. Model di Work dan Codex tidak berubah. [Pengumuman](https://openai.com/index/gpt-6-for-everyone/) |
| 26 Oktober | GPT-6.1 Terra | Model API `gpt-6.1-terra`; ChatGPT Work dan Codex untuk Plus, Pro, Business, Enterprise, dan Edu. Saat rilis, Terra tidak tersedia di Chat. [Pengumuman](https://openai.com/index/introducing-gpt-6-1-terra/), [Catatan rilis ChatGPT](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), [Catatan rilis model](https://help.openai.com/en/articles/9624314-model-release-notes) |
| 29 Oktober | Pembaruan gaya GPT-6 di Chat | Jawaban lebih ringkas dan lebih sedikit "overly flattering language" untuk pengguna Free, Go, dan tanpa login; di Plus dan Pro hanya model cadangannya yang berubah. [Catatan rilis model](https://help.openai.com/en/articles/9624314-model-release-notes) |
| 17 November | GPT-6.2 Astra, GPT-6.2 Sol | Model API `gpt-6.2-astra` dan `gpt-6.2-sol`; juga di ChatGPT Work dan Codex untuk Plus, Pro, Business, Enterprise, dan Edu, diawali sebagai preview. [Pengumuman](https://openai.com/index/introducing-gpt-6-2-astra-sol/), [Catatan rilis ChatGPT](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), [Catatan rilis Business](https://help.openai.com/en/articles/11391654-chatgpt-business-release-notes), [Changelog API](https://developers.openai.com/api/docs/changelog) |
| 23 November | GPT-6.2 di ChatGPT Chat | Chat beralih ke salah satu versi GPT-6.2 Sol untuk Plus, Pro, Business, dan Enterprise; di Enterprise bergantung pada pengaturan admin. Panduan model OpenAI mencantumkan GPT-6 Luna sebagai default Free dan Go. [Catatan rilis ChatGPT](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), [Panduan model](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt) |
| 11 Desember | GPT-6.3 Astra | Model utama OpenAI per pemeriksaan ini; model API `gpt-6.3-astra`, dengan rollout bertahap di ChatGPT dan Codex untuk Plus, Pro, Business, Enterprise, dan Edu. [Pengumuman](https://openai.com/index/introducing-gpt-6-3-astra/), [Changelog API](https://developers.openai.com/api/docs/changelog) |
| 14 Desember | Chat dan Work digabung | ChatGPT mulai menghapus tab Chat dan Work yang terpisah di Plus, Pro, dan Business; Enterprise mulai dari beta. Codex tetap terpisah. [Artikel bantuan](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt) |

Panduan API OpenAI saat ini menyarankan GPT-6.3 Astra untuk pekerjaan kompleks, GPT-6.2 Sol untuk keseimbangan kemampuan dan biaya, dan GPT-6 Luna untuk volume tinggi. GPT-6.1 Terra masih Terra terbaru. `gpt-6.1-sol` masih berfungsi, tetapi `gpt-6.2-sol` menggantikannya dengan harga token yang sama. [Model](https://developers.openai.com/api/docs/models) Di paket ChatGPT Pro, posisi Pro pada slider default kini memakai GPT-6.3 Astra. Di tempat pemilih model Chat yang terpisah masih ada, opsi "6 Pro" tetap berarti GPT-6 Pro, yang memakai GPT-6 Astra. [Panduan model](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt)

**Penghentian:** Model API `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, dan `o3` yang asli dihentikan pada 11 Desember 2026. [Deprecations](https://developers.openai.com/api/docs/deprecations) OpenAI menargetkan 23 Desember untuk menghentikan GPT-5.6 Sol di Chat serta GPT-5.6 Sol dan Terra di Work dan Codex; penyelesaiannya belum terkonfirmasi saat pemeriksaan ini ditutup. [Catatan rilis model](https://help.openai.com/en/articles/9624314-model-release-notes) Custom GPTs mencapai tanggal penghentian standarnya pada 11 Desember 2026. [FAQ penghentian](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq) Rencana GPT-6.1 Astra dibatalkan sebelum rilis; OpenAI mengonfirmasinya pada 28 September. [Reuters](https://www.reuters.com/business/openai-shelves-new-ai-model-after-internal-safety-tests-wsj-reports-2026-09-28/)

**Klaim vendor tentang tulisan:** OpenAI menyebut GPT-6.1 Terra menggabungkan computer use dengan "clearer, more natural writing", dan menyebut pembaruan GPT-5.6 Sol bulan Agustus lebih fokus. OpenAI juga menyebut dokumen dari GPT-6.2 Astra "read less like AI" dengan "fewer generic takeaways and less filler", dan GPT-6.2 Sol "writes clearly and naturally". [Panduan developer GPT-6.2](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra) menambahkan dua peringatan yang relevan untuk penyunting: model ini "more concise and direct by default", jadi instruksi lama seperti "be concise" perlu ditinjau lagi, dan pada tugas panjang model "can carry shorthand from its reasoning" ke jawaban akhir. Panduan yang sama menyarankan instruksi berikut untuk menyunting: "preserve the author's content and wording". Pengukuran independen ada di bagian bawah.

### Claude / Anthropic

| Tanggal (2026) | Model | Cakupan dan sumber |
|---|---|---|
| 24 Juli | Claude Opus 5 | Dirilis untuk Claude dan developer. [Pengumuman Opus 5](https://www.anthropic.com/news/claude-opus-5) |
| 1 September | Claude Fable 5.1, Mythos 5.1 | Fable tersedia umum; Mythos dibatasi lewat program trusted access. Model dasarnya sama dengan safeguards berbeda. Tanggalnya berasal dari catatan rilis platform; halaman peluncurannya sendiri terbit belakangan pada September. [Peluncuran](https://www.anthropic.com/claude-fable-and-mythos-5-1), [Catatan rilis platform](https://platform.claude.com/docs/en/release-notes/overview) |
| 22 September | Claude Opus 5.5 | Dirilis. [Pengumuman Opus 5.5](https://www.anthropic.com/claude-opus-5-5) |
| 28 September | Claude Sonnet 5.5 | Tersedia di semua platform sebagai `claude-sonnet-5-5`. [Pengumuman Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5) |
| 7 Oktober | Claude Haiku 5.5 | Tersedia di semua platform sebagai `claude-haiku-5-5`. [Pengumuman Haiku 5.5](https://www.anthropic.com/claude-haiku-5-5) |
| 9 November | Claude Fable 5.2, Mythos 5.2 | `claude-fable-5-2` tersedia umum; `claude-mythos-5-2` hanya untuk organisasi terverifikasi. Model dasarnya sama. [Peluncuran](https://www.anthropic.com/claude-fable-and-mythos-5-2) |
| 21 Desember | Claude Opus 5.6, Sonnet 5.6 | Model API `claude-opus-5-6` dan `claude-sonnet-5-6`. Keduanya ada di paket Claude berbayar, dan Sonnet 5.6 menjadi default di Free. Di Enterprise, keduanya nonaktif secara default sampai owner mengaktifkannya; Anthropic menyebut akses dan default Enterprise akan diperbarui pada 5 Januari kecuali owner menolaknya. [Pengumuman](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), [Changelog Claude](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) |

Haiku 5.5 masih Haiku terbaru. Opus 5.5 dan Sonnet 5.5 tetap aktif di API. Claude Sonnet 4.5 dihentikan di Claude API pada 30 November 2026, dan Opus 4.5 dijadwalkan menyusul pada 22 Januari 2027. [Daftar model](https://platform.claude.com/docs/en/models/overview), [Deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)

**Klaim dan panduan vendor tentang tulisan:** Anthropic melaporkan komunikasi Opus 5.5 lebih jelas, natural, dan lebih patuh pada instruksi menulis, serta menyebut Sonnet 5.5 "writes more clearly than our previous generation of models". [Panduan prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) mendefinisikan *mannered prose* sebagai tulisan yang "substitutes metaphor and flourish for direct statement" dan menyarankan pola itu disebut langsung dalam prompt. Panduan yang sama mencatat Fable 5.1 lebih jarang memakai bold, header, dan daftar dibanding model sebelumnya, sehingga aturan anti-format yang menyeluruh sebaiknya diganti dengan aturan tentang kapan format membantu.

Panduan untuk model yang lebih baru mempertajam saran itu:

- [Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2): batas kaku seperti "one instruction per sentence, in 20 words or fewer" bisa membuat prosa terputus-putus. Contoh prompt-nya tetap meminta kalimat pendek dan kata sederhana, memakai "flowing prose where ideas connect", dan hanya memakai bullet untuk butir yang memang terpisah.
- [Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6): hapus aturan lama yang "drop grammar for brevity". Model ini bisa sedikit melewati batas kata. Anthropic juga menyebutnya lebih ringkas daripada Opus 5.5 dan, dalam kasus yang jarang, [terlalu singkat untuk pekerjaan yang butuh detail](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6).
- [Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6): model ini mengikuti instruksi format dengan sangat ketat, sehingga aturan anti-Markdown dari model lama bisa menghapus daftar yang dibutuhkan pembaca.

### Gemini / Google

| Tanggal (2026) | Model | Cakupan dan sumber |
|---|---|---|
| 21 Juli | Gemini 3.6 Flash, 3.5 Flash-Lite | Model umum yang mendukung teks. [Peluncuran](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/) |
| 13 Agustus | Gemini 3.7 Flash | Rilis Flash berikutnya; deprecated sejak 8 Oktober, dan permintaan API dialihkan ke 3.8 Flash. [Peluncuran](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-3-7-flash/), [Catatan rilis API](https://aistudio.google.com/docs/changelog) |
| 2 September | Gemini 3.8 Flash | Rilis Flash stabil. [Peluncuran](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/) |
| 30 September | Gemini 4 Argon (diumumkan) | Akses awal untuk pembela siber tepercaya lewat Fairwind Program. [Pengumuman](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) |
| 13 Oktober | Gemini 4 Argon (tersedia umum) | Dirilis sebagai `gemini-4-argon` di API, serta di aplikasi Gemini dan AI Mode untuk Google AI Pro dan Ultra. **Sudah dihentikan:** sejak 15 Desember, permintaan dari proyek lama dialihkan ke Gemini 4 Carbon dan proyek baru tidak bisa memanggil ID ini. [Pengumuman ketersediaan](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/), [Deprecations](https://aistudio.google.com/docs/deprecations) |
| 10 November | Gemini 4 Carbon | Model API `gemini-4-carbon`; aplikasi Gemini dan AI Mode untuk Google AI Ultra. Diumumkan 28 Oktober dengan akses terbatas. [Pengumuman ketersediaan](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) |
| 12 November | Gemini 4 Hydrogen | Model API `gemini-4-hydrogen`; dirilis untuk semua pengguna aplikasi Gemini. Digantikan Helium pada Desember; ID-nya masih aktif. [Peluncuran](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) |
| 18 November | Gemini 4 Neon | Model API `gemini-4-neon`; aplikasi Gemini untuk Google AI Pro dan Ultra. [Peluncuran](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) |
| 18 Desember | Gemini Helium | Model API `gemini-helium` (tanpa "4" di ID), model serbaguna default Google per pemeriksaan ini; di aplikasi Gemini untuk semua pengguna. [Peluncuran](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), [Panduan model terbaru](https://aistudio.google.com/docs/latest-model) |

`gemini-3.8-flash` masih ID stabil, tetapi Google menyebutnya model generasi sebelumnya dan menyarankan `gemini-helium` sebagai penerusnya. [Katalog model](https://aistudio.google.com/docs/models), [Memilih model](https://aistudio.google.com/docs/choosing-a-model) Di aplikasi Gemini, Auto memilih antara Helium dan model ringan yang tidak disebut namanya; pelanggan juga bisa memilih Helium, Neon, atau Carbon sesuai paket. [Bantuan Gemini Apps](https://support.google.com/gemini/answer/18648722)

Registri API memisahkan model stabil dari preview, dan label di aplikasi bisa berbeda dari ID API. Rilis Live, TTS, gambar, video, embedding, dan Cyber khusus tidak dimasukkan. [Registri rilis/deprecation](https://aistudio.google.com/docs/deprecations), [Katalog model](https://aistudio.google.com/docs/models)

**Klaim vendor tentang tulisan:** Google menyebut Argon "follows style instructions better than any of our previous Gemini models", menjawab "with less hedging", dan "skips clichés". Pengukuran Graphite pada 21 Oktober menemukan enam frasa klise dalam artikel uji Argon dengan frekuensi 10 sampai 70 kali tulisan manusia (lihat di bawah). Untuk model yang lebih baru, Google menyebut Neon menulis "with well-structured responses and a natural, direct tone" dan Hydrogen "sticks closely to your tone, format, and specific rules". Pengumuman Helium tidak membuat klaim langsung tentang gaya prosa.

**Perubahan produk:** Pada 30 September 2026, Google menambahkan skills ke aplikasi Gemini sebagai pengganti Gems. [Catatan rilis Gemini](https://gemini.google/release-notes/) Di akun pribadi pengguna 18 tahun ke atas, Gems menjadi hanya-baca sejak 17 November dan dijadwalkan dihapus pada 17 Desember, dengan konversi otomatis ke skills. Di akun Workspace, Gems tetap bisa dipakai setidaknya sampai 1 Maret 2027 (bisnis dan enterprise) atau 1 Juni 2027 (pendidikan). [Panduan transisi](https://support.google.com/gemini/answer/18560919), [Jadwal Workspace](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/about-the-transition-to-skills) Skill dapat diunggah sebagai file `SKILL.md`, atau sebagai folder maupun `.zip` yang memuat `SKILL.md` di folder utamanya. [Bantuan Gemini Apps](https://support.google.com/gemini/answer/17094296)

### Grok / SpaceXSI (sebelumnya xAI)

| Tanggal (2026) | Model | Cakupan dan sumber |
|---|---|---|
| 16 Juli | Grok 4.5 | Peluncuran untuk developer/agent; rollout konsumen menyusul terpisah. [Peluncuran](https://spacexsi.com/news/grok-4-5) |
| 12 Agustus | Grok 4.6 | Awalnya di Grok Build dan Cursor; ketersediaan API dicatat terpisah. [Peluncuran](https://spacexsi.com/news/grok-4-6), [Catatan rilis API](https://docs.grok.com/developers/release-notes) |
| 21 September | Grok 4.7 | Model teks umum terbaru per pemeriksaan ini; model API `grok-4.7`, diluncurkan di Grok Build dan Cursor. Sejak 3 Oktober model ini menjalankan mode Expert di grok.com dan mode Fast untuk pelanggan berbayar. [Peluncuran](https://spacexsi.com/news/grok-4-7), [Catatan rilis API](https://docs.grok.com/developers/release-notes), [Changelog Grok](https://grok.com/product/grok/changelog) |

Catatan rilis API dari 22 September sampai 23 Desember tidak memuat model teks umum yang lebih baru. Dalam unggahan yang diarsipkan dengan tanggal 18 Desember, Elon Musk menyebut Grok 4.8 akan dirilis "next week", tetapi belum ada catatan rilis, ID model, atau halaman model saat pemeriksaan ini ditutup pada 23 Desember. [Arsip unggahan](https://elonmuskarchive.org/posts/2133743338071212488), [Model](https://docs.grok.com/developers/models)

Penyedianya memakai nama SpaceXSI (SpaceX Super Intelligence). Dokumentasi pindah ke `docs.grok.com`, dan host API yang didokumentasikan kini `api.grok.com`; changelog SDK vendor menyebut `api.x.ai` tetap berfungsi. [Changelog SDK](https://raw.githubusercontent.com/xai-org/xai-sdk-ts/main/CHANGELOG.md) Dokumentasi menandai Chat Completions sebagai deprecated dan menyarankan Responses API. [Perbandingan API](https://docs.grok.com/developers/model-capabilities/text/comparison) Cursor berganti nama menjadi Grok Build pada 30 November. [Pengumuman](https://grok.com/news/cursor-is-now-grok-build) Pengumuman Grok 4.7 mengklaim dokumen dan presentasi yang lebih baik, tanpa klaim langsung tentang gaya prosa. Jangan menyamakan merek Grok dengan suara yang diminta atau mengira setiap produk konsumen memakai model API terbaru.

## Bukti independen tentang pola khas model

### Graphite, "AI Tells" (16 September 2026) dan lanjutannya

Graphite membandingkan 10.000 artikel web tulisan manusia yang terbit sebelum ChatGPT diluncurkan dengan 90.000 artikel buatan AI bertopik sama, masing-masing 10.000 dari sembilan model: GPT-4.1, GPT-5, GPT-5.6 Sol, GPT-6 Astra, Claude Opus 4, Opus 4.6, Opus 5, Gemini 2.5 Pro, dan Gemini 3.1 Pro. *Tell* adalah kata, frasa, atau bingkai yang muncul setidaknya dua kali lebih sering daripada di artikel manusia. Studi lanjutan menambahkan Claude Opus 5.5 (1 Oktober) dan Gemini 4 Argon (21 Oktober). [Studi](https://graphite.io/research/ai-tells), [Pembaruan Opus 5.5](https://graphite.io/research/ai-tells-opus-5-5-update), [Pembaruan Gemini 4 Argon](https://graphite.io/research/ai-tells-gemini-4-argon-update) Sampai 23 Desember 2026 belum ada pengukuran Graphite untuk model yang lebih baru daripada Argon.

Temuan yang relevan untuk menyunting:

- Tiap keluarga punya pola sendiri: 65% tell hanya muncul pada satu keluarga model. Di antara dua versi terbaru tiap keluarga, 55% sampai 72% tell hanya muncul pada salah satu versi.
- GPT-6 Astra memakai bingkai korektif ("rather than", "not just", "not simply", "does not") sekitar 12 kali tingkat tulisan manusia, naik dari sekitar 3 kali pada GPT-4.1. Bingkai yang sering muncul antara lain "the ___ is not simply" (576 kali tingkat manusia), "matters because" (357x), "without requiring" (70x), "dependable" (59x), dan "practical" (26x).
- Claude Opus 5 sering memakai "less like a ___ and more like" (105x), "rather than merely" (160x), superlatif seperti "single most", dan "is genuinely". Opus 5.5 jauh lebih jarang memakai "is genuinely" dan lebih sering memakai frasa membantu: "is especially helpful", "can help you", "makes it easier", dan "helps you avoid" muncul 5 sampai 12 kali lebih sering daripada di Opus 5.
- Gemini 3.1 Pro memakai intensifier ("incredibly", "absolutely", "entirely", "highly") sekitar 13 kali tingkat manusia, menyukai transisi formal ("furthermore", "additionally"), dan hampir tidak memakai kontraksi. "Furthermore" muncul di 45% artikel Gemini 4 Argon, dan Argon memakai frasa klise "fast-paced world", "half the battle", "bridges the gap", "crystal clear", "heavy lifting", dan "gold standard" 10 sampai 70 kali tingkat manusia.
- Artikel manusia rata-rata memuat sekitar 3,1 em dash per 1.000 kata. GPT-6 Astra memakai sekitar seperdelapannya, Claude Opus 5 kira-kira sama, Gemini 4 Argon sekitar 38% lebih sedikit, sedangkan Gemini 3.1 Pro dan Claude Opus 5.5 hampir tidak memakainya.
- Panjang kalimat dalam artikel AI jauh lebih seragam: simpangan baku sekitar 6 sampai 8 kata, dibanding sekitar 17 kata pada artikel manusia. Artikel manusia jauh lebih sering memakai tanda seru, sisipan dalam kurung, orang pertama, sapaan langsung ke pembaca, dan anekdot kecil.
- *Mannered prose*, yang dinilai oleh Claude Opus 5 memakai definisi Anthropic, berada di sekitar 1,2 kali skor manusia untuk GPT-6 Astra, 1,6 untuk Opus 5.5, 2,5 untuk Opus 5 dan Gemini 3.1 Pro, serta 2,9 untuk Gemini 4 Argon.
- Dalam studi utama, frekuensi gabungan tell lama yang terkenal, seperti "delve" dan "crucial", turun 41% sampai 86% dari model teruji paling awal ke yang terbaru di tiap keluarga, sementara tell baru menggantikannya. Argon membalik sebagian tren ini: kekuatan rata-rata (effect size) tell tersebut 13% lebih tinggi daripada di Gemini 3.1 Pro.

Batasan yang disebut Graphite: korpusnya artikel web yang dibuat dari satu prompt tetap, artikel manusianya terbit sebelum ChatGPT, penilai *mannered prose* sendiri adalah model Claude, dan hasilnya hanya berlaku untuk versi yang diuji. Graphite tidak menyarankan menilai penulis dari tell tunggal. Semua angka di atas berasal dari teks berbahasa Inggris; skill ini memakainya sebagai bahan tinjauan, dan padanan Indonesianya adalah adaptasi editorial yang belum diukur.

### Pengukuran yang lebih baru (November dan Desember 2026)

Studi berikut memakai prompt, genre, dan pembanding manusia yang berbeda, jadi angkanya tidak bisa dibandingkan satu sama lain. Kecuali artikel jurnal, preprint, dan benchmark, semuanya berasal dari perusahaan yang menjual atau membuat aplikasi bantu menulis, dan tidak ada yang melalui peer review. Semua angka di bagian ini berasal dari teks berbahasa Inggris.

- **Menulis ulang menambah kata-kata kecil dan meratakan ritme.** Zavus membandingkan 7.554 hasil tulis ulang teks blog oleh sepuluh model dengan teks aslinya. "For instance" muncul 2 kali di teks asli dan 298 kali di hasil tulis ulang. "Genuinely" 12,5 kali lebih sering, sedangkan "roughly", "plenty of", dan "essentially" masing-masing sekitar 7 kali lebih sering. Variasi panjang kalimat (simpangan baku dibagi rata-rata) turun dari 0,65 menjadi 0,59 pada model OpenAI dan 0,56 pada Claude. Draf yang ditulis dari nol hampir tidak berbeda dari teks manusia pada ukuran itu. [Studi](https://zavus.ai/research/ai-writing-tells-2026/)
- **"Terdengar manusiawi" adalah instruksi yang lemah.** Claude Sonnet 4.6 menyunting 1.501 abstrak kedokteran gigi dari 2021, sekali dengan instruksi standar dan sekali dengan tambahan permintaan agar menghindari kata-kata yang terdengar buatan mesin. Tambahan itu hanya mengurangi perbedaan pilihan kata sebesar 10% sampai 32%. Studi ini mencakup satu model dan satu bidang. [Research Integrity and Peer Review](https://link.springer.com/article/10.1186/s41073-026-00269-0)
- **"Rather than" masih tinggi, tetapi sebagian tell terkenal tidak.** Mnemosyne membandingkan 4.199 balasan dari tujuh model, termasuk GPT-6.1 Sol, GPT-6 Luna, Sonnet 5.5, dan Opus 5.5, dengan 600 balasan forum tulisan manusia. "Rather than" 4,3 kali lebih sering; Zavus menemukan rasio yang sama pada draf dari nol. "It's not X, it's Y" dan "it's worth noting" justru lebih jarang daripada di balasan manusia. Panjang kalimat yang lebih seragam memang terukur, tetapi efeknya lemah. [Studi](https://mnemosyneresearch.com/findings/what-gives-away-ai-writing)
- **Frekuensi em dash bergantung pada model dan pengujiannya.** Model Claude 5.5 hampir tidak memakainya dalam beberapa pengujian. Untuk fiksi, KudoNovel menghitung 0,87 per 1.000 kata pada GPT-6.1 Sol, 4,03 pada Grok 4.7, dan 5,02 pada Gemini 4 Argon, dibanding 8,56 dalam *The Great Gatsby*. Pengujian lain atas 300 teks pendek dari model Claude 5.5 dan GPT-6.2 tidak menemukan satu pun. Lewat API, gounslop mengukur GPT-6 Astra pada 6,97, berlawanan dengan hasil Graphite, dan model default ChatGPT pada 0,75. [KudoNovel](https://kudonovel.com/guides/should-i-stop-using-em-dashes-because-of-ai), [gounslop](https://gounslop.com/did-chatgpt-stop-using-em-dashes), [Sounday](https://sounday.ai/guides/em-dash-ai/)
- **GPT-6.2 lebih singkat dan lebih jarang mengakui ketidakpastian.** Artificial Analysis melaporkan rata-rata jawaban turun dari 352 menjadi 210 kata pada Astra dan dari 337 menjadi 223 pada Sol, dengan heading yang jauh lebih sedikit. Skor pengakuan ketidakpastian, yang dinilai AI, turun dari 96 menjadi 24 dan dari 98 menjadi 51. Skor itu adalah peringkat 1 sampai 100 terhadap model lain yang diuji, bukan persentase jawaban, dan pengujiannya memakai tingkat reasoning maksimum. [The Decoder](https://the-decoder.com/gpt-6-2-astra-and-sol-get-to-the-point-faster-but-score-lower-on-transparency-than-claude/)
- **Gaya lebih menunjukkan penyedia daripada versi.** Dalam preprint November, Claude Fable 5.2 menyebut lab yang benar untuk 99,8% teks uji dari model Anthropic, Google, dan OpenAI. Model ini menyebut versi yang tepat hanya untuk 10,7% dari seluruh teks, dan hanya untuk satu dari 1.792 teks buatan model yang dirilis pada 2026. [arXiv 2611.26216](https://arxiv.org/abs/2611.26216)

### Bukti untuk Bahasa Indonesia

Buktinya masih sedikit. Satu studi kecil (Pendas, Agustus 2026) membandingkan 30 esai ilmiah tulisan manusia dengan 30 teks dari ChatGPT (GPT-4) dan Claude pada topik dan panjang yang sama. Penghubung "Selain itu", "Oleh karena itu", "Dengan demikian", dan "Hal ini menunjukkan bahwa" muncul sampai tiga kali lebih sering di teks AI, dan rata-rata panjang kalimatnya bertahan di 14,1 sampai 17,8 kata. Studi itu sebagian besar kualitatif, memakai model lama, dan hanya membahas teks akademik. [Artikel](https://journal.unpas.ac.id/index.php/pendas/article/view/65123)

Studi lain di Journal of Pragmatics membandingkan GPT-5, Claude Opus 4.1, dan Gemini 3 Pro dengan 150 penutur asli. Menurut abstraknya, model lebih jarang memakai basa-basi, partikel percakapan, dan campur kode. Hanya abstraknya yang dibaca untuk referensi ini. [Artikel](https://www.sciencedirect.com/science/article/pii/S0378216626001980)

Belum ditemukan studi yang mengukur padanan Indonesia untuk bingkai korektif, penanda pentingnya sesuatu, relasi samar, atau frasa klise pada model terbaru. Pemicu tinjauan Indonesia untuk pola tersebut tetap merupakan adaptasi editorial.

### Wikipedia: Signs of AI writing (revisi Desember 2026)

Panduan lapangan WikiProject AI Cleanup sudah banyak berubah sejak salinan Maret 2026 yang diarsipkan di repositori proyek ini. Poin berikut diperiksa pada [revisi 1392949432](https://en.wikipedia.org/w/index.php?title=Wikipedia:Signs_of_AI_writing&oldid=1392949432) (23 Desember 2026).

Perubahan sejak revisi 26 Oktober yang dikutip di v4.2:

- Nada promosi ("vibrant", "nestled", "groundbreaking") dipindahkan ke "Historical indicators" dengan rentang 2023 sampai 2025. Panduan itu menyebutnya "is no longer common in newer LLM output unless a user specifically asks for it". Kata-kata seperti itu tetap bisa melemahkan prosa.
- Tanda baru: penekanan berlebihan bahwa sesuatu tercatat di sumber primer atau tersier, seperti "was identified by [source] as", "is listed in", dan "their professional profile lists". Tanda ini disebut lebih kuat bila faktanya sepele atau tidak diperdebatkan.
- Tanda baru: klaim bahwa suatu topik "has shaped discussions" atau perdebatan tentang topik-topik terkait. Bagian signifikansi juga menambahkan "forms part of the wider".
- Penafian korektif mendapat variasi "should be distinguished from".
- Sumber daftar kosakata pertengahan 2026 (GPT-6) kini ditandai mungkin tidak andal, dan daftarnya ditandai belum punya contoh. Graphite secara terpisah mengukur "dependable", "practical", "steady", dan "matters".
- Tanda format, seperti title case, huruf tebal, dan daftar, dipindahkan ke [subhalaman Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style).

Yang masih berlaku dari pemeriksaan Oktober:

- Penggunaan em dash berlebihan tetap menjadi tanda historis, dengan rentang 2022 sampai September 2026. Bagian itu mengutip analisis Economist Juli 2026 yang menemukan hanya Claude yang memakai em dash lebih sering daripada penulis profesional; pengujian di atas menunjukkan model Claude 5.5 hampir tidak memakainya.
- Penafian korektif ("should be treated as X rather than Y", "does not establish") dicatat sejak pertengahan 2026, dan disebut jarang muncul sebelum rilis GPT-5.6 pada Juli 2026.
- Entri tentang relasi samar ("associated with", "in connection with") dan paralelisme negatif terbalik "Y rather than X" masih ada. *Elegant variation* (siklus sinonim) tetap menjadi tanda historis.
- Bagian tentang perbedaan antarmodel menyebut tiap model dan versi menulis dengan idiolek sendiri.

Panduan itu dibuat untuk suntingan Wikipedia. Penulisnya menyebutnya kumpulan pengamatan dan mengingatkan bahwa teks dengan tanda-tanda ini belum tentu buatan AI. Siapa pun yang membaca sumber mentah halamannya perlu tahu bahwa sejak 17 Desember sumber itu memuat bagian pengecoh tersembunyi yang tidak terlihat oleh pembaca biasa.

### Watermark teks

Watermark adalah sinyal statistik dalam pilihan kata dan terpisah dari pola gaya di skill ini. OpenAI menerapkannya pada output ChatGPT dan Codex yang memenuhi syarat di Uni Eropa, sedangkan watermark di API nonaktif secara default. Anthropic menandai teks dari model Claude saat ini di platform yang didukung. API Grok menyediakannya sebagai opsi yang bisa diaktifkan admin tim. OpenAI mengingatkan bahwa tidak adanya watermark "does not prove human authorship", dan Anthropic menyebut tandanya tidak bisa membedakan teks yang ditulis Claude dari teks yang banyak disunting Claude. Skill ini tidak mendeteksi, menambahkan, atau mencoba menghapus watermark. [OpenAI](https://openai.com/index/eu-text-provenance/), [Penjelasan Anthropic](https://www.anthropic.com/news/claude-text-watermark), [Model Anthropic yang didukung](https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content), [Grok API](https://docs.grok.com/developers/advanced-api-usage/watermarking)

## Cek editorial untuk keempat keluarga

Cek berikut menggabungkan praktik editorial dengan pengukuran di atas. Terapkan hanya kalau masalahnya memang muncul di draf:

- Hapus pembuka asisten, tawaran lanjutan yang tidak diminta, dan narasi proses dari artikel, memo, atau caption. Pertahankan penjelasan penalaran ketika format yang diminta membutuhkannya.
- Potong reassurance, pujian, frasa membantu yang klise ("dapat membantu Anda", "mempermudah Anda"), hook motivasi, dan lelucon tempelan. Ikuti suara yang diminta; empati atau sarkasme bisa tepat kalau konteks mendukung.
- Pertahankan batasan korektif ("tidak membuktikan bahwa", "sebaiknya dipahami sebagai") hanya bila pembaca bisa salah menyimpulkan tanpanya, dan nyatakan sekali.
- Ganti kata penilai, intensifier, penanda pentingnya sesuatu, dan janji tanpa kompromi dengan detail yang didukung sumber. Jangan mengarang nama, angka, kutipan, sitasi, atau pengalaman pribadi agar tulisan terasa spesifik.
- Pastikan tiap sitasi mendukung klaim di dekatnya, informasinya masih berlaku, dan ketidakpastian tidak hilang setelah rewrite. Snippet pencarian dan ringkasan yang lancar tetap perlu diperiksa.
- Gabungkan klaim berulang dan heading atau bullet yang tidak perlu. Pertahankan daftar, perbandingan, dan template yang diminta, dan tambahkan struktur bila pembaca membutuhkannya; sebagian model terbaru justru kurang memakai format.
- Baca ulang untuk pola kalimat berulang, panjang kalimat yang terlalu seragam, dan penutup template. Perbaiki makna dan alur tanpa kuota panjang kalimat, jumlah item acak, atau hitungan tanda baca.
- Setelah menulis ulang, bandingkan hasilnya dengan teks asli. Hapus kata kecil yang ditambahkan tanpa alasan ("misalnya", "benar-benar", "pada dasarnya"), dan kembalikan ritme kalimat penulis bila jadi terlalu rata.
- Jika draf sangat singkat, periksa langkah yang hilang, singkatan tanpa penjelasan, dan ketidakpastian yang ikut terpotong.
- Nyatakan fakta dan kutip sumbernya daripada menjelaskan di mana fakta itu tercatat, kecuali atribusinya memang penting.

Skill ini menyunting bahasa dan struktur. Skill tidak bisa menentukan penulis atau menjamin hasil detektor. Tidak ada output model baru yang dibuat untuk pemeriksaan ini; pola yang terukur berasal dari sumber yang dikutip di atas. Untuk pembaruan berikutnya, verifikasi rilis resmi bertanggal, catat status aksesnya, dan utamakan studi terukur atau draf nyata daripada kesan sebelum menambahkan pola khas model tertentu.
