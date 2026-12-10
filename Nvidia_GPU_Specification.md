# Nvidia GPU Specification

[English guide](README.md) · [中文指南](READMECN.md) · [VRAM reference](OtherModels_gguf.md)

**GPU series:** [RTX 30 desktop](#desktop-geforce-rtx-30-series-pc) · [RTX 30 laptop](#laptop-geforce-rtx-30-series-mobile) · [RTX 40 desktop](#desktop-rtx-40-series-pc) · [RTX 40 laptop](#laptop-rtx-40-series-mobile) · [RTX 50 desktop](#desktop-rtx-50-series-pc) · [RTX 50 laptop](#laptop-rtx-50-series-mobile)

- Time Spy performance (only laptop/mobile version): <br>
[SOCPK-Laptopgpucurve](https://socpk.com/laptopgpucurve/)
- [**LLM VRAM Usage Table**](OtherModels_gguf.md)
- [**【★】Local LLMs Collection For Translation**](https://github.com/CYBIRD-D/Local-LLMs-Collection-For-Translation)
- [**Deploy Local Models**](https://github.com/CYBIRD-D/How-to-Choose-your-LLM-Model-for-translation?tab=readme-ov-file#deploying-local-models)

> **LLM benchmark column:** Mistral-7B-Instruct-v0.3-Q8_0 <br>
> **OpenBenchmarking** / Llama.cpp; Text Generation 128 tokens/s <br>
> Backend is shown in parentheses, e.g. `80.38 (CUDA)`

### Desktop GeForce RTX 30 Series (PC)

| GPU | CUDA Cores | VRAM (GB) | VRAM Bandwidth (GB/s) | LLM TG128 tok/s |
| --- | ---: | ---: | ---: | ---: |
| RTX 3050 6GB | 2304 | 6 | 168 | — |
| RTX 3050 8GB | 2560 | 8 | 224 | — |
| RTX 3060 8GB | 3584 | 8 | 240 | — |
| RTX 3060 12GB | 3584 | 12 | 360 | — |
| RTX 3060 Ti 8GB (GDDR6) | 4864 | 8 | 448 | — |
| RTX 3060 Ti 8GB (GDDR6X) | 4864 | 8 | 608 | — |
| RTX 3070 8GB | 5888 | 8 | 448 | — |
| RTX 3070 Ti 8GB | 6144 | 8 | 608 | — |
| RTX 3080 10GB | 8704 | 10 | 760 | 80.38 (CUDA) |
| RTX 3080 12GB | 8960 | 12 | 912 | — |
| RTX 3080 Ti 12GB | 10240 | 12 | 912 | 92.69 (CUDA) |
| RTX 3090 24GB | 10496 | 24 | 936 | 95.29 (CUDA) |
| RTX 3090 Ti 24GB | 10752 | 24 | 1008 | — |

### Laptop GeForce RTX 30 Series (Mobile)

| GPU | CUDA Cores | VRAM (GB) | VRAM Bandwidth (GB/s) | LLM TG128 tok/s |
| --- | ---: | ---: | ---: | ---: |
| RTX 3050 L 4GB | 2048 | 4 | 192 | — |
| RTX 3050 Ti L 4GB | 2560 | 4 | 192 | — |
| RTX 3060 L 6GB | 3840 | 6 | 336 | — |
| RTX 3070 L 8GB | 5120 | 8 | 448 | — |
| RTX 3070 Ti L 8GB | 5888 | 8 | 448 | — |
| RTX 3080 L 8GB | 6144 | 8 | 448 | — |
| RTX 3080 L 16GB | 6144 | 16 | 448 | — |
| RTX 3080 Ti L 16GB | 7424 | 16 | 512 | — |

*L: Laptop; some may write as m (mobile).*

### Desktop RTX 40 Series (PC)

| GPU | CUDA Cores | VRAM (GB) | VRAM Bandwidth (GB/s) | LLM TG128 tok/s |
| --- | ---: | ---: | ---: | ---: |
| RTX 4060 | 3072 | 8 | 272 | — |
| RTX 4060 Ti 8/16GB | 4352 | 8/16 | 288 | — |
| RTX 4070 | 5888 | 12 | 504 | 57.36 (CUDA) |
| RTX 4070 SUPER | 7168 | 12 | 504 | 57.48 (CUDA) |
| RTX 4070 Ti | 7680 | 12 | 504 | — |
| RTX 4070 Ti SUPER | 8448 | 16 | 672 | 74.55 (CUDA) |
| RTX 4080 | 9728 | 16 | 716.8 | 78.50 (CUDA) |
| RTX 4080 SUPER | 10240 | 16 | 736 | 81.17 (CUDA) |
| RTX 4090 | 16384 | 24 | 1008 | 105.68 (CUDA) |
| RTX 4090 D | 14592 | 24 | 1008 | — |

### Laptop RTX 40 Series (Mobile)

| GPU | CUDA Cores | VRAM (GB) | VRAM Bandwidth (GB/s) | LLM TG128 tok/s |
| --- | ---: | ---: | ---: | ---: |
| RTX 4050 L | 2560 | 6 | 192 | — |
| RTX 4060 L | 3072 | 8 | 256 | — |
| RTX 4070 L | 4608 | 8 | 256 | — |
| RTX 4080 L | 7424 | 12 | 432 | — |
| RTX 4090 L | 9728 | 16 | 576 | — |

### Desktop RTX 50 Series (PC)

| GPU | CUDA Cores | VRAM (GB) | VRAM Bandwidth (GB/s) | LLM TG128 tok/s |
| --- | ---: | ---: | ---: | ---: |
| RTX 5050 (GDDR6) | 2560 | 8 | 320 | — |
| RTX 5060 | 3840 | 8 | 448 | — |
| RTX 5060 Ti 8/16GB | 4608 | 8/16 | 448 | 53.80 (Vulkan) |
| RTX 5070 | 6144 | 12 | 672 | 78.39 (Vulkan) |
| RTX 5070 Ti | 8960 | 16 | 896 | — |
| RTX 5080 | 10752 | 16 | 960 | 107.87 (Vulkan) |
| RTX 5090 / RTX 5090D <br> RTX 5090D(v2) | 21760 | 32 <br> 24(v2) | 1792 <br> 1344(v2) | 180.91 (Vulkan; RTX 5090 only) |

### Laptop RTX 50 Series (Mobile)

| GPU | CUDA Cores | VRAM (GB) | VRAM Bandwidth (GB/s) | LLM TG128 tok/s |
| --- | ---: | ---: | ---: | ---: |
| RTX 5050 L | 2560 | 8 | 384 | — |
| RTX 5060 L | 3328 | 8 | 384 | — |
| RTX 5070 L | 4608 | 8 | 384 | — |
| RTX 5070 Ti L | 5888 | 12 | 672 | — |
| RTX 5080 L | 7680 | 16 | 896 | — |
| RTX 5090 L | 10496 | 24 | 896 | — |
