# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português** · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

Um skill não oficial para Claude Code e OpenAI Codex que clona uma voz localmente, em chinês ou inglês, com o GLM-TTS da Z.ai e [audio.cpp](https://github.com/0xShug0/audio.cpp).

## Artigos relacionados

- Teste do modelo: [GLM-TTS para clonar voz com IA em chinês e inglês](https://terryl.in/pt/blog/glm-tts-voice-cloning)
- Comparativo de vozes integradas TTS: [Texto em voz grátis: 12 modelos, com foco nas vozes integradas](https://terryl.in/pt/blog/open-source-tts-builtin-voices)
- Comparativo de clonagem de voz: [Testei 11 modelos open source para clonar voz com IA](https://terryl.in/pt/blog/open-source-tts-voice-cloning)

## Repos relacionados

| Repo | Modelo | Artigo de teste |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [Clonagem de voz grátis com o VoxCPM2 em frases com anglicismos](https://terryl.in/pt/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [Gerador de voz com IA grátis: Kokoro TTS dubla personagens](https://terryl.in/pt/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS na prática: clonar voz com IA](https://terryl.in/pt/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Clonagem de voz com IA no notebook: testei o Fish Audio Drama 3](https://terryl.in/pt/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3: clonar a voz com IA grátis, até na CPU](https://terryl.in/pt/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS: clonagem de voz, GPU Intel ~8 s por fala](https://terryl.in/pt/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS: clonar voz grátis com IA na CPU do notebook](https://terryl.in/pt/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS para clonar voz com IA em chinês e inglês](https://terryl.in/pt/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [Clonagem de voz com IndexTTS-2.5: uso comercial grátis](https://terryl.in/pt/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [Clonar voz com o OmniVoice: 646 idiomas, TTS não comercial](https://terryl.in/pt/blog/omnivoice-voice-cloning) |

## O que faz

- Clona uma voz a partir de uma gravação curta e da transcrição exata dela.
- Gera várias tomadas e lê roteiros em JSON offline.
- Salva o áudio bruto e processado, uma prévia `index.html` e um manifest com texto e seeds.
- Confere as palavras com transcrição opcional pelo Whisper.

## Instalação

Claude Code:
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex:
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

Ou simplesmente peça ao seu agente:
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

Para um único projeto, clone em `.claude/skills/glm-tts` (Claude Code) ou `.agents/skills/glm-tts` (Codex) dentro do projeto. Reinicie o agente se o skill não aparecer.

## Uso

Rode `doctor` primeiro. Se precisar instalar, revise o plano antes de aprovar. Para clonar, forneça uma gravação que você tem direito de usar e a transcrição exata dela.

Claude Code:
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (digite `$` em vez de `/`, ou escolha o skill em `/skills`):
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### Ou simplesmente peça

```
Clone minha voz a partir de me.wav com o GLM-TTS (ela diz "Oi, isto é um teste") e diga "Obrigado por jogar!"
Use o GLM-TTS para ler todas as falas de dialogue.json com a minha voz e confira cada palavra
Me dê 3 versões desta fala com o GLM-TTS, em ogg para o Godot
```

| Subcomando | O que faz |
|---|---|
| `doctor` | Verifica sistema, ferramentas, GPU e runtime instalado. |
| `setup` | Mostra a instalação prevista e instala após aprovação. |
| `clone` | Lê o texto com a voz de referência. |
| `codex-rule` | Mostra uma regra que permite ao script acessar a GPU fora do sandbox do Codex. |

Por padrão, a saída vai para `./glm-tts-output/<time>-<name>/` no seu projeto.

## Hardware

Linux x86-64, inclusive Windows via WSL2. Use Vulkan em GPUs Intel ou AMD, CUDA em NVIDIA, ou a CPU. No macOS (Apple Silicon ou Intel), use Metal. Veja [requisitos, configuração do WSL2 e velocidade medida](../references/hardware.md) e [acesso à GPU no Codex](../references/troubleshooting.md#gpu_not_visible).

## O que não faz

- Usar uma voz integrada ou projetada, ou definir a emoção independentemente da referência.
- Ler idiomas além de chinês e inglês.
- Ler de forma confiável frases que misturam chinês e inglês. Veja as [armadilhas de pronúncia](../references/pitfalls.md#text-and-pronunciation) e os modelos relacionados abaixo.

## Licença

- Skill: [MIT](../LICENSE).
- GLM-TTS: o [código Apache-2.0](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) e os [pesos MIT](https://huggingface.co/zai-org/GLM-TTS) permitem uso comercial. Veja os [detalhes de licença](../references/license.md).

## Mais do autor

Ferramentas de IA para desenvolvimento de jogos em 15 idiomas. <https://terryl.in/pt/blog>
