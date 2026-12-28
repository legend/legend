<img src="./dusk.svg" width="100%" alt="luc — a fox watching the sun set over a mountain lake" />

Hi! I’m Luc, a CS student at UNC Chapel Hill. I spend most of my time optimizing LLM inference on my two RTX PRO 6000s. My model releases and evaluations are on [Hugging Face](https://huggingface.co/lovesenko).

### What broke after 7,808 tokens?

I [forked brandonmusic’s GLM-5.3 Flash EXL3 4bpw runtime](https://github.com/legend/glm-5.3-flash-exl3-4bpw) to investigate persistent, previously undiagnosed crashes during long-context inference.

I eventually traced the issue to overlapping KV cache allocations across 12 sparse attention layers. Beyond 7,808 tokens, layers began reading each other’s cached data, causing silent corruption or GPU faults.

I [reworked the cache layout](https://github.com/legend/glm-5.3-flash-exl3-4bpw/blob/main/README-PATCHES.md) to isolate each layer’s memory and resolved several related issues. A workload that consistently crashed within 90 seconds subsequently passed five consecutive stress tests.

### More projects

**[SwiftCloud](https://github.com/legend/swiftcloud)** · A native SoundCloud client I built with Rust and Slint. When a track disappears from your likes, it tells you which one.

**[DeepSeek V4](https://github.com/legend/deepseek-v4-vllm-patches)** · Patches for vLLM and FlashInfer that enable a 4-bit NVFP4 KV cache for sparse attention on Blackwell.

**[Hy3](https://github.com/legend/hy3-sglang-sm120)** · My SGLang setup fits the full 262,144-token KV cache across both GPUs. I measured **100–103 tokens/s** in a separate single-stream test with 512 output tokens.




