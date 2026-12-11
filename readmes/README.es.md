# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Español** · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

Un skill no oficial para Claude Code y OpenAI Codex que clona una voz en local, en chino o inglés, con GLM-TTS de Z.ai y [audio.cpp](https://github.com/0xShug0/audio.cpp).

## Artículos relacionados

- Prueba del modelo: [GLM-TTS permite clonar voz con IA en dos idiomas](https://terryl.in/es/blog/glm-tts-voice-cloning)
- Comparativa de voces integradas TTS: [Voces integradas a prueba: 12 modelos de texto a voz gratis](https://terryl.in/es/blog/open-source-tts-builtin-voices)
- Comparativa de clonación de voz: [Clonar voz con IA: puse a prueba 11 modelos de código abierto](https://terryl.in/es/blog/open-source-tts-voice-cloning)

## Repos relacionados

| Repo | Modelo | Artículo de prueba |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [Clonar voz gratis con VoxCPM2: lo probé en Spanglish](https://terryl.in/es/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [Generador de voz con IA gratis: Kokoro TTS para juegos](https://terryl.in/es/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS: clonar voz con IA en español](https://terryl.in/es/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Probé Fish Audio Drama 3: clonar la voz sin GPU dedicada](https://terryl.in/es/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: clonar la voz con IA gratis, incluso en CPU](https://terryl.in/es/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS: clonar voz, ~8 s por frase en GPU Intel](https://terryl.in/es/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS a prueba: clonar voz gratis en un portátil](https://terryl.in/es/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS permite clonar voz con IA en dos idiomas](https://terryl.in/es/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [Clonar voces con IA: IndexTTS 2.5, gratis para uso comercial](https://terryl.in/es/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [Clonar voz con OmniVoice: 646 idiomas, TTS no comercial](https://terryl.in/es/blog/omnivoice-voice-cloning) |

## Qué hace

- Clona una voz a partir de una grabación corta y su transcripción exacta.
- Genera varias tomas y lee guiones desde JSON sin conexión.
- Guarda el audio sin procesar y procesado, una vista previa `index.html` y un manifest con el texto y las seeds.
- Comprueba las palabras con una transcripción opcional de Whisper.

## Instalación

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

O simplemente díselo a tu agente:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

Para un solo proyecto, clona en `.claude/skills/glm-tts` (Claude Code) o `.agents/skills/glm-tts` (Codex) dentro del proyecto. Reinicia el agente si el skill no aparece.

## Uso

Ejecuta `doctor` primero. Si hace falta instalar, revisa el plan antes de aprobarlo. Para clonar, aporta una grabación que tengas derecho a usar y su transcripción exacta.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (escribe `$` en lugar de `/`, o elige el skill con `/skills`):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### O simplemente pídelo

```
Clona mi voz de me.wav con GLM-TTS (dice «Hola, esto es una prueba») y di «¡Gracias por jugar!»
Usa GLM-TTS para leer cada línea de dialogue.json con mi voz y comprueba cada palabra
Dame 3 versiones de esta frase con GLM-TTS, en ogg para Godot
```

| Subcomando | Qué hace |
|---|---|
| `doctor` | Revisa el sistema, las herramientas, la GPU y el runtime instalado. |
| `setup` | Muestra la instalación prevista e instala tras tu aprobación. |
| `clone` | Lee el texto con la voz de referencia. |
| `codex-rule` | Muestra una regla que permite al script acceder a la GPU fuera del sandbox de Codex. |

Por defecto, la salida va a `./glm-tts-output/<time>-<name>/` en tu proyecto.

## Hardware

Linux x86-64, incluido Windows con WSL2. Usa Vulkan en GPU Intel o AMD, CUDA en NVIDIA, o la CPU. En macOS (Apple Silicon o Intel), usa Metal. Consulta [requisitos, configuración de WSL2 y velocidad medida](../references/hardware.md) y [acceso a la GPU en Codex](../references/troubleshooting.md#gpu_not_visible).

## Qué no puede hacer

- Usar una voz integrada o diseñada, ni ajustar la emoción independientemente de la referencia.
- Leer idiomas distintos del chino y el inglés.
- Leer de forma fiable frases que mezclan chino e inglés. Consulta los [problemas de pronunciación](../references/pitfalls.md#text-and-pronunciation) y los modelos relacionados más abajo.

## Licencia

- Skill: [MIT](../LICENSE).
- GLM-TTS: el [código Apache-2.0](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) y los [pesos MIT](https://huggingface.co/zai-org/GLM-TTS) permiten uso comercial. Consulta los [detalles de licencia](../references/license.md).

## Más del autor

Herramientas de IA para desarrollo de videojuegos en 15 idiomas. <https://terryl.in/es/blog>
