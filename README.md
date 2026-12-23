# Atlas Expert Analyzer

**How well does your local model hold up after 30 minutes?** Atlas measures generation speed and checks whether repeated responses match a reference. Run a GGUF model on CPU, Vulkan GPU or both, then inspect individual runs for slowdowns and output changes.

[Explore the results in English](https://atlas-local-ai.driedmandrill256.chatgpt.site/?lang=en) · [Open the interactive demo](https://atlas-local-ai.driedmandrill256.chatgpt.site/demo.html) · [Report an issue](https://github.com/tramevio/atlas-ai/issues/new)

## Windows x64 · v1.9.0

[Download the installer](https://atlas-local-ai.driedmandrill256.chatgpt.site/Atlas-v1.9-Setup-x64.exe) or [get the portable ZIP](https://atlas-local-ai.driedmandrill256.chatgpt.site/Atlas-v1.9-Windows-x64.zip). The installer is unsigned and Windows may display a warning. Compare your download with the SHA-256 values below.

| File | SHA-256 |
| --- | --- |
| Installer | 4c22b1ad4f618844e966abafb933d8074cebcad29f85ad7004fa2cb1981f0a6c |
| Portable ZIP | 5b6c56bcb6b445467a28a2270f610f5482ee8f4b43e495ac458f02fa9d40ea93 |

You need Windows x64, AVX2/FMA, WebView2, .NET Framework 4.8 and Visual C++ x64 with OpenMP. Supply your own GGUF weights and LM Studio llama.cpp engines. The app and demo use French labels. The web demo lets you explore recorded sessions. New hardware tests run in the desktop app.

## Try it in three steps

1. Open **Stability Center** and select a local model. Start with one minute on CPU or Vulkan.
2. Repeat with the same model, prompt, context and power source. Change one setting at a time.
3. Compare median tokens per second, the throughput trace and response fingerprints. Matching fingerprints tell you about repeatability, not factual accuracy.

## A slowdown the median missed

In a 30-minute OLMoE session on AC power, all 487 responses matched the reference. Median throughput was 40.24 tokens/s. Between 05:31 and 05:50, five overlapping alerts flagged a drop of more than 20% in the three-run rolling median relative to the first three runs. The trace alone cannot identify the cause.

A [separate five-model test](https://atlas-local-ai.driedmandrill256.chatgpt.site/rapport.html) recorded 38 generations on battery with an Intel Core Ultra 9 285H, Intel Arc Pro 140T and 64 GB RAM. [Download the raw measurements](https://atlas-local-ai.driedmandrill256.chatgpt.site/mesures.json).

## Feedback

This repository hosts release information and issue reports. Application source code is not included. When reporting a problem, include your Atlas version, CPU, GPU, RAM, model and quantization, backend, power mode, expected result and steps to reproduce. Remove personal paths, private prompts and credentials before attaching anything.
