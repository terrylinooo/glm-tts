# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

Z.ai의 GLM-TTS와 [audio.cpp](https://github.com/0xShug0/audio.cpp)로 중국어 또는 영어 음성을 로컬에서 복제하는 비공식 Claude Code 및 OpenAI Codex skill입니다.

## 관련 글

- 모델 실측: [GLM-TTS로 AI 목소리 복제: 영어 5문장 중 4문장을 정확히 읽었다](https://terryl.in/ko/blog/glm-tts-voice-cloning)
- TTS 내장 음성 비교: [무료 TTS 12종 비교: 오픈소스 모델의 내장 음성](https://terryl.in/ko/blog/open-source-tts-builtin-voices)
- 음성 클론 비교: [오픈소스 TTS 11종으로 보이스 클로닝 테스트: AI 목소리 복제 비교](https://terryl.in/ko/blog/open-source-tts-voice-cloning)

## 관련 저장소

| 저장소 | 모델 | 실측 글 |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [VoxCPM2 보이스 클로닝 테스트, 판교 사투리도 읽을까?](https://terryl.in/ko/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [무료 TTS로 게임 AI 더빙: CPU로 돌리는 Kokoro TTS](https://terryl.in/ko/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS로 AI 목소리 복제: 한국어 음성 10개 중 9개 정확](https://terryl.in/ko/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Fish Audio Drama 3 후기: 외장 그래픽 없이 AI 목소리 복제](https://terryl.in/ko/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3 사용법: 무료 AI 보이스 클로닝, CPU로도 실행](https://terryl.in/ko/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS 사용법: AI 보이스 클로닝, Intel GPU 한 문장 약 8초](https://terryl.in/ko/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS 실측: 무료 AI 목소리 복제, 노트북 CPU로 충분](https://terryl.in/ko/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS로 AI 목소리 복제: 영어 5문장 중 4문장을 정확히 읽었다](https://terryl.in/ko/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [IndexTTS-2.5로 AI 목소리 복제, 상업적 이용도 무료](https://terryl.in/ko/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice 보이스 클로닝 실험: 646개 언어 지원 비상업용 TTS](https://terryl.in/ko/blog/omnivoice-voice-cloning) |

## 기능

- 짧은 녹음과 정확한 대본으로 음성을 복제합니다.
- 여러 테이크를 생성하고 JSON 스크립트를 오프라인으로 읽습니다.
- 원본 및 처리된 오디오, `index.html` 미리보기, 텍스트와 seed를 담은 manifest를 저장합니다.
- 선택적 Whisper 전사로 단어를 확인합니다.

## 설치

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

또는 에이전트에게 말하세요:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

한 프로젝트에서만 쓰려면 프로젝트 안의 `.claude/skills/glm-tts`(Claude Code) 또는 `.agents/skills/glm-tts`(Codex)에 clone하세요. skill이 보이지 않으면 에이전트를 다시 시작하세요.

## 사용법

먼저 `doctor`를 실행하세요. 설치가 필요하면 계획을 검토한 뒤 승인하세요. 복제하려면 사용 권한이 있는 녹음과 정확한 대본을 준비하세요.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (`/` 대신 `$`를 입력하거나 `/skills`에서 skill 선택):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### 그냥 말로 요청하기

```
GLM-TTS로 me.wav에서 내 목소리를 복제해서("안녕하세요, 테스트입니다"라고 말함) "플레이해 주셔서 감사합니다!"라고 말해 줘
GLM-TTS로 dialogue.json의 모든 대사를 내 목소리로 읽고 단어를 하나하나 확인해 줘
GLM-TTS로 이 대사를 3가지 버전, Godot용 ogg로 만들어 줘
```

| 하위 명령 | 기능 |
|---|---|
| `doctor` | 시스템, 도구, GPU, 설치된 런타임을 점검합니다. |
| `setup` | 설치 내용을 미리 보여 주고 승인 후 설치합니다. |
| `clone` | 참조 음성으로 텍스트를 읽습니다. |
| `codex-rule` | 스크립트가 Codex 샌드박스 밖에서 GPU에 접근하도록 하는 규칙을 출력합니다. |

출력은 기본적으로 프로젝트의 `./glm-tts-output/<time>-<name>/`에 저장됩니다.

## 하드웨어

Linux x86-64, WSL2를 통한 Windows 포함. Intel이나 AMD GPU는 Vulkan, NVIDIA는 CUDA를 쓰거나 CPU를 사용하세요. macOS(Apple Silicon 또는 Intel)에서는 Metal을 사용하세요. [요구 사항, WSL2 설정, 실측 속도](../references/hardware.md)와 [Codex에서 GPU 접근](../references/troubleshooting.md#gpu_not_visible)을 참고하세요.

## 할 수 없는 것

- 내장 음성이나 디자인한 음성 사용, 참조 음성과 별개로 감정 설정.
- 중국어와 영어 외의 언어 읽기.
- 중국어·영어 혼합 문장을 안정적으로 읽기. [발음 관련 주의점](../references/pitfalls.md#text-and-pronunciation)과 아래 관련 모델을 참고하세요.

## 라이선스

- Skill: [MIT](../LICENSE).
- GLM-TTS: [Apache-2.0 코드](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE)와 [MIT 가중치](https://huggingface.co/zai-org/GLM-TTS)로 상업적 이용이 가능합니다. [라이선스 상세](../references/license.md)를 참고하세요.

## 작성자의 다른 글

게임 개발을 위한 AI 도구 글, 15개 언어. <https://terryl.in/ko/blog>
