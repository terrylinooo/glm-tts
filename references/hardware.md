# Hardware and backends

Requires Linux x86-64 or macOS, Python 3.9+, `git`, `cmake`, `ffmpeg` and OpenCC for Chinese. Setup builds [audio.cpp](https://github.com/0xShug0/audio.cpp) in a few minutes and downloads the 5.14 GB Q8 GGUF (Llama component in F16). For the official Python release, see [zai-org/GLM-TTS](https://github.com/zai-org/GLM-TTS).

| `setup --backend` | Hardware and requirements |
|---|---|
| `auto` (default) | Metal on macOS. On Linux, CUDA if NVIDIA and `nvcc` are detected, otherwise Vulkan if a GPU is detected, otherwise CPU. |
| `vulkan` | Intel or AMD GPU, integrated or dedicated. Needs `glslc` (shaderc) and Vulkan headers or the LunarG SDK. Pass `--backend vulkan` when building manually to override audio.cpp's CUDA auto-selection. |
| `cuda` | NVIDIA GPU with the CUDA Toolkit (`nvcc`). |
| `cpu` | x86-64 Linux CPU. |
| `metal` | macOS on Apple Silicon or Intel, Xcode Command Line Tools. |

Vulkan took about 16–30 seconds per line, including model load, on an Intel Core Ultra 5 laptop iGPU. A batch (`--jobs`) loads the model once per take.

## macOS

Apple Silicon or Intel Macs run audio.cpp with the Metal backend (`--backend metal`, chosen by `doctor`). Install the build tools:

```bash
xcode-select --install
brew install cmake ffmpeg opencc
```

Setup builds `audiocpp_cli` with `scripts/build_metal.sh --deployment-build --model-set custom --models glm_tts --target audiocpp_cli` into `build/macos-metal-release`. A Homebrew install of audio.cpp is reused when present:

```bash
brew tap 0xShug0/audio-cpp
brew trust 0xShug0/audio-cpp
brew install audio-cpp
```

## Windows

Run `wsl --install` in PowerShell and restart. In Ubuntu, install the tools and your agent:

```sh
sudo apt update && sudo apt install -y git cmake build-essential ffmpeg python3 opencc
```

Install the skill and run Claude Code or Codex inside Ubuntu. See [Install](../README.md#install).

## Runtime paths

- Runtime: `~/.local/share/glm-tts` (`GLM_TTS_HOME`).
- Checkout: `<runtime>/audio.cpp` (`AUDIOCPP_HOME`). Shared builds keep existing models when setup adds `glm_tts`.
- GGUF under the checkout: `models/GLM-TTS-Q8/Text to audio (TTS)/GLM-TTS_Q8.gguf` (`GLM_MODEL`). Quote the path.
- `--with-whisper` adds faster-whisper and the default `large-v3` model (~3.1 GB in the Hugging Face cache). Override the Python at `<runtime>/venv-whisper/bin/python` with `WHISPER_PYTHON` and the model with `WHISPER_MODEL`.
