# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

非官方的 Claude Code 和 OpenAI Codex skill，用 Z.ai 的 GLM-TTS 和 [audio.cpp](https://github.com/0xShug0/audio.cpp) 在本地克隆中文或英文的声音。

## 相关文章

- 模型实测：[GLM-TTS 实测：智谱开源 AI声音克隆，免费可商用](https://terryl.in/zh-cn/blog/glm-tts-voice-cloning)
- TTS 内置声音比较：[免费文字转语音：12 款开源 TTS 内置音色对比](https://terryl.in/zh-cn/blog/open-source-tts-builtin-voices)
- 声音克隆比较：[AI 声音克隆实测：11 款开源 TTS 的声音相似度和错字率](https://terryl.in/zh-cn/blog/open-source-tts-voice-cloning)

## 相关 repo

| Repo | 模型 | 实测文章 |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [VoxCPM2 实测：3 GB 的免费 AI 声音克隆，中英夹杂也念得好](https://terryl.in/zh-cn/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [免费 AI 配音，可商用：Kokoro TTS 为游戏角色配音](https://terryl.in/zh-cn/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS 实测：免费可商用的 AI声音克隆](https://terryl.in/zh-cn/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Fish Audio Drama 3 实测：中英夹杂声音克隆，没有独显也能跑](https://terryl.in/zh-cn/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3 教程：免费开源 AI 声音克隆，CPU 也能跑](https://terryl.in/zh-cn/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS 教程：免费 AI 声音克隆，Intel 核显一句约 8 秒](https://terryl.in/zh-cn/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS 实测：免费 AI 声音克隆，笔记本 CPU 也能跑](https://terryl.in/zh-cn/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS 实测：智谱开源 AI声音克隆，免费可商用](https://terryl.in/zh-cn/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [IndexTTS-2.5 实测：B 站开源 AI 声音克隆，免费可商用](https://terryl.in/zh-cn/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice 实测：支持 646 种语言的声音克隆，非商用 TTS](https://terryl.in/zh-cn/blog/omnivoice-voice-cloning) |

## 功能

- 用一段短录音和它的准确文本稿克隆声音。
- 生成多个版本，并离线读取 JSON 脚本。
- 保存原始和处理后的音频、`index.html` 试听页，以及记录文本和 seed 的 manifest。
- 可选用 Whisper 转写来校验读出的字。

## 安装

Claude Code：
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex：
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

或者直接告诉你的 agent：
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

只给单个项目用的话，clone 到项目里的 `.claude/skills/glm-tts`（Claude Code）或 `.agents/skills/glm-tts`（Codex）。skill 没出现就重启 agent。

## 使用方法

先运行 `doctor`。需要安装时，先看过计划再同意。克隆声音时，请提供你有权使用的录音和它的准确文本稿。

Claude Code：
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex（把 `/` 换成 `$`，或用 `/skills` 选择 skill）：
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### 或者直接说

```
用 GLM-TTS 从 me.wav 克隆我的声音（内容是“嗨，这是测试”），说“感谢游玩！”
用 GLM-TTS 以我的声音读 dialogue.json 里的每一句，并检查每个字
用 GLM-TTS 给我这句的 3 个版本，输出 Godot 用的 ogg
```

| 子命令 | 作用 |
|---|---|
| `doctor` | 检查系统、工具、GPU 和已安装的运行环境。 |
| `setup` | 预览安装内容，经你同意后安装。 |
| `clone` | 用参考录音的声音朗读文本。 |
| `codex-rule` | 输出一条规则，让脚本在 Codex 沙箱外访问 GPU。 |

默认输出到你项目里的 `./glm-tts-output/<time>-<name>/`。

## 硬件

Linux x86-64，包括通过 WSL2 使用的 Windows。Intel 或 AMD 显卡用 Vulkan，NVIDIA 用 CUDA，也可以用 CPU。macOS（Apple Silicon 或 Intel）用 Metal。参见[要求、WSL2 配置和实测速度](../references/hardware.md)以及[在 Codex 中访问 GPU](../references/troubleshooting.md#gpu_not_visible)。

## 做不到的事

- 使用内置或设计的音色，或脱离参考录音单独设置情绪。
- 读中文和英文以外的语言。
- 稳定读出中英混杂的句子。参见[发音问题](../references/pitfalls.md#text-and-pronunciation)和下方的相关模型。

## 许可证

- Skill：[MIT](../LICENSE)。
- GLM-TTS：[Apache-2.0 代码](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE)和 [MIT 权重](https://huggingface.co/zai-org/GLM-TTS)都允许商用。参见[许可证说明](../references/license.md)。

## 作者的其他文章

用 15 种语言撰写的游戏开发 AI 工具文章。<https://terryl.in/zh-cn/blog>
