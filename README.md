# glm-tts

**English** · [繁體中文](readmes/README.zh-TW.md) · [简体中文](readmes/README.zh-CN.md) · [日本語](readmes/README.ja.md) · [한국어](readmes/README.ko.md) · [Français](readmes/README.fr.md) · [Deutsch](readmes/README.de.md) · [Español](readmes/README.es.md) · [Português](readmes/README.pt-BR.md) · [Italiano](readmes/README.it.md) · [Русский](readmes/README.ru.md) · [Türkçe](readmes/README.tr.md) · [العربية](readmes/README.ar.md) · [Tiếng Việt](readmes/README.vi.md) · [Bahasa Indonesia](readmes/README.id.md)

An unofficial Claude Code and OpenAI Codex skill for cloning a voice locally in Chinese or English with Z.ai's GLM-TTS and [audio.cpp](https://github.com/0xShug0/audio.cpp).

## Hands-on tests

- Hands-on test: [GLM-TTS Voice Cloning Test: Free for Commercial Use](https://terryl.in/en/blog/glm-tts-voice-cloning)
- TTS built-in voice comparison: [Free Open-Source TTS: Built-in Voices Across 12 Models](https://terryl.in/en/blog/open-source-tts-builtin-voices)
- Voice cloning comparison: [AI Voice Cloning: I Tested 11 Free, Open Source TTS Models](https://terryl.in/en/blog/open-source-tts-voice-cloning)

## What it does

- Clones a voice from a short recording and its exact transcript.
- Generates multiple takes and reads scripts from JSON offline.
- Saves raw and processed audio, an `index.html` preview and a manifest with text and seeds.
- Checks the words with optional Whisper transcription.

## Install

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

Or just tell your agent:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

For one project only, clone into `.claude/skills/glm-tts` (Claude Code) or `.agents/skills/glm-tts` (Codex) inside the project. Restart the agent if the skill does not show up.

## Use

Run `doctor` first. If setup is needed, review its plan before approving installation. For cloning, provide a recording you have the right to use and its exact transcript.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (type `$` instead of `/`, or pick the skill with `/skills`):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### Or just say it

```
Clone my voice from me.wav with GLM-TTS (it says "Hi, this is a test") and say "Thanks for playing!"
Use GLM-TTS to read every line in dialogue.json in my voice and check each word
Give me 3 versions of this line with GLM-TTS, as ogg for Godot
```

| Subcommand | Action |
|---|---|
| `doctor` | Check the system, tools, GPU and installed runtime. |
| `setup` | Preview installation, then install after approval. |
| `clone` | Read text in the reference voice. |
| `codex-rule` | Print a rule that lets the script access the GPU outside Codex's sandbox. |

Output defaults to `./glm-tts-output/<time>-<name>/` in your project.

## Hardware

Linux x86-64, including Windows via WSL2. Use Vulkan on Intel or AMD GPUs, CUDA on NVIDIA, or CPU. On macOS (Apple Silicon or Intel), use Metal. See [requirements, WSL2 setup and measured speed](references/hardware.md) and [GPU access in Codex](references/troubleshooting.md#gpu_not_visible).

## What it cannot do

- Use a built-in or designed voice, or set emotion independently of the reference.
- Read languages beyond Chinese and English.
- Reliably read mixed Chinese-English lines. See [pronunciation pitfalls](references/pitfalls.md#text-and-pronunciation) and related models below.

## Related repos

| Repo | Model | Test article |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [Testing VoxCPM2 Voice Cloning on Code Switching and Tech Jargon](https://terryl.in/en/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [Kokoro TTS: Free Open Source TTS for Game Character Voices](https://terryl.in/en/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS Voice Cloning: All 10 English Clips Passed](https://terryl.in/en/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Fish Audio Drama 3: Local Voice Cloning, No Dedicated GPU](https://terryl.in/en/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: Free Open-Source AI Voice Cloning That Runs on CPU](https://terryl.in/en/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS Voice Cloning: Intel GPU at ~8 s per Line](https://terryl.in/en/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS Tested: Free AI Voice Cloning on a Laptop CPU](https://terryl.in/en/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS Voice Cloning Test: Free for Commercial Use](https://terryl.in/en/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [IndexTTS 2.5 Voice Cloning Test: Free for Commercial Use](https://terryl.in/en/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice Voice Cloning: 646 Languages, Non-Commercial TTS](https://terryl.in/en/blog/omnivoice-voice-cloning) |

## License

- Skill: [MIT](LICENSE).
- GLM-TTS: [Apache-2.0 code](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) and [MIT weights](https://huggingface.co/zai-org/GLM-TTS) allow commercial use. See [license details](references/license.md).

## More from the author

AI tools for game development in 15 languages. <https://terryl.in/en/blog>
