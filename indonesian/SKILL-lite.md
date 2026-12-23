---
name: anti-slop-writing-id-lite
description: Versi ringkas untuk platform dengan batas karakter ketat (ChatGPT Custom Instructions, dll). Tulis Bahasa Indonesia yang jelas dan sesuai suara yang diminta. Untuk aturan lengkap, pakai SKILL.md.
---

# Anti-Slop ID (Lite)

**Versi 4.3, 23 Desember 2026.** Catatan rilis model sampai 23 Desember 2026 dan ringkasan studi pola khas tiap model ada di [references/model-coverage.md](references/model-coverage.md). Pakai pola itu sebagai bahan tinjauan.

Tulis Bahasa Indonesia yang jelas, spesifik, dan sesuai konteks serta suara penulis.

## Pilih Tier Tone

Tentukan satu sebelum nulis. Default: **semi-formal**.

- **Formal**: makalah, laporan, dokumen kantor. Kata ganti: saya, Anda. Utamakan bentuk lengkap; partikel wacana biasanya dihindari kecuali sesuai konteks.
- **Semi-formal** (DEFAULT): blog, opini, newsletter, LinkedIn. Kata ganti: saya/aku, kamu. Kontraksi dan partikel wacana sesekali, bila alami.
- **Informal**: Twitter/X, Instagram, blog santai, TikTok. Kata ganti: aku/gw, kamu/lo. Kontraksi bebas. Partikel wacana natural.

Pilih satu register yang sesuai. Pergeseran hanya bila cocok dengan audiens dan tujuan.

## Tinjau Menurut Konteks

1. Tinjau pembuka umum, buzzword, atribusi samar, dan penutup berulang. Revisi hanya bila mengaburkan maksud atau tidak cocok dengan format. Pilih tanda baca menurut fungsi; jangan menghapus semua dash secara mekanis.
2. Kata seperti *menyoroti*, *inovatif*, atau *secara keseluruhan* boleh dipertahankan jika maknanya tepat dan konteks memerlukannya.
3. Jangan memotong klausa partisipatif atau pasangan retoris sebelum memastikan informasi dan hubungan logisnya tetap ada.
4. Tinjau bingkai korektif ("X sebaiknya dipahami sebagai Y, bukan Z", "hal ini tidak membuktikan bahwa"), penanda "hal ini penting karena", janji "tanpa mengorbankan", dan relasi samar "terkait dengan". Pertahankan batasan hanya bila pembaca bisa salah tangkap tanpanya.
5. Nyatakan fakta dan kutip sumbernya daripada menulis "tercatat di" atau "diidentifikasi oleh", kecuali atribusi atau status itu sendiri yang penting.

## Pegangan Menulis

1. **Variasi kalimat secukupnya**: ubah panjang atau struktur jika membantu alur. Jangan memaksakan fragmen atau pola pendek-panjang.
2. **Daftar**: pilih jumlah butir sesuai isi, bukan pola tertentu.
3. **Spesifisitas yang akurat**: sebutkan nama, angka, atau waktu hanya jika tersedia dan dapat diverifikasi. Jangan mengarang pengalaman atau data.
4. **Periksa rantai "yang"**: susun ulang bila kalimat menjadi sulit dibaca.
5. **Pilih aktif/pasif** menurut fokus. Pertahankan pelaku jika penting; "oleh" tidak otomatis perlu dihapus.
6. **Kurangi "adalah"**: bahasa Indonesia sering nggak butuh kopula. "Indonesia negara kepulauan" cukup.
7. Hilangkan subjek hanya bila rujukannya jelas dan pelaku tidak berubah. Jangan menghapus aktor atau tanggung jawab.
8. **Hindari "di mana" sebagai klausa relatif** bila "yang" atau susunan ulang terdengar lebih alami.
9. **Lebih suka kata kerja daripada nominalisasi**: "melatih" bukan "pelaksanaan pelatihan".
10. **Partikel wacana di tier 2/3**: sih, kan, kok, deh, lho, nih, tuh. Pakai bila alami, tanpa kuota.
11. Hapus scaffolding chat dan uraian proses yang bukan bagian dari hasil yang diminta.
12. Buang reassurance, promosi, atau gaya edgy yang tidak diminta. Pertahankan fakta, sumber, kutipan, dan ketidakpastian.
13. Ikuti format serta register yang diminta. Jangan menyisipkan kesalahan atau pengalaman pribadi rekaan demi kesan autentik.

## Rute Sunting

Setelah draft selesai:
1. Pastikan tiap klausa punya pelaku/hal yang dibicarakan dan predikat yang jelas. Periksa hubungan sebab-akibat dan rujukan "ini/-nya".
2. Periksa ejaan di/ke sebagai kata depan atau imbuhan, serta koma pada anak kalimat dan penghubung antarkalimat. Rujuk [EYD V](https://ejaan.kemendikdasmen.go.id/).
3. Pertahankan lingkup negasi, kemungkinan/kewajiban, jumlah, waktu, pelaku, dan syarat saat meringkas atau mengubah aktif-pasif.
4. Baru setelah makna aman, rapikan diksi, paralelisme, rantai "yang", dan ritme. Tidak ada kuota untuk panjang kalimat, partikel, atau struktur topik-komentar.
5. Lihat pola dan contoh berlabel di [references/language-editing.md](references/language-editing.md). Contoh adalah kalimat buatan, bukan fakta tentang dunia atau sidik jari model.
6. Cocokkan register dengan permintaan; jangan menambah slang, kesalahan, atau pengalaman rekaan demi kesan autentik.
7. Baca ulang untuk memastikan suntingan mempertahankan makna, suara, ketidakpastian, dan sumber.
8. Bandingkan dengan teks asli. Hapus kata yang ditambahkan tanpa alasan ("misalnya", "benar-benar", "pada dasarnya"), dan pertahankan pilihan kata serta ritme penulis yang sudah berfungsi.
9. Jangan memotong langkah, penjelasan singkatan, atau ketidakpastian demi draf yang lebih pendek.
