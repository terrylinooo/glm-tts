---
name: glm-tts
description: Clone a voice locally in Chinese or English from a recording and its transcript using Z.ai's GLM-TTS and audio.cpp. Use for GLM-TTS or Zhipu TTS voiceovers, or when invoked as /glm-tts or $glm-tts.
argument-hint: "[doctor|setup|clone|codex-rule] <text>"
---

# GLM-TTS

Run `python3 <skill-dir>/scripts/glm_tts.py` from the user's project, where `<skill-dir>` contains this file. Pass user text as individual arguments or use `--text-file`, `--ref-text-file` or `--jobs`. Keep raw user text out of shell command strings.

## Route the request

Use the first word after `/glm-tts` or `$glm-tts` if it matches a subcommand. Otherwise infer the intent. For an empty request, show the examples in [README.md](README.md#use).

| Request | Action |
|---|---|
| `doctor` | Run the read-only check and explain the result. |
| `setup` | Follow the approval workflow below. |
| `clone <text>`, “read this line” or “make a voice-over” | Follow the cloning workflow below. |
| `codex-rule` | Print the rule and show the save instructions in [Troubleshooting](references/troubleshooting.md#gpu_not_visible). |

For built-in voices, voice design or explicit emotion controls, suggest another model. Before the first mixed Chinese-English run, share the [test results](references/pitfalls.md#text-and-pronunciation) and confirm the user still wants GLM-TTS. Ming 3.0 TTS supports more languages, and VoxCPM2 scored better in the author's tests.

## Check and set up

1. Run `doctor` first. If the build or model is missing, explain its recommendation. Generation runs offline and cannot install dependencies.
2. Run `setup [--backend vulkan|cuda|cpu|metal] [--with-whisper]` without `--yes`. Show the plan and give the user install commands for any missing tools. Offer `--with-whisper` for `--verify`. See [Hardware](references/hardware.md) for prerequisites and runtime paths.
3. After the user approves, rerun the same command with `--yes`. Request sandbox approval if needed for network access or runtime writes. If blocked, give the user the exact command to run. Setup ends with `Ready.`

## Clone

Ask for a reference recording the user has the right to use and its word-for-word transcript. Confirm permission for third-party recordings. Ask for one speaker, 3 to 10 seconds (about 6 works well), free of music, background noise and long silences. Prefer WAV. MP3 and M4A also work. The output follows the reference's tone.

| User says | CLI |
|---|---|
| “Clone my voice from me.wav and say …” | `clone --ref me.wav --ref-text "<what me.wav says>" --text "..."` |
| “In English” | `--lang en`. For Chinese use `--lang zh`. Auto-detection uses `zh` for Chinese characters and `en` for English. |
| “3 versions” or “that take again” | `--n 3` (default 1, max 10) or `--seed` with the seed from `manifest.json`. |
| “As OGG” or “for Godot/Unity” | `--formats mp3,ogg` |
| “Check every word” | `--verify` |
| “Read the whole script” | `--jobs` with a JSON array such as `[{"id": "intro-01", "text": "...", "lang": "zh"}]`. Each line shares the reference. `lang` is optional. |

Read [Pitfalls](references/pitfalls.md) before the first generation in a session.

```text
python3 <skill-dir>/scripts/glm_tts.py clone --ref <recording> --ref-text "<transcript>" --text "<line>" --name <short-name> --request "<user's words>" [--n N] [--lang zh|en]
python3 <skill-dir>/scripts/glm_tts.py clone --ref <recording> --ref-text-file ref.txt --jobs lines.json --name <short-name> [--n 3] [--verify]
```

Use `--dry-run` to print the audio.cpp commands and exact text without generating. For `GPU_NOT_VISIBLE`, follow [Troubleshooting](references/troubleshooting.md#gpu_not_visible) and tell the user before switching backends. Report the generated files, text sent and `index.html` preview path, then offer more takes.

## License reminder

On the first generation per project, tell the user that GLM-TTS code (Apache-2.0) and weights (MIT) allow commercial use, and audio.cpp is Apache-2.0. See [License details](references/license.md).

## Hands-on test

[GLM-TTS Voice Cloning Test: Free for Commercial Use](https://terryl.in/en/blog/glm-tts-voice-cloning)
