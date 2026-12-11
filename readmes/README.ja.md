# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

Z.ai の GLM-TTS と [audio.cpp](https://github.com/0xShug0/audio.cpp) を使い、中国語または英語の声をローカルでクローンする非公式の Claude Code / OpenAI Codex 用 skill です。

## 関連記事

- モデル実測：[GLM-TTSのボイスクローンを試す：中国語と英語のみ](https://terryl.in/ja/blog/glm-tts-voice-cloning)
- TTS 内蔵音声の比較：[無料でAI読み上げ：オープンソースTTS 12種の内蔵音声比較](https://terryl.in/ja/blog/open-source-tts-builtin-voices)
- 音声クローンの比較：[ボイスクローン比較：無料で使えるオープンソースTTS 11種を検証](https://terryl.in/ja/blog/open-source-tts-voice-cloning)

## 関連リポジトリ

| リポジトリ | モデル | 実測記事 |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [VoxCPM2 のボイスクローンを試す：IT の横文字交じりのセリフ](https://terryl.in/ja/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [AI 読み上げを無料で商用利用：Kokoro TTS でゲームのボイス](https://terryl.in/ja/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTSのボイスクローンを日本語で試す](https://terryl.in/ja/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Fish Audio Drama 3 レビュー：専用 GPU なしで音声クローン](https://terryl.in/ja/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3の使い方：無料AIボイスクローン、CPUだけでも動く](https://terryl.in/ja/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTSの使い方：ボイスクローン、Intel GPUで1文約8秒](https://terryl.in/ja/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS 実測：無料ボイスクローンがノート PC の CPU で動く](https://terryl.in/ja/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTSのボイスクローンを試す：中国語と英語のみ](https://terryl.in/ja/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [IndexTTS 2.5でボイスクローンを実測：無料で商用利用可](https://terryl.in/ja/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice ボイスクローン実測：646 言語対応の非商用 TTS](https://terryl.in/ja/blog/omnivoice-voice-cloning) |

## できること

- 短い録音とその正確な書き起こしから声をクローンします。
- 複数のテイクを生成し、JSON のスクリプトをオフラインで読み上げます。
- 生の音声と処理済みの音声、`index.html` の試聴ページ、テキストと seed を記録した manifest を保存します。
- Whisper による書き起こし（任意）で読み上げた語を確認します。

## インストール

Claude Code：
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex：
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

エージェントに頼むこともできます：
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

特定のプロジェクトだけで使う場合は、プロジェクト内の `.claude/skills/glm-tts`（Claude Code）または `.agents/skills/glm-tts`（Codex）に clone します。skill が表示されなければエージェントを再起動してください。

## 使い方

まず `doctor` を実行します。セットアップが必要なら、計画を確認してからインストールを承認してください。クローンには、使用する権利がある録音とその正確な書き起こしを用意してください。

Claude Code：
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex（`/` の代わりに `$` を入力するか、`/skills` で skill を選択）：
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### 自然な言葉で頼む

```
GLM-TTS で me.wav から私の声をクローンして（内容は「こんにちは、これはテストです」）、「遊んでくれてありがとう！」と言って
GLM-TTS で dialogue.json の全セリフを私の声で読み上げて、一語ずつ確認して
GLM-TTS でこのセリフを 3 パターン、Godot 用に ogg で作って
```

| サブコマンド | 内容 |
|---|---|
| `doctor` | システム、ツール、GPU、インストール済みランタイムを確認します。 |
| `setup` | インストール内容をプレビューし、承認後にインストールします。 |
| `clone` | 参照音声の声でテキストを読み上げます。 |
| `codex-rule` | Codex のサンドボックス外でスクリプトが GPU にアクセスできるようにするルールを出力します。 |

出力先はデフォルトでプロジェクト内の `./glm-tts-output/<time>-<name>/` です。

## ハードウェア

Linux x86-64（WSL2 経由の Windows を含む）。Intel や AMD の GPU では Vulkan、NVIDIA では CUDA、または CPU を使います。macOS（Apple Silicon または Intel）では Metal を使います。[要件、WSL2 の設定、実測速度](../references/hardware.md)と [Codex での GPU アクセス](../references/troubleshooting.md#gpu_not_visible)を参照してください。

## できないこと

- 内蔵ボイスやデザインしたボイスの使用、参照音声と切り離した感情の指定。
- 中国語と英語以外の言語の読み上げ。
- 中国語と英語が混ざった文の安定した読み上げ。[発音の注意点](../references/pitfalls.md#text-and-pronunciation)と下記の関連モデルを参照してください。

## ライセンス

- Skill：[MIT](../LICENSE)。
- GLM-TTS：[Apache-2.0 のコード](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE)と [MIT の重み](https://huggingface.co/zai-org/GLM-TTS)で、商用利用できます。[ライセンスの詳細](../references/license.md)を参照してください。

## 作者のその他の記事

ゲーム開発のための AI ツール（15 言語）。<https://terryl.in/ja/blog>
