[English guide](README.md) · [中文指南](READMECN.md) · [GPU specifications / 显卡规格](Nvidia_GPU_Specification.md)

**Contents / 目录**
- [Practical quantization and memory guide](#practical-quantization-and-memory-guide) · [量化与显存实用指南](#量化与显存实用指南)
1. **LLM VRAM USAGE LISTS**/**LLM 显存使用表**
2. **[GGUF Quantization Types & Relative Quality/GGUF 量化类型与相对质量](https://github.com/CYBIRD-D/How-to-Choose-your-LLM-Model-for-translation/blob/main/OtherModels_gguf.md#gguf-quantization-types--relative-quality-eng-down-below--gguf-%E9%87%8F%E5%8C%96%E7%B1%BB%E5%9E%8B%E4%B8%8E%E7%9B%B8%E5%AF%B9%E8%B4%A8%E9%87%8F)**
- [**Nvidia GPU Specification**](Nvidia_GPU_Specification.md)
3. [**Local LLMS Collection For Translate**](https://github.com/CYBIRD-D/Local-LLMs-Collection-For-Translation)

> Note: Some finetune models may have different size compared to their base models. <br>
> For translation task, quantizations above `Q5` usually no noticing quality loss. <br>
> For llama.cpp, some visual models are seperated as **two gguf file**, you may block the visual one to save vram.

```mermaid
flowchart TD
    A["Backend & Model Compatibility"] --> B{"Inference Mode"}

    B --> C["Full GPU Offload"]
    B --> D["CPU + GPU Hybrid"]
    B --> E["Unified Memory"]

    C --> C1["VRAM Capacity"]
    C1 --> C2["VRAM Bandwidth + GPU Compute"]
    C2 --> C3["RAM / CPU: Secondary"]

    D --> D1["VRAM + RAM Capacity"]
    D1 --> D2["RAM Bandwidth + CPU/GPU Compute"]
    D2 --> D3["PCIe / Interconnect"]

    E --> E1["Usable Memory Capacity"]
    E1 --> E2["Memory Bandwidth + GPU Compute"]
    E2 --> E3["Backend Optimisation"]
```

# LLM VRAM USAGE LISTS <br> LLM 显存使用表 
> 小模型一般对于**CPU有优化**，可以查看具体模型卡页面是否有优化/纯用CPU跑试试 <br>
 Small models are generally **optimized for the CPU**, check official model card/try offload to cpu to test speed.

## CPU Only or less than 2/3G VRAM

### Gemma3-270M（GGUF）

| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q8_0 | 292 MB | ≥ 1 GB |
| Q8_K_XL | 471 MB | ≥ 1 GB |
| F16 | 543 MB | ≥ 1 GB |

### LFM2-700M (GGUF)

| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q5_K_M | 538 MB | ≥ 1 GB |
| Q6_K | 612 MB | ≥ 1 GB |
| Q8 | 792 MB | ≥ 1~2 GB |
| F16 | 1.49 GB | ≥ 2 GB |

### LFM2-1.2B (GGUF)

| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q5_K_M | 843 MB | ≥ 2 GB |
| Q6_K | 963 MB | ≥ 2 GB |
| Q8 | 1.25 GB | ≥ 2 GB |
| F16 | 2.34 GB | ≥ 3 GB |

## 4G~8G VRAM

### Qwen3-4B（GGUF）

| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q4_K_M | 2.5 GB | ≥ 3~4 GB |
| Q5_K_M | 2.89 GB | ≥ 4 GB |
| Q6_K | 3.31 GB | ≥ 4~6 GB |
| Q8_0 | 4.28 GB | ≥ 6 GB |

### Gemma-3n-E4B-it (8B total / 4B effective)*（GGUF）

| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q4_K_M | 4.24 GB | ≥ 6 GB |
| Q5_K_M | 4.95 GB | ≥ 6 GB |
| Q6_K | 5.7 GB | ≥ 6~8 GB |
| Q8_0 | 7.35 GB | ≥ 8 GB |

\* Good for CPU. [Gemma 3n parameter counts](https://huggingface.co/blog/gemma3n).

### Qwen3-8B（GGUF）

| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q4_K_M | 5.03 GB | ≥ 6 GB |
| Q5_0 | 5.72 GB | ≥ 7~8 GB |
| Q5_K_M | 5.85 GB | ≥ 7~8 GB |
| Q6_K | 6.73 GB | ≥ 8 GB |
| Q8_0 | 8.71 GB | ≥ 10~12 GB |

## 12~16G VRAM

### Gemma-3-12b-it（GGUF）
| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q4_K_M | 7.3 GB | ≥ 10~12 GB |
| Q5_K_S | 8.23 GB | ≥ 10~12 GB |
| Q5_K_M | 8.44 GB | ≥ 10~12 GB |
| Q6_K | 9.66 GB | ≥ 12~16 GB |
| Q8_0 | 12.5 GB | ≥ 16 GB |

### Qwen3-14B（GGUF）
| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q4_K_M | 9.00 GB | ≥ 11~12 GB |
| Q5_0 | 10.3 GB | ≥ 12 GB |
| Q5_K_M | 10.5 GB | ≥ 12 GB |
| Q6_K | 12.1 GB | ≥ 14~16 GB |
| Q8_0 | 15.7 GB | ≥ 18~20 GB |

## 20G VRAM and Above

### Gemma3-27B-it（GGUF）

| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q4_K_M | 16.5 GB | ≥ 20 GB |
| Q5_K_M | 19.3 GB | ≥ 24 GB |
| Q6_K | 22.2 GB | ≥ 24 GB |
| Q8_0 | 28.7 GB | ≥ 32 GB |
> gemma-3-27b-it-qat-q4_0 (17.2 GB) （better）>>> usual 4bit version.

### Qwen3-32B（GGUF）

| 量化<br>Quantization | 模型文件大小<br>Model file size | 推荐显存（仅权重+余量）<br>Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q4_K_M | 19.8 GB | ≥ 24 GB |
| Q5_K_M | 23.2 GB | ≥ 32* GB |
| Q6_K | 26.9 GB | ≥ 32 GB |
| Q8_0 | 34.8 GB | ≥ Work Station(工作站)/Mac/AMD AI MAX |

\* Among consumer GeForce cards as of August 2025, the RTX 5090 / 5090 D (32GB variants) provided 32GB; workstation GPUs also offered 32GB or more. (**NOT INCLUDED DIY VERSION**)

## For Mac (M series Pro/Max/Ultra) <br> NVIDIA WORKSTATION <br> GPU Server

### Hermes-4-70B (Llama 3.1 70B) (GGUF)

| 量化<br>Quantization | 模型文件大小<br>Model file size | 
|---|---:|
| Q4_K_M | 42.5 GB | 
| Q5_K_M | 49.9 GB | 
| Q6_K | 57.9 GB |
| Q8_0 | 75 GB |

### GLM-4.5-Air (110B) （GGUF）

| 量化<br>Quantization | 模型文件大小<br>Model file size | 
|---|---:|
| Q4_K_M | 72.9 GB | 
| Q5_K_S | 78.3 GB | 
| Q5_K_M | 83.4 GB | 
| Q6_K | 99 GB |
| Q8_0 | 117 GB |

### Qwen3-235B-A22B （GGUF）

| 量化<br>Quantization | 模型文件大小<br>Model file size | 
|---|---:|
| Q4_K_M | 142 GB | 
| Q5_K_M | 167 GB | 
| Q6_K | 193 GB |
| Q8_0 | 250 GB |

### GLM-4.6 （357B) （GGUF）

| 量化<br>Quantization | 模型文件大小<br>Model file size | 
|---|---:|
| Q4_K_M | 216 GB | 
| Q5_K_S | 246 GB | 
| Q5_K_M | 253 GB | 
| Q6_K | 293 GB |
| Q8_0 | 379 GB |

## Practical quantization and memory guide

[简体中文](#量化与显存实用指南) · [Existing GGUF quality table](#gguf-quantization-types--relative-quality)

This section focuses on local translation on **Windows and Apple Silicon Macs**, rather than server-specific deployment formats.

### GGUF vs MLX

| Model distribution | Typical platform / runtime | What to check |
|---|---|---|
| GGUF | Windows: llama.cpp (CUDA, Vulkan or compatible AMD/Intel backend); Mac: llama.cpp / Metal | Architecture support, quantization type, total GGUF file size and offload options |
| MLX model (usually safetensors + config.json) | Apple Silicon: MLX / MLX-LM; compatible LM Studio MLX runtime | Architecture support, weight bits, group size, quantization method and total weight file size |

GGUF is a file format, not a single quantization method. MLX is an array/ML framework; MLX models commonly use its own quantized weight representation. A GGUF model and an MLX 4-bit model are not interchangeable just because both are called 4-bit. On Mac, compare both when the model and runtime support them. On Windows, GGUF is the main focus of this guide.

### GGUF quantization beyond the basic table

| Type / label | What it means | Practical use |
|---|---|---|
| Q4_K_M / Q5_K_M / Q6_K / Q8_0 | Common GGUF presets; see the existing quality table below | Use as familiar baselines for comparing size and translation quality |
| IQ4_XS / IQ4_NL | Non-linear I-Quant tensor types (base 4.25 / 4.5 bpw respectively); a model can contain other tensor types too | Alternatives when memory is tight; compare actual speed and output |
| IQ3_S / IQ3_M / IQ2 variants | Lower-bit I-Quant types or mixed presets | Consider mainly when a larger model cannot fit otherwise; test for omissions, mistranslation and formatting errors |
| imatrix | Importance statistics collected using calibration text during quantization | Can guide quantization towards preserving important weights; can also be used with K-Quants |
| UD-… / …_XL | Example: Unsloth UD-Q4_K_XL; publisher-specific mixed-precision GGUF recipes | Compare actual file size, calibration, tests and runtime support, not the name alone |
| QAT | Quantization-aware training, where training accounts for low-precision representation | Can reduce quality loss; does not itself specify the inference format or guarantee faster inference |

**imatrix is not a separate file format or a bit depth.** It is used while creating the quantized model; the inference user normally only downloads the resulting GGUF. Mixed-precision releases may retain attention, embeddings or sensitive layers at higher precision, or use different expert precisions. In this context, dynamic quantization refers to the publisher choosing quantization per tensor/layer during model conversion, not necessarily changing weight precision during every inference.

IQ and UD names do not guarantee that a particular file is faster or better at translation than a K-Quant. Backend kernels and calibration data matter. Compare the same source model/revision on the same language pair and device.

Sources: [llama.cpp quantization guide](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md) · [Importance matrix](https://github.com/ggml-org/llama.cpp/blob/master/tools/imatrix/README.md) · [Perplexity / KLD examples](https://github.com/ggml-org/llama.cpp/blob/master/tools/perplexity/README.md) · [Unsloth Dynamic GGUF methodology](https://unsloth.ai/blog/dynamic-v2).

### MLX quantization on Mac

Common MLX releases are labelled 4-bit, 5-bit, 6-bit or 8-bit. A 4-bit model can be a starting point when unified memory is limited; use higher precision when memory allows and the model benefits from it. Check the model's configuration (bits, group size, quantization mode and any per-layer overrides). Scales, biases and unquantized tensors add overhead; smaller groups can increase overhead. MLX-LM also supports learned and mixed-precision methods. Do not equate MLX 4-bit directly with GGUF Q4_K_M.

See [MLX-LM](https://github.com/ml-explore/mlx-lm) and [learned quantization](https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/LEARNED_QUANTS.md).

### Estimating memory before downloading

**1. Weights:** use the actual combined weight file size if available (include all GGUF shards; include a vision projector only if used). Otherwise estimate:

```text
Weight size (GB) ≈ total parameters (billions) × effective bpw / 8
Weight size (GiB) = weight bytes / 1,073,741,824
1 GB = 1,000,000,000 bytes; 1 GiB = 1,073,741,824 bytes
```

Use whole-model effective bpw, not merely the nominal quantization bits. A file may include metadata or optional components; file size is an approximation, not an exact allocation measurement.

**2. KV cache:** for a conventional Transformer with uniform full-attention layers, equal K/V head dimensions and the same uncompressed K/V precision:

```text
KV bytes ≈ 2 × attention layers × cached tokens × KV heads
           × head dimension × bytes per element
```

For example, 32 layers, 8 KV heads, head dimension 128, 4,096 cached tokens and FP16 (2 bytes) need about 512 MiB for one sequence; 8,192 tokens need about 1 GiB. GQA uses KV heads, not the number of query heads. Hybrid attention/recurrent architectures, sliding-window attention, different K/V dimensions, cache padding, quantized cache metadata and multiple sequences require architecture/runtime-specific estimates. Some runtimes allocate memory based on configured maximum context, not only tokens already generated.

**3. Runtime overhead:** add GPU-resident weights, GPU-resident cache, compute buffers (affected by batch size and backend), expert cache if enabled, and other GPU allocations. Leave capacity for the OS/display/apps. Do not add the same weights twice if already counted in a runtime's memory report.

Example (illustrative, not a measured recommendation): a 5.03 GB GGUF is about 4.68 GiB. With the 512 MiB example cache and an assumed 1 GiB of other overhead, it would use about 6.18 GiB before any separate system/display usage. A longer context or different model may need more. A fixed extra 1 GB is only an initial rule of thumb.

### Dense, MoE and memory placement

| Architecture | Weight capacity | Speed considerations |
|---|---|---|
| Dense (e.g. 8B) | All weights for the model | Most weights participate in each token; memory bandwidth and compute matter |
| MoE (e.g. 30B-A3B) | Based on total 30B weights, not 3B | Active experts reduce computation per token, but routing, shared layers, memory traffic and placement still matter |
| Hybrid attention / recurrent | Model-specific | Cache/state size and scaling with context differ from ordinary full attention |

For illustration, a 30B-A3B model at 4.8 effective bpw has roughly 18 GB (16.76 GiB) of weights, not 1.8 GB. It may still run on a smaller GPU with sufficient system RAM and supported expert placement/cache options.

| Inference mode | Practical memory considerations |
|---|---|
| Full GPU offload | Fit weights, KV cache and buffers within usable VRAM; usually a good starting point for speed |
| CPU + GPU hybrid | Some weights/cache are stored or computed in system RAM; CPU/RAM bandwidth and interconnect can limit speed |
| MoE expert offload | Keep selected expert tensors in CPU memory, retain other tensors on GPU; the computation path depends on the backend |
| Expert cache | A supported engine can cache host experts in VRAM, reducing repeated transfers on hits. Reserve extra VRAM; misses, routing and cache size affect speed. It is not the KV cache |
| Apple Silicon unified memory | CPU/GPU share physical memory. Do not add advertised RAM and GPU memory together. Leave room for macOS and apps; the usable GPU working set varies by device and system |

Windows shared GPU memory is system RAM, not extra dedicated VRAM of equivalent bandwidth. Avoid treating automatic paging as the same thing as configured CPU/ GPU offload. A model fitting in combined memory is not a guarantee of usable translation speed.

Sources: [llama.cpp server options](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) · [MoE expert cache](https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md) · [LM Studio load settings](https://lmstudio.ai/docs/developer/rest/load) · [Apple Metal working-set guidance](https://developer.apple.com/documentation/metal/mtldevice/recommendedmaxworkingsetsize).

### A quick practical checklist

1. Check the model architecture and supported runtime before downloading.
2. Compare the actual file size against available memory, including context and cache.
3. Start with a moderate context length; use the existing quantization table as a baseline.
4. For MoE, test expert placement/cache separately from normal layer offload.
5. Verify actual memory use and translation throughput with a representative passage and glossary; compare the same prompt, context and generation settings.

See [local speed optimization](Model_Speed_EN.md) for more settings.

## 量化与显存实用指南

[English](#practical-quantization-and-memory-guide) · [现有 GGUF 量化质量表](#gguf-quantization-types--relative-quality-eng-down-below--gguf-量化类型与相对质量)

本节主要面向 **Windows 和 Apple Silicon Mac** 的本地翻译场景，不展开服务器专用量化格式。

### GGUF 与 MLX

| 模型形式 | 常用平台 / 后端 | 需要关注 |
|---|---|---|
| GGUF | Windows：llama.cpp（CUDA、Vulkan 或兼容的 AMD/Intel 后端）；Mac：llama.cpp / Metal | 架构兼容性、量化类型、文件总大小、卸载方式 |
| MLX 模型（通常为 safetensors + config.json） | Apple Silicon：MLX / MLX-LM、兼容的 LM Studio MLX 后端 | 模型架构、位宽、group size、量化方式、权重文件总大小 |

GGUF 是文件格式，不是单一种量化方法；MLX 是数组计算与机器学习框架，其模型通常使用 MLX 对应的量化权重表示。GGUF 和 MLX 都有 4-bit 模型，但不能直接互换或视作相同量化。Mac 可在兼容的情况下对比两种后端；Windows 主要关注 GGUF。

### GGUF 常见量化与进阶版本

| 类型 / 标签 | 含义 | 使用场景 |
|---|---|---|
| Q4_K_M / Q5_K_M / Q6_K / Q8_0 | 常见 GGUF 量化方案，具体见下方现有质量表 | 作为模型大小和翻译质量对比的基准 |
| IQ4_XS / IQ4_NL | 非线性 I-Quant 张量类型，基础 bpw 分别为 4.25 / 4.5；模型也可能包含其他精度张量 | 显存紧张时的备选，需实测速度与输出 |
| IQ3_S / IQ3_M / IQ2 系列 | 更低位宽的 I-Quant 类型或混合方案 | 主要在较大模型无法装入时考虑，注意漏译、错译和格式问题 |
| imatrix（重要性矩阵） | 量化时通过校准文本收集的重要性统计 | 可帮助保留重要权重，K-Quant 也能使用 imatrix |
| UD-… / …_XL | 例如 Unsloth UD-Q4_K_XL，发布者自定义混合精度 GGUF 方案 | 比较实际大小、校准数据、测试及兼容性，而非只看命名 |
| QAT（量化感知训练） | 训练过程中考虑低精度表示 | 可降低量化质量损失，本身不指定推理格式，也不保证速度更快 |

**imatrix 不是独立文件格式或量化位宽**，它在制作量化权重时使用，普通推理用户通常只需下载生成的 GGUF。混合精度方案可将注意力层、embedding、敏感层或特定专家保留在较高精度。这里的 Dynamic Quantization 指发布者在转换权重时选择不同张量/层的精度，不一定是在每次推理过程中动态改变位宽。

IQ 或 UD 并不保证一定比 K-Quant 更快或翻译效果更好。实际结果取决于后端算子、校准语料等。建议对同一源模型/版本，在自己的语言对和设备上测试。

参考：[llama.cpp 量化指南](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md) · [imatrix](https://github.com/ggml-org/llama.cpp/blob/master/tools/imatrix/README.md) · [困惑度/KLD 测试](https://github.com/ggml-org/llama.cpp/blob/master/tools/perplexity/README.md) · [Unsloth Dynamic GGUF 方法](https://unsloth.ai/blog/dynamic-v2)。

### Mac 常见 MLX 量化

MLX 模型常见 4-bit、5-bit、6-bit、8-bit 标注。统一内存有限时可从 4-bit 开始，空间充足且质量有收益时可尝试更高精度。注意 config 中的 bits、group size、量化模式和各层单独配置；缩放系数、偏置及未量化张量会带来额外占用，较小的 group size 也可能增加开销。MLX-LM 支持学习式量化及混合精度方案。不要将 MLX 4-bit 直接等同于 GGUF Q4_K_M。

参考：[MLX-LM](https://github.com/ml-explore/mlx-lm) · [学习式量化说明](https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/LEARNED_QUANTS.md)。

### 下载前估算显存与内存

**1. 权重大小：** 优先看实际权重文件总大小（分片 GGUF 需全部相加；只有使用视觉功能时才计入相应 projector）。没有文件数据时可粗略计算：

```text
权重大小（GB）≈ 总参数量（B）× 实际平均 bpw / 8
权重大小（GiB）= 权重字节数 / 1,073,741,824
1 GB = 1,000,000,000 字节；1 GiB = 1,073,741,824 字节
```

这里使用整个模型的实际平均 bpw，而非名义位宽。文件可能含元数据或可选组件，文件大小并不等于精确运行占用。

**2. KV Cache：** 对各层结构一致、全注意力且 K/V head dimension 和未量化精度相同的传统 Transformer：

```text
KV 字节数 ≈ 2 × 注意力层数 × 缓存 token 数 × KV heads
            × head dimension × 每个元素字节数
```

例如 32 层、8 个 KV heads、head dimension 128、4,096 tokens、FP16（2 字节），单序列约需 512 MiB；8,192 tokens 约需 1 GiB。GQA 应使用 KV heads，而非 query heads。混合注意力/循环架构、滑动窗口注意力、K/V 维度差异、缓存对齐、缓存量化元数据与多序列均需按实际架构/后端计算。有些后端根据设置的最大上下文预分配缓存，而非只按已生成 token 分配。

**3. 运行开销：** 显存占用包括 GPU 上的权重、KV Cache、计算缓冲区（受 batch 与后端影响）、启用的专家缓存及其他 GPU 分配。还需给系统、显示输出和其他应用预留空间。若运行时日志已包含某部分权重，不要重复计入。

举例（仅为估算，并非实测）：5.03 GB 的 GGUF 约为 4.68 GiB，加上上述 512 MiB 缓存和假设 1 GiB 的其他开销，约需 6.18 GiB，尚未计入单独的系统/显示占用。不同模型及上下文会改变结果。固定增加 1GB 仅为初步经验估算。

### Dense、MoE 与内存分配

| 架构 | 权重容量 | 速度相关因素 |
|---|---|---|
| Dense（如 8B） | 整个模型的权重 | 每 token 通常使用大部分权重，带宽和算力重要 |
| MoE（如 30B-A3B） | 以总参数 30B 的权重为准，而非 3B | 激活专家减少计算量，但路由、共享层、内存访问与分配仍影响速度 |
| 混合注意力/循环架构 | 取决于具体模型 | 缓存/状态大小及其随上下文变化的规律不同于普通全注意力 |

例如实际平均 4.8 bpw 的 30B-A3B 模型权重约为 18 GB（16.76 GiB），而非 1.8 GB。如果系统 RAM 足够且后端支持专家卸载/缓存，仍可尝试在更小显存的 GPU 上运行。

| 推理方式 | 内存与显存特点 |
|---|---|
| Full GPU Offload（全 GPU 卸载） | 权重、缓存及计算缓冲区需适配可用显存；通常是追求速度的优先尝试 |
| CPU + GPU Hybrid（混合推理） | 部分权重/缓存保存在系统内存，部分计算可在 CPU 执行；内存带宽、CPU 算力及互连影响速度 |
| MoE Expert Offload（专家卸载） | 部分专家张量放入 CPU 内存，其他张量保留在 GPU；计算位置取决于后端 |
| Expert Cache（专家缓存） | 支持的引擎将主机内存中的专家缓存至 GPU，命中时减少传输；需预留额外显存，速度取决于缓存命中、路由等。与 KV Cache 不同 |
| Apple Silicon 统一内存 | CPU/GPU 共享物理内存，不能把标称 RAM 和 GPU 内存相加；需预留 macOS 与应用占用，GPU 可用工作集因设备和系统而异 |

Windows 的 Shared GPU Memory（共享 GPU 内存）是系统 RAM，不是等带宽的额外独立显存。系统自动分页与主动配置的 CPU/GPU 卸载也不同。能装入显存与内存不等于能以可接受速度完成翻译。

参考：[llama.cpp 参数](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) · [MoE 专家缓存](https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md) · [LM Studio 加载配置](https://lmstudio.ai/docs/developer/rest/load) · [Apple Metal 工作集说明](https://developer.apple.com/documentation/metal/mtldevice/recommendedmaxworkingsetsize)。

### 实际选择步骤

1. 先确认模型架构与推理后端兼容。
2. 对比实际文件大小和可用内存，计入上下文与缓存。
3. 从适中上下文长度开始，使用下方原有量化表作为基准。
4. MoE 模型单独测试专家卸载/缓存，不与普通层卸载混淆。
5. 使用代表性文本和术语表实测显存、翻译速度及质量，比较时保持 prompt、上下文及生成设置一致。

更多参数说明见[本地模型速度优化](Model_Speed.md)。

## GGUF quantization types & relative quality ([ENG](#gguf-quantization-types--relative-quality) down below) <br> GGUF 量化类型与相对质量 

<details>
<summary>简体中文-点击展开</summary> 

> 注：质量为**相对 FP16 的总体逼近**与社区常用基准（如困惑度/客观评测）综合判断的**经验级**分档；
> 同一量化在不同模型/任务上可能有差异。
> `_K` 为更先进的 K 类量化；`_S/_M` 为不同“混合策略”，一般 `_M` 质量高于 `_S`。

| 量化类型 | 张量 bpw* | 相对质量（对比 FP16） | 典型使用场景 / 建议 | 备注 |
|---|---:|---|---|---|
| **Q8_0** | 8.5 | 最高（接近 FP16） | VRAM 充足、要尽量贴近原精度或做严谨评测 | 属于“旧法（legacy）”，但质量最高的量化档，相较FP16基本没有质量下降 |
| **Q6_K** | 6.5625 | 很高（接近 Q8_0） | 追求高质量且希望显存更省 | K-Quant，质量/体积效率优于同位数的旧法 |
| **Q5_K_M** | 5.5 (base)* | 较高 | 5-bit 档的通用首选；综合部署的“甜点位” | `_M` 较 `_S` 更注重质量 |
| **Q5_0** | 5.5 | 中等—较高 | 仅在兼容旧工作流时考虑(相对更高量化） | 旧法，质量通常逊于 Q5_K_ |
| **Q4_K_M** | 4.5 (base)* | 中等（**4-bit 中**质量最佳之一） | 显存较紧张但仍需可用质量；常见平衡点 | 社区普遍认为 **4-bit**内首选|
| **Q4_K_S** | 4.5 (base)* | 中等偏下（低于 `_M`） | 更追求速度/更小体积时的 4-bit 选项 | `_S` 为更激进混合，质量略降 |
| **Q4_0** | 4.5 | 中等—较低 | 仅做兼容/对比用途 | 旧法（legacy），质量较低，通常不再推荐* |
| **Q3_K_M** | 3.4375 (base)* | 较低 | 极限内存或边缘设备权衡 | 质量明显劣化，不推荐 |

具体技术文章
> [**GGUF 测试**](https://gist.github.com/Artefact2/b5f810600771265fc1e39442288e8ec9) <Br>
> [**Unsloth Dynamic 2.0 GGUFs**](https://unsloth.ai/docs/basics/unsloth-dynamic-2.0-ggufs) <Br>

\* *bpw（bits per weight）包含量化块的元数据。_K_S/_K_M 为混合量化方案，表中数值为对应 Q3_K/Q4_K/Q5_K 基础张量类型的 bpw，不是整个模型的固定平均值。其他张量类型与 GGUF 元数据也会影响文件大小。参见 [GGML 量化块定义](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-common.h)及[量化方案](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/quantize.cpp)。*<br>
\* *特殊情况：Gemma 3 12B Instruct QAT 虽为q4_0量化，但量化感知训练（Quantization-Aware Training, QAT）可改善相较普通训练后 Q4 量化的质量；推理速度则取决于量化格式和后端。*<br> 

</details>

### GGUF quantization types & relative quality
> Note: “Quality” here is an **experience-based** tiering of overall closeness to FP16 + common community metrics (e.g., perplexity/objective evals).
> The same quant level can vary by model/task.
> `_K` denotes newer K-quant; `_S/_M` are mixed strategies—`_M` is usually higher quality than `_S`.

| Quantization | Tensor bpw* | Relative quality (vs FP16) | Typical use / advice | Notes |
|---|---:|---|---|---|
| **Q8_0** | 8.5 | Highest (near FP16) | When VRAM is plenty and you want FP16-like fidelity or rigorous evals | “Legacy” method but the highest-quality quant; negligible drop vs FP16 |
| **Q6_K** | 6.5625 | Very high (near Q8_0) | Aim for very high quality while saving some VRAM | K-Quant; better quality/size than same-bit legacy |
| **Q5_K_M** | 5.5 (base)* | High | A great 5-bit default; deployment “sweet spot” | `_M` prioritizes quality over `_S` |
| **Q5_0** | 5.5 | Medium–High | Consider only for old workflows | Legacy; usually worse than Q5_K_* |
| **Q4_K_M** | 4.5 (base)* | Medium (one of the best among many 4-bit options) | Tight VRAM yet usable quality; common balance | Often the 4-bit sweet spot |
| **Q4_K_S** | 4.5 (base)* | Medium (lower than `_M`) | When you need speed/smaller size in 4-bit | More aggressive mix, slight quality drop |
| **Q4_0** | 4.5 | Medium–Low | Compatibility/contrast only | Legacy; generally not recommended* |
| **Q3_K_M** | 3.4375 (base)* | Low | Low memory/edge devices | Noticeable degradation; not recommended |

Further reading: 
> [**GGUF Test**](https://gist.github.com/Artefact2/b5f810600771265fc1e39442288e8ec9) <Br>
> [**Unsloth Dynamic 2.0 GGUFs**](https://unsloth.ai/docs/basics/unsloth-dynamic-2.0-ggufs) <Br>

\* *bpw (bits per weight) includes block metadata. For mixed _K_S/_K_M recipes, the listed value is the underlying Q3_K/Q4_K/Q5_K tensor type, not a fixed whole-model average. Other tensor types and GGUF metadata affect file size. See [GGML block definitions](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-common.h) and [quantization recipes](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/quantize.cpp).*<br>
\* *Special case: Gemma 3 12B Instruct QAT is q4_0, but quantization-aware training (QAT) can improve quality relative to conventional post-training Q4 quantization; speed depends on the inference format and backend.*<br>
