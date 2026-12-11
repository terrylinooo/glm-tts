# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · **Deutsch** · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

Ein inoffizieller Skill für Claude Code und OpenAI Codex, der eine Stimme lokal auf Chinesisch oder Englisch klont, mit GLM-TTS von Z.ai und [audio.cpp](https://github.com/0xShug0/audio.cpp).

## Verwandte Artikel

- Praxistest: [GLM-TTS kann per KI eine Stimme klonen](https://terryl.in/de/blog/glm-tts-voice-cloning)
- Vergleich der integrierten TTS-Stimmen: [Gratis-TTS im Test: integrierte Stimmen bei 12 Modellen](https://terryl.in/de/blog/open-source-tts-builtin-voices)
- Vergleich des Voice Cloning: [Stimme klonen mit KI: 11 Open-Source-Modelle im Test](https://terryl.in/de/blog/open-source-tts-voice-cloning)

## Verwandte Repos

| Repo | Modell | Testartikel |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [Stimme klonen mit VoxCPM2 im Denglisch-Praxistest](https://terryl.in/de/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [KI-Stimme kostenlos für Spiele: Kokoro TTS auf der CPU](https://terryl.in/de/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS kann eine Stimme klonen und neue Stimmen entwerfen](https://terryl.in/de/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Stimme klonen mit Fish Audio Drama 3 ohne dedizierte GPU](https://terryl.in/de/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: Stimme klonen mit KI, kostenlos und auf der CPU](https://terryl.in/de/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS: Stimme klonen, Intel-GPU ca. 8 s pro Satz](https://terryl.in/de/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS im Test: Stimme kostenlos klonen auf der CPU](https://terryl.in/de/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS kann per KI eine Stimme klonen](https://terryl.in/de/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [Stimme klonen mit IndexTTS-2.5: auch kommerziell kostenlos](https://terryl.in/de/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice im Test: Stimme klonen mit nichtkommerziellem TTS](https://terryl.in/de/blog/omnivoice-voice-cloning) |

## Funktionen

- Klont eine Stimme aus einer kurzen Aufnahme und ihrem exakten Transkript.
- Erzeugt mehrere Takes und liest Skripte aus JSON offline.
- Speichert Roh- und bearbeitetes Audio, eine `index.html`-Vorschau und ein Manifest mit Text und Seeds.
- Prüft die Wörter mit optionaler Whisper-Transkription.

## Installation

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

Oder sag es einfach deinem Agenten:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

Für ein einzelnes Projekt klonst du nach `.claude/skills/glm-tts` (Claude Code) oder `.agents/skills/glm-tts` (Codex) im Projekt. Starte den Agenten neu, wenn der Skill nicht erscheint.

## Verwendung

Führe zuerst `doctor` aus. Ist ein Setup nötig, prüfe den Plan, bevor du die Installation freigibst. Zum Klonen brauchst du eine Aufnahme, die du nutzen darfst, und ihr exaktes Transkript.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (tippe `$` statt `/` oder wähle den Skill mit `/skills`):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### Oder einfach sagen

```
Klone meine Stimme aus me.wav mit GLM-TTS (darin sage ich „Hallo, das ist ein Test“) und sag „Danke fürs Spielen!“
Lies mit GLM-TTS jede Zeile in dialogue.json mit meiner Stimme und prüfe jedes Wort
Gib mir 3 Versionen dieser Zeile mit GLM-TTS, als ogg für Godot
```

| Unterbefehl | Funktion |
|---|---|
| `doctor` | Prüft System, Tools, GPU und installierte Runtime. |
| `setup` | Zeigt die Installation vorab und installiert nach Freigabe. |
| `clone` | Liest Text mit der Referenzstimme. |
| `codex-rule` | Gibt eine Regel aus, mit der das Skript außerhalb der Codex-Sandbox auf die GPU zugreifen kann. |

Die Ausgabe landet standardmäßig in `./glm-tts-output/<time>-<name>/` in deinem Projekt.

## Hardware

Linux x86-64, auch Windows über WSL2. Nutze Vulkan auf Intel- oder AMD-GPUs, CUDA auf NVIDIA oder die CPU. Unter macOS (Apple Silicon oder Intel) nutze Metal. Siehe [Anforderungen, WSL2-Setup und gemessene Geschwindigkeit](../references/hardware.md) und [GPU-Zugriff in Codex](../references/troubleshooting.md#gpu_not_visible).

## Was es nicht kann

- Eine eingebaute oder designte Stimme nutzen oder die Emotion unabhängig von der Referenz einstellen.
- Andere Sprachen als Chinesisch und Englisch lesen.
- Gemischte chinesisch-englische Sätze zuverlässig lesen. Siehe [Aussprache-Stolperfallen](../references/pitfalls.md#text-and-pronunciation) und die verwandten Modelle unten.

## Lizenz

- Skill: [MIT](../LICENSE).
- GLM-TTS: [Apache-2.0-Code](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) und [MIT-Gewichte](https://huggingface.co/zai-org/GLM-TTS) erlauben kommerzielle Nutzung. Siehe [Lizenzdetails](../references/license.md).

## Mehr vom Autor

KI-Tools für die Spieleentwicklung in 15 Sprachen. <https://terryl.in/de/blog>
