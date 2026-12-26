# Android AICore & ML Kit GenAI Reference

PAIOS communicates with Google's on-device Gemini Nano runtime through **Android AICore** and the **ML Kit GenAI Prompt API (`com.google.mlkit:genai-prompt:1.0.0` GA)**.

> [!TIP]
> **Device without AI Core or unlocked bootloader?** PAIOS also includes an optional **Local GGUF & Vulkan Engine (`llama.cpp`)** that runs on any ARM64 Android 13+ (`minSdk 33`) device—see **[Local GGUF & Vulkan Engine](Local-GGUF-and-Vulkan-Engine)**.

---

## Official Links

- **Android AICore on Google Play**: [`com.google.android.aicore`](https://play.google.com/store/apps/details?id=com.google.android.aicore)
- **Android Gemini Nano & ML Kit GenAI Overview**: [developer.android.com/ai/gemini-nano/ml-kit-genai](https://developer.android.com/ai/gemini-nano/ml-kit-genai)
- **ML Kit GenAI Prompt API Guide**: [developers.google.com/ml-kit/genai/prompt/android](https://developers.google.com/ml-kit/genai/prompt/android)

---

## Detailed Wiki Guides

- [Supported Devices & AICore Error Taxonomy](Supported-Devices-and-AICore-Errors) — Qualified Pixel, Samsung Galaxy, Xiaomi, and Motorola hardware, Developer Options / Persistent Mode setup, and verified `GenAiException.ErrorCode` recovery (`-101`, `9`, `12`, `4`/`11`, `27`, `30`, `8`/`16`, `601`, `606`).
- [Architecture & Model Variants](Architecture-and-Model-Variants) — How PAIOS uses ML Kit GenAI `1.0.0` GA APIs (`warmup()`, `PromptPrefix`, native `ImagePart`, `countTokens`, `getAvailableFeatures()`, `FunctionCall`), Nano `v3` vs `v4`, Local GGUF fallback, and the continuation/reliability pipeline.
- [Local GGUF & Vulkan Engine](Local-GGUF-and-Vulkan-Engine) — Optional `llama.cpp` backend (`libpaios_llama.so`) with ARM64 SIMD CPU, opt-in Vulkan GPU, Tensor G6 NPU, and `2K–65K` context windows.
- [Offline Tooling & Built-in Documentation](Offline-Tooling-and-Documentation) — How PAIOS bundles all 22 official Google ML Kit GenAI `.md.txt` guides + the hardware/error matrix for `0ms` offline access and RAG.
