# Cakupan model dan bukti (v4.2)

**Diperiksa:** 27 Oktober 2026. **Pemeriksaan sebelumnya:** 27 September 2026 (snapshot v4.0 yang dibawa tanpa perubahan ke v4.1). Referensi ini mencatat model teks umum dan perubahan produk terkait dari Juli sampai Oktober 2026, lalu merangkum pengukuran independen tentang cara model terbaru menulis. Ini catatan bertanggal; akses bisa berbeda menurut paket, wilayah, dan produk.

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
| 26 Oktober | GPT-6.1 Terra | Model API `gpt-6.1-terra`; ChatGPT Work dan Codex untuk Plus, Pro, Enterprise, dan Edu. Terra tidak tersedia di Chat. [Pengumuman](https://openai.com/index/introducing-gpt-6-1-terra/), [Catatan rilis model](https://help.openai.com/en/articles/9624314-model-release-notes) |

GPT-6 Pro adalah penawaran ChatGPT yang memakai GPT-6 Astra. [Panduan model/akses ChatGPT](https://help.openai.com/en/articles/20001354-gpt-56-and-gpt-6-pro-in-chatgpt) Rencana GPT-6.1 Astra dibatalkan sebelum rilis; OpenAI mengonfirmasinya pada 28 September. [Reuters](https://www.reuters.com/business/openai-shelves-new-ai-model-after-internal-safety-tests-wsj-reports-2026-09-28/)

**Klaim vendor tentang tulisan:** OpenAI menyebut GPT-6.1 Terra menggabungkan computer use dengan "clearer, more natural writing", dan menyebut pembaruan GPT-5.6 Sol bulan Agustus lebih fokus. Pengukuran independen ada di bagian bawah.

### Claude / Anthropic

| Tanggal (2026) | Model | Cakupan dan sumber |
|---|---|---|
| 24 Juli | Claude Opus 5 | Dirilis untuk Claude dan developer. [Pengumuman Opus 5](https://www.anthropic.com/news/claude-opus-5) |
| 1 September | Claude Fable 5.1, Mythos 5.1 | Fable tersedia umum; Mythos dibatasi lewat program trusted access. Model dasarnya sama dengan safeguards berbeda. Tanggal tepat tercatat di newsroom; halaman peluncuran hanya menampilkan bulan. [Peluncuran](https://www.anthropic.com/claude-fable-and-mythos-5-1), [Newsroom](https://www.anthropic.com/news) |
| 22 September | Claude Opus 5.5 | Dirilis. [Pengumuman Opus 5.5](https://www.anthropic.com/claude-opus-5-5) |
| 28 September | Claude Sonnet 5.5 | Tersedia di semua platform sebagai `claude-sonnet-5-5`. [Pengumuman Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5) |
| 7 Oktober | Claude Haiku 5.5 | Tersedia di semua platform sebagai `claude-haiku-5-5`. [Pengumuman Haiku 5.5](https://www.anthropic.com/claude-haiku-5-5) |

**Klaim dan panduan vendor tentang tulisan:** Anthropic melaporkan komunikasi Opus 5.5 lebih jelas, natural, dan lebih patuh pada instruksi menulis, serta menyebut Sonnet 5.5 "writes more clearly than our previous generation of models". [Panduan prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) mendefinisikan *mannered prose* sebagai tulisan yang "substitutes metaphor and flourish for direct statement" dan menyarankan pola itu disebut langsung dalam prompt. Panduan yang sama mencatat Fable 5.1 lebih jarang memakai bold, header, dan daftar dibanding model sebelumnya, sehingga aturan anti-format yang menyeluruh sebaiknya diganti dengan aturan tentang kapan format membantu.

### Gemini / Google

| Tanggal (2026) | Model | Cakupan dan sumber |
|---|---|---|
| 21 Juli | Gemini 3.6 Flash, 3.5 Flash-Lite | Model umum yang mendukung teks. [Peluncuran](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/) |
| 13 Agustus | Gemini 3.7 Flash | Rilis Flash berikutnya. [Peluncuran](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-3-7-flash/) |
| 2 September | Gemini 3.8 Flash | Rilis Flash stabil. [Peluncuran](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/) |
| 30 September | Gemini 4 Argon (diumumkan) | Akses awal untuk pembela siber tepercaya lewat Fairwind Program. [Pengumuman](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) |
| 13 Oktober | Gemini 4 Argon (tersedia umum) | Model API `gemini-4-argon` di AI Studio dan Gemini platform; aplikasi Gemini dan AI Mode untuk pelanggan Google AI Pro dan Ultra. [Pengumuman ketersediaan](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/), [Catatan rilis API](https://ai.google.dev/gemini-api/docs/changelog) |

Registri API memisahkan model stabil dari preview, dan label di aplikasi bisa berbeda dari ID API. Rilis Live, TTS, gambar, video, embedding, dan Cyber khusus tidak dimasukkan. [Registri rilis/deprecation](https://ai.google.dev/gemini-api/docs/deprecations), [Katalog model](https://ai.google.dev/gemini-api/docs/models)

**Klaim vendor tentang tulisan:** Google menyebut Argon "follows style instructions better than any of our previous Gemini models", menjawab "with less hedging", dan "skips clichés". Pengukuran Graphite pada 21 Oktober menemukan enam frasa klise dalam artikel uji Argon dengan frekuensi 10 sampai 70 kali tulisan manusia (lihat di bawah).

**Perubahan produk:** Pada 30 September 2026, Google menambahkan skills ke aplikasi Gemini dan menyatakan skills akan menggantikan Gems; Gems yang ada akan dikonversi otomatis. Skill dapat diunggah sebagai file `SKILL.md`, atau sebagai folder maupun `.zip` yang memuat `SKILL.md` di folder utamanya. [Bantuan Gemini Apps](https://support.google.com/gemini/answer/17094296)

### Grok / SpaceXSI (sebelumnya xAI)

| Tanggal (2026) | Model | Cakupan dan sumber |
|---|---|---|
| 16 Juli | Grok 4.5 | Peluncuran untuk developer/agent; rollout konsumen menyusul terpisah. [Peluncuran](https://x.ai/news/grok-4-5) |
| 12 Agustus | Grok 4.6 | Awalnya di Grok Build dan Cursor; ketersediaan API dicatat terpisah. [Peluncuran](https://x.ai/news/grok-4-6), [Catatan rilis API](https://docs.x.ai/developers/release-notes) |
| 21 September | Grok 4.7 | Model teks umum terbaru per pemeriksaan ini; model API `grok-4.7`, juga di Grok Build dan Cursor. [Peluncuran](https://x.ai/news/grok-4-7), [Catatan rilis API](https://docs.x.ai/developers/release-notes) |

Catatan rilis API dari 22 September sampai 27 Oktober berisi field permintaan baru serta model suara dan transkripsi, termasuk Grok Voice 3.0 pada 14 Oktober. Dokumentasi developer kini memakai nama SpaceXSI (SpaceX Super Intelligence); host API tetap `api.x.ai`. Jangan menyamakan merek Grok dengan suara yang diminta atau mengira setiap produk konsumen memakai model API terbaru.

## Bukti independen tentang pola khas model

### Graphite, "AI Tells" (16 September 2026) dan lanjutannya

Graphite membandingkan 10.000 artikel web tulisan manusia yang terbit sebelum ChatGPT diluncurkan dengan 90.000 artikel buatan AI bertopik sama, masing-masing 10.000 dari sembilan model: GPT-4.1, GPT-5, GPT-5.6 Sol, GPT-6 Astra, Claude Opus 4, Opus 4.6, Opus 5, Gemini 2.5 Pro, dan Gemini 3.1 Pro. *Tell* adalah kata, frasa, atau bingkai yang muncul setidaknya dua kali lebih sering daripada di artikel manusia. Studi lanjutan menambahkan Claude Opus 5.5 (1 Oktober) dan Gemini 4 Argon (21 Oktober). [Studi](https://graphite.io/five-percent/research/ai-tells), [Pembaruan Opus 5.5](https://graphite.io/five-percent/research/ai-tells-opus-5-5-update), [Pembaruan Gemini 4 Argon](https://graphite.io/five-percent/research/ai-tells-gemini-4-argon-update)

Temuan yang relevan untuk menyunting:

- Tiap keluarga punya pola sendiri: 65% tell hanya muncul pada satu keluarga model. Di antara dua versi terbaru tiap keluarga, 55% sampai 72% tell hanya muncul pada salah satu versi.
- GPT-6 Astra memakai bingkai korektif ("rather than", "not just", "not simply", "does not") sekitar 12 kali tingkat tulisan manusia, naik dari sekitar 3 kali pada GPT-4.1. Bingkai yang sering muncul antara lain "the ___ is not simply" (576 kali tingkat manusia), "matters because" (357x), "without requiring" (70x), "dependable" (59x), dan "practical" (26x).
- Claude Opus 5 sering memakai "less like a ___ and more like" (105x), "rather than merely" (160x), superlatif seperti "single most", dan "is genuinely". Opus 5.5 jauh lebih jarang memakai "is genuinely" dan lebih sering memakai frasa membantu: "is especially helpful", "can help you", "makes it easier", dan "helps you avoid" muncul 5 sampai 12 kali lebih sering daripada di Opus 5.
- Gemini 3.1 Pro memakai intensifier ("incredibly", "absolutely", "entirely", "highly") sekitar 13 kali tingkat manusia, menyukai transisi formal ("furthermore", "additionally"), dan hampir tidak memakai kontraksi. "Furthermore" muncul di 45% artikel Gemini 4 Argon, dan Argon memakai frasa klise "fast-paced world", "half the battle", "bridges the gap", "crystal clear", "heavy lifting", dan "gold standard" 10 sampai 70 kali tingkat manusia.
- Artikel manusia rata-rata memuat sekitar 3,1 em dash per 1.000 kata. GPT-6 Astra memakai sekitar seperdelapannya, Claude Opus 5 kira-kira sama, Gemini 4 Argon sekitar 38% lebih sedikit, sedangkan Gemini 3.1 Pro dan Claude Opus 5.5 hampir tidak memakainya.
- Panjang kalimat dalam artikel AI jauh lebih seragam: simpangan baku sekitar 6 sampai 8 kata, dibanding sekitar 17 kata pada artikel manusia. Artikel manusia jauh lebih sering memakai tanda seru, sisipan dalam kurung, orang pertama, sapaan langsung ke pembaca, dan anekdot kecil.
- *Mannered prose*, yang dinilai oleh Claude Opus 5 memakai definisi Anthropic, berada di sekitar 1,2 kali skor manusia untuk GPT-6 Astra, 1,6 untuk Opus 5.5, 2,5 untuk Opus 5 dan Gemini 3.1 Pro, serta 2,9 untuk Gemini 4 Argon.
- Tell lama yang terkenal seperti "delve", "crucial", dan "it is important to note" makin jarang di semua keluarga, sementara tell baru menggantikannya.

Batasan yang disebut Graphite: korpusnya artikel web yang dibuat dari satu prompt tetap, artikel manusianya terbit sebelum ChatGPT, penilai *mannered prose* sendiri adalah model Claude, dan hasilnya hanya berlaku untuk versi yang diuji. Graphite tidak menyarankan menilai penulis dari tell tunggal. Semua angka di atas berasal dari teks berbahasa Inggris; skill ini memakainya sebagai bahan tinjauan, dan padanan Indonesianya adalah adaptasi editorial yang belum diukur.

### Wikipedia: Signs of AI writing (revisi Oktober 2026)

Panduan lapangan WikiProject AI Cleanup sudah banyak berubah sejak salinan Maret 2026 yang diarsipkan di repositori proyek ini. Perubahan yang relevan untuk prosa umum, per [revisi 1382015304](https://en.wikipedia.org/w/index.php?title=Wikipedia:Signs_of_AI_writing&oldid=1382015304) (26 Oktober 2026):

- Penggunaan em dash berlebihan dipindahkan ke "Historical indicators" dengan rentang 2022 sampai September 2026. Bagian itu menyebut model terbaru makin sering menghindari em dash, dan mengutip analisis Economist Juli 2026 yang menemukan hanya Claude yang memakai em dash lebih sering daripada penulis profesional.
- Entri baru "mid-2026 to present" mencatat penafian korektif: "should be treated as X rather than Y", peringatan bahwa informasi "does not establish" suatu kesimpulan, dan, dengan keandalan lebih rendah, "should not be confused with". Panduan itu menyebut pola ini jarang muncul sebelum rilis GPT-5.6 pada Juli 2026.
- Entri baru membahas relasi samar ("associated with", "in connection with") dan paralelisme negatif terbalik "Y rather than X".
- Daftar kosakata AI kini dikelompokkan per era. Kelompok pertengahan 2026 (GPT-6) memuat "challenge", "clearer", "dependable", "foster", "leverage", "matters", "practical", "prioritize", "quietly", dan "steady", disertai kalimat lebih pendek serta lebih banyak titik dan koma.
- *Elegant variation* (siklus sinonim) dipindahkan ke tanda historis.
- Bagian baru "Differences between LLMs" merangkum riset bahwa tiap model dan versi menulis dengan idiolek sendiri.

Panduan itu dibuat untuk suntingan Wikipedia. Penulisnya menyebutnya kumpulan pengamatan dan mengingatkan bahwa teks dengan tanda-tanda ini belum tentu buatan AI.

## Cek editorial untuk keempat keluarga

Cek berikut menggabungkan praktik editorial dengan pengukuran di atas. Terapkan hanya kalau masalahnya memang muncul di draf:

- Hapus pembuka asisten, tawaran lanjutan yang tidak diminta, dan narasi proses dari artikel, memo, atau caption. Pertahankan penjelasan penalaran ketika format yang diminta membutuhkannya.
- Potong reassurance, pujian, frasa membantu yang klise ("dapat membantu Anda", "mempermudah Anda"), hook motivasi, dan lelucon tempelan. Ikuti suara yang diminta; empati atau sarkasme bisa tepat kalau konteks mendukung.
- Pertahankan batasan korektif ("tidak membuktikan bahwa", "sebaiknya dipahami sebagai") hanya bila pembaca bisa salah menyimpulkan tanpanya, dan nyatakan sekali.
- Ganti kata penilai, intensifier, penanda pentingnya sesuatu, dan janji tanpa kompromi dengan detail yang didukung sumber. Jangan mengarang nama, angka, kutipan, sitasi, atau pengalaman pribadi agar tulisan terasa spesifik.
- Pastikan tiap sitasi mendukung klaim di dekatnya, informasinya masih berlaku, dan ketidakpastian tidak hilang setelah rewrite. Snippet pencarian dan ringkasan yang lancar tetap perlu diperiksa.
- Gabungkan klaim berulang dan heading atau bullet yang tidak perlu. Pertahankan daftar, perbandingan, dan template yang diminta, dan tambahkan struktur bila pembaca membutuhkannya; sebagian model terbaru justru kurang memakai format.
- Baca ulang untuk pola kalimat berulang, panjang kalimat yang terlalu seragam, dan penutup template. Perbaiki makna dan alur tanpa kuota panjang kalimat, jumlah item acak, atau hitungan tanda baca.

Skill ini menyunting bahasa dan struktur. Skill tidak bisa menentukan penulis atau menjamin hasil detektor. Tidak ada output model baru yang dibuat untuk pemeriksaan ini; pola yang terukur berasal dari sumber yang dikutip di atas. Untuk pembaruan berikutnya, verifikasi rilis resmi bertanggal, catat status aksesnya, dan utamakan studi terukur atau draf nyata daripada kesan sebelum menambahkan pola khas model tertentu.
