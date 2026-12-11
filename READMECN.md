# 如何选择适合你的 LLM？

**大语言模型翻译入门与实践指南**

简体中文 · [English](README.md)

面向 LLM 翻译初学者，主要以视觉小说（VN）为例，也适用于游戏、小说、字幕和其他翻译任务。

## 快速开始

| 我想要…… | 从这里开始 |
| --- | --- |
| 了解基础概念、选择模型 | [FAQ 常见问题](FAQ.md) |
| 不在本地运行模型，直接翻译 | [免费 LLM API 平台](https://github.com/CYBIRD-D/FREE-LLM-API-Provider) |
| 查找本地翻译模型 | [本地翻译模型合集](https://github.com/CYBIRD-D/Local-LLMs-Collection-For-Translation) |
| 查看硬件能运行多大的模型 | [显存使用与 GGUF 量化](OtherModels_gguf.md) · [NVIDIA 显卡规格](Nvidia_GPU_Specification.md) |
| 在本地部署模型 | [部署本地模型](#部署本地模型) |
| 优化模型推理速度 | [性能优化指南](Model_Speed.md) |
| 查看模型发布时间 | [AI 模型时间轴](https://cybird-d.github.io/AI-Model-LLM-Timeline/) |

> [!NOTE]
> 文中的模型、价格、额度和性能示例保留其原参考时期的信息。最新资料请查看对应项目，并根据实际语言对及翻译任务测试模型。

## 目录

- [LLM 的优势](#llm的优势)
- [如何选择 LLM？在线 VS 本地](#如何选择llm在线-vs-本地)
  - [闭源模型](#闭源模型)
  - [本地开放权重 / 开源模型](#本地开放权重开源模型)
- [优化本地模型速度](Model_Speed.md)
- [翻译工具](#翻译工具)
- [部署本地模型](#部署本地模型)
- [AI 时间线](#ai时间线)

## 推荐翻译工具

[LunaTranslator](https://github.com/HIllya51/LunaTranslator) · [PDFMathTranslate](https://github.com/PDFMathTranslate-next/PDFMathTranslate-next) · [AiNiee](https://github.com/NEKOparapa/AiNiee) · [LinguaGacha](https://github.com/neavo/LinguaGacha)

如果本指南对你有帮助，欢迎为仓库点 Star。

> GGUF / MLX 量化、显存估算和 MoE 专家卸载请查看[量化与显存实用指南](OtherModels_gguf.md#量化与显存实用指南)。

## LLM的优势？
LLM相较传统神经机器翻译-NMT（指专门为翻译训练的序列到序列/Transformer 系统）**并非**在所有指标上全面碾压<br>

但在若干关键方面具有明显优势，尤其是**上下文，术语表与跨语言能力**等
- **更强的上下文能力**<br>
  LLM 的长上下文窗口与“上下文感知提示”，有助于保持篇章连贯、指代/省略消解、术语一致

- **术语表和语境(gpt字典）**<br>
  LLM 能**理解**指令化约束（术语/语域/语气/人称代词），在vn翻译（或**需要上下文理解**）上体验整体超过传统神经机器翻译
  - 能根据你的指令（取决于模型能力）对于翻译自动做调整 <br>
        例如，传统句子级 NMT 在缺少上下文时往往难以正确处理代词，即使使用字典也可能无法解决；[上下文感知 NMT](https://aclanthology.org/P18-1117/) 同样可以改善此问题。<br>
        对于 LLM，它可以阅读字典解释：`黄三：男性名字` <br>
        LLM 将阅读字典的解释并将其作为背景调整人称代词<br>

- **跨语言能力**<br>
  因为LLM的特性（LLM 预训练的跨语言迁移与多域泛化能力强），较新的模型更容易支持多语言

## 如何选择LLM？在线 VS 本地
### [FAQ 常见问题](FAQ.md)

关于模型/本地VS在线/部署的一些常见问答

不想通读全文可先看这个

如何选择模型取决于你对于以下因素的需求和取舍，这里做一个简单的介绍：<br>

- 只想使用本地模型但不知道大小：[**LLM显存使用表**](OtherModels_gguf.md)

### 速度/价格/性能

"Cuda out of money, pls charge💸 "

  
LLM可以分为
- **本地模型**
- **在线模型**
  - 在线模型又可分为**官方api**
  - **第三方托管api**
  
本地（托管）模型，顾名思义为用户用自己的电脑/服务器运行LLM

能运行多大参数的模型取决于 **显卡显存带宽/显存大小/算力**
  
- 无论是**本地模型**还是**在线api**，都有价格取舍的问题。<br>
  本地模型需要显卡，在线api需要按量付费，这些价格取决于模型参数大小和你使用的token数量<br>
更大的模型/更快的速度=更好的效果=更多的显存+更多的cuda core=更贵的api价格
  - 谷歌提供**免费层api**，且gemini 2.0flash通常强于70%开源小模型，但有额度限制 更大的模型=更多的限制<br>

- 如果没有8G及以上显卡（最低条件通常6G）（Mac为16G统一内存），**建议选择**[**Free API Provider**](https://github.com/CYBIRD-D/FREE-LLM-API-Provider)
  - cn内也有类似第三方平台提供一定的免费token服务
  - 笔者没有使用过AMD AI Max+ 395系列，不确定其兼容性或性能
    - 其设计类似 Mac 统一内存，理论带宽 256 GB/s，高于 M3（100 GB/s）及 M3 Pro（150 GB/s），低于 M3 Max（300/400 GB/s）；128GB 版本可分配最高 96GB 专用显存，实际速度取决于模型与后端。[AMD](https://www.amd.com/en/blogs/2025/amd-ryzen-ai-max-395-processor-breakthrough-ai-.html) · [Apple](https://support.apple.com/en-us/117736)

- 6G及以上显存显卡可选择本地部署大模型
    - 详细请看[**LLM显存使用表**](OtherModels_gguf.md)
        - 通常4B以下模型已难以保持翻译质量，8B为质量较好的甜点区 

 

 
### 隐私/审查

  -  **本地模型**：一般不用担心隐私泄露，都是在本地跑 <br>
    唯一的问题是审查（可选择特定**微调模型**避免）
    
  -  **google ai studio/免费层[API](Freellmapi.md)** 也不用担心隐私泄露，因为没有隐私（笑）。<br>
    根据 Google 自 2026-03-23 生效的[服务条款](https://ai.google.dev/gemini-api/terms)，免费服务的输入输出可能用于改进产品和机器学习技术，并可能由人工审阅。欧洲经济区、英国、瑞士的免费服务适用付费服务数据条款；符合 Cloud Billing 条件或 Workspace 企业账户的 AI Studio 也适用付费服务条款。

  -  **付费api**：因为其性质暂时无法做到E2EE端到端加密，相对接近的TEE（CC-ON/机密计算）需看云服务商是否提供。<br>
     绝大多数服务商只做传输加密与存储加密，服务端可见明文。承诺保护你的数据并定时删除，且有关闭数据用于训练的选项。
      - **审查存在**.一般**越新的模型越严格**（模型本身安全审查更先进）, 但第三方托管通常较官方api更宽松
        - 部分服务商明确有上报协议
    
  - **第三方托管开源模型**：隐私条款由托管方服务商规定<br>
    因为可选模型缘故，用户可选择已经过微调的模型来避免模型审查（托管方/平台是否有审查 笔者不能确定）

 
### 多语言/跨语言能力

   
  - 多语言能力取决于基础模型训练的**语料/模型大小/训练技术能力**
    
    - 特定的微调模型相比其基础模型会在**特定领域**进一步加强<br>
    
      - 例如[SakuraLLM](https://github.com/SakuraLLM/SakuraLLM) 针对通用日文语料与轻小说/Galgame等领域的中日语料上进行继续预训练与微调，中日翻译水平大幅增加，<br>
    但在**其他领域和语系**能力会显著下降，且失去基础模型（Qwen2.5）其余大部分功能，基本仅能用于翻译任务
        
        - 原因为针对性微调会导致训练语料在不同语言上的不均衡及模型容量/分词问题，基底模型多语言语料越少，模型越小，这种现象越明显

### 思维模型

  
  - 思维模型（Thinking）因理解上下文语境和用户指令能力进一步加强<br>
    理论上在需要**长上下文关联**的情况下（例如名字/人称）对于整篇文章的翻译会优于未开启时的结果（non-thinking mode）
    - 其文本质量同样取决于训练语料
  - 需模型本身为思维模型（进行过特定训练&具有思维mode）
    - 模拟CoT流程并不一定带来正收益
  - 思考时间较长，且思维链也需要消耗大量token，通常不适合实时快速翻译
  

### 闭源模型

<details>
<summary>价格 — 不同模型的价格不同</summary>

以 Gemini 2.5 系列历史价格及 10 USD 为例做一个快速估算（非当前报价）：

| 特性         | 2.5 Pro | 2.5 Flash | 2.5 Flash-Lite |
| :----------- | :-----: | :-------: | :--------: |
| 输入上限(或） | ~8M     | ~33.3M     |~100M      |
| 输出上限     | ~1M     |     ~4M    | ~25M       |

成本 = 未缓存输入 token × 输入单价 + 缓存命中 token × 缓存单价 + 计费输出 token × 输出单价 + 其他费用。Thinking token 按平台规则计入输出或单独收费，不重复计算；统一单价单位（如 USD/百万 token）。[官方价格](https://ai.google.dev/gemini-api/docs/pricing)。
1. 这里没有计算thinking token
2. 100token≈75 words(English)
3. 或者假设小型聊天式调用≈每次 1,000 个输入 token + 500 个输出 token.<br>
2.5 Pro：约 1,600 次调用<br>
  2.5 Flash：约 6,450 次调用<br>
  2.5 Flash-Lite 或 2.0 Flash：约 33,000 次调用<br>

> Google提供免费层（free tier）api   
> 但会受
> - 请求/分钟 (RPM)
> - Token/分钟 (TPM)
> - 请求/天 (RPD)  
> 等速率限制影响。每天配额按太平洋时间午夜重置

以下为历史额度记录，不代表当前可用额度；最新信息见[免费 API 平台](https://github.com/CYBIRD-D/FREE-LLM-API-Provider)。

| 模型              | 官方 API 免费层额度（基准）        | AI Studio 内常见/悬停观察到的额度 |
|-------------------|-----------------------------------|--------------------------------|
| Gemini 2.5 Pro    | 5 RPM / 250k TPM / 100 RPD        | 未固定显示     |
| Gemini 2.5 Flash  | 10 RPM / 250k TPM / 250 RPD       | 常见 10 RPM / 500 RPD；2025-06 起部分场景降至 250 RPD |
| Gemini 2.5 Flash-Lite | 15 RPM / 250k TPM / 1000 RPD  | 常见 15 RPM / 500 RPD |
| Gemini 2.0 Flash  | 15 RPM / 1M TPM / 200 RPD         | 常见 15 RPM / 1500 RPD |
| Gemini 2.0 Flash-Lite | 30 RPM / 1M TPM / 200 RPD     | 常见 30 RPM / 1500 RPD |

\*AI Studio vs API：AI Studio 页面提供免费使用方式，但其界面内的限额与 API 文档表格不总是完全一致；Google 会不定期调整（例如 2.5 Flash 的 RPD 曾被观察到从 500 降到 250）
</details>
  
<details>
<summary>性能 — 新闭源模型能力多方面优于开源模型</summary>

  
代表为（截至2025/08）
  - xai（grok 4）
  - Openai （GPT-5 Thinking)
  - Google (Gemini 2.5pro)
  - Anthropic (Claude 4)<br>
  同系列模型之间参数越大，能力越强 （gemini2.5 pro>flash>lite)

多项测评（benchmark）可在[Kaggle](https://www.kaggle.com/benchmarks)查看

</details>

<details>
<summary>审查 — 闭源模型普遍存在较严格的安全审查机制（也很合理）</summary>

**审查机制由弱到强为**<br>
grok3/4(容易绕过）≤ claude 3.7 ≤ gemini 2.0 series < gemini 2.5 series < openai第三方api <<< openai(越新的模型越难绕过）
1. Gemini 2.5 free tier审查疑似更严重
2. 各模型网页/客户端Chat版本审核强于api
3. 第三方托管通常审查弱于官方api

</details>

<details>
<summary>多语言/跨语言能力 — 领先的闭源模型通常有强大的跨语言能力</summary>

> 以下数量来自不同统计口径（模型评测、开发者语言清单和产品/UI 语言），不能直接作为翻译支持语言数量的横向比较。

| 模型或产品 | 报告数量 | 依据（范围） | 备注 |
|---|---:|---|---|
| **xAI Grok-3** | **27** | 官方清单（模型） | 厂商列出的文本语言列表。 |
| **xAI Grok-4** | — | — | **未披露**（无官方数据）。 |
| **OpenAI GPT-4** | **26** | 评测覆盖（翻译版 MMLU） | 评测含 26 种语言；评测≠能力上限。 |
| **OpenAI GPT-4o** | **超过GPT-4** | 官方宣称 |   |
| **OpenAI GPT-5** | — | — | **未披露**（无官方数据）。 |
| **Google Gemini 2.5 Pro** | **37** / **40+** | 开发者提示语言 / Web 应用 UI | 两套口径：开发者清单 37；Web 应用 UI 为 40+。 |
| **Anthropic Claude 3.7 / 4 / 4.1** | **15** / **11** | 官方评测覆盖 / 产品/UI 语言 | 评测：英语+14 种非英语（共 15）；UI 语言：11。 |
<details>
<summary>Grok3</summary>

  
> English（英语）、Spanish（西班牙语）、French（法语）、Afrikaans（南非荷兰语）、Arabic（阿拉伯语）、Bengali（孟加拉语）、Welsh（威尔士语）、German（德语）、Greek（希腊语）、Indonesian（印尼语）、Icelandic（冰岛语）、Italian（意大利语）、Japanese（日语）、Korean（韩语）、Latvian（拉脱维亚语）、Marathi（马拉地语）、Nepali（尼泊尔语）、Punjabi（旁遮普语）、Polish（波兰语）、Russian（俄语）、Swahili（斯瓦希里语）、Telugu（泰卢固语）、Thai（泰语）、Turkish（土耳其语）、Ukrainian（乌克兰语）、Urdu（乌尔都语）、Chinese（中文） <br>
  
 </details>

<details>
<summary>GPT-4</summary>

  
> English（英语）、Italian（意大利语）、Afrikaans（南非荷兰语）、Spanish（西班牙语）、German（德语）、French（法语）、Indonesian（印尼语）、Russian（俄语）、Polish（波兰语）、Ukrainian（乌克兰语）、Greek（希腊语）、Latvian（拉脱维亚语）、Mandarin（中文）、Arabic（阿拉伯语）、Turkish（土耳其语）、Japanese（日语）、Swahili（斯瓦希里语）、Welsh（威尔士语）、Korean（韩语）、Icelandic（冰岛语）、Bengali（孟加拉语）、Urdu（乌尔都语）、Nepali（尼泊尔语）、Thai（泰语）、Punjabi（旁遮普语）、Marathi（马拉地语）、Telugu（泰卢固语） <br>
</details>

<details>
<summary>Gemini</summary>

  
> 阿拉伯语、孟加拉语、保加利亚语、中文（简体/繁体）、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、波斯语、芬兰语、法语、德语、希腊语、古吉拉特语、希伯来语、印地语、匈牙利语、印尼语、意大利语、日语、卡纳达语、韩语、拉脱维亚语、立陶宛语、马拉雅拉姆语、马拉地语、挪威语、波兰语、葡萄牙语、罗马尼亚语、俄语、塞尔维亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、斯瓦希里语、瑞典语、泰米尔语、泰卢固语、泰语、土耳其语、乌克兰语、乌尔都语、越南语
</details>

<details>
<summary>Claude</summary>

  
> English（英语，基线）、Spanish（西班牙语）、Portuguese（Brazil）（巴西葡萄牙语）、Italian（意大利语）、French（法语）、Indonesian（印尼语）、German（德语）、Arabic（阿拉伯语）、Chinese（Simplified）（简体中文）、Korean（韩语）、Japanese（日语）、Hindi（印地语）、Bengali（孟加拉语）、Swahili（斯瓦希里语）、Yoruba（约鲁巴语）
</details>

</details>

### 本地开放权重/开源模型

<details>
<summary>开源/开放权重模型解释</summary>

  
  - 目前开源模型一般指的是开放权重模型  <br>
  - **开放权重**：指模型权重（模型本身）发布，使用、修改、微调、再分发和商业化权限取决于具体许可证（例如 MIT）<br>
  - **真正开源**：按 [OSI 开源 AI 定义 1.0](https://opensource.org/ai/open-source-ai-definition)，应允许使用、研究、修改与分享，提供充分的数据说明、代码及模型参数；不要求公开每条原始训练数据或完全复现训练结果<br>

</details> 

- **哪里寻找开源模型？** <br>
[Huggingface](https://huggingface.co/)
  - CN平台例如ModelScope(魔搭社区)

- **模型名称解释** <br>
例如 **Qwen3-8B-Thinking-2507-abliterated-Q8_0-gguf** <br>
（模型并不存在，仅为举例）<br>

  - **Qwen3**: 基底模型系列名称
    
  - **8B**：模型参数大小，常见为4B±；8B±；14B±；30B±；70B±；100B+
    - **MoE**架构模型（例如30B-A3B) 30B为总参数，A3B仅为活跃参数
    - 不同参数对应显存使用量请看下方 **量化与GPU显存对照举例**
      
  - **Thinking**: 模型为或具有thinking mode（思维模型），并非所有思维模型都会标注
  
  - **2507**：时间版本号（2025/07），通常为小版本更新
  
  - **abliterated**: 去安全审核的一种方式，通常意味着此微调模型已去审核
    - 常见还有 uncensored; NSFW; amoral（不一定为尾缀）等
   
  - **Q8_0 (gguf)**: llama.cpp的量化方式， 具体请查看链接或下文
    - [**LLM显存使用表**](OtherModels_gguf.md)
      -  **量化与GPU显存对照举例**
      - **GGUF量化类型与相对质量**

<details>
<summary>如何选择适合的模型参数大小</summary>

  
  - 通常需GPU显存 ≥ 模型文件大小 + 上下文占用
  
  - 模型规模×数据×算力越大，通常效果越好(scaling law)
    - 例如Qwen3-4B<Qwen3-8B<Qwen3-14B<Qwen3-32B
  
  - 通常开源模型规模分布：4B±；8B±；14B±；32B±；70B±；100B+
    - 小于4B的模型往往翻译质量不佳，可在Huggingface自行寻找微调版测试
      - 在此可查看其他不同大小模型例子 | [**LLM显存使用表**](OtherModels_gguf.md) 
    - Moe架构模型以**总参数**为准
  
> 说明：推荐显存为“模型文件大小 + 1GB余量”的保守估算；更长上下文或将 KV cache 放入显存时需要更多 VRAM。<br>

> 爆显存（即超过显存大小导致占用内存）会大幅降低速度（统一内存架构除外） <br>

> 理论上模型参数越大，翻译质量越高；不同系列难以对比

</details>

<details>
<summary>量化与GPU显存对照举例</summary>

  
以Qwen3 GGUF 量化尺寸与推荐显存为例（llama.cpp）<br>
这里仅讨论支持llama.cpp的GGUF模型（可由ollama/LM studio等平台布置）（MLX类似）<br>

#### Qwen3-8B（GGUF）

| 量化 | 模型文件大小 | 推荐显存（仅权重+余量） |
|---|---:|---:|
| Q4_K_M | 5.03 GB | ≥ 6 GB |
| Q5_0 | 5.72 GB | ≥ 7/8 GB |
| Q5_K_M | 5.85 GB | ≥ 7/8 GB |
| Q6_K | 6.73 GB | ≥ 8 GB |
| Q8_0 | 8.71 GB | ≥ 10 GB |

#### Qwen3-14B（GGUF）

| 量化 | 模型文件大小 | 推荐显存（仅权重+余量） |
|---|---:|---:|
| Q4_K_M | 9.00 GB | ≥ 11/12 GB |
| Q5_0 | 10.3 GB | ≥ 12 GB |
| Q5_K_M | 10.5 GB | ≥ 12 GB |
| Q6_K | 12.1 GB | ≥ 14/16 GB |
| Q8_0 | 15.7 GB | ≥ 18/20 GB |

在此可查看其他不同大小模型例子 | [**LLM显存使用表**](OtherModels_gguf.md)  
\* *Apple Mac(M1版本及以上）统一内存为RAM+VRAM，扣除6~8G系统&程序需求剩余可近似看为显存（多数优化方式需更多内存）。*<br>
\* *MOE（混合专家）例如Qwen3-30b-A3b：其总参数大小为 30B，A3B 为每 token 近似激活参数；总参数影响权重存储大小，但 CPU/GPU 混合推理或 [MoE 专家卸载/缓存](https://github.com/lmstudio-ai/lmstudio-js/blob/main/packages/lms-shared-types/src/llm/LLMLoadModelConfig.ts) 不要求全部权重驻留显存。*<br>
</details>

<details>
<summary>GGUF 量化类型与相对质量</summary>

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

具体技术文章 https://gist.github.com/Artefact2/b5f810600771265fc1e39442288e8ec9

\* *bpw（bits per weight）包含量化块的元数据。_K_S/_K_M 为混合量化方案，表中数值为对应 Q3_K/Q4_K/Q5_K 基础张量类型的 bpw，不是整个模型的固定平均值。其他张量类型与 GGUF 元数据也会影响文件大小。参见 [GGML 量化块定义](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-common.h)及[量化方案](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/quantize.cpp)。*<br>
\* *特殊情况：Gemma 3 12B Instruct QAT 虽为q4_0量化，但量化感知训练（Quantization-Aware Training, QAT）可改善相较普通训练后 Q4 量化的质量；推理速度则取决于量化格式和后端。*<br> 
</details>

<details>
<summary>哪些模型更适合使用？</summary>

  - **大多数情况下，越新越好**： 新模型通常意味着新训练技术/更多语料，在多语言方面一般更强。
    - 也存在模型越新，审查技术越严格的情况（热门模型一般会有第三方去审核微调） <br><br>
  - **模型参数越大越好**： 在你的**显存可支持范围内**，参数越大越好
    - 不同参数 但 不同量化 之间对比？
      仅针对翻译任务而言，**Q5_K_M/Q6** 及以上级别量化不会有明显质量损失，所以 Qwen3-8B-Q8_0/FP16 < Qwen3-14B-Q5_K_M
      - **QAT** （Quantization-Aware Training），例如Gemma 3 12B Instruct QAT q4其质量可超过传统训练后 q4 量化，速度取决于量化格式和推理后端<br>
    - 针对翻译和指令遵循一般无需**Q8**精度，**Q5_K_M/Q6**及以上基本无质量损失。
      - Q4 （4bit）档位一般可感知到**明显质量下滑**（除QAT外）<br><br>
  - **语言微调**：大部分模型对于**英文**支持最好（英文数据最多），别的语言质量则取决于训练数据数量与质量/训练方式与技术。<br>
    - CN模型因基底同样依赖中文（中文数据也多），会导致语言输出方面可能夹带中文
    
    社区微调模型（例如尾缀带-JP）一般是用日语数据进行微调，会显著加强EN-JP能力，但针对性微调通常会削弱其他所有语言的能力
    因其训练语料在不同语言上的不均衡及模型容量/分词问题; 基底模型多语言语料越少，模型越小，这种现象越明显<br><br>
    
  - **无审查**：如果你需要翻译的内容会被模型安全审核，则需要找无审查模型。<br>
    例如：
    - Qwen3-8B-abliterated
    - gemma-3-27b-it-abliterated
    - Llama-3-70b-Uncensored
    - Dhanishtha-nsfw
    - amoral-gemma3-12B <br>   
    其中abliterated; uncensored; NSFW; amoral等都代表去安全审核微调，其他还有意义相近的诸如evil等<br>
    取决于技术和能力，这些模型可能会有质量下降<br>

</details>

    
### [优化本地模型速度](Model_Speed.md)
<details>
<summary>这里仅作简单介绍，详细请查看上面链接</summary>

    
以LM STUDIO为例
<p align="center">
  <img src="./LM%20STUDIO.png" width="800" alt="LM Studio 截图">
</p>

1. **Context Length（上下文长度）** <br>
设定一次推理中模型可“记住/处理”的最大 token 数（包含提示词与模型生成的回复本身）。数值越大，能处理的长文本越多，但显著增加显存/内存与计算开销，超过模型训练或实现允许的最大窗口还可能导致输出异常。<br><br>
2. **GPU Offload（GPU 分层卸载）** <br>
指定将多少层网络权重与计算卸载到 GPU 上执行（llama.cpp 对应 n_gpu_layers/-ngl；设为 -1 或远大于层数通常意味着尽量全卸载）。更多层在 GPU 上可显著提升吞吐，但受显存限制；不足部分仍会在 CPU 上跑<br><br>
3. **CPU Thread Pool Size（CPU 线程池大小）** <br>
控制推理时使用的 CPU 线程数（llama.cpp 参数 n_threads）。线程数越高不一定线性提速，通常接近物理核数或系统建议值即可；很多封装默认取系统 CPU 数的一半到全部。<br><br>
4. **Evaluation Batch Size（评估批大小 / n_batch）** <br>
预填充阶段一次并行送入模型的 token 数。批越大，通常吞吐更高但占用内存/显存也更大；批大小主要影响速度与资源占用；浮点计算差异仍可能影响具体输出。<br><br>
5. **RoPE Frequency Base（RoPE 频率基数）** <br>
调整旋转位置编码（RoPE）的基频。该进阶参数影响模型如何编码位置信息；适当调大常用于尝试在更长上下文下保持稳定性（具体极限取决于模型/实现）。<br><br>
6. **RoPE Frequency Scale（RoPE 频率缩放）** <br>
RoPE 的缩放因子；改变位置编码的“粒度”，常与上项配合，用于扩展有效上下文或做长上下文实验。<br><br>
7. **Offload KV Cache to GPU Memory（将 KV 缓存卸载到 GPU）** <br>
把注意力的 K/V 缓存及相关 KQV 运算放到 GPU/显存中，可降低 CPU/RAM 压力并提升上下文的速度；是否可用取决于后端与硬件。<br><br>
8. **Keep Model in Memory（将模型常驻内存）** <br>
使已加载的模型不被自动移出系统内存，换取更快的再次调用与交互体验；代价是占用更多 RAM。<br><br>
9. **Try mmap()（尝试内存映射）** <br>
通过内存映射从磁盘“按需”映射权重，通常能加快加载并减少常驻内存占用；但当模型大于可用 RAM 时可能产生频繁页换而降速。LM Studio 提供该开关；llama.cpp 默认使用 mmap，可按需要禁用。<br><br>
10. **Seed（随机种子）** <br>
控制采样中的随机性以便复现实验结果；设定固定值有助于复现输出，但后端、并行及浮点计算差异仍可能改变结果。<br><br>
11. **Flash Attention（可选）** <br>
一种对注意力计算的高效实现，通过重排计算与分块把大量显存读写转化为片上缓存操作，从而显著降低内存占用并加速长序列推理；llama.cpp/部分后端提供 --flash-attn 开关，具体可用性取决于模型与硬件。<br><br>
12. **K Cache Quantization Type（K 缓存量化类型，实验性）** <br>
选择注意力中 K（Key）缓存的存储精度/量化格式（对应实现里的 type_k/ggml 类型）。量化 KV 缓存可明显降低内存/显存占用以换取极小精度损失或在部分场景带来速度收益；可用格式与稳定性依实现与硬件而异。<br><br>
13. **V Cache Quantization Type（V 缓存量化类型，实验性）** <br>
同上，但作用于 V（Value）缓存（实现字段 type_v）。与 K 缓存配合量化常用于长上下文或小显存卡以扩大可用窗口/降低占用。<br><br>
14. **Speculative Decoding（推测/投机解码）** | [**LM STUDIO官方介绍**](https://lmstudio.ai/blog/lmstudio-v0.3.10) <br>
Speculative Decoding（推测/投机解码）用一个更小更快的“草稿模型”先并行起草一串候选 token，再让更大的“主模型”按目标分布验证候选 token（贪婪解码时可按是否匹配判断），从而在不牺牲输出分布/质量的前提下提升生成速度.
> 一般情况下RoPE；kv cache可保持默认状态，部分模型容易出错。

</details>   

### 翻译工具

<details>
<summary>可自制游戏补丁或翻译文件</summary>

  - [LunaTranslator](https://github.com/HIllya51/LunaTranslator) —— 面向视觉小说/galgame 的一体化翻译器。支持文本抓取（HOOK/OCR/剪贴板/语音识别/文件翻译）、多种在线/本地翻译引擎、预翻译与缓存、Python 扩展；并提供 TTS 合成、日语分词与假名注音、词典查词（MDICT/在线）、Anki 生词卡、加载 Yomitan 等插件。

  - [AiNiee](https://github.com/NEKOparapa/AiNiee) —— 一键式 AI 长文本翻译工具。适配常见游戏文本工作流（MTool、Ren’Py、Translator++ 等）与多格式（i18next、EPUB/TXT、SRT/VTT/LRC、Word/PDF/Markdown）；支持自动识别文件与语种、上下文一致性与术语表、AI 润色/排版/术语提取，在线与本地模型接口可配置。

  - [LinguaGacha](https://github.com/neavo/LinguaGacha) —— “开箱即用、几乎零配置”的多语言文本翻译器。支持字幕/电子书/游戏文本等类型，兼容多家在线或本地模型（如 Claude / ChatGPT 等），强调高速度与格式/代码样式保留；多数 WOLF/Ren’Py/RPGMaker/Kirikiri 游戏可即翻即玩，并提供命令行模式与使用教程。

  - [BallonsTranslator](https://github.com/dmMaze/BallonsTranslator) —— 面向漫画/条漫的深度学习辅助翻译与排版工具。支持一键机翻、所见即所得的文本编辑（查找替换、批量样式）、图像编辑与修复（掩膜/修复画笔）、OCR 文本检测；可用 Windows 打包版或 Python 源码运行，兼容多种机翻/LLM 与离线模型。

</details>    

### 部署本地模型
以部署量化模型为例（llama.cpp) <br>
下面介绍最为常见且好用的平台

**可选择平台** 
- [**LM Studio**](https://lmstudio.ai/)  <br>
  - 一体化集成，本地 LLM 桌面应用 + OpenAI 兼容本地服务；部署简单快速（装了就能用） <br>
  - 自带模型发现/下载（Huggingface)；支持局域网共享<br>
  - 带RAG、MCP 集成与多后端 GPU Runtime（CUDA/Metal/Vulkan/ROCm） <br>

- [**Koboldcpp**](https://github.com/LostRuins/koboldcpp)  <br>
  - 重点服务写作/角色扮演与同人创作工作流；内置 KoboldAI Lite UI（记忆、世界观设定、角色卡、场景等写作工具），支持多对话模式（chat/adventure/instruct/storywriter）<br>
  - 除文本外，还内置 TTS/ASR 与 Stable Diffusion 图像生成，并提供多种兼容 API（含 OpenAI/Ollama 兼容）<br>
  - 提供 OpenAI/Ollama/Kobold 等多种兼容 API 端点<br>

- [**Ollama**](https://ollama.com/) <br>
  - 类“Docker 管模型”的本地/局域网推理引擎与 CLI/REST API，支持 Modelfile 自定义与模型管理<br>
  - 2025 推出官方 GUI（Win/mac）降低纯命令行的门槛，并提供云与本地一体化选项。

**模型大小/量化规格选择**  <br>
见上文： 
- **“本地开放权重/开源模型 —— 量化与GPU显存对照举例”**
- 及其他模型 [**Other Model GGUF**](OtherModels_gguf.md) 

 **应该选择什么模型？** <br>
 见上文： 
 - **“如何选择LLM”**？
 - **“本地开放权重/开源模型**——**哪些模型更适合使用？”** <br>
 

## AI时间线

[交互式模型发布时间轴](https://cybird-d.github.io/AI-Model-LLM-Timeline/) · [原版静态时间轴](TIMELINE%201.jpg)
