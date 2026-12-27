<img src="./dusk.svg" width="100%" alt="luc — a fox watching the sun set over a mountain lake" />

I’m **Luc**, a CS student at **UNC Chapel Hill**. I work on local LLM inference, mostly on two RTX PRO 6000s. My model releases and evaluations are on [Hugging Face](https://huggingface.co/lovesenko).

### What broke after 7,808 tokens?

Short prompts worked fine in my [GLM-5.3 Flash runtime fork](https://github.com/legend/glm-5.3-flash-exl3-4bpw). Longer ones could crash the GPU or produce nonsense. I traced the problem to 12 attention layers with overlapping KV cache regions. Once the first page filled up, one layer could read another’s data.

I [changed the cache layout](https://github.com/legend/glm-5.3-flash-exl3-4bpw/blob/main/README-PATCHES.md) to give each layer its own region and fixed related memory bugs. A stress test that used to crash within 90 seconds passed five times in a row.

### More projects

**[Hy3](https://github.com/legend/hy3-sglang-sm120)** · My SGLang setup fits the full 262,144-token KV cache across both GPUs. I measured **100–103 tokens/s** in a separate single-stream test with 512 output tokens.

**[DeepSeek V4](https://github.com/legend/deepseek-v4-vllm-patches)** · Patches for vLLM and FlashInfer that enable a 4-bit NVFP4 KV cache for sparse attention on Blackwell.

**[SwiftCloud](https://github.com/legend/swiftcloud)** · A native SoundCloud client I built with Rust and Slint. When a track disappears from your likes, it tells you which one.
