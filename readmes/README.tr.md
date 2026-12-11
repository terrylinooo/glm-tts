# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · **Türkçe** · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

Z.ai'nin GLM-TTS modeli ve [audio.cpp](https://github.com/0xShug0/audio.cpp) ile Çince veya İngilizce bir sesi yerelde klonlayan resmî olmayan bir Claude Code ve OpenAI Codex skill'i.

## İlgili yazılar

- Model testi: [GLM-TTS ile ses klonlama: İngilizce test sonuçları](https://terryl.in/tr/blog/glm-tts-voice-cloning)
- TTS yerleşik ses karşılaştırması: [Ücretsiz metin seslendirme: 12 açık kaynak TTS’de yerleşik ses](https://terryl.in/tr/blog/open-source-tts-builtin-voices)
- Ses klonlama karşılaştırması: [11 açık kaynaklı modelle ses klonlama: Türkçe ve İngilizce testi](https://terryl.in/tr/blog/open-source-tts-voice-cloning)

## İlgili depolar

| Depo | Model | Test yazısı |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [Ses klonlama testinde VoxCPM2 plaza dilini okuyabiliyor mu?](https://terryl.in/tr/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [Ücretsiz yapay zeka seslendirme: Kokoro TTS ile oyun sesi](https://terryl.in/tr/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS ile ses klonlama ve tek cümleyle ses tasarımı](https://terryl.in/tr/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Fish Audio Drama 3 ile harici GPU olmadan ses klonlama](https://terryl.in/tr/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: ücretsiz yapay zekâ ile ses klonlama, CPU'da bile](https://terryl.in/tr/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS ses klonlama: Intel GPU ile cümle başına ~8 sn](https://terryl.in/tr/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS ile ücretsiz ses klonlama: dizüstü CPU yeterli](https://terryl.in/tr/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS ile ses klonlama: İngilizce test sonuçları](https://terryl.in/tr/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [IndexTTS-2.5 ile ses klonlama: ticari kullanım da ücretsiz](https://terryl.in/tr/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice ile 600 dilde ses klonlama: ticari olmayan TTS](https://terryl.in/tr/blog/omnivoice-voice-cloning) |

## Neler yapar

- Kısa bir kayıt ve birebir transkriptiyle bir sesi klonlar.
- Birden fazla çekim üretir ve JSON'daki betikleri çevrimdışı okur.
- Ham ve işlenmiş sesi, `index.html` önizlemesini ve metin ile seed'leri içeren bir manifest'i kaydeder.
- Kelimeleri isteğe bağlı Whisper transkripsiyonuyla kontrol eder.

## Kurulum

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

Ya da ajanınıza söyleyin:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

Tek bir proje için projenin içindeki `.claude/skills/glm-tts` (Claude Code) veya `.agents/skills/glm-tts` (Codex) klasörüne clone edin. Skill görünmezse ajanı yeniden başlatın.

## Kullanım

Önce `doctor` çalıştırın. Kurulum gerekiyorsa onaylamadan önce planı inceleyin. Klonlama için kullanma hakkına sahip olduğunuz bir kayıt ve birebir transkriptini verin.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (`/` yerine `$` yazın veya skill'i `/skills` ile seçin):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### Ya da sadece söyleyin

```
GLM-TTS ile me.wav'dan sesimi klonla (kayıtta "Merhaba, bu bir test" diyor) ve "Oynadığın için teşekkürler!" de
GLM-TTS ile dialogue.json'daki her repliği benim sesimle oku ve her kelimeyi kontrol et
GLM-TTS ile bu repliğin 3 versiyonunu ver, Godot için ogg olarak
```

| Alt komut | Ne yapar |
|---|---|
| `doctor` | Sistemi, araçları, GPU'yu ve kurulu çalışma ortamını kontrol eder. |
| `setup` | Kurulumu önizler, onaydan sonra kurar. |
| `clone` | Metni referans sesle okur. |
| `codex-rule` | Betiğin Codex sandbox'ı dışında GPU'ya erişmesini sağlayan bir kural yazdırır. |

Çıktı varsayılan olarak projenizdeki `./glm-tts-output/<time>-<name>/` klasörüne gider.

## Donanım

Linux x86-64, WSL2 ile Windows dahil. Intel ya da AMD GPU'larda Vulkan, NVIDIA'da CUDA veya CPU kullanın. macOS'ta (Apple Silicon veya Intel) Metal kullanın. [Gereksinimler, WSL2 kurulumu ve ölçülen hız](../references/hardware.md) ile [Codex'te GPU erişimi](../references/troubleshooting.md#gpu_not_visible) sayfalarına bakın.

## Neler yapamaz

- Hazır veya tasarlanmış bir ses kullanmak ya da duyguyu referanstan bağımsız ayarlamak.
- Çince ve İngilizce dışındaki dilleri okumak.
- Karışık Çince-İngilizce cümleleri güvenilir biçimde okumak. [Telaffuz tuzaklarına](../references/pitfalls.md#text-and-pronunciation) ve aşağıdaki ilgili modellere bakın.

## Lisans

- Skill: [MIT](../LICENSE).
- GLM-TTS: [Apache-2.0 kod](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) ve [MIT ağırlıklar](https://huggingface.co/zai-org/GLM-TTS) ticari kullanıma izin verir. [Lisans ayrıntılarına](../references/license.md) bakın.

## Yazarın diğer yazıları

Oyun geliştirme için yapay zekâ araçları, 15 dilde. <https://terryl.in/tr/blog>
