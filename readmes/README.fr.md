# glm-tts

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Français** · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

Un skill non officiel pour Claude Code et OpenAI Codex qui clone une voix en local, en chinois ou en anglais, avec GLM-TTS de Z.ai et [audio.cpp](https://github.com/0xShug0/audio.cpp).

## Articles liés

- Test du modèle: [GLM-TTS à l’essai : le clonage de voix](https://terryl.in/fr/blog/glm-tts-voice-cloning)
- Comparatif des voix intégrées TTS: [Synthèse vocale gratuite : les voix intégrées de 12 modèles](https://terryl.in/fr/blog/open-source-tts-builtin-voices)
- Comparatif du clonage vocal: [Clonage de voix en local avec 11 modèles open source gratuits](https://terryl.in/fr/blog/open-source-tts-voice-cloning)

## Dépôts liés

| Dépôt | Modèle | Article de test |
|---|---|---|
| [voxcpm2-tts](https://github.com/terrylinooo/voxcpm2-tts) | VoxCPM2 | [J’ai testé le clonage de voix gratuit de VoxCPM2 en franglais](https://terryl.in/fr/blog/voxcpm2-voice-cloning) |
| [kokoro-tts](https://github.com/terrylinooo/kokoro-tts) | Kokoro | [Voix IA gratuite pour vos jeux : Kokoro TTS, open source](https://terryl.in/fr/blog/open-source-tts-game-voice) |
| [ming-tts](https://github.com/terrylinooo/ming-tts) | Ming 3.0 TTS | [Ming 3.0 TTS à l’essai : le clonage de voix en français](https://terryl.in/fr/blog/ming-tts-voice-cloning) |
| [fish-drama3-tts](https://github.com/terrylinooo/fish-drama3-tts) | Fish Audio Drama 3 | [Fish Audio Drama 3 : clonage de voix sans GPU dédié](https://terryl.in/fr/blog/fish-audio-drama-3) |
| [cosyvoice3-tts](https://github.com/terrylinooo/cosyvoice3-tts) | CosyVoice 3 | [CosyVoice 3 : clonage de voix IA gratuit, même sur CPU](https://terryl.in/fr/blog/cosyvoice-3-voice-cloning) |
| [bluemagpie-tts](https://github.com/terrylinooo/bluemagpie-tts) | BlueMagpie-TTS | — |
| [qwen3-tts](https://github.com/terrylinooo/qwen3-tts) | Qwen3-TTS | [Qwen3-TTS : clonage de voix, ~8 s/phrase sur GPU Intel](https://terryl.in/fr/blog/qwen3-tts-intel-gpu) |
| [chatterbox-tts](https://github.com/terrylinooo/chatterbox-tts) | Chatterbox | [Chatterbox TTS testé : clonage de voix IA gratuit sur CPU](https://terryl.in/fr/blog/chatterbox-voice-cloning) |
| [glm-tts](https://github.com/terrylinooo/glm-tts) ⭐ | GLM-TTS | [GLM-TTS à l’essai : le clonage de voix](https://terryl.in/fr/blog/glm-tts-voice-cloning) |
| [indextts2-tts](https://github.com/terrylinooo/indextts2-tts) | IndexTTS-2.5 | [Clonage vocal avec IndexTTS 2.5 : usage commercial gratuit](https://terryl.in/fr/blog/indextts-2-5-voice-cloning) |
| [omnivoice-tts](https://github.com/terrylinooo/omnivoice-tts) | OmniVoice | [Clonage de voix OmniVoice : 646 langues, TTS non commercial](https://terryl.in/fr/blog/omnivoice-voice-cloning) |

## Fonctionnalités

- Clone une voix à partir d'un court enregistrement et de sa transcription exacte.
- Génère plusieurs prises et lit des scripts JSON hors ligne.
- Enregistre l'audio brut et traité, un aperçu `index.html` et un manifest avec le texte et les seeds.
- Vérifie les mots avec une transcription Whisper optionnelle.

## Installation

Claude Code :
```
git clone https://github.com/terrylinooo/glm-tts ~/.claude/skills/glm-tts
```

Codex :
```
git clone https://github.com/terrylinooo/glm-tts ~/.agents/skills/glm-tts
```

Ou dites-le simplement à votre agent :
```
Install this skill: https://github.com/terrylinooo/glm-tts
```

Pour un seul projet, clonez dans `.claude/skills/glm-tts` (Claude Code) ou `.agents/skills/glm-tts` (Codex) à l'intérieur du projet. Redémarrez l'agent si le skill n'apparaît pas.

## Utilisation

Lancez d'abord `doctor`. Si une installation est nécessaire, relisez son plan avant de l'approuver. Pour le clonage, fournissez un enregistrement que vous avez le droit d'utiliser et sa transcription exacte.

Claude Code :
```
/glm-tts doctor
/glm-tts setup
/glm-tts clone Welcome to the lunar base.
/glm-tts clone 歡迎來到月球基地。 3 versions
```

Codex (tapez `$` au lieu de `/`, ou choisissez le skill avec `/skills`) :
```
$glm-tts doctor
$glm-tts setup
$glm-tts clone Welcome to the lunar base.
$glm-tts clone 歡迎來到月球基地。 3 versions
```

### Ou demandez simplement

```
Clone ma voix à partir de me.wav avec GLM-TTS (on y entend « Salut, ceci est un test ») et dis « Merci d'avoir joué ! »
Avec GLM-TTS, lis chaque réplique de dialogue.json avec ma voix et vérifie chaque mot
Donne-moi 3 versions de cette réplique avec GLM-TTS, en ogg pour Godot
```

| Sous-commande | Rôle |
|---|---|
| `doctor` | Vérifie le système, les outils, le GPU et le runtime installé. |
| `setup` | Affiche l'installation prévue, puis installe après accord. |
| `clone` | Lit le texte avec la voix de référence. |
| `codex-rule` | Affiche une règle qui permet au script d'accéder au GPU hors du sandbox de Codex. |

Par défaut, la sortie va dans `./glm-tts-output/<time>-<name>/` de votre projet.

## Matériel

Linux x86-64, y compris Windows via WSL2. Utilisez Vulkan sur GPU Intel ou AMD, CUDA sur NVIDIA, ou le CPU. Sous macOS (Apple Silicon ou Intel), utilisez Metal. Voir [prérequis, configuration WSL2 et vitesse mesurée](../references/hardware.md) et [accès au GPU dans Codex](../references/troubleshooting.md#gpu_not_visible).

## Limites

- Utiliser une voix intégrée ou conçue, ou régler l'émotion indépendamment de la référence.
- Lire d'autres langues que le chinois et l'anglais.
- Lire de façon fiable des phrases mêlant chinois et anglais. Voir les [pièges de prononciation](../references/pitfalls.md#text-and-pronunciation) et les modèles associés ci-dessous.

## Licence

- Skill : [MIT](../LICENSE).
- GLM-TTS : le [code Apache-2.0](https://github.com/zai-org/GLM-TTS/blob/main/LICENSE) et les [poids MIT](https://huggingface.co/zai-org/GLM-TTS) autorisent l'usage commercial. Voir les [détails de licence](../references/license.md).

## Du même auteur

Outils d'IA pour le développement de jeux, en 15 langues. <https://terryl.in/fr/blog>
