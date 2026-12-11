# Generation pitfalls

## Text and pronunciation

- OpenCC converts Chinese lines and transcripts to Simplified. In hands-on tests, 0 of 20 mixed lines were fully correct in Traditional and 6 of 20 in Simplified. English alone scored 4 of 5. A Traditional transcript added words at the start of every line. `--keep-traditional` bypasses conversion.
- Check jargon (Sprint, Cloudflare, cold start, Godot, boss fight, Midjourney) and listen for dropped Chinese words and substitutions such as 帶著 → 帶住 and 下次 → 下去. All three reference voices misread “CLI” (e.g., “Cloth” or “Cloud”). Write `C L I` or expand it.
- The [paper](https://arxiv.org/abs/2512.14291) reports 0.89% character error on the Seed-TTS-eval Chinese set. Listen to the [hands-on audio](https://terryl.in/en/blog/glm-tts-voice-cloning).

## Takes and verification

- Batch input folds each job's whitespace, including internal newlines, into one line.
- Make three takes of important lines. Seeds default to random. Reuse the recorded seed with the same inputs and settings to reproduce a take. With `--seed`, additional takes increment it.
- Sampling defaults are temperature 1.0, top-k 25 and top-p 0.8. For example, pass `--extra "--request-option top_k=20"`.
- `--verify` transcribes with Whisper and reports word errors in English and toneless pinyin errors in Chinese when pypinyin is installed. A score of 0 means the comparison matched. Listen for homophones, polyphonic character errors and tone. Retry bad takes with a new seed. Listen to `LONG` takes (`check_length` in the manifest) and regenerate if broken.

## Output files

- `raw/` holds original WAVs. Processed `<id>-seed<seed>.wav` files keep 24 kHz with -45 dB silence trim, 30 ms fade-out and -16 LUFS (true peak -1.5 dB). MP3 is on by default and OGG is optional. Use `--no-post` for raw audio only.
- `manifest.json` records the requested and sent text, reference and transcript, seeds, model, backend and timings. `index.html` previews successful takes.
