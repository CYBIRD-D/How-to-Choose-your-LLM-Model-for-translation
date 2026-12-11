# How to Choose Your LLM?

**A practical guide to large language models for translation**

English · [简体中文](READMECN.md)

Learn how to choose, deploy and optimize LLMs for visual novels (VN), games, novels, subtitles and other translation tasks.

## Quick start

| I want to… | Start here |
| --- | --- |
| Understand the basics and choose a model | [FAQ & quick guide](FAQ_EN.md) |
| Translate without running a model locally | [Free LLM API providers](https://github.com/CYBIRD-D/FREE-LLM-API-Provider) |
| Find a local translation model | [Local LLM collection](https://github.com/CYBIRD-D/Local-LLMs-Collection-For-Translation) |
| Check which model fits my hardware | [VRAM usage & GGUF quantization](OtherModels_gguf.md) · [NVIDIA GPU specifications](Nvidia_GPU_Specification.md) |
| Run a model locally | [Local deployment](#deploying-local-models) |
| Improve inference speed | [Performance optimization](Model_Speed_EN.md) |
| Explore model releases | [AI model timeline](https://cybird-d.github.io/AI-Model-LLM-Timeline/) |

> [!NOTE]
> Model names, pricing, quotas and performance examples in this guide reflect their original reference dates. Consult the linked collections for newer information, and test models on your own language pair and workload.

## Contents

- [What are LLMs good at?](#what-are-llms-good-at)
- [How to choose an LLM? Online vs Local](#how-to-choose-an-llm-online-vs-local)
  - [Online models](#online-models-closed-source-models)
  - [Local models](#local-models-open-weight--open-source)
- [Optimize local model speed](Model_Speed_EN.md)
- [Translation tools](#translation-tools)
- [Deploying local models](#deploying-local-models)
- [AI timeline](#ai-timeline)

## Recommended translation tools

[LunaTranslator](https://github.com/HIllya51/LunaTranslator) · [PDFMathTranslate](https://github.com/PDFMathTranslate-next/PDFMathTranslate-next) · [AiNiee](https://github.com/NEKOparapa/AiNiee) · [LinguaGacha](https://github.com/neavo/LinguaGacha)

If this guide helps, consider giving the repository a star.

> For GGUF / MLX, memory estimation and MoE offload, see the [practical quantization and memory guide](OtherModels_gguf.md#practical-quantization-and-memory-guide).

## What are LLMs good at?
Compared with traditional Neural Machine Translation (NMT — classic seq2seq / Transformer models trained only for translation),    
LLMs are not better at everything. <br>

But LLMs are clearly stronger in several important areas, especially: <br>
**Context handling**, **Controlling proper nouns / glossary**, and **Cross-lingual ability**:

- **Context Handling**<br>
 LLMs usually have **long context windows**. With suitable prompts, they can:
    - Keep the story or conversation coherent
    - Resolve pronouns and omitted parts (“he / she / that person / there”)
    - Maintain consistent terminology and style over long texts

- **Controlling proper nouns/glossary/GPT-DICTIONARY** (Proper Noun Translation) <br>
 LLMs are good at following user instructions, such as:

    - Terminology rules
    - Tone and style
    - Pronouns (he / she / they)
    - Custom dictionary explanations

 For VN translation (or any task where context matters), LLMs often **feel better overall** than traditional NMT.

 `They can understand your prompts/instructions (depending on the model) and adjust translation accordingly.` <Br>
 Traditional sentence-level NMT often struggles with pronouns when context is missing, even with a dictionary; [context-aware NMT](https://aclanthology.org/P18-1117/) can also address this problem.
    
  - LLMs can read explanations like:<br>
    `James: A man's name`

  and treat that as context, so later they are more likely to use **“he”** instead of **“she”**.  
  
   `You can also control style via prompt (formal, casual, cute, etc.), depending on the model’s ability.`

- **Cross-lingual ability**<br>
  Because modern LLMs are pretrained on large multilingual datasets, newer models usually:

  - Support more languages easier
  - Transfer knowledge across languages
  - Work across different domains (everyday language, games, documents, etc.)

## How to choose an LLM? Online vs Local
What you choose depends on your needs and trade-offs across the following factors. Here’s a quick guide:<br>

- Only Want to use local models but unsure about the Vram: <br>
[**LLM VRAM USAGE LISTS**](OtherModels_gguf.md) 

LLMs can be:
- **Local models**
- **Online models**
  - **Official APIs** (online)
  - **Third-party hosted APIs** (online)

### Speed / Price / Performance

"CUDA out of money, pls charge💸"

  
**Local (self-hosted)** means you run the LLM on your **own machine**.  
How large a model you can run mainly depends on:

- GPU memory **bandwidth**
- **VRAM** size
- Compute (CUDA cores, etc.)

Whether you use **local** or **online API**, there are cost considerations:

- **Local**: you "pay" for hardware (GPU, electricity, etc.).
- **Online**: you "pay per token" to API providers.  
  (Tokens ≈ pieces of text; more text → more tokens.)

In general:

> Bigger / newer models → better quality and/or speed → need more VRAM locally

Google offers a **free-tier API**. For example, Gemini 2.0 / 2.5 Flash often performs better than most small open models, but:

- Free-tier has quota limits (requests per minute/day, tokens per minute/day).
  - Larger models usually have tighter limits.
- newer models have more strict censorship.(explained in the next section)

If you do **NOT** have an 8GB+ GPU,  
- (6GB is often the bare minimum; on Mac no less than 16GB **unified memory** is recommended)
  - M series, not intel CPU
 
you can consider platforms like:

- [**Free LLM API Provider**](https://github.com/CYBIRD-D/FREE-LLM-API-Provider)

Some CN platforms also provide limited free tokens （check the article above).

With a **6GB+ VRAM GPU**, you may try local deployment. See:

- [**Nvidia GPU Specification**](Nvidia_GPU_Specification.md)
- [**LLM VRAM USAGE LISTS**](OtherModels_gguf.md)
- [**Deployment & GPU Specification**](https://github.com/CYBIRD-D/How-to-Choose-your-LLM-Model-for-translation/blob/main/FAQ_EN.md#deployment--gpu-specification)

Usually:

- Models smaller than **~4B parameters** struggle with high translation quality.
- Around **8B** is a good “sweet spot” between quality and resource usage.

 

 
### Privacy / Moderation

  - **Local models**  
      - Data stays on your machine (no external upload).  
      - Only moderation/censorship comes from the model itself; you can choose fine-tuned models with weaker or almost no moderation.
  
  -  **Google AI Studio / free-tier [API](https://github.com/CYBIRD-D/FREE-LLM-API-Provider)**:
      -  privacy isn’t a concern because there’s no private at all (lol).
          -  Under Google's [terms](https://ai.google.dev/gemini-api/terms) effective March 23, 2026, unpaid-service inputs and outputs may be used to improve products and machine learning technologies, and may be reviewed by humans. Paid-service data terms apply in the EEA, Switzerland and the UK, and to qualifying AI Studio accounts with active Cloud Billing access or Workspace enterprise accounts.
      
  -  **Paid APIs**: <br>
    True end-to-end encryption (E2EE) is not yet standard for LLM inference. TEE/Confidential Computing (CC-ON) depends on the cloud provider.
      -  Most providers offer:
          - Encryption in transit (HTTPS)
          - Encryption at rest
              - But plaintext is visible in memory on the server while the model runs.
    
      - Providers usually promise to:
          - Protect data
          - Delete it regularly
          - Offer opt-out from training
  
  - **Third-party hosted open-source models**:
      - You can choose fine-tuned variants that reduce or disable moderation.  
      - Platform-level logging and moderation depend on the host.

 

 
### Multilingual / Cross-lingual ability

   
 - Multilingual strength depends on:
    - The base model’s training data (which languages and domains)
    - Model size
    - Training techniques and fine-tuning

- Domain-/language-tuned models strengthen some areas compared with their base model.
    - Example: [SakuraLLM](https://github.com/SakuraLLM/SakuraLLM)
        - Continues pretraining and fine-tuning on general Japanese and light-novel / Galgame bilingual (ZH–JP) data.
        - Performance improves sharply in these domains (e.g. VN translation, EN↔JP).
            - But performance in other domains/languages is dramatically degraded, loses most of the base model (Qwen2.5) other capabilities.<br>
              Which only can be used for translation tasks in those specific areas.

### Thinking models

  
 - **Thinking** mode aims to strengthen:
    - Contextual understanding
    - Instruction following

In theory, this means better whole-document translation when long-range context is important (compared with non-thinking mode).
> Actual quality still largely depends on data and training.

- However, thinking mode （often **chain-of-thought**) requires extra tokens, <br> 
  This increases token usage and latency, so it is usually **not** ideal for real-time translation.

  

### Online models (Closed-source models)

<details>
<summary>Price & Free API — Different models have different prices</summary>

- Cost = uncached input tokens × input price + cached input tokens × cache price + billed output tokens × output price + any additional fees. Thinking tokens may be included in billed output or billed separately; do not count them twice. Use matching price units (e.g. USD per million tokens). See [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing).
    - 100 tokens ≈ 75 English words  

> Google provides a [**free-tier API**](https://github.com/CYBIRD-D/FREE-LLM-API-Provider) (check details in the link).  
> But it’s limited by:
> - Requests per minute (RPM)
> - Tokens per minute (TPM)
> - Requests per day (RPD)  
> Daily quota resets at midnight Pacific Time.

Check the above link for rate limit details.

\* AI Studio vs API: AI Studio offers free usage, but its UI quotas don’t always match the API docs exactly; Google adjusts them periodically.
</details>
  
<details>
<summary>Performance — New closed-source models outperform open models in many areas</summary>

Check [**Timeline**](https://github.com/CYBIRD-D/How-to-Choose-your-LLM-Model-for-translation/blob/main/TIMELINE%201.jpg) here
  
Representatives (as of 2026/05):
  - xAI (Grok-4.2/4.3)
  - OpenAI (GPT-5.5 Thinking)
  - Google (Gemini 3/3.1 Pro/3.5 Flash)
  - Anthropic (Claude 4.6/4.7)<br>
  Within the same generation of family, larger models are usually stronger (Gemini 3 Pro > Flash > Lite).

See various benchmarks on [Kaggle](https://www.kaggle.com/benchmarks).
</details>

<details>
<summary>Moderation — Closed-source models generally implement stricter safety moderation (which is reasonable)</summary>

**Rough moderation strictness (weaker → stronger):**<br>
Grok-3/4 (easier to bypass) ≤ Claude 3.7 ≤ Gemini 2.0 series < Gemini 2.5 series < Gemini 3 series <<< OpenAI (newer the model, harder the bypass)
1. Gemini free tier appears stricter.
2. Web/client Chat versions are stricter than APIs.
3. Third-party hosting tends to be less strict than official APIs.

</details>

<details>
<summary>Multilingual / Cross-lingual ability — Leading closed-source models are typically strong across languages</summary>

> The counts below use different scopes (model evaluations, developer language lists and product/UI languages). They are not directly comparable translation-language counts.

| Model or product | Reported count | Basis (scope) | Notes |
|---|---:|---|---|
| **xAI Grok-3~4.3** <br> | **27** <br> - | Official language list (model) <br> - | Vendor-listed supported text languages. <br> **Undisclosed**. |
| **OpenAI GPT-4** <br> **GPT-4o** | **26** <br> **More than GPT-4**| Evaluation coverage (translated MMLU) <br> **Official statement** | Eval includes 26 languages; eval ≠ upper bound. |
| **ChatGPT (product)** | **60** | Product language list | 59 + English; not a GPT-5 model translation evaluation |
| **Google Gemini 2.5 Pro** <br> **Gemini 3+** | **37** / **40+** <Br> **109** | Dev prompt languages / Web app UI <br> **Official statement** | Two counts: dev list 37; Web UI “40+”. |
| **Anthropic Claude 3.7 / 4 / 4.1** <br> **Claude Sonnet 4.6** | **15** / **11** <br> 42 | Official eval coverage / Product/UI languages <Br> Claude Sonnet 4.6 System Card | Eval: English + 14 non-English (15 total); UI languages: 11 <Br> GMMLU |

<details>
<summary>Grok-3</summary>

  
> English, Spanish, French, Afrikaans, Arabic, Bengali, Welsh, German, Greek, Indonesian, Icelandic, Italian, Japanese, Korean, Latvian, Marathi, Nepali, Punjabi, Polish, Russian, Swahili, Telugu, Thai, Turkish, Ukrainian, Urdu, Chinese <br>
  
</details>

<details>
<summary>GPT-5~5.5</summary>

  
> English, Albanian, Amharic, Arabic, Armenian, Bengali, Bosnian, Bulgarian, Burmese, Catalan, Chinese, Croatian, Czech, Danish, Dutch, Estonian, Finnish, French, Georgian, German, Greek, Gujarati, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Korean, Latvian, Lithuanian, Macedonian, Malay, Malayalam, Marathi, Mongolian, Norwegian, Persian, Polish, Portuguese, Punjabi, Romanian, Russian, Serbian, Slovak, Slovenian, Somali, Spanish, Swahili, Swedish, Tagalog, Tamil, Telugu, Thai, Turkish, Ukrainian, Urdu, Vietnamese <br>
</details>

<details>
<summary>Gemini 3+</summary>

  
> Afrikaans, Albanian, Amharic, Arabic, Armenian, Assamese, Azerbaijani, Basque, Belarusian, Bengali, Bosnian, Bulgarian, Catalan, Cebuano, Chinese (Simplified and Traditional), Corsican, Croatian, Czech, Danish, Dhivehi, Dutch, English, Esperanto, Estonian, Filipino (Tagalog), Finnish, French, Frisian, Galician, Georgian, German, Greek, Gujarati, Haitian Creole, Hausa, Hawaiian, Hebrew, Hindi, Hmong, Hungarian, Icelandic, Igbo, Indonesian, Irish, Italian, Japanese, Javanese, Kannada, Kazakh, Khmer, Korean, Krio, Kurdish, Kyrgyz, Lao, Latin, Latvian, Lithuanian, Luxembourgish, Macedonian, Malagasy, Malay, Malayalam, Maltese, Maori, Marathi, Meiteilon (Manipuri), Mongolian, Myanmar (Burmese), Nepali, Norwegian, Nyanja (Chichewa), Odia (Oriya), Pashto, Persian, Polish, Portuguese, Punjabi, Romanian, Russian, Samoan, Scots Gaelic, Serbian, Sesotho, Shona, Sindhi, Sinhala (Sinhalese), Slovak, Slovenian, Somali, Spanish, Sundanese, Swahili, Swedish, Tajik, Tamil, Telugu, Thai, Turkish, Ukrainian, Urdu, Uyghur, Uzbek, Vietnamese, Welsh, Xhosa, Yiddish, Yoruba, Zulu
</details>

<details>
<summary>Claude</summary>

  
> English (baseline), Spanish, Portuguese (Brazil), Italian, French, Indonesian, German, Arabic, Chinese (Simplified), Korean, Japanese, Hindi, Bengali, Swahili, Yoruba
</details>

</details>

### Local models (Open-weight / Open-source)

<details>
<summary>What open-source & open-weight means</summary>

  - Today, “open-source models” usually means **open-weight**.  <br>
  - **Open-weight**: the model weights are released; permissions to use, modify, fine-tune, redistribute or commercialize depend on the license (e.g., MIT). <br>
  - **Truly open-source**: under the [OSI Open Source AI Definition 1.0](https://opensource.org/ai/open-source-ai-definition), users have the freedoms to use, study, modify and share; sufficient data information, code and model parameters must be available under appropriate terms. Identical reproduction and publication of every raw training sample are not mandatory.
</details>

- **Where to find models?** <br>
[Hugging Face](https://huggingface.co/)  
  - CN platforms include ModelScope (魔搭社区).

- **How to read model names?** <br>
Example: **Qwen3-8B-Thinking-2507-abliterated-Q8_0-gguf** <br>
(This model name is hypothetical for illustration.)<br>

  - **Qwen3**: base model family
    
  - **8B**: parameter count. Common sizes: 4B±; 8B±; 14B±; 30B±; 70B±; 100B+
    - **MoE** models (e.g., 30B-A3B): 30B is total params; A3B are the active params.
    - For VRAM vs params, see [**LLM VRAM USAGE LISTS**](OtherModels_gguf.md)
      
  - **Thinking**: indicates a thinking-mode model (not all such models are labeled).
  
  - **2507**: time tag (2025/07), often small updates.
  
  - **abliterated**: a style of “**de-safety-filtered**” fine-tune; typically means moderation is reduced or removed.
    - You’ll also see
        - ***uncensored*/*NSFW*/*amoral*/*evil*/*heretic(heresy)*/**, etc
   
  - **Q8_0 (gguf)**: a llama.cpp quantization type. See the link:
    - [**LLM VRAM USAGE LISTS**](OtherModels_gguf.md) 
      - **GGUF Quantization types & relative quality**

<details>
<summary>Choosing an appropriate parameter size</summary>

  
  - Typically, **GPU VRAM** > model file size + context memory usage.
      - Context can be stored in ram with slower token speed.
     
  - **Larger** model(parameters) × more data × more compute → better results (scaling law).
    - For example: Qwen3-32B > Qwen3-14B > Qwen3-8B > Qwen3-4B
  
  - Common open-model size tiers: 4B±; 8B±; 14B±; 32B±; 70B±; 100B++
    - <4B models often means poor translation quality — you can still test on Hugging Face or LMArena if curious.
 

> Note: A conservative VRAM estimate is “model file size + ~1GB headroom.” Longer context or placing KV cache on-GPU requires more VRAM.<br>
>
> If you exceed VRAM (spilling into system RAM), speed drops sharply (except on unified-memory systems).<br>
>
> In theory, larger parameters models translate better; family-to-family comparisons are tricky.

</details>

<details>
<summary>Quantization & VRAM guide (examples)</summary>

  
Using Qwen3 GGUF sizes with llama.cpp as examples.<br>
Here we only discuss GGUF models supported by llama.cpp (deployable via Ollama / LM Studio etc.). (MLX is similar.)<br>

#### Qwen3-8B (GGUF)

| Quantization | Model file size | Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q4_K_M | 5.03 GB | ≥ 6 GB |
| Q5_0 | 5.72 GB | ≥ 7/8 GB |
| Q5_K_M | 5.85 GB | ≥ 7/8 GB |
| Q6_K | 6.73 GB | ≥ 8 GB |
| Q8_0 | 8.71 GB | ≥ 10 GB |

#### Qwen3-14B (GGUF)

| Quantization | Model file size | Recommended VRAM (weights + headroom) |
|---|---:|---:|
| Q4_K_M | 9.00 GB | ≥ 11/12 GB |
| Q5_0 | 10.3 GB | ≥ 12 GB |
| Q5_K_M | 10.5 GB | ≥ 12 GB |
| Q6_K | 12.1 GB | ≥ 14/16 GB |
| Q8_0 | 15.7 GB | ≥ 18/20 GB |

See more examples for different sizes here | [**LLM VRAM USAGE LISTS**](OtherModels_gguf.md)    
\* *On Apple Mac (M1+), unified memory = RAM + VRAM. After subtracting 6–8GB for system/apps, the remainder approximates usable VRAM (many optimizations may need more memory).*<br>
> For Apple (M series), the recommended GPU working-set limit depends on the device and OS; it is not a fixed 75% of unified memory.

\* *For MoE (e.g., Qwen3-30B-A3B): total params = 30B; A3B are the approximate parameters activated per token. Total weights determine storage requirements, but not all weights need to reside in VRAM with CPU/GPU hybrid inference or [MoE expert offload/cache](https://github.com/lmstudio-ai/lmstudio-js/blob/main/packages/lms-shared-types/src/llm/LLMLoadModelConfig.ts).*<br>

</details>

<details>
<summary>GGUF quantization types & relative quality</summary>

[**Link**](https://github.com/CYBIRD-D/How-to-Choose-your-LLM-Model-for-translation/blob/main/OtherModels_gguf.md#gguf-quantization-types--relative-quality)

> Note: “Quality” here is an **experience-based** tiering of overall closeness to FP16 + common community metrics (e.g., perplexity/objective evals). The same quant level can vary by model/task. `_K` denotes newer K-quant; `_S/_M` are mixed strategies—`_M` is usually higher quality than `_S`.

| Quantization | Tensor bpw* | Relative quality (vs FP16) | Typical use / advice | Notes |
|---|---:|---|---|---|
| **Q8_0** | 8.5 | Highest (near FP16) | When VRAM is plenty and you want FP16-like fidelity or rigorous evals | “Legacy” method but the highest-quality quant; negligible drop vs FP16 |
| **Q6_K** | 6.5625 | Very high (near Q8_0) | Aim for high quality while saving VRAM | K-Quant; better quality/size than same-bit legacy |
| **Q5_K_M** | 5.5 (base)* | High | A great 5-bit default; deployment “sweet spot” | `_M` prioritizes quality over `_S` |
| **Q5_0** | 5.5 | Medium–High | Consider only for old workflows | Legacy; usually worse than Q5_K_* |
| **Q4_K_M** | 4.5 (base)* | Medium (best among many 4-bit options) | Tight VRAM yet usable quality; common balance | Often the 4-bit go-to |
| **Q4_K_S** | 4.5 (base)* | Medium–Low (lower than `_M`) | When you need speed/smaller size in 4-bit | More aggressive mix, slight quality drop |
| **Q4_0** | 4.5 | Medium–Low | Compatibility/contrast only | Legacy; generally not recommended* |
| **Q3_K_M** | 3.4375 (base)* | Low | Extreme memory/edge devices | Noticeable degradation; not recommended |

Further reading: 
> [GGUF Test](https://gist.github.com/Artefact2/b5f810600771265fc1e39442288e8ec9) <Br>
> [Unsloth Dynamic 2.0 GGUFs](https://unsloth.ai/docs/basics/unsloth-dynamic-2.0-ggufs) <Br>

\* *bpw (bits per weight) includes block metadata. For mixed _K_S/_K_M recipes, the listed value is the underlying Q3_K/Q4_K/Q5_K tensor type, not a fixed whole-model average. Other tensor types and GGUF metadata affect file size. See [GGML block definitions](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-common.h) and [quantization recipes](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/quantize.cpp).*<br>
\* *Special case: Gemma 3 12B Instruct QAT is q4_0, but quantization-aware training (QAT) can improve quality relative to conventional post-training Q4 quantization; speed depends on the inference format and backend.*<br> 
</details>

<details>
<summary>Which models are better to use?</summary>

  - **In most cases, newer is better**: newer training techniques/more data → generally stronger multilingual ability.<br>
  - **Bigger is better (within your VRAM)**:
    - Different ***parameters*** at different ***quant*** levels?  
      For translation, **Q5_K_M** and above show little loss.<br>
      So, Qwen3-8B-Q8_0/FP16 < Qwen3-14B-Q5_K_M (for translation quality).
      - QAT (Quantization-Aware Training), e.g., Gemma 3 12B Instruct QAT q4, can outperform traditional q4 in quality; inference speed depends on the format and backend.

    - For translation & instruction following you usually **don’t need Q8**; **Q6_K** and above are typically good enough in quality.
  
  - **Language fine-tunes**: English is usually best supported (most data). Other languages depend on data quantity/quality and training methods.<br>
    Community fine-tunes (suffix like -JP) use Japanese data to significantly strengthen EN↔JP, but targeted fine-tunes often weaken other languages.
    > Due to uneven multilingual corpora, tokenizer effects, and limited capacity, the fewer the multilingual data and the smaller the model, the more pronounced this trade-off.
    
  - **Unmoderated**: If your content trips safety filters, choose an unmoderated model, e.g.:
    - Qwen3-8B-abliterated
    - gemma-3-27b-it-abliterated
    - Llama-3-70b-Uncensored
    - Dhanishtha-nsfw
    - amoral-gemma3-12B <br>
  *Just for example, not really recommendation<br>
  
          Suffixes such as uncensored/abliterated/NSFW/amoral/evil/heretic(heresy)/derestricted, etc. 
         
    Depending on technique, these may sacrifice some quality.

</details>

    
### [Optimize local model speed](Model_Speed_EN.md)
<details>
<summary>Quick notes here—see the link above for details</summary>

    
Using LM STUDIO as an example:
<p align="center">
  <img src="./LM%20STUDIO.png" width="800" alt="LM Studio screenshot">
</p>

1. **Context Length** <br>
Max tokens the model can “remember/process” per run (prompt + generated output). Larger windows handle longer texts but require much more RAM/VRAM and compute; exceeding the true max can cause odd outputs.
2. **GPU Offload** <br>
How many layers run on GPU (llama.cpp `n_gpu_layers` / `-ngl`; `-1` or >#layers ≈ full offload). More GPU layers boost throughput but are VRAM-limited; the rest runs on CPU.
3. **CPU Thread Pool Size** <br>
Number of CPU threads during inference (`n_threads`). More threads ≠ linear gains; near physical cores/system default is typical.
4. **Evaluation Batch Size (n_batch)** <br>
How many tokens are fed in parallel during prefill. Larger batch → higher throughput but more RAM/VRAM; numerical differences may affect exact outputs.
5. **RoPE Frequency Base** <br>
Controls rotary position encoding base frequency; sometimes increased for longer-context stability (model/impl dependent).
6. **RoPE Frequency Scale** <br>
Scaling factor for RoPE; used with the above for extending effective context.
7. **Offload KV Cache to GPU Memory** <br>
Put K/V cache and KQV ops on GPU to ease CPU/RAM pressure and speed up long contexts; availability varies.
8. **Keep Model in Memory** <br>
Avoid unloading weights between calls for snappier reuse; costs RAM.
9. **Try mmap()** <br>
Map weights from disk on demand; speeds loading and reduces resident memory. (llama.cpp uses mmap by default; can disable if needed.)
10. **Seed** <br>
Fix randomness for reproducibility.
11. **Flash Attention (optional)** <br>
A more efficient attention implementation that reduces memory traffic and speeds long-sequence inference; availability varies.
12. **K Cache Quantization Type (experimental)** <br>
Quantize the K cache to cut memory/VRAM with minimal loss; stability varies by backend/hardware.
13. **V Cache Quantization Type (experimental)** <br>
Same idea for the V cache; often paired with K quantization for long contexts on small GPUs.
14. **Speculative Decoding** | [**LM STUDIO intro**](https://lmstudio.ai/blog/lmstudio-v0.3.10) <br>
Use a small, fast “draft” model to propose tokens that the large “main” model quickly verifies; improves speed without changing the final distribution.
> In most cases, keeping RoPE/KV defaults is fine; some models are sensitive.

</details>   

### Translation tools

<details>
<summary>Make fan-patches or translation files</summary>

  - [**LunaTranslator**](https://github.com/HIllya51/LunaTranslator) — an all-in-one translator for visual novels/galgames. Supports text hooking (HOOK/OCR/clipboard/ASR/file translation), multiple online/local engines, pre-translation & caching, Python extensions; plus TTS, Japanese tokenization & furigana, dictionaries (MDICT/online), Anki flashcards, Yomitan plugins, etc.

  - [**AiNiee**](https://github.com/NEKOparapa/AiNiee) — one-click AI long-text translator. Fits common game text workflows (MTool, Ren’Py, Translator++), and many formats (i18next, EPUB/TXT, SRT/VTT/LRC, Word/PDF/Markdown). Auto file & language detection, context consistency & glossary, AI polishing/layout/term extraction; configurable for online and local models.

  - [LinguaGacha](https://github.com/neavo/LinguaGacha) — “nearly zero-config” multi-language text translator. Supports subtitles/ebooks/game texts, compatible with many online/local models (Claude/ChatGPT/etc.), emphasizes speed and preservation of format/code style. Many WOLF/Ren’Py/RPGMaker/Kirikiri games can be “translate-and-play,” with CLI and guides.

  - [BallonsTranslator](https://github.com/dmMaze/BallonsTranslator) — DL-assisted translation & typesetting for comics/webtoons. One-click MT, WYSIWYG text editing (find/replace, batch styles), image editing & inpainting (masks/heal), OCR detection; Windows packaged build or Python source; compatible with many MT/LLM and offline models.

</details>    

### Deploying Local Models
Quantized-model deployment example (llama.cpp). <br>
Below are common, practical platforms:

**Possible platforms** 
- [**LM Studio**](https://lmstudio.ai/)  <br>
  - [**Official Guide**](https://lmstudio.ai/docs/app/basics)
  - **All-in-one**: local desktop app + OpenAI-compatible local server; **easy setup (“install and go”)**. <br>
  - Built-in model discovery/download (Hugging Face); LAN sharing.<br>
  - Includes RAG, MCP integrations, and multiple GPU runtimes (CUDA/Metal/Vulkan/ROCm). <br>

- [**Ollama**](https://ollama.com/) <br>
  - [**Official Guide**](https://docs.ollama.com/quickstart)
  - [**Ollama Github**](https://github.com/ollama/ollama?tab=readme-ov-file)
    - [**API Reference**](https://docs.ollama.com/api/introduction)
  - “Docker-for-models” **local/LAN runtime and CLI/REST API**. Supports Modelfile customization and model management.<br>
  - In 2025, official **GUI** (Win/mac) released; offers unified cloud + local options.
    - [**Ollama cloud models**](https://github.com/CYBIRD-D/FREE-LLM-API-Provider?tab=readme-ov-file#ollama-)

- [**koboldcpp**](https://github.com/LostRuins/koboldcpp)  <br>
  - Focused on writing/RP/fan-fic workflows; ships KoboldAI Lite UI (memory, world facts, character cards, scenes, etc.), multiple modes (chat/adventure/instruct/storywriter).<br>
  - Beyond text, includes TTS/ASR and Stable Diffusion image generation; multiple compatible APIs (OpenAI/Ollama compatible).<br>
  - Provides OpenAI/Ollama/Kobold compatible endpoints.<br>

[**Other Platform**](https://github.com/ggml-org#use-cases)

**Model size / quantization spec choices**  <br>
See [**LLM VRAM USAGE LISTS**](OtherModels_gguf.md) 

**Which model should I pick?** <br>
See above: 
 - **“How to choose an LLM?”**
 - **“Open-weight/Open-source local models——Which models are better to use?”** <br>

## AI Timeline

[Interactive model release timeline](https://cybird-d.github.io/AI-Model-LLM-Timeline/) · [Original static timeline](TIMELINE%201.jpg)
