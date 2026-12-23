# Installation Guide / Panduan Instalasi

**Bahasa Indonesia (default)** | [English](#english)

Repo ini berisi skill anti-slop-writing yang bisa dipakai di banyak platform AI, bukan cuma Claude. Halaman ini jelasin cara install di tiap platform.

## Pilih Versi yang Tepat

Repo ini punya dua versi:

| Versi | Ukuran | Untuk Platform |
|---|---|---|
| **Full** (`SKILL.md` / `system-prompt.md`) | sekitar 30 KB (English) / 46 KB (Indonesia), di luar referensi | Projects, skills, agents, API, atau platform yang menerima file referensi |
| **Lite** (`SKILL-lite.md`) | sekitar 4,7 KB (English) / 4,8 KB (Indonesia) | Chat atau kolom instruksi dengan batas lebih ketat; periksa batas karakter |

Lite tetap lebih dari 1.500 karakter, jadi mungkin tidak muat di kolom instruksi akun ChatGPT Free/Go. Pilih dan tempel hanya aturan yang sesuai dengan batas platform, atau unggah Full sebagai file referensi bila platform mendukungnya. Tidak ada versi yang dijamin muat di semua kolom instruksi.

Bahasa: pilih folder `indonesian/` (Bahasa Indonesia) atau `english/` (English).

Cakupan model, sumber rilis, dan studi pola khas model (v4.3): [Bahasa Indonesia](indonesian/references/model-coverage.md) | [English](english/references/model-coverage.md).

Panduan tata bahasa: [Bahasa Indonesia](indonesian/references/language-editing.md) | [English](english/references/language-editing.md). Saat menyalin adapter Full (`AGENTS.md`, `GEMINI.md`, atau `system-prompt.md`), sediakan juga folder `references/` dari bahasa yang sama di lokasi relatif yang diminta, atau unggah referensinya sebagai sumber proyek. Untuk kolom yang hanya menerima teks, Lite memuat pemeriksaan inti; referensi menambah contoh jika platform mendukung file.

Untuk membangun empat paket dari checkout ini, jalankan `python scripts/build_skills.py`; gunakan `python scripts/build_skills.py --check` untuk memeriksa paket tanpa menulis ulang. Perintah ini hanya memakai pustaka standar Python dan tidak memanggil API model.

---

## ChatGPT

### Skills di ChatGPT (Business, Enterprise, Healthcare, Edu)

Skills tersedia untuk pengguna ChatGPT Business, Enterprise, Healthcare, dan Edu yang memenuhi syarat, sesuai pengaturan workspace.

1. Unduh paket dari [rilis v4.3](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3), lalu ekstrak (file `.skill` adalah ZIP). Hasilnya folder skill berisi `SKILL.md` dan `references/`.
2. Buka **Plugins** di sidebar → tab **Skills → Add → Upload from your computer**, lalu unggah folder skill atau paketnya; format yang diterima bisa berbeda. Jika pengunggah meminta `.zip`, ganti ekstensi `.skill` menjadi `.zip` tanpa mengemas ulang.
3. ChatGPT memindai skill yang diunggah sebelum skill bisa dipakai. Admin workspace dapat membatasi unggahan skill.

Sumber: [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

### Custom Instructions (semua paket)

1. Di web atau desktop, buka **Settings → Personalization**. Di bagian **Custom instructions**, pilih **ChatGPT**. Di ponsel, buka **Settings → Customize ChatGPT**.
2. Tempel aturan pilihan ke **ChatGPT instructions**. Batas resmi saat ini: Free dan Go hingga 1.500 karakter; Plus, Pro, Enterprise, Business, dan Education hingga 5.000 karakter. Lite English sekitar 4.400 karakter dan Indonesia sekitar 4.600 karakter; keduanya melampaui 1.500 karakter. Pilih beberapa aturan utama agar sesuai dengan batas akun Anda.
3. Klik **Save**.
4. Mulai chat baru agar instruksinya pasti terpakai. Halaman bantuan OpenAI memberi keterangan yang berbeda soal apakah chat lama ikut berubah.

Sumber batas dan langkah UI: [ChatGPT Custom Instructions](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions).

### ChatGPT Projects (semua paket)

1. Bikin Project baru: sidebar kiri → **New project**.
2. Di dalam project, buka menu **•••** di kanan atas → **Project settings**, lalu isi **Instructions** dengan aturan pilihan.
3. Upload `indonesian/SKILL.md` atau `english/SKILL.md`, serta file referensi yang diperlukan, sebagai project sources.

Batas file per project: 5 untuk Free; 25 untuk Go dan Plus; 40 untuk Edu, Pro, Business, dan Enterprise. Project instructions hanya berlaku di dalam project dan mengalahkan custom instructions global. [Panduan Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt).

### Custom GPTs (sudah dihentikan)

OpenAI menetapkan 11 Desember 2026 sebagai tanggal penghentian standar Custom GPTs, dan akun pribadi tidak bisa lagi membuatnya. Sebagian workspace Enterprise dan FedRAMP mendapat waktu sampai 28 Februari 2027. Pakai Project seperti di atas, atau skill bila workspace Anda menyediakannya. [FAQ penghentian dan migrasi](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq).

---

## Gemini (Google)

### Skills di aplikasi Gemini (pengganti Gems)

Google mengumumkan skills untuk aplikasi Gemini pada 30 September 2026 sebagai pengganti Gems. Skills bisa dipakai tanpa langganan Google AI, untuk pengguna 18 tahun ke atas. Unggahan skill didokumentasikan untuk aplikasi web dan Mac, dengan batas total 100 MB. Untuk akun Workspace, Google menyebut skills awalnya hanya tersedia dalam bahasa Inggris, jadi versi Indonesia mungkin belum didukung di sana.

1. Unduh paket dari [rilis v4.3](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3), lalu ekstrak (file `.skill` adalah ZIP). Folder hasilnya, misalnya `anti-slop-writing-id`, memuat `SKILL.md` di folder utamanya.
2. Buka [gemini.google.com](https://gemini.google.com) → **Customize** (atau **More → Customize**) → **Skills**.
3. Klik **Create → Upload**, lalu pilih folder tersebut. Bisa juga memilih `SKILL.md` saja, tetapi file referensinya perlu Anda tambahkan sendiri.
4. Periksa isinya, lalu klik **Create**. Panggil dengan `/` (atau `@` di sebagian akun) di chat, atau biarkan Gemini memakainya saat relevan.

Untuk memperbarui, ganti file satu per satu di editor skill (**Add files** atau **Replace file**) atau unggah ulang seluruh skill. Sumber: [Create & manage skills for Gemini Apps](https://support.google.com/gemini/answer/17094296).

**Gems:** di akun pribadi pengguna 18 tahun ke atas, Gems menjadi hanya-baca sejak 17 November 2026 dan dijadwalkan dihapus pada 17 Desember, jadi pakai skills. Di akun kantor atau sekolah, Gems pindah ke Settings dan tetap bisa dipakai setidaknya sampai 1 Maret 2027 (bisnis dan enterprise) atau 1 Juni 2027 (pendidikan). Di akun seperti itu, tempel isi `indonesian/GEMINI.md` atau `english/GEMINI.md` ke **Instructions**; jika Full tidak muat, pakai Lite. [Panduan transisi](https://support.google.com/gemini/answer/18560919).

### Gemini API (developers)

Kalau lo pakai Gemini via API:

```python
from google import genai

with open("english/system-prompt.md", encoding="utf-8") as f:
    sp = f.read()

client = genai.Client()
interaction = client.interactions.create(
    model="gemini-helium",
    system_instruction=sp,
    input="Tulis artikel tentang kopi specialty di Bandung, 600 kata.",
)
print(interaction.output_text)
```

Contoh ini memakai Interactions API dari paket `google-genai` versi terbaru. Kode lama yang memakai `client.models.generate_content` masih didukung. Model lain, termasuk `gemini-4-neon` dan `gemini-4-carbon`, ada di [katalog model Gemini API](https://aistudio.google.com/docs/models). `gemini-4-argon` dihentikan pada 15 Desember 2026.

Untuk Bahasa Indonesia, pakai `indonesian/system-prompt.md`.

### Gemini di Google Workspace

Skills mulai diluncurkan bertahap di Workspace Studio, Gmail, Docs, Slides, Drive, dan Chat pada 9 November 2026 (Rapid Release) dan 30 November 2026 (Scheduled Release) untuk edisi yang memenuhi syarat. Fitur ini belum ada di Sheets dan Meet, dan **saat ini hanya mendukung prompt dan instruksi berbahasa Inggris**, jadi pakai versi English.

1. Buka Workspace Studio → **Skills → Create**, lalu tempel isi `english/SKILL-lite.md`.
2. Aktifkan skill, lalu panggil dengan `@` di aplikasi Workspace.

File lokal tidak bisa dilampirkan; taruh referensi di Drive dan tautkan. Skill Workspace tidak tersinkron dengan skill di aplikasi Gemini. Untuk teks Bahasa Indonesia, tempel aturan pilihan di awal prompt. Sumber: [Workspace Updates](https://workspaceupdates.googleblog.com/2026/11/skills-in-workspace.html).

---

## GitHub Copilot / Microsoft 365

### Copilot Chat (VS Code, Visual Studio)

GitHub Copilot Chat baca `.github/copilot-instructions.md` dari root repo:

```bash
git clone https://gitlab.com/adenaufal/anti-slop-writing.git /tmp/anti-slop-writing
mkdir -p .github
cp /tmp/anti-slop-writing/indonesian/AGENTS.md .github/copilot-instructions.md
```

Atau untuk English: ganti `indonesian/` dengan `english/`.

Copilot Chat di repo itu otomatis pakai instructions-nya. Copilot juga membaca `AGENTS.md` di root repo; pakai salah satu saja supaya aturannya tidak dobel.

### Copilot Custom Instructions (per-user)

Simpan teks Lite sebagai file instruksi pribadi:

```bash
[ -d /tmp/anti-slop-writing ] || git clone https://gitlab.com/adenaufal/anti-slop-writing.git /tmp/anti-slop-writing
mkdir -p ~/.copilot
cp -n /tmp/anti-slop-writing/indonesian/SKILL-lite.md ~/.copilot/copilot-instructions.md
```

Kalau file itu sudah ada, perintah di atas tidak menimpanya; gabungkan isinya secara manual. Hapus blok metadata `---` di bagian atas hasil salinan. Lewat VS Code: Command Palette → **Chat: Open Customizations** → **Instructions** → **+** di samping **User**. [Panduan VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions).

### Microsoft 365 Copilot

1. Buka [m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat) → **… (Settings and more) → Chat settings → Personalization**.
2. Di **Custom instructions**, pilih **Edit instructions**, tempel isi `SKILL-lite.md`, lalu pilih **Save instructions**.

Admin bisa mematikan fitur ini. Panduan Microsoft membahas Copilot Chat; belum terkonfirmasi apakah instruksinya ikut berlaku di Word dan Outlook. Kalau tidak tersedia, mulai prompt dengan "Pakai aturan anti-slop: [paste ringkas aturan utama]...". [Panduan Microsoft](https://support.microsoft.com/en-us/microsoft-365-copilot/customize-how-microsoft-365-copilot-responds-to-you).

### Microsoft 365 Copilot Agents (Copilot Studio)

1. Di Copilot Studio, buka **… → Open classic experience**, lalu bikin agent atau buka yang sudah ada.
2. Di **Overview → Instructions**, pilih **Edit**, tempel isi `SKILL-lite.md`, lalu simpan.
3. Pilih **Publish**.

Instruksi agent klasik dibatasi 8.000 karakter, jadi `system-prompt.md` tidak muat. [Panduan Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-first-bot).

---

## Generic/API (OpenAI, Anthropic, xAI, Local LLM)

### OpenAI API

```python
from openai import OpenAI

with open("english/system-prompt.md", encoding="utf-8") as f:
    sp = f.read()

client = OpenAI()
response = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[
        {"role": "system", "content": sp},
        {"role": "user", "content": "Tulis artikel 500 kata tentang kopi Aceh Gayo."}
    ]
)
```

Model ID: [`gpt-6.2-sol` API docs](https://developers.openai.com/api/docs/models/gpt-6.2-sol). Untuk pekerjaan yang lebih kompleks, OpenAI menyarankan `gpt-6.3-astra`.

Untuk Indonesian: pakai `indonesian/system-prompt.md`.

### Anthropic API (Claude)

```python
import anthropic

with open("english/system-prompt.md", encoding="utf-8") as f:
    sp = f.read()

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    system=sp,
    messages=[{"role": "user", "content": "Tulis essay 800 kata..."}],
)
print("".join(block.text for block in response.content if block.type == "text"))
```

Model ID: [Claude Opus 5.6](https://www.anthropic.com/claude/opus). Untuk biaya lebih rendah, pakai `claude-sonnet-5-6` atau `claude-haiku-5-5`. Thinking selalu aktif di Opus 5.6 dan Sonnet 5.6 dan ikut dihitung dalam `max_tokens`, jadi sisakan ruang di luar panjang teks yang diminta. Angka 16000 di atas hanya contoh.

### SpaceXSI (xAI) API (Grok)

Pakai model API `grok-4.7` dengan klien OpenAI-compatible. Simpan API key di environment variable `XAI_API_KEY`; jangan tempel key langsung di kode.

```python
import os
from openai import OpenAI

with open("indonesian/system-prompt.md", encoding="utf-8") as f:
    sp = f.read()

client = OpenAI(base_url="https://api.grok.com/v1", api_key=os.environ["XAI_API_KEY"])
response = client.responses.create(
    model="grok-4.7",
    input=[
        {"role": "system", "content": sp},
        {"role": "user", "content": "Tulis artikel 500 kata tentang kopi Aceh Gayo."},
    ],
)
print(response.output_text)
```

Dokumentasinya kini menyarankan Responses API dan host `api.grok.com`. Kode lama dengan Chat Completions atau `api.x.ai` masih berfungsi, tetapi Chat Completions sudah ditandai deprecated. Model ID dan contoh klien: [Grok 4.7 API docs](https://docs.grok.com/developers/grok-4-7).

### Grok (chat konsumen)

Di awal chat, tempel isi `indonesian/SKILL-lite.md` sebagai instruksi menulis. Jika akun atau aplikasi Anda menyediakan kolom instruksi khusus, Anda juga bisa menaruh aturan pilihan di sana. Nama menu dan ketersediaannya dapat berbeda; bila teks terlalu panjang, pilih aturan yang paling penting.

### Ollama (local LLM)

```bash
# Clone repo
git clone https://gitlab.com/adenaufal/anti-slop-writing.git /tmp/anti-slop-writing

# Bikin Modelfile
cat > Modelfile <<EOF
FROM llama3.2
PARAMETER num_ctx 16384
SYSTEM """
$(cat /tmp/anti-slop-writing/english/system-prompt.md)
"""
EOF

# Bikin model custom
ollama create anti-slop -f Modelfile

# Jalanin
ollama run anti-slop
```

Konteks bawaan Ollama hanya 4k token di mesin dengan VRAM di bawah 24 GiB, terlalu kecil untuk Full. Untuk versi Indonesia, naikkan `num_ctx` ke 32768, atau pakai teks Lite jika memori terbatas.

### LM Studio

1. Download model via LM Studio
2. Di chat window → **System Prompt** icon (kiri atas)
3. Paste isi `english/system-prompt.md` atau `indonesian/system-prompt.md`
4. Save

### Kobold.cpp / Text Generation WebUI

Biasanya ada field **System Prompt** atau **Character Card**. Paste isi `system-prompt.md` di situ.

### Open WebUI

1. Settings → **Default Models** → **System Prompt**
2. Paste isi skill
3. Save

---

## Claude (recap)

### Claude.ai Web

1. Unduh paket Full atau Lite untuk bahasa yang dipilih dari [Release v4.3](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3).
2. Di Claude.ai, buka **Plugins** di sidebar ([claude.ai/plugins](https://claude.ai/plugins)) → **Add → Upload plugin**, lalu unggah paket dan aktifkan. Jika sidebar masih menampilkan **Customize**, buka **Customize → Skills → + → + Create skill → Upload a skill**. Panduan Claude meminta file ZIP, jadi ganti ekstensi `.skill` menjadi `.zip` bila ditolak, tanpa membongkar isinya.
3. Ikuti [panduan resmi Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) untuk mengaktifkan code execution, yang diperlukan skill. Setelah skill aktif, minta Claude menulis atau menyunting teks.

### Claude Code

```bash
git clone https://gitlab.com/adenaufal/anti-slop-writing.git anti-slop-writing
mkdir -p ~/.claude/skills/anti-slop-writing-id
cp -R anti-slop-writing/indonesian/. ~/.claude/skills/anti-slop-writing-id/
```

Contoh Bash untuk macOS/Linux/Git Bash. Salin seluruh folder bahasa beserta `references/`; jangan menempatkan root repo sebagai satu skill karena `SKILL.md` ada di subfolder bahasa. Untuk English, gunakan folder `english/` dan tujuan `anti-slop-writing`. Skill yang aktif di Claude.ai juga dimuat di Claude Code v2.1.273 ke atas bila login dengan akun yang sama; pilih salah satu cara supaya tidak dobel.

### Claude Projects

1. Bikin Project baru
2. **Set project instructions** → paste `english/system-prompt.md` atau `indonesian/system-prompt.md`
3. Upload file referensi via **Project Knowledge**

---

## Troubleshooting

### "System prompt too long"
Ganti dari `SKILL.md` ke `SKILL-lite.md`. Kalau masih kepanjangan, potong bagian yang nggak perlu (misal bagian checklist bisa dipotong, tier tone bisa dipilih satu aja).

### Output masih kedengaran AI
1. Cek platform lo support system prompt dengan benar. Beberapa tool chat web nggak support.
2. Kalau Custom Instructions kepotong, mungkin cuma sebagian yang kepake.
3. Uji dengan suntingan yang harus mempertahankan makna, misalnya: "Tulis ulang pengumuman ini menjadi tepat tiga butir: hanya uji coba yang ditunda; peluncuran belum dibatalkan; tanggal baru belum ditentukan." Periksa format dan kata pembatasnya. Satu instruksi yang gagal belum tentu berarti skill tidak aktif, dan tanda baca saja bukan cara menguji aktivasi.

### Output di Indonesian masih pakai "Anda" di konteks santai
Tambahkan di prompt lo: "Pakai tier [semi-formal/informal], jangan pakai 'Anda'."

---

<a name="english"></a>

# English

**English** | [Bahasa Indonesia](#installation-guide--panduan-instalasi)

This repo contains the anti-slop-writing skill that works across many AI platforms, not just Claude. This page covers installation per platform.

## Choose the Right Version

This repo has two versions:

| Version | Size | Best For |
|---|---|---|
| **Full** (`SKILL.md` / `system-prompt.md`) | about 30 KB (English) / 46 KB (Indonesian), excluding references | Projects, skills, agents, APIs, or platforms that accept reference files |
| **Lite** (`SKILL-lite.md`) | about 4.7 KB (English) / 4.8 KB (Indonesian) | Chats or instruction fields with tighter limits; check the character limit |

Lite still exceeds 1,500 characters, so it may not fit ChatGPT Free/Go instruction fields. Select and paste only rules that fit the platform's displayed limit, or upload Full as a reference file where supported. No version is guaranteed to fit every instruction field.

Language: pick `english/` or `indonesian/` folder.

For model coverage, release sources, and measured tell studies (v4.3), see [English](english/references/model-coverage.md) | [Bahasa Indonesia](indonesian/references/model-coverage.md).

Language guidance: [English](english/references/language-editing.md) | [Bahasa Indonesia](indonesian/references/language-editing.md). When you copy a Full adapter (`AGENTS.md`, `GEMINI.md`, or `system-prompt.md`), also provide the `references/` folder for the same language at the relative path it expects, or upload the references as project sources. For text-only fields, Lite contains the core checks; the references add examples where the platform supports files.

To build the four packages from this checkout, run `python scripts/build_skills.py`; use `python scripts/build_skills.py --check` to verify packages without rewriting them. The script uses only the Python standard library and does not call any model API.

---

## ChatGPT

### Skills in ChatGPT (Business, Enterprise, Healthcare, Edu)

Skills are available to eligible ChatGPT Business, Enterprise, Healthcare, and Edu users, subject to workspace settings.

1. Download a package from the [v4.3 release](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3) and extract it (a `.skill` file is a ZIP). You get a skill folder with `SKILL.md` and `references/`.
2. Open **Plugins** in the sidebar → **Skills** tab → **Add → Upload from your computer** and upload the skill folder or package; accepted formats may vary. If the uploader asks for `.zip`, rename `.skill` to `.zip` without repacking.
3. ChatGPT scans an uploaded skill before it becomes available. Workspace admins can restrict skill uploads.

Source: [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

### Custom Instructions (all plans)

1. On web or desktop, open **Settings → Personalization**. Under **Custom instructions**, select **ChatGPT**. On mobile, open **Settings → Customize ChatGPT**.
2. Paste selected rules into **ChatGPT instructions**. Current official limits: up to 1,500 characters for Free and Go; up to 5,000 for Plus, Pro, Enterprise, Business, and Education. The English Lite text is about 4,400 characters and the Indonesian Lite text about 4,600; both exceed 1,500 characters. Select a few core rules that fit your account's limit.
3. Click **Save**.
4. Start a new chat to be sure the instructions apply. OpenAI's help page gives conflicting statements about whether existing chats change.

Source for current limits and steps: [ChatGPT Custom Instructions](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions).

### ChatGPT Projects (all plans)

1. Create a new Project: sidebar, **New project**.
2. In the project, open the **•••** menu at the upper right → **Project settings**, and add selected rules to **Instructions**.
3. Upload `english/SKILL.md` and needed reference files as project sources.

File limits per project: 5 on Free; 25 on Go and Plus; 40 on Edu, Pro, Business, and Enterprise. Project instructions apply only inside the project and override your global custom instructions. [Projects guide](https://help.openai.com/en/articles/10169521-projects-in-chatgpt).

### Custom GPTs (retired)

OpenAI set December 11, 2026 as the standard retirement date for custom GPTs, and personal accounts can no longer create them. Some Enterprise and FedRAMP workspaces have until February 28, 2027. Use a Project as described above, or a skill if your workspace offers them. [Retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq).

---

## Gemini (Google)

### Skills in the Gemini app (replacing Gems)

Google announced skills for the Gemini app on September 30, 2026 as the replacement for Gems. Skills work without a Google AI subscription, for users 18 or over. Skill upload is documented for the web and Mac apps, with a 100 MB total limit. For Workspace accounts, Google says skills are initially available in English only, so the Indonesian version may not be supported there yet.

1. Download a package from the [v4.3 release](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3) and extract it (a `.skill` file is a ZIP). The extracted folder, such as `anti-slop-writing`, has `SKILL.md` in its main folder.
2. Open [gemini.google.com](https://gemini.google.com) → **Customize** (or **More → Customize**) → **Skills**.
3. Click **Create → Upload** and select that folder. You can select `SKILL.md` alone, but then you need to add the reference files yourself.
4. Review the skill and click **Create**. Call it with `/` (or `@` in some accounts) in a chat, or let Gemini use it when relevant.

To update it, change single files in the skill editor (**Add files** or **Replace file**) or upload the whole skill again. Source: [Create & manage skills for Gemini Apps](https://support.google.com/gemini/answer/17094296).

**Gems:** on personal accounts for users 18 or over, Gems became read-only on November 17, 2026 and were scheduled for removal on December 17, so use skills. On work and school accounts, Gems moved to Settings and stay usable until at least March 1, 2027 (business and enterprise) or June 1, 2027 (education). There, paste `english/GEMINI.md` into **Instructions**; if the full skill does not fit, use Lite. [Transition guide](https://support.google.com/gemini/answer/18560919).

### Gemini API (developers)

```python
from google import genai

with open("english/system-prompt.md", encoding="utf-8") as f:
    sp = f.read()

client = genai.Client()
interaction = client.interactions.create(
    model="gemini-helium",
    system_instruction=sp,
    input="Write a 600-word essay on specialty coffee.",
)
print(interaction.output_text)
```

This example uses the Interactions API from a current `google-genai` package. Existing code that uses `client.models.generate_content` is still supported. Other models, including `gemini-4-neon` and `gemini-4-carbon`, are in the [Gemini API model catalog](https://aistudio.google.com/docs/models). `gemini-4-argon` was shut down on December 15, 2026.

### Gemini in Workspace (Docs, Gmail, etc)

Skills began rolling out in Workspace Studio, Gmail, Docs, Slides, Drive, and Chat on November 9, 2026 (Rapid Release) and November 30, 2026 (Scheduled Release) for eligible editions. They are not in Sheets or Meet yet, and they currently support English prompts and instructions only.

1. Open Workspace Studio → **Skills → Create** and paste `english/SKILL-lite.md`.
2. Turn the skill on, then call it with `@` in a Workspace app.

You cannot attach local files; put references in Drive and link them. Workspace skills do not sync with Gemini app skills. If skills are not available to you, paste selected rules at the start of each prompt. Source: [Workspace Updates](https://workspaceupdates.googleblog.com/2026/11/skills-in-workspace.html).

---

## GitHub Copilot / Microsoft 365

### Copilot Chat (VS Code, Visual Studio)

GitHub Copilot Chat reads `.github/copilot-instructions.md`:

```bash
git clone https://gitlab.com/adenaufal/anti-slop-writing.git /tmp/anti-slop-writing
mkdir -p .github
cp /tmp/anti-slop-writing/english/AGENTS.md .github/copilot-instructions.md
```

Copilot Chat in that repo will automatically use these instructions. Copilot also reads a root `AGENTS.md`; keep only one copy so the rules are not duplicated.

### Copilot Custom Instructions (per-user)

Save the Lite text as your personal instructions file:

```bash
[ -d /tmp/anti-slop-writing ] || git clone https://gitlab.com/adenaufal/anti-slop-writing.git /tmp/anti-slop-writing
mkdir -p ~/.copilot
cp -n /tmp/anti-slop-writing/english/SKILL-lite.md ~/.copilot/copilot-instructions.md
```

If that file already exists, the command leaves it unchanged; merge the text by hand. Remove the `---` metadata block at the top of the copy. In VS Code: Command Palette → **Chat: Open Customizations** → **Instructions** → **+** next to **User**. [VS Code guide](https://code.visualstudio.com/docs/agent-customization/custom-instructions).

### Microsoft 365 Copilot

1. Open [m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat) → **… (Settings and more) → Chat settings → Personalization**.
2. Under **Custom instructions**, select **Edit instructions**, paste the `SKILL-lite.md` contents, and select **Save instructions**.

An admin can turn this off. Microsoft's guide covers Copilot Chat; whether the instructions also apply in Word and Outlook is unconfirmed. If the option is missing, start prompts with "Use anti-slop rules: [paste key rules summary]...". [Microsoft guide](https://support.microsoft.com/en-us/microsoft-365-copilot/customize-how-microsoft-365-copilot-responds-to-you).

### Microsoft 365 Copilot Agents (Copilot Studio)

1. In Copilot Studio, open **… → Open classic experience**, then create an agent or open an existing one.
2. In **Overview → Instructions**, select **Edit**, paste the `SKILL-lite.md` contents, and save.
3. Select **Publish**.

Classic agents limit instructions to 8,000 characters, so `system-prompt.md` does not fit. [Copilot Studio guide](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-first-bot).

---

## Generic/API (OpenAI, Anthropic, xAI, Local LLM)

### OpenAI API

```python
from openai import OpenAI

with open("english/system-prompt.md", encoding="utf-8") as f:
    sp = f.read()

client = OpenAI()
response = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[
        {"role": "system", "content": sp},
        {"role": "user", "content": "Write a 500-word article on specialty coffee."}
    ]
)
```

Model ID: [`gpt-6.2-sol` API docs](https://developers.openai.com/api/docs/models/gpt-6.2-sol). For more complex work, OpenAI suggests `gpt-6.3-astra`.

### Anthropic API (Claude)

```python
import anthropic

with open("english/system-prompt.md", encoding="utf-8") as f:
    sp = f.read()

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    system=sp,
    messages=[{"role": "user", "content": "Write an 800-word essay..."}],
)
print("".join(block.text for block in response.content if block.type == "text"))
```

Model ID: [Claude Opus 5.6](https://www.anthropic.com/claude/opus). For lower cost, use `claude-sonnet-5-6` or `claude-haiku-5-5`. Thinking is always on in Opus 5.6 and Sonnet 5.6 and counts toward `max_tokens`, so leave room beyond the requested text length. The 16000 above is only an example.

### SpaceXSI (xAI) API (Grok)

Use the `grok-4.7` model through the OpenAI-compatible client. Store your API key in the `XAI_API_KEY` environment variable; do not paste the key into code.

```python
import os
from openai import OpenAI

with open("english/system-prompt.md", encoding="utf-8") as f:
    sp = f.read()

client = OpenAI(base_url="https://api.grok.com/v1", api_key=os.environ["XAI_API_KEY"])
response = client.responses.create(
    model="grok-4.7",
    input=[
        {"role": "system", "content": sp},
        {"role": "user", "content": "Write a 500-word article on specialty coffee."},
    ],
)
print(response.output_text)
```

The documentation now recommends the Responses API and the `api.grok.com` host. Existing code with Chat Completions or `api.x.ai` still works, but Chat Completions is marked deprecated. For the model ID and client example, see [Grok 4.7 API docs](https://docs.grok.com/developers/grok-4-7).

### Grok (consumer chat)

At the start of a chat, paste `english/SKILL-lite.md` as your writing instruction. If your account or app provides a custom-instructions field, you can put selected rules there too. Menu names and availability may vary; if the text is too long, select the rules that matter most.

### Ollama (local LLM)

```bash
git clone https://gitlab.com/adenaufal/anti-slop-writing.git /tmp/anti-slop-writing

cat > Modelfile <<EOF
FROM llama3.2
PARAMETER num_ctx 16384
SYSTEM """
$(cat /tmp/anti-slop-writing/english/system-prompt.md)
"""
EOF

ollama create anti-slop -f Modelfile
ollama run anti-slop
```

Ollama defaults to a 4k context on machines with less than 24 GiB of VRAM, which is too small for the Full prompt. For the Indonesian version, raise `num_ctx` to 32768, or use the Lite text if memory is limited.

### LM Studio

1. Download model via LM Studio
2. In chat, click **System Prompt** icon (top-left)
3. Paste `english/system-prompt.md`
4. Save

### Kobold.cpp / Text Generation WebUI

Look for **System Prompt** or **Character Card** field. Paste `system-prompt.md` there.

### Open WebUI

1. Settings, **Default Models**, **System Prompt**
2. Paste the skill
3. Save

---

## Claude (recap)

### Claude.ai Web

1. Download the Full or Lite package for your language from [Release v4.3](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3).
2. In Claude.ai, open **Plugins** in the sidebar ([claude.ai/plugins](https://claude.ai/plugins)) → **Add → Upload plugin**, upload the package, and enable it. If your sidebar still shows **Customize**, use **Customize → Skills → + → + Create skill → Upload a skill**. Claude's guide asks for a ZIP, so if `.skill` is rejected, rename the extension to `.zip` without unpacking it.
3. Follow [Claude's official guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) to enable code execution, which skills require. Once the skill is enabled, ask Claude to write or edit your text.

### Claude Code

```bash
git clone https://gitlab.com/adenaufal/anti-slop-writing.git anti-slop-writing
mkdir -p ~/.claude/skills/anti-slop-writing
cp -R anti-slop-writing/english/. ~/.claude/skills/anti-slop-writing/
```

Bash example for macOS/Linux/Git Bash. Copy the entire language folder, including `references/`; the repository root itself is not one skill because its `SKILL.md` files live in language subfolders. For Indonesian, use `indonesian/` and the destination `anti-slop-writing-id`. Skills enabled in Claude.ai also load in Claude Code v2.1.273 or later when you sign in with the same account, so use one method to avoid duplicates.

### Claude Projects

1. Create a new Project
2. **Set project instructions**, paste `english/system-prompt.md`
3. Upload reference files via **Project Knowledge**

---

## Troubleshooting

### "System prompt too long"
Switch from `SKILL.md` to `SKILL-lite.md`. If still too long, trim sections (the checklist can be removed; pick only one tier for Indonesian).

### Output still reads as AI
1. Check that your platform actually supports system prompts. Some web chat tools don't.
2. If Custom Instructions got truncated, only part of the rules may be active.
3. Test a concrete edit that preserves meaning, such as: "Rewrite this notice as exactly three bullets: only the trial is delayed; the launch has not been cancelled; no new date has been set." Check the format and qualifiers. A single failed instruction does not prove the skill is inactive, and punctuation alone is not an activation test.

### Output still uses "Anda" in casual Indonesian contexts
Add to your prompt: "Use [semi-formal/informal] tier. No 'Anda'."
