# Troubleshooting

- **Missing build or model.** Follow the [setup approval workflow](../SKILL.md#check-and-set-up). For an existing checkout set `AUDIOCPP_HOME`. For a custom layout use `AUDIOCPP_CLI` and `GLM_MODEL`. Set `AUDIOCPP_BACKEND` if the CLI uses a backend other than the default `vulkan`.
- **Vulkan build fails.** On Arch run `pacman -S shaderc vulkan-headers vulkan-icd-loader`. On Ubuntu run `apt install glslc libvulkan-dev`. Or point `VULKAN_SDK` at the LunarG SDK so setup uses its `include`, `lib` and `bin`.
- **Build fails after an audio.cpp update.** Retry with known-good commit `d09b2d78`. Fetch it if the shallow clone lacks it, run `git -C <audio.cpp> checkout d09b2d78`, then follow the setup workflow again.
- **OpenCC is required.** Run `pip install opencc`, `pacman -S opencc` (Arch) or `apt install opencc` (Ubuntu).
- **Wrong or extra words.** Check the transcript (`--ref-text "..."` or `--ref-text-file ref.txt`) and see [Pitfalls](pitfalls.md#text-and-pronunciation).
- **Verification skipped or failed.** Follow the setup workflow with `setup --with-whisper` or configure `WHISPER_PYTHON` with faster-whisper and cached weights for offline use. faster-whisper 1.2 needs `av<16`.
- **Reference conversion fails or only raw WAV is produced.** Ensure ffmpeg is available and can read the reference. The script uses it to convert the reference to mono WAV. Check `--no-post` and `--formats` for export settings.

## GPU_NOT_VISIBLE

If the command works in a normal terminal, the agent sandbox may be hiding the GPU. Approve running outside the sandbox or use `--backend cpu` if `doctor` lists a CPU build.

For recurring use in Codex, print the rule for this script. From the skill directory run `python3 scripts/glm_tts.py codex-rule`, or use the installed path:

```sh
python3 ~/.agents/skills/glm-tts/scripts/glm_tts.py codex-rule
```

To allow the script to run outside the sandbox without prompting, save the output to `~/.codex/rules/glm-tts.rules` and restart Codex.
