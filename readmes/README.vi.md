# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · **Tiếng Việt** · [Bahasa Indonesia](README.id.md)

Skill không chính thức cho Claude Code và OpenAI Codex, nhân bản giọng tiếng Trung hoặc tiếng Anh ngay trên máy bằng GLM-TTS của Z.ai và [audio.cpp](https://github.com/0xShug0/audio.cpp).

## Bài viết liên quan

- Thử nghiệm mô hình: [GLM-TTS: thử nhân bản giọng nói trên laptop](https://terryl.in/vi/blog/glm-tts-voice-cloning)
- So sánh giọng có sẵn của TTS: [12 mô hình TTS mã nguồn mở: so sánh giọng đọc có sẵn](https://terryl.in/vi/blog/open-source-tts-builtin-voices)
- So sánh nhân bản giọng nói: [Thử nhân bản giọng nói bằng AI với 11 mô hình TTS mã nguồn mở](https://terryl.in/vi/blog/open-source-tts-voice-cloning)

## Repo liên quan

| Repo | Mô hình | Bài thử nghiệm |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [Thử VoxCPM2 nhân bản giọng nói miễn phí với câu chêm tiếng Anh](https://terryl.in/vi/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [AI lồng tiếng Anh miễn phí: Kokoro TTS cho nhân vật game](https://terryl.in/vi/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS: thử nhân bản giọng nói trên laptop](https://terryl.in/vi/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Fish Audio Drama 3: nhân bản giọng nói, không cần card rời](https://terryl.in/vi/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: nhân bản giọng nói AI miễn phí, chạy trên CPU](https://terryl.in/vi/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS: nhân bản giọng nói, GPU Intel ~8 giây/câu](https://terryl.in/vi/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS: clone giọng nói AI miễn phí bằng CPU laptop](https://terryl.in/vi/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS: thử nhân bản giọng nói trên laptop](https://terryl.in/vi/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [Thử IndexTTS-2.5: nhân bản giọng nói, dùng thương mại miễn phí](https://terryl.in/vi/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [OmniVoice: nhân bản giọng nói 646 ngôn ngữ, TTS phi thương mại](https://terryl.in/vi/blog/omnivoice-voice-cloning) |

## Tính năng

- Nhân bản giọng từ một bản ghi âm ngắn và bản ghi lời chính xác của nó.
- Tạo nhiều bản thu và đọc kịch bản từ JSON khi không có mạng.
- Lưu âm thanh thô và đã xử lý, trang nghe thử `index.html` và một manifest ghi văn bản cùng seed.
- Kiểm tra từng từ bằng phiên âm Whisper (tùy chọn).

## Cài đặt

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

Hoặc chỉ cần bảo agent:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

Nếu chỉ dùng cho một dự án, clone vào `.claude/skills/glm-tts` (Claude Code) hoặc `.agents/skills/glm-tts` (Codex) trong dự án. Khởi động lại agent nếu không thấy skill.

## Cách dùng

Chạy `doctor` trước. Nếu cần cài đặt, xem kế hoạch rồi mới duyệt. Để nhân bản giọng, hãy dùng bản ghi âm bạn có quyền sử dụng cùng bản ghi lời chính xác.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (gõ `$` thay cho `/`, hoặc chọn skill bằng `/skills`):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### Hoặc chỉ cần nói

```
Nhân bản giọng tôi từ me.wav bằng GLM-TTS (trong đó nói "Xin chào, đây là bản thử") và nói "Cảm ơn bạn đã chơi!"
Dùng GLM-TTS đọc mọi câu trong dialogue.json bằng giọng tôi và kiểm tra từng từ
Cho tôi 3 phiên bản câu này bằng GLM-TTS, xuất ogg cho Godot
```

| Lệnh con | Chức năng |
|---|---|
| `doctor` | Kiểm tra hệ thống, công cụ, GPU và runtime đã cài. |
| `setup` | Xem trước nội dung cài đặt, cài sau khi được duyệt. |
| `clone` | Đọc văn bản bằng giọng tham chiếu. |
| `codex-rule` | In ra quy tắc cho phép script truy cập GPU bên ngoài sandbox của Codex. |

Mặc định kết quả lưu ở `./glm-tts-output/<time>-<name>/` trong dự án.

## Phần cứng

Linux x86-64, kể cả Windows qua WSL2. Dùng Vulkan cho GPU Intel hoặc AMD, CUDA cho NVIDIA, hoặc CPU. Trên macOS (Apple Silicon hoặc Intel), dùng Metal. Xem [yêu cầu, thiết lập WSL2 và tốc độ đo thực tế](../references/hardware.md) và [truy cập GPU trong Codex](../references/troubleshooting.md#gpu_not_visible).

## Những gì không làm được

- Dùng giọng có sẵn hoặc giọng thiết kế, hay đặt cảm xúc độc lập với giọng tham chiếu.
- Đọc các ngôn ngữ ngoài tiếng Trung và tiếng Anh.
- Đọc ổn định câu trộn tiếng Trung với tiếng Anh. Xem [lỗi phát âm thường gặp](../references/pitfalls.md#text-and-pronunciation) và các mô hình liên quan bên dưới.

## Giấy phép

- Skill: [MIT](../LICENSE).
- GLM-TTS: [mã nguồn Apache-2.0](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) và [trọng số MIT](https://huggingface.co/zai-org/GLM-TTS) cho phép dùng thương mại. Xem [chi tiết giấy phép](../references/license.md).

## Thêm từ tác giả

Công cụ AI cho phát triển game, viết bằng 15 ngôn ngữ. <https://terryl.in/vi/blog>
