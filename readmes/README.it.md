# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · **Italiano** · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

Uno skill non ufficiale per Claude Code e OpenAI Codex che clona una voce in locale, in cinese o in inglese, con GLM-TTS di Z.ai e [audio.cpp](https://github.com/0xShug0/audio.cpp).

## Articoli correlati

- Test del modello: [GLM-TTS per clonare la voce: la prova in inglese](https://terryl.in/it/blog/glm-tts-voice-cloning)
- Confronto delle voci integrate TTS: [Text to speech gratis: voci integrate di 12 modelli a confronto](https://terryl.in/it/blog/open-source-tts-builtin-voices)
- Confronto della clonazione vocale: [Voice cloning open source: 11 modelli TTS gratuiti a confronto](https://terryl.in/it/blog/open-source-tts-voice-cloning)

## Repo correlati

| Repo | Modello | Articolo di test |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [Clonare la voce con VoxCPM2 in un italiano pieno di anglicismi](https://terryl.in/it/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [Text to speech italiano gratis: Kokoro TTS per i giochi](https://terryl.in/it/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS per clonare la voce: la prova in inglese](https://terryl.in/it/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Fish Audio Drama 3 alla prova: clonare la voce su GPU integrata](https://terryl.in/it/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: clonare gratis la voce con l'AI, anche su CPU](https://terryl.in/it/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS: clonare la voce, GPU Intel ~8 s a frase](https://terryl.in/it/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS: clonare la voce gratis con l'AI anche su CPU](https://terryl.in/it/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS per clonare la voce: la prova in inglese](https://terryl.in/it/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [Clonare la voce con IndexTTS 2.5: gratis per uso commerciale](https://terryl.in/it/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [Clonare voce con OmniVoice: 646 lingue, TTS non commerciale](https://terryl.in/it/blog/omnivoice-voice-cloning) |

## Cosa fa

- Clona una voce da una breve registrazione e dalla sua trascrizione esatta.
- Genera più take e legge script da JSON offline.
- Salva l'audio grezzo ed elaborato, un'anteprima `index.html` e un manifest con testo e seed.
- Controlla le parole con una trascrizione Whisper opzionale.

## Installazione

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

Oppure dillo al tuo agente:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

Per un solo progetto, clona in `.claude/skills/glm-tts` (Claude Code) o `.agents/skills/glm-tts` (Codex) dentro il progetto. Riavvia l'agente se lo skill non compare.

## Uso

Esegui prima `doctor`. Se serve il setup, rivedi il piano prima di approvare l'installazione. Per clonare, fornisci una registrazione che hai il diritto di usare e la sua trascrizione esatta.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (digita `$` al posto di `/`, oppure scegli lo skill con `/skills`):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### Oppure chiedilo a parole

```
Clona la mia voce da me.wav con GLM-TTS (dice «Ciao, questa è una prova») e di' «Grazie per aver giocato!»
Usa GLM-TTS per leggere ogni battuta di dialogue.json con la mia voce e controlla ogni parola
Dammi 3 versioni di questa battuta con GLM-TTS, in ogg per Godot
```

| Sottocomando | Cosa fa |
|---|---|
| `doctor` | Controlla sistema, strumenti, GPU e runtime installato. |
| `setup` | Mostra l'installazione prevista, poi installa dopo l'approvazione. |
| `clone` | Legge il testo con la voce di riferimento. |
| `codex-rule` | Stampa una regola che permette allo script di accedere alla GPU fuori dalla sandbox di Codex. |

Per default l'output va in `./glm-tts-output/<time>-<name>/` nel tuo progetto.

## Hardware

Linux x86-64, compreso Windows tramite WSL2. Usa Vulkan su GPU Intel o AMD, CUDA su NVIDIA, oppure la CPU. Su macOS (Apple Silicon o Intel) usa Metal. Vedi [requisiti, setup di WSL2 e velocità misurata](../references/hardware.md) e [accesso alla GPU in Codex](../references/troubleshooting.md#gpu_not_visible).

## Cosa non può fare

- Usare una voce integrata o progettata, o impostare l'emozione indipendentemente dal riferimento.
- Leggere lingue diverse da cinese e inglese.
- Leggere in modo affidabile frasi miste cinese-inglese. Vedi le [insidie di pronuncia](../references/pitfalls.md#text-and-pronunciation) e i modelli correlati qui sotto.

## Licenza

- Skill: [MIT](../LICENSE).
- GLM-TTS: il [codice Apache-2.0](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) e i [pesi MIT](https://huggingface.co/zai-org/GLM-TTS) consentono l'uso commerciale. Vedi i [dettagli sulla licenza](../references/license.md).

## Altro dall'autore

Strumenti di IA per lo sviluppo di videogiochi in 15 lingue. <https://terryl.in/it/blog>
