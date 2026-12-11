# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · **العربية** · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

skill غير رسمي لـ Claude Code وOpenAI Codex لاستنساخ صوت محليًا بالصينية أو الإنجليزية باستخدام GLM-TTS من Z.ai و[audio.cpp](https://github.com/0xShug0/audio.cpp).

## مقالات ذات صلة

- تجربة النموذج: [GLM-TTS لاستنساخ الصوت: اختبار النطق بالصينية والإنجليزية](https://terryl.in/ar/blog/glm-tts-voice-cloning)
- مقارنة الأصوات المدمجة في TTS: [أصوات جاهزة: مقارنة 12 نموذجًا مفتوح المصدر لتحويل النص إلى كلام](https://terryl.in/ar/blog/open-source-tts-builtin-voices)
- مقارنة استنساخ الصوت: [استنساخ الصوت مجانًا: جرّبت 11 نموذجًا مفتوح المصدر](https://terryl.in/ar/blog/open-source-tts-voice-cloning)

## مستودعات ذات صلة

| المستودع | النموذج | مقال التجربة |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [استنساخ الصوت مجانًا مع VoxCPM2 حين أمزج العربية بالإنجليزية](https://terryl.in/ar/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [تحويل النص إلى صوت مجانًا: Kokoro TTS لدبلجة الألعاب بالإنجليزية](https://terryl.in/ar/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS: استنساخ الصوت مجانًا لأغراض تجارية](https://terryl.in/ar/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [تجربة Fish Audio Drama 3: استنساخ الصوت بلا بطاقة مستقلة](https://terryl.in/ar/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: استنساخ الصوت بالذكاء الاصطناعي مجانًا على المعالج](https://terryl.in/ar/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS: استنساخ الصوت، Intel GPU نحو 8 ثوانٍ للجملة](https://terryl.in/ar/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [استنساخ الصوت مجانًا مع Chatterbox TTS على معالج حاسوب محمول](https://terryl.in/ar/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS لاستنساخ الصوت: اختبار النطق بالصينية والإنجليزية](https://terryl.in/ar/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [IndexTTS-2.5 لاستنساخ الصوت: مجاني حتى للاستخدام التجاري](https://terryl.in/ar/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice لاستنساخ الصوت بـ600 لغة: TTS غير تجاري](https://terryl.in/ar/blog/omnivoice-voice-cloning) |

## ما الذي يفعله

- يستنسخ صوتًا من تسجيل قصير ونصه المطابق.
- يولّد عدة نسخ ويقرأ النصوص من JSON دون اتصال.
- يحفظ الصوت الخام والمعالَج ومعاينة `index.html` وملف manifest يضم النص وقيم seed.
- يتحقق من الكلمات عبر تفريغ اختياري بـ Whisper.

## التثبيت

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

أو أخبر الوكيل ببساطة:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

لمشروع واحد فقط، انسخ المستودع إلى `.claude/skills/glm-tts` (Claude Code) أو `.agents/skills/glm-tts` (Codex) داخل المشروع. أعد تشغيل الوكيل إذا لم يظهر الـ skill.

## الاستخدام

شغّل `doctor` أولًا. إذا لزم الإعداد، راجع خطته قبل الموافقة على التثبيت. للاستنساخ، قدّم تسجيلًا يحق لك استخدامه ونصه المطابق.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (اكتب `$` بدلًا من `/`، أو اختر الـ skill من `/skills`):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### أو اطلب ذلك بكلماتك

```
استنسخ صوتي من me.wav باستخدام GLM-TTS (يقول فيه "مرحبًا، هذا اختبار") وقل "شكرًا على اللعب!"
استخدم GLM-TTS لقراءة كل جملة في dialogue.json بصوتي وتحقق من كل كلمة
أعطني 3 نسخ من هذه الجملة باستخدام GLM-TTS، بصيغة ogg لـ Godot
```

| الأمر الفرعي | الوظيفة |
|---|---|
| `doctor` | يفحص النظام والأدوات وGPU وبيئة التشغيل المثبتة. |
| `setup` | يعرض التثبيت مسبقًا ثم يثبّت بعد الموافقة. |
| `clone` | يقرأ النص بالصوت المرجعي. |
| `codex-rule` | يطبع قاعدة تتيح للسكربت الوصول إلى GPU خارج sandbox الخاص بـ Codex. |

تُحفظ المخرجات افتراضيًا في `./glm-tts-output/<time>-<name>/` داخل مشروعك.

## العتاد

Linux x86-64، بما في ذلك Windows عبر WSL2. استخدم Vulkan على بطاقات Intel أو AMD، وCUDA على NVIDIA، أو المعالج المركزي. على macOS (Apple Silicon أو Intel) استخدم Metal. راجع [المتطلبات وإعداد WSL2 والسرعة المقاسة](../references/hardware.md) و[الوصول إلى GPU في Codex](../references/troubleshooting.md#gpu_not_visible).

## ما لا يستطيع فعله

- استخدام صوت مدمج أو مصمم، أو ضبط المشاعر بمعزل عن التسجيل المرجعي.
- قراءة لغات غير الصينية والإنجليزية.
- قراءة الجمل الممزوجة بالصينية والإنجليزية بشكل موثوق. راجع [مشكلات النطق](../references/pitfalls.md#text-and-pronunciation) والنماذج ذات الصلة أدناه.

## الترخيص

- الـ Skill: [MIT](../LICENSE).
- GLM-TTS: [شيفرة Apache-2.0](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) و[أوزان MIT](https://huggingface.co/zai-org/GLM-TTS) تسمح بالاستخدام التجاري. راجع [تفاصيل الترخيص](../references/license.md).

## المزيد من المؤلف

أدوات الذكاء الاصطناعي لتطوير الألعاب بـ 15 لغة. <https://terryl.in/ar/blog>
