# Optimize local model speed

[Guide home](README.md) · [简体中文](Model_Speed.md) · [VRAM reference](OtherModels_gguf.md) · [GPU specifications](Nvidia_GPU_Specification.md)

Use LM STUDIO as an example

<p align="center">
  <img src="./LM%20STUDIO.png" width="800" alt="LM Studio screenshot">
</p>

### Context Length
“Context length” means the maximum number of **tokens** the model can “see” in a single forward/decoding pass (input + generated history).

- A token ≠ a character/word. A rough rule of thumb in English: 
  - **1 token ≈ 4 characters ≈ 0.75 words** (varies by language).
- Going over the limit will result in truncation or an error.
- The larger the number, the longer the text it can handle; but it significantly increases VRAM/RAM and compute.   
  Exceeding the model’s trained or implemented maximum window may also lead to abnormal outputs.

- The larger the model, the more VRAM/RAM the context requires; the longer the window, the more VRAM/RAM it needs. <br>
- As the used context length increases, model capability gradually degrades; beyond the trained/supported window, capability can drop sharply.

### GPU Offload
- Specifies how many layers’ weights and computation are offloaded to the GPU    
  (llama.cpp uses `n_gpu_layers` / `-ngl`; setting ≥ the total number of layers usually means “offload as much as possible to GPU”).

- Putting more layers on GPU can significantly boost throughput, but it is limited by VRAM; any excess still runs on the CPU.

### CPU Thread Pool Size
In LM Studio, this is the number of CPU worker threads allocated to model inference. In SDK/API it corresponds to the `cpuThreads` field (an inference-time parameter, not a load-time parameter).
- **CPU-only inference**: more threads allow more parallelism in GGML/llama.cpp ops, but you’ll quickly hit **memory bandwidth** limits; further increases bring diminishing returns or even slowdowns.

- **With GPU offload (Vulkan/CUDA)**: many weights compute on the GPU, but some ops and sampling still run on the CPU, so `cpuThreads` still matters; however, the CPU is no longer the sole bottleneck, and setting it too high may yield smaller or even negative gains (as reported by the community).
> Set it with respect to the **number of physical cores** (not logical threads/hyper-threads). A value near the physical core count or system suggestion is usually fine.

### Evaluation Batch Size (n_batch)
**Definition**: Evaluation batch size / `evalBatchSize` is how many input tokens are fed to the model and computed **in parallel** in one forward pass.
- Increasing it typically better utilizes parallel compute, improving **throughput/prefill speed**; the trade-off is higher VRAM/RAM use. Batch size mainly affects speed and resource usage; numerical differences can still affect exact outputs.

- **Relation to llama.cpp**: This applies to LM Studio's llama.cpp backend (Apple Silicon also supports [MLX](https://lmstudio.ai/docs/app)). In llama.cpp, `n_batch` (logical batch size) ≈ `evalBatchSize` here. The backend may further split into **`n_ubatch` (micro-batches)** to fit VRAM/RAM, so even if you set `evalBatchSize` high, it may still run in chunks. Hence **raising it doesn’t necessarily yield linear speedups**.
> Start conservatively (512 is a safe starting point on many machines). Watch prompt-processing tokens/s (prefill speed) and responsiveness, then double gradually (512→1024→2048…).

### RoPE Frequency Base
Adjusts the base frequency of Rotary Position Embeddings (RoPE). This advanced setting affects how positional information is encoded. Increasing it is sometimes used to maintain stability at longer contexts (the exact limit depends on model/implementation).
- **If you’re not sure, don’t touch this!**

### RoPE Frequency Scale
A scaling factor for RoPE; changes the “granularity” of positional encoding. Often used in tandem with the above to extend the effective context or for long-context experiments.
- **If you’re not sure, don’t touch this!**

### Offload KV Cache to GPU Memory
Keeps the K/V cache resident in GPU VRAM (instead of system RAM/CPU). This avoids PCIe round-trips when attention reads K/V, usually reducing CPU/RAM pressure and significantly speeding up long-context runs, at the cost of more VRAM usage.
- In v0.3.9, LM Studio exposed this both as a model-load option and a toggle in the GPU settings panel.

### Keep Model in Memory
Prevents an already loaded model from being evicted from system memory, yielding **faster subsequent calls and a snappier experience**; the trade-off is higher RAM usage.

### Try mmap()
Memory-maps weights from disk on demand, which often **speeds up loading and reduces resident memory**; however, if the model exceeds available RAM, frequent page faults can cause slowdowns.
- LM Studio provides this toggle; llama.cpp uses mmap by default and allows disabling it as needed.

### Seed
Controls randomness in sampling to reproduce results; a fixed value helps reproduce outputs, but backend, parallelism and floating-point differences can still affect exact results.

### Flash Attention (optional)
**Definition**: Flash Attention (FA) is an I/O-aware, **exact** attention implementation. By tiling Q·Kᵀ → softmax → ·V on the GPU and keeping intermediates in on-chip SRAM, it drastically reduces HBM (VRAM) traffic and intermediate activations, thus significantly accelerating long sequences/high throughput without approximation.
- Official docs: **Enabling it can reduce memory usage and speed up generation, especially for long sequences.**

- The [llama.cpp feature matrix](https://github.com/ggml-org/llama.cpp/wiki/Feature-matrix) lists Flash Attention support for CUDA, Metal, ROCm, Vulkan and CPU (AVX/AVX2 and ARM NEON); SYCL support is not confirmed there. Availability depends on the model, hardware and backend version.

### K Cache Quantization Type (experimental)
Selects the storage precision/quantization format for the K (Key) cache in attention (corresponds to `type_k`/ggml type in implementations). Quantizing the KV cache can noticeably reduce RAM/VRAM usage with minimal quality loss and sometimes speed benefits; availability and stability vary by backend/hardware.
- Because model quantization is involved, **if you’re not sure, don’t touch this**.

### V Cache Quantization Type (experimental)
Same idea but for the V (Value) cache (implementation field `type_v`). Quantizing both K and V caches is often used for long contexts or small-VRAM GPUs to expand the usable window and lower memory.
- Because model quantization is involved, **if you’re not sure, don’t touch this**.

### Speculative Decoding [LM Studio Article](https://lmstudio.ai/blog/lmstudio-v0.3.10)  
In LM Studio, Speculative Decoding accelerates inference by running two models: a smaller, faster **draft model** first proposes a span of candidate tokens in parallel, then the larger **main model** quickly verifies candidates according to the target model's decoding rule—thus **improving speed without changing the output distribution/quality**.
- The draft model proposes several tokens; the main model evaluates them in parallel. In greedy decoding, candidates are accepted while they match the target's choices. In [standard speculative sampling](https://proceedings.mlr.press/v202/leviathan23a.html), candidates are accepted probabilistically using the draft and target distributions; rejection triggers sampling from a corrected distribution. When all candidates are accepted, the target may emit an additional token. This preserves the target distribution, not necessarily identical sampled text.
  - **Compatibility**: the draft model should share a sufficiently consistent vocabulary/tokenizer with the main model. LM Studio auto-checks this and indicates valid pairings in the UI.
  
- **Pairing tips**: Prefer a smaller model from the **same family** as the draft, for example:  
Llama 3.1 8B ↔ Llama 3.2 1B; Qwen 2.5 14B ↔ Qwen 2.5 0.5B  

- Size ratios (from LM Studio’s guidance)

| Main model size | Suggested draft size |
|---|---:|
| 3–7B | ≤ 1B |
| 14B | ≤ 3B |
| 32B | ≤ 7B |
| | **If acceptance rate is OK <br>smaller draft is better** |

- **API usage**: The local server supports this too; set the draft model in the server UI, or add a `draft_model` field in your request.
> Why speed is **sometimes very fast** and **sometimes only moderate**:
> 1. The smaller the draft model is **relative** to the main model, the better/faster.
> 2. The draft’s **acceptance rate** for the current prompt needs to be high. Smaller draft + higher acceptance → bigger speedup.
> 3. **Prompt-dependent**: factual/structured tasks (e.g., formulas/code) are easier for the main model to accept in long spans; open-ended creative writing branches a lot, causing more rejections and smaller gains.
> 4. **Resource trade-off**: running two models increases VRAM/RAM and compute; if the draft is too large or acceptance is low, it can even be slower.
