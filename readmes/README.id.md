# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · **Bahasa Indonesia**

Skill tidak resmi untuk Claude Code dan OpenAI Codex untuk mengkloning suara secara lokal dalam bahasa Mandarin atau Inggris dengan GLM-TTS dari Z.ai dan [audio.cpp](https://github.com/0xShug0/audio.cpp).

## Artikel terkait

- Uji model: [GLM-TTS untuk kloning suara dalam dua bahasa](https://terryl.in/id/blog/glm-tts-voice-cloning)
- Perbandingan suara bawaan TTS: [Menguji suara bawaan pada 12 model TTS sumber terbuka](https://terryl.in/id/blog/open-source-tts-builtin-voices)
- Perbandingan kloning suara: [Kloning suara AI: hasil uji 11 model TTS sumber terbuka](https://terryl.in/id/blog/open-source-tts-voice-cloning)

## Repo terkait

| Repo | Model | Artikel uji |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [Kloning Suara AI Gratis dengan VoxCPM2 untuk Bahasa Jaksel](https://terryl.in/id/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [Dubbing AI gratis bahasa Inggris: Kokoro TTS untuk karakter game](https://terryl.in/id/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS untuk kloning suara dan desain suara](https://terryl.in/id/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Uji Fish Audio Drama 3: Kloning Suara Campur Inggris di Laptop](https://terryl.in/id/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: kloning suara AI gratis, berjalan di CPU](https://terryl.in/id/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS: kloning suara, GPU Intel ~8 detik per kalimat](https://terryl.in/id/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS: Kloning Suara AI Gratis, Cukup CPU Laptop](https://terryl.in/id/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS untuk kloning suara dalam dua bahasa](https://terryl.in/id/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [Kloning suara IndexTTS-2.5, gratis untuk keperluan komersial](https://terryl.in/id/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [Kloning suara OmniVoice 646 bahasa: TTS non-komersial](https://terryl.in/id/blog/omnivoice-voice-cloning) |

## Fitur

- Mengkloning suara dari rekaman singkat dan transkripnya yang persis.
- Membuat beberapa take dan membaca skrip dari JSON secara offline.
- Menyimpan audio mentah dan hasil olahan, pratinjau `index.html`, serta manifest berisi teks dan seed.
- Memeriksa kata-kata dengan transkripsi Whisper opsional.

## Instalasi

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

Atau cukup beri tahu agen Anda:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

Untuk satu proyek saja, clone ke `.claude/skills/glm-tts` (Claude Code) atau `.agents/skills/glm-tts` (Codex) di dalam proyek. Mulai ulang agen jika skill tidak muncul.

## Cara pakai

Jalankan `doctor` dulu. Jika perlu setup, tinjau rencananya sebelum menyetujui instalasi. Untuk kloning, siapkan rekaman yang boleh Anda gunakan beserta transkripnya yang persis.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (ketik `$` alih-alih `/`, atau pilih skill lewat `/skills`):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### Atau cukup katakan

```
Kloning suaraku dari me.wav dengan GLM-TTS (isinya "Halo, ini tes") dan ucapkan "Terima kasih sudah bermain!"
Gunakan GLM-TTS untuk membaca setiap baris di dialogue.json dengan suaraku dan periksa setiap kata
Buatkan 3 versi kalimat ini dengan GLM-TTS, dalam ogg untuk Godot
```

| Subperintah | Fungsi |
|---|---|
| `doctor` | Memeriksa sistem, alat, GPU, dan runtime terpasang. |
| `setup` | Menampilkan pratinjau instalasi, lalu memasang setelah disetujui. |
| `clone` | Membacakan teks dengan suara referensi. |
| `codex-rule` | Mencetak aturan agar skrip bisa mengakses GPU di luar sandbox Codex. |

Secara default hasil disimpan di `./glm-tts-output/<time>-<name>/` dalam proyek Anda.

## Perangkat keras

Linux x86-64, termasuk Windows lewat WSL2. Gunakan Vulkan di GPU Intel atau AMD, CUDA di NVIDIA, atau CPU. Di macOS (Apple Silicon atau Intel), gunakan Metal. Lihat [kebutuhan, setup WSL2, dan kecepatan terukur](../references/hardware.md) serta [akses GPU di Codex](../references/troubleshooting.md#gpu_not_visible).

## Yang tidak bisa dilakukan

- Memakai suara bawaan atau suara desain, atau mengatur emosi terpisah dari referensi.
- Membaca bahasa selain Mandarin dan Inggris.
- Membaca kalimat campuran Mandarin-Inggris secara andal. Lihat [masalah pelafalan](../references/pitfalls.md#text-and-pronunciation) dan model terkait di bawah.

## Lisensi

- Skill: [MIT](../LICENSE).
- GLM-TTS: [kode Apache-2.0](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) dan [bobot MIT](https://huggingface.co/zai-org/GLM-TTS) boleh dipakai secara komersial. Lihat [detail lisensi](../references/license.md).

## Lainnya dari penulis

Alat AI untuk pengembangan game dalam 15 bahasa. <https://terryl.in/id/blog>
