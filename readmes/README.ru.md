# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · **Русский** · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

Неофициальный skill для Claude Code и OpenAI Codex: локальное клонирование голоса на китайском или английском с GLM-TTS от Z.ai и [audio.cpp](https://github.com/0xShug0/audio.cpp).

## Статьи по теме

- Тест модели: [GLM-TTS: клонирование голоса на китайском и английском](https://terryl.in/ru/blog/glm-tts-voice-cloning)
- Сравнение встроенных голосов TTS: [Озвучка текста нейросетью: тест встроенных голосов 12 моделей](https://terryl.in/ru/blog/open-source-tts-builtin-voices)
- Сравнение клонирования голоса: [Клонирование голоса: сравнил 11 моделей TTS с открытым кодом](https://terryl.in/ru/blog/open-source-tts-voice-cloning)

## Связанные репозитории

| Репозиторий | Модель | Статья с тестом |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [Клонирование голоса в VoxCPM2. Как звучат англицизмы и китайский](https://terryl.in/ru/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [Озвучка текста нейросетью: Kokoro TTS для игр на английском](https://terryl.in/ru/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS: клонирование голоса и новый голос по описанию](https://terryl.in/ru/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Клонирование голоса в Fish Audio Drama 3 на встроенной графике](https://terryl.in/ru/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: клонирование голоса нейросетью на CPU](https://terryl.in/ru/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS: клонирование голоса, Intel GPU ~8 с на фразу](https://terryl.in/ru/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS: клонирование голоса бесплатно на CPU ноутбука](https://terryl.in/ru/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS: клонирование голоса на китайском и английском](https://terryl.in/ru/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [Клонирование голоса в IndexTTS-2.5: бесплатно и для коммерции](https://terryl.in/ru/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice: клонирование голоса на 646 языках, некоммерческий TTS](https://terryl.in/ru/blog/omnivoice-voice-cloning) |

## Возможности

- Клонирует голос по короткой записи и её точной расшифровке.
- Создаёт несколько дублей и читает сценарии из JSON офлайн.
- Сохраняет исходное и обработанное аудио, превью `index.html` и manifest с текстом и seed.
- Проверяет слова через необязательную расшифровку Whisper.

## Установка

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

Или просто скажите агенту:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

Для одного проекта клонируйте в `.claude/skills/glm-tts` (Claude Code) или `.agents/skills/glm-tts` (Codex) внутри проекта. Если skill не появился, перезапустите агента.

## Использование

Сначала запустите `doctor`. Если нужна установка, просмотрите план перед одобрением. Для клонирования нужна запись, которую вы вправе использовать, и её точная расшифровка.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (вводите `$` вместо `/` или выберите skill через `/skills`):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### Или просто попросите

```
Клонируй мой голос из me.wav с GLM-TTS (там звучит «Привет, это тест») и скажи «Спасибо за игру!»
Прочитай с GLM-TTS каждую реплику из dialogue.json моим голосом и проверь каждое слово
Сделай 3 варианта этой реплики с GLM-TTS, в ogg для Godot
```

| Подкоманда | Что делает |
|---|---|
| `doctor` | Проверяет систему, инструменты, GPU и установленную среду. |
| `setup` | Показывает план установки и устанавливает после одобрения. |
| `clone` | Читает текст голосом из референса. |
| `codex-rule` | Выводит правило, которое даёт скрипту доступ к GPU вне песочницы Codex. |

По умолчанию результаты сохраняются в `./glm-tts-output/<time>-<name>/` в вашем проекте.

## Оборудование

Linux x86-64, включая Windows через WSL2. Vulkan на GPU Intel или AMD, CUDA на NVIDIA, либо CPU. На macOS (Apple Silicon или Intel) используйте Metal. См. [требования, настройку WSL2 и измеренную скорость](../references/hardware.md) и [доступ к GPU в Codex](../references/troubleshooting.md#gpu_not_visible).

## Ограничения

- Использовать встроенный или созданный голос либо задавать эмоцию независимо от референса.
- Читать на языках, кроме китайского и английского.
- Надёжно читать смешанные китайско-английские фразы. См. [проблемы с произношением](../references/pitfalls.md#text-and-pronunciation) и связанные модели ниже.

## Лицензия

- Skill: [MIT](../LICENSE).
- GLM-TTS: [код под Apache-2.0](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) и [веса под MIT](https://huggingface.co/zai-org/GLM-TTS) разрешают коммерческое использование. См. [подробности о лицензиях](../references/license.md).

## Другие статьи автора

ИИ-инструменты для разработки игр на 15 языках. <https://terryl.in/ru/blog>
