# glm-tts

[English](../README.md) · **繁體中文** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

非官方的 Claude Code 與 OpenAI Codex skill，用 Z.ai 的 GLM-TTS 和 [audio.cpp](https://github.com/0xShug0/audio.cpp) 在本機複製中文或英文的聲音。

## 相關文章

- 模型實測：[GLM-TTS 實測：智譜開源的中英文 AI 聲音克隆，可商用](https://terryl.in/zh-tw/blog/glm-tts-voice-cloning)
- TTS 內建聲音比較：[免費文字轉語音推薦：12 款開源 TTS 內建聲音比較](https://terryl.in/zh-tw/blog/open-source-tts-builtin-voices)
- 聲音克隆比較：[AI 聲音克隆比較：11 款免費開源 TTS 模型實測](https://terryl.in/zh-tw/blog/open-source-tts-voice-cloning)

## 相關 repo

| Repo | 模型 | 實測文章 |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [VoxCPM2 實測：3 GB 的免費 AI 聲音克隆，晶晶體也念得好](https://terryl.in/zh-tw/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [免費 AI 配音可商用：Kokoro TTS 幫遊戲角色配音](https://terryl.in/zh-tw/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS 實測：免費可商用的 AI 聲音克隆，一句話設計聲音](https://terryl.in/zh-tw/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Fish Audio Drama 3 實測：中文晶晶體最佳表現，沒有獨立顯卡也能跑](https://terryl.in/zh-tw/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3 教學：免費開源 AI 聲音克隆，CPU 也能跑](https://terryl.in/zh-tw/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS 教學：免費 AI 聲音克隆，Intel 內顯 8 秒一句](https://terryl.in/zh-tw/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS 實測：免費 AI 聲音克隆，筆電 CPU 也能跑](https://terryl.in/zh-tw/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS 實測：智譜開源的中英文 AI 聲音克隆，可商用](https://terryl.in/zh-tw/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [IndexTTS-2.5 實測：B 站開源 AI 聲音克隆，免費可商用](https://terryl.in/zh-tw/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice 實測：600 種語言的 AI 聲音克隆，非商用 TTS](https://terryl.in/zh-tw/blog/omnivoice-voice-cloning) |

## 功能

- 用一段短錄音和它的精確逐字稿複製聲音。
- 產生多個版本，並離線讀取 JSON 腳本。
- 保存原始和處理後的音訊、`index.html` 試聽頁，以及記錄文字和 seed 的 manifest。
- 可選用 Whisper 轉寫來檢查唸出的字。

## 安裝

Claude Code：
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex：
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

或直接告訴你的 agent：
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

只給單一專案用的話，clone 到專案裡的 `.claude/skills/glm-tts`（Claude Code）或 `.agents/skills/glm-tts`（Codex）。skill 沒出現就重新啟動 agent。

## 使用方式

先跑 `doctor`。需要安裝時，先看過計畫再同意。複製聲音時，請提供你有權使用的錄音和它的精確逐字稿。

Claude Code：
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex（把 `/` 換成 `$`，或用 `/skills` 選擇 skill）：
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### 或直接用說的

```
用 GLM-TTS 從 me.wav 複製我的聲音（內容是「嗨，這是測試」），說「感謝遊玩！」
用 GLM-TTS 以我的聲音唸 dialogue.json 裡的每一句，並檢查每個字
用 GLM-TTS 給我這句的 3 個版本，輸出 Godot 用的 ogg
```

| 子指令 | 用途 |
|---|---|
| `doctor` | 檢查系統、工具、GPU 和已安裝的執行環境。 |
| `setup` | 預覽安裝內容，經你同意後安裝。 |
| `clone` | 用參考錄音的聲音朗讀文字。 |
| `codex-rule` | 印出一條規則，讓腳本在 Codex 沙箱外存取 GPU。 |

預設輸出到你專案裡的 `./glm-tts-output/<time>-<name>/`。

## 硬體

Linux x86-64，包含透過 WSL2 使用的 Windows。Intel 或 AMD 顯示晶片用 Vulkan，NVIDIA 用 CUDA，也可以用 CPU。macOS（Apple Silicon 或 Intel）用 Metal。詳見[需求、WSL2 設定和實測速度](../references/hardware.md)以及[在 Codex 裡存取 GPU](../references/troubleshooting.md#gpu_not_visible)。

## 做不到的事

- 使用內建或設計的聲音，或脫離參考錄音單獨設定情緒。
- 唸中文和英文以外的語言。
- 穩定唸出中英夾雜的句子。詳見[發音問題](../references/pitfalls.md#text-and-pronunciation)和下方的相關模型。

## 授權

- Skill：[MIT](../LICENSE)。
- GLM-TTS：[Apache-2.0 程式碼](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE)和 [MIT 權重](https://huggingface.co/zai-org/GLM-TTS)都允許商用。詳見[授權說明](../references/license.md)。

## 作者的其他文章

用 15 種語言寫的遊戲開發 AI 工具文章。<https://terryl.in/zh-tw/blog>
