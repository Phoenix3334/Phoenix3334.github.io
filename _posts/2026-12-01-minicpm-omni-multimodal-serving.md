---
layout: post
title: "从 ViT、CLIP 到 DiT 与 Omni-Flow：多模态模型和推理系统入门"
date: 2026-12-01 20:00:00 +0800
lang: zh-CN
summary: "以输入表示、核心计算、输出重建为主线，串起 ViT、CLIP、Whisper、Codec、VAE、DiT 与 Omni；结合 MiniCPM-o 源码接口、EPD、全双工 Runtime 及昇腾实测理解多模态推理优化。"
tags: [Multimodal, Transformer, ViT, DiT, EPD, MiniCPM-o, Inference]
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 5 个问题（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">先尝试口述再展开参考回答；每组、每题均默认收起。详细推导与实验边界见原正文。</p>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>多模态架构与 Runtime</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · MiniCPM-o 全双工与普通 VLM 有什么区别？</strong></summary>
<p><strong>参考回答：</strong>除了视觉/音频编码和 LLM Thinker，还要管理 Talker、语音生成、流式 chunk 与交互状态；不能把文本输出吞吐当整个端到端实时指标。</p>
<figure style="margin:12px 0"><a href="/assets/posts/minicpm-omni-runtime.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/minicpm-omni-runtime.svg" width="100%" alt="复习示意图：minicpm-omni-runtime" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · EPD 分离的 E、P、D 分别做什么？</strong></summary>
<p><strong>参考回答：</strong>E 执行模态 Encoder，输出 embedding 等中间表示；P 处理输入 token/embedding 并建立 LLM 历史状态；D 逐步生成。E→P 传 embedding，P→D 传 KV/Hybrid state；资源池组合以负载和通信成本决定。</p>
<figure style="margin:12px 0"><a href="/assets/posts/multimodal-io-contract.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/multimodal-io-contract.svg" width="100%" alt="复习示意图：multimodal-io-contract" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>昨天面试 · DSpark 实践</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · 你如何训练 MiniCPM-o 4.5 的 Draft？</strong></summary>
<p><strong>参考回答：</strong>冻结 Qwen3-8B LLM backbone，提取 5 层 target hidden，离线 teacher feature cache 约 98.21 GiB，B300 DP8 适配 DSpark，Stage11 从 Stage10 warmstart。离线接受长度由 3.4923 提到 3.8620；不代表所有设备 E2E 都能加速。</p>
<figure style="margin:12px 0"><a href="/assets/posts/speculative-minicpm-training-serving.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-minicpm-training-serving.svg" width="100%" alt="复习示意图：speculative-minicpm-training-serving" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · 为什么独立文本加速却没有在实时全双工保留 DSpark？</strong></summary>
<p><strong>参考回答：</strong>DSpark 主要影响 Thinker AR；全双工还有 Encoder、Talker 等路径，短 chunk 的 draft/verify 成本难摊销。实测实时输出碎片化，core RTF 3.979→4.460，未晋升；token/hidden/语音同步可能相关但未证实。最终 0.4829 RTF 不是 DSpark 收益。</p>
<figure style="margin:12px 0"><a href="/assets/posts/minicpm-duplex-scheduler.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/minicpm-duplex-scheduler.svg" width="100%" alt="复习示意图：minicpm-duplex-scheduler" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · N-gram 能替代神经 Draft 吗？</strong></summary>
<p><strong>参考回答：</strong>N-gram 从已有序列检索候选，不需额外模型训练或 forward；适合重复序列，但仍要 target 验证及状态提交，不能保证解决 TTS 同步。最终具体启动配置须核实。</p>

</details>
</div>
</details>
</div>
</details>
<!-- infra-review-end -->


多模态模型究竟在 LLM 的基础上增加了什么？为什么视觉理解需要 ViT，而图像生成往往使用 DiT？语音输入和语音输出为什么需要不同的模型？SGLang 与 vLLM 为什么从 PD 走向 EPD，又进一步发展出 Omni Runtime？

在 ThermoPulse 医疗 AI 原型中，我使用过 YOLO、ResNet 和 Transformer 处理视觉信息，再将结构化结果交给语言模型。在后续 MiniCPM-o 4.5 跨平台项目中，我接触到了连续的视觉、音频与语音生成链路；而百度的 SGLang 推理工作让我更加关注这些组件进入 Runtime 后的调度和执行成本。

这篇文章面向有基本机器学习或 LLM 知识、但尚未系统学习多模态的读者。先理解**表示、融合、生成**，再理解 **Serving、EPD、全双工**。MiniCPM-o 是贯穿后半篇的工程案例，不代表整个多模态领域。

## 1. 什么是多模态？先区分任务、模型和交互

模态是信息的表现形式，例如文本、图像、音频、视频。传感器时间序列、深度图和动作也可以成为额外模态。多个输入源并不必然要求一个统一的大模型。

同样输入一张图片，分类模型可能输出一个标签，目标检测模型输出位置与类别，VLM 则可能根据问题生成自然语言。生成一张图片又是另一个方向。先问模型输入什么、输出什么，再讨论它的内部架构。

| 类型 | 输入 → 输出 | 代表性系统 |
| --- | --- | --- |
| CV 理解 | 图像 → 类别、框、掩码或特征 | ResNet、YOLO、ViT |
| 跨模态检索 | 文本/图像 → 对齐向量 | CLIP、SigLIP |
| 视觉语言理解（VLM） | 图像/视频 + 文本 → 文本 | LLaVA、Qwen-VL、MiniCPM-V |
| ASR / TTS | 音频 → 文本 / 文本 → 音频 | Whisper / CosyVoice |
| 图像/视频生成 | 文本或图像 → 图像/视频 | 扩散模型、DiT |
| Omni | 多类输入 → 多类输出 | Qwen3-Omni、MiniCPM-o |
| 全双工交互 | 持续音视频输入 ↔ 实时语音/文本输出 | MiniCPM-o 4.5 |

Omni 是能力范围，并不意味着每个叫 Omni 的模型都支持任意输入输出组合。Full-duplex 是交互方式，也不等于能够生成视频或图像。MLLM 通常以语言模型为核心；多模态生成模型则不一定包含大型自回归语言模型。

<p align="center"><a href="/assets/posts/multimodal-model-map.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/multimodal-model-map.svg" width="100%" alt="多模态模型的输入表示、理解与生成路线总览"></a></p>

*图 1 · 多模态模型知识地图：表示、理解、生成是三个不同问题。*

### 一个贯穿全文的抽象：输入适配 → 核心计算 → 输出适配

从熟悉的 Decoder-only LLM 出发，可以把多模态理解为输入、输出接口及其计算路径的扩展。这个抽象很适合 AI Infra，但需要区分轻量的编解码操作与真正的神经网络计算。

<p align="center"><a href="/assets/posts/multimodal-io-contract.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/multimodal-io-contract.svg" width="100%" alt="文本、VLM、Omni 与 DiT 的输入表示、核心计算和输出适配对比"></a></p>

*图 2 · I/O 视角下的典型模型计算链路。独立 DiT 路径不要求 LLM Backbone；各组件的位置由具体模型决定。*

| 模态 | 输入端如何表示 | 核心模型生成什么 | 输出端如何还原 |
| --- | --- | --- | --- |
| 文本 | Tokenizer + Embedding | 词表 token ID | Detokenizer / 字节解码 |
| 图像理解 | Vision Encoder + Projector | 文本 token ID | 文本 Detokenizer |
| 语音交互 | Audio Encoder + Projector | 文本及声学 token（不同组件） | Code2Wav / Vocoder |
| 图像或视频生成 | 条件编码；可选媒体 Encoder | 离散视觉 token 或连续 latent | 媒体 Decoder，例如 VAE Decoder |

所谓“输入端 Tokenizer 和输出端 Detokenizer 变复杂了”，是**广义功能类比**：不同模态需要不同的表示和重建。但 Vision Encoder 不是通常意义的文本 Tokenizer；Talker 和 DiT 是具有独立生成机制的模型，不是简单的 Detokenizer。尤其是纯文生图系统，DiT 本身就是核心生成网络，不能把它当作某个 LLM 的后处理。

这个抽象也解释了优化的继承与扩展：对 VLM 和 Omni 的语言 Backbone，传统 LLM 推理优化仍然大量适用；与此同时新增的 Encoder、Speech Model、Denoiser 和 Media Decoder 构成新的计算图、资源占用与调度边界。

## 2. 统一入口：Token、Embedding、Latent 与 Codec

LLM 并不是直接处理字符串，而是处理数值张量。多模态的起点也是如此，但不同信息的结构决定了不同表示方式。

| 数据 | 原始形式 | 常见模型表示 |
| --- | --- | --- |
| 文本 | 字符序列 | 离散 token ID → 连续 embedding |
| 图像 | H × W × C 像素 | patch embedding、视觉特征、VAE latent 或离散视觉码 |
| 音频 | 按采样率采集的波形 | Mel 特征、连续声学向量或离散 codec code |
| 视频 | 按时间排列的图像帧 | 时空 patch、帧级特征或视频 latent |

Token 可以表示计算序列中的一个位置，并不一定是整数词表 ID。视觉 Encoder 输出的每个连续向量也常被称为 visual token；它与 LLM 最后从词表采样出的离散 token 不完全相同。

Embedding 是向量表示；latent 通常指模型内部的压缩表示；codec 则强调可编码、可解码的媒体表示，可能使用离散 codebook。不要把这几个词全部理解为文本 Tokenizer。

### 文本：从词表到 Hidden States

文本经过 Tokenizer 得到 ID，再查表得到形状为 [N, H] 的 Embedding。Transformer 在这一表示上计算 Attention 和 FFN，最后通过 LM Head 映射到词表 Logits，再 Sampling。

~~~text
Text → Tokenizer → Token IDs → Embedding → Transformer → LM Head
     → Sampling → New Token IDs → Detokenizer → Text
~~~

### 图像与视频：为什么需要 Patch 和压缩？

例如 224 × 224 的图像按 16 × 16 划分，可以得到 14 × 14 = 196 个 Patch。每个 Patch 被投影为向量，附加位置信息后进入视觉网络。实际模型可以采用不同尺寸、动态分辨率、切片与压缩策略。像素网格不等于 LLM 序列长度。

视频除了空间还有时间维度，可以采样帧、建模时空 patch 或使用时序压缩。帧率翻倍并不保证视觉能力翻倍，却可能显著增加编码和 LLM 上下文成本。

### 音频：语义信息与声学细节不同

语音波形例如以 16 kHz 采样，每秒有 16,000 个采样点。直接把每个点视为 LLM token 非常低效。Whisper 一类模型先提取时频特征（如 log-Mel spectrogram），再由编码器学习语义表示；语音生成则经常使用 codec 或连续声学 latent 保存音色、节奏与发音信息。

因此输入语音的 Encoder 与输出语音的 Decoder 不需要互为逆函数。前者服务于理解，后者服务于声音重建。

## 3. 从 CNN、ViT 到 CLIP：视觉模型究竟怎样理解图像？

ResNet 使用卷积和残差结构，通过局部感受野提取特征；[ViT](https://arxiv.org/abs/2010.11929) 将图像 Patch 作为序列输入 Transformer Encoder，通过 Attention 建模空间关系。YOLO 在视觉 Backbone 之外还需要用于检测的任务头。ViT 并非只能用于分类，其输出特征也能被其他模型使用。

| 对象 | 核心作用 | 不等于什么 |
| --- | --- | --- |
| CNN / ResNet | 局部视觉特征与层次建模 | 不等于目标检测系统 |
| ViT | Transformer 视觉编码 | 不等于语言模型 |
| CLIP / SigLIP | 通过图文监督学习跨模态表示 | 不等于图像问答 LLM |
| LLaVA | 把视觉特征接到语言模型进行生成 | 不等于 CLIP 本身 |

[CLIP](https://arxiv.org/abs/2103.00020) 的经典训练方式是让配对图片与文本的表示接近，而不匹配的样本在向量空间中更容易区分。SigLIP 则采用不同的图文对比损失形式。这里的核心价值，是让视觉特征获得与语言有关的语义，而不仅仅是识别纹理。

但检索式图文对齐不是图文对话。CLIP 的相似度可以告诉我们图片更接近哪段文字，不代表它会生成一份报告。[LLaVA](https://llava-vl.github.io/) 将预训练视觉 Encoder 与 LLM 连接，并进行视觉指令训练，才形成可生成语言回答的多模态模型。

### Encoder 与 Decoder-only 为什么同属 Transformer？

Encoder-only 和 Decoder-only 可以共享很多基础计算：QKV 投影、Attention、FFN、Norm、Residual。常见区别在于信息可见范围和生成方式。

| 计算 | ViT Encoder | Qwen / Llama Decoder-only |
| --- | --- | --- |
| Attention | 通常双向 | 因果 mask |
| 目标 | 表示整段视觉信息 | 预测后续 token |
| 推理 | 通常并行编码输入 | Prefill + 逐步 Decode |
| 状态 | 通常无逐 token AR KV Cache | 自回归 KV 复用 |

不能仅凭名称认定 Encoder 都是双向的，流式音频编码可能采用因果或分块注意力；也不能认为所有 Decoder 都是 LLM 的自回归 Decode，例如 VAE Decoder 只是重建媒体。

## 4. 多模态理解：怎样把视觉与音频接入 LLM？

Encoder 输出的特征维度与 LLM 的隐藏维度可能不同，因此需要 Projector、Merger、Resampler 或 Cross-Attention 等接口。有些接口不仅改变通道数，还改变 token 数。

以连续 embedding 注入为例，Vision Encoder 输出形状为 [Nv, Dv]，Projector 将它映射成 [Nv', H]；Text Embedding 是 [Nt, H]，再按多模态模板将视觉向量填入对应位置。

~~~text
Image / Video → Vision Encoder → Projector / Resampler ─┐
Audio         → Audio Encoder  → Projector             ├→ LLM → Text
Text          → Tokenizer + Embedding                   ┘
~~~

这与经典 Encoder–Decoder Transformer（例如 T5）的 cross-attention 结构不是同一个概念。主流 VLM 可以仍然使用 Decoder-only LLM，感知编码器只是为它提供上下文。

但连接方式不止一种：外挂 Encoder 并注入 embedding、通过 Cross-Attention 访问视觉记忆、将媒体量化成离散 token 后统一进行 next-token prediction，都属于可行设计。并非所有多模态模型都必须增加一个独立 Transformer Encoder。

### 从一个真实接口看多模态 Prefill

假设用户输入一张图片并提问“图中是什么？”，其逻辑处理过程为：

~~~python
# 概念性伪代码，省略 batch、设备、特殊 token 和 position 处理
ids, image_ranges = processor.build_prompt(question, image)
x = llm.embed_tokens(ids)                       # [N, H]
z = projector(vision_encoder(image))            # [Nv, H]
x[image_ranges] = z                             # 对应视觉占位区间
hidden, kv = llm.prefill(inputs_embeds=x)
logits = lm_head(hidden[-1])
next_id = sample(logits)
# 后续 Decode 使用生成的 token 和已存在的 KV
~~~

这里的 N 包含展开后的媒体占位位置。Nv 个视觉向量不是 Nv 个来自文本词表的 token ID，但它们同样可以占用语言模型序列位置，在 Prefill 中参与 Attention 并形成 KV。实际 API 可能在 batch 维度、占位区间和模型内部特征注入方式上有所不同。

这不是我为模型虚构的机制：[MiniCPM-o 官方架构说明](https://openbmb.github.io/MiniCPM-o-Demo/site/en/model.html) 与[模型源码](https://huggingface.co/openbmb/MiniCPM-o-4_5/blob/main/modeling_minicpmo.py) 中，视觉和音频特征被用于构建融合后的 inputs_embeds，交给 Qwen3 进行自回归生成。[vLLM 多模态输入文档](https://docs.vllm.ai/en/latest/features/multimodal_inputs/) 也提供了直接输入预计算 embedding 的接口。

因此，Model Runner 不能仅管理 input_ids，还要处理媒体预处理、占位区间、embedding 注入以及位置编码。部分视觉语言模型还采用多维 RoPE 等位置机制，保存时间、高度、宽度等信息；不要把这些机制直接套用于每一种 VLM。

这就是多模态输入影响 LLM 性能的具体路径：即使 Backbone 权重不变，输入 token 数和位置布局变了，Prefill 成本、KV 容量、Attention 负载以及 batch shape 也会变化。

### 为什么只把维度对齐还不够？

随机初始化的 Projector 即使能把 [Nv, Dv] 变成 [Nv', H]，LLM 也未必知道这些向量代表什么。维度对齐是接口条件，语义对齐是学习问题。典型训练路线包括：

- 视觉/音频 Encoder 与语言模型的独立预训练；
- 使用图文、音文等配对数据训练连接模块或联合适配模型；
- 使用多模态 SFT 训练问答与指令遵循；
- 按任务增加偏好学习、强化学习或语音生成目标。

冻结哪些模块、联合优化哪些组件，取决于模型设计。多模态训练也并非只做 CPT/SFT：例如对比学习、重建、声学 token 预测和扩散损失都可能出现。

### 从我的医疗 CV 项目理解特征接口

在 [ThermoPulse](/#medical) 中，红外热图经过 YOLOv11 定位与 ResNet18 / Transformer 特征处理，使用 CUDA / TensorRT 执行视觉网络，结构化热学与视觉结果再进入经过医学 CPT / SFT 的 Qwen3-8B。这个系统级组合没有证据表明视觉 embedding 被直接注入 LLM，因此不能把它等同于端到端 VLM。

| 维度 | ThermoPulse（系统级融合） | MiniCPM-o（模型级融合） |
| --- | --- | --- |
| 感知 | ROI、视觉和热学特征 | 通用视觉、音频特征 |
| 接口 | 结构化分析结果 | 连续多模态 embedding |
| LLM | 基于分析结果生成报告 | 在多模态上下文中生成 |
| 工程重点 | CV 执行、数据接口 | Encoder、LLM、语音阶段协同 |

两者都需要将原始信号转成有意义的表示；差别在于信息以什么形式进入语言模型，以及训练能否通过连续连接联合优化。


## 5. 多模态生成：Talker、Codec、VAE 和 DiT 是什么？

理解输入与生成输出是两个方向。VLM 读图后回答文字，不代表它能够画图；Whisper 能转录语音，不代表它能合成语音。生成模型需要能够重建相应模态的表示。

### 音频生成：ASR、TTS 与原生语音对话

传统语音助手常采用 ASR → 文本 LLM → TTS。它部署简单、组件可替换，但 ASR 转录可能丢失语气、环境声和细粒度声学信息。原生语音模型可以直接消费 Audio Encoder 的连续特征，并将文本或语义 hidden states 传给语音生成模型。

[EnCodec](https://arxiv.org/abs/2210.13438) 是神经音频压缩的一类代表。神经 Codec 可把波形压缩成低帧率表示，再用 codebook 将特征量化成离散 code（例如多级残差向量量化）；解码器将其重建为 waveform。不同语音模型也可能分别使用语义 token、声学 token、连续 Mel 特征或 flow-based decoder。

~~~text
理解：Waveform → Audio Encoder → Semantic Features → LLM
生成：Text / Hidden States → Speech Model → Codec Tokens / Acoustic Latent → Waveform
~~~

Thinker 负责语义和语言生成；Talker 负责产生语音相关表示；Code2Wav / Vocoder 负责波形重建。三者不是必然各自一个 Transformer，也不是所有系统都采用这套命名。

### Code2Wav：为什么语音 Detokenization 是一个计算阶段？

文本 Detokenizer 主要把词表或字节 ID 还原成字符序列；Code2Wav（Code to Waveform）则需要从压缩声学表示重建连续波形。例如输出 24 kHz 的音频时，每秒对应 24,000 个采样点，但不意味着 Talker 要逐一预测这 24,000 个采样点。

| 模块 | 输入 | 输出 | 典型计算 |
| --- | --- | --- | --- |
| Thinker | 多模态 embedding、历史上下文 | 文本 token、语义 hidden states | LLM AR |
| Talker | 文本、hidden states、声音条件等 | 声学 token | AR 或其他生成机制 |
| Code2Wav | 语音 token 与相关条件 | PCM waveform | Codec Decoder、Flow / ConvNet、上采样 |

MiniCPM-o 4.5 使用流式 Flow Matching 及波形合成链路。Qwen3-Omni 则通过多码本声学表示与因果卷积式解码降低音频重建延迟。它们都实现 Code2Wav 的功能，却有不同的计算结构。Vocoder 通常特指由声学特征重建波形的模块；在包含 Flow 与 Vocoder 的实现中，Code2Wav 可以覆盖两者。

从 Infra 角度，重要的是这部分不是普通 CPU 字符串后处理：需要关注设备算子、音频状态、chunk 粒度、跨阶段同步和缓冲区。Talker 还可能有自己的 KV Cache，不能复用 Thinker 的 KV 来替代。

### 图像与视频生成：从 VAE 到 Diffusion Transformer

[VAE](https://arxiv.org/abs/1312.6114)（Variational Autoencoder）学习潜在变量表示。图像生成系统常使用一个预训练 VAE 把高分辨率图像映射到更小的空间 latent，并在生成完成后把 latent 解码为图像。图生图会用到图像编码；纯文生图推理则通常直接从噪声 latent 开始，不需要先编码一张输入图片。

扩散/flow-based 生成模型学习从噪声逐步得到符合条件的媒体表示。传统 latent diffusion 常使用 U-Net；[DiT](https://arxiv.org/abs/2212.09748) 用 Transformer 处理带噪 latent 的 patch，并根据时间步和条件预测更新方向。Flow Matching 与 diffusion 的训练目标和采样方程不同，这里只概括它们常见的迭代生成执行模式。

~~~text
Prompt → Text Encoder → Conditioning ────────────────────────┐
                                                              ↓
Noise latent → DiT step 1 → DiT step 2 → ... → DiT step K → VAE Decoder
                                                              ↓
                                                          Image / Video
~~~

DiT 中的 Transformer 与 LLM 共享矩阵乘法、Attention 和 FFN 等计算基础，但典型 DiT 每次更新一组 latent，重复多个去噪或流积分步骤；自回归 LLM 则沿序列追加 token。DiT 不等于 Decoder-only LLM 加一个 VAE，也不等于用于视觉理解的 ViT。

### AR 与 Diffusion：推理 Infra 的第二条主线

| 维度 | AR 生成（LLM / 部分 Talker） | Diffusion / Flow（典型 DiT） |
| --- | --- | --- |
| 每步处理 | 下一个 token 或 token block | 一组空间/时空 latent |
| 循环依赖 | 历史已生成 token | 上一步更新后的 latent |
| 常见状态 | KV Cache、采样状态 | Latent、时间步、条件特征 |
| 典型指标 | TTFT、TPOT、tokens/s | Steps/s、生成延迟、images/s |
| 优化 | Continuous Batching、Paged KV、Spec Decode | DiT batching、attention、序列并行、计算图、特征复用 |

两类生成都具有顺序迭代，但每一步内部的并行度、缓存语义和调度策略不同。某些图像模型使用离散视觉 token 自回归生成，某些语音模型使用扩散或 flow，不能按输出模态直接判定计算范式。

## 6. Omni：从多个独立模块到统一交互

前面几类任务可以组成完整系统，但组成方式决定了信息能否在模块间充分流动。以语音助手为例：

| 架构 | 信息接口 | 优势与限制 |
| --- | --- | --- |
| ASR → LLM → TTS | 文本 | 组件独立，但转录可能损失声学信息 |
| Encoder → LLM → Speech Decoder | 连续特征、文本或 codec | 可联合学习，保留更多跨模态信息 |
| 原生统一 token 模型 | 多模态 token 序列 | 可统一建模，但表示与训练设计复杂 |

[Qwen3-Omni](https://arxiv.org/abs/2509.17765) 采用 Thinker–Talker MoE 架构，Thinker 接受多模态输入并生成文本，Talker 生成多码本的语音表示，Code2Wav 负责重建。它与 MiniCPM-o 都体现了语义处理和声学生成的分工，但两者的语音模块、时间建模、路由与推理实现不同。

端到端也不是说只有一个神经网络。多个可微连接的学习组件可以构成联合训练的端到端模型；系统级 pipeline 可以同样提供多模态能力，却未必端到端联合优化。

最后，是否支持 Full-duplex 与是否 End-to-end 是独立维度。传统 turn-based 模型可以端到端；持续对话也可以由多个模块通过调度实现。MiniCPM-o 4.5 的特别之处正是在全模态建模基础上显式处理连续交互时间轴。

## 7. MiniCPM-o 4.5：理解模型而非重新发明 Transformer

<p align="center"><a href="/assets/posts/minicpm-omni-runtime.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/minicpm-omni-runtime.svg" width="100%" alt="从多模态编码、EPD 数据边界到 Omni-Flow 持续交互的逻辑架构"></a></p>

*图 3 · 多模态推理的计算组件、数据边界与 Session 循环。为便于解释而绘制，不是特定框架的物理部署拓扑。*

根据 [MiniCPM-o 4.5 技术报告](https://arxiv.org/html/2604.27393v1) 第 2 节，它采用约 9B 参数的全模态架构：

| 组件 | 作用 | 公开报告中的配置 |
| --- | --- | --- |
| Vision Encoder | 图像与视频特征 | SigLIP ViT + Resampler；每个图像 slice 从 1024 压缩至 64 tokens |
| Audio Encoder | 流式音频特征 | Whisper Medium + Projector；约 50 → 10 tokens/s |
| Thinker | 多模态理解、Listen/Speak 控制与自回归文本生成 | Qwen3-8B Decoder-only Backbone |
| Speech Token Decoder | 文本及上下文特征到语音 token | 轻量自回归语音模型 |
| Waveform Decoder | 语音 token 到波形 | Streaming Flow Matching / waveform synthesis |

这些压缩发生在 LLM 之前。视觉 token 数与分辨率、切片和帧数有关；音频 token 数与时长有关。因此 Encoder 不只是一个前处理模块，它还改变了后续 Prefill 长度、KV 占用与传输开销。

语音生成也没有让 8B Backbone 承担所有高频声学 token。它主要生成文本和相应 hidden states，较小的下游语音模型负责声学序列。这种计算分工使语言推理与语音合成可以分别优化。

这里讨论的是典型 Encoder-based MLLM，并不是所有多模态模型都使用同一种接口。例如视觉生成中的 DiT 往往处理 latent 上的去噪过程，不应机械地等同于 LLM 自回归 Decode。

### Thinker、Talker 与 LLM Decode 的关系

Thinker 并不是 Qwen3-8B 之外的额外模型，而是对这个 Backbone 功能的命名。它运行常规 Attention、FFN、LM Head 和 Sampling，生成文字及交互控制 token；在全双工下，每个时间窗口还需要决定监听还是输出。Talker 则接收文本及其隐藏状态等条件，生成语音 token，之后由流式声学解码模块重建波形。两条 AR 链路可能分别维护自己的生成状态，不能把所有 Decode 耗时归为语言模型。

## 8. 从 PD 到 EPD：模型组件与部署阶段的区别

PD 分离将同一个 LLM 的 Prefill 和 Decode 放入不同实例；EPD 则进一步把多模态 Encoder 拆成独立资源池。常见布局包括 EPD 聚合、EP/D、E/PD 和 E/P/D。

| 阶段 | 典型执行特征 | 调度变量 |
| --- | --- | --- |
| Encode | 多 token 并行特征提取 | 分辨率、帧数、音频长度 |
| Prefill | 构建语言模型上下文与 KV | 输入 token 数、batch |
| Decode | 逐步生成、读取权重及 KV | 活跃序列、输出长度、KV 预算 |

这些只是常见瓶颈倾向，并非 Encode/Prefill 一定算力受限、Decode 一定带宽受限。实际需要结合 batch、模型、设备与 profiling 判断。

EPD 的两个跨实例数据边界尤其重要：E→P 通常传输 encoder embeddings，P→D 则传输 LLM 的 KV 等生成状态。以 BF16 为例，N 个 H 维 encoder embedding 的原始张量大小为 2 × N × H bytes。对标准 MHA/GQA，KV 的理论大小为 2 × L × S × Hkv × dh × b bytes，其中 L 是层数，S 是序列长度，Hkv 是 KV head 数，dh 是 head dimension，b 是每元素字节数。MLA、量化或分页布局等需要另算。

两种缓存因此也不相同：Encoder Cache 复用编码后的特征；Prefix/Radix Cache 复用已经构造的 LLM 上下文 KV。命中前者不代表一定命中后者，缓存键还必须区分模型、预处理与多模态内容。

[SGLang EPD 文档](https://github.com/sgl-project/sglang/blob/main/docs/docs/advanced_features/epd_disaggregation.mdx) 和 [vLLM Encoder Disaggregation 技术博客（2026-11-11）](https://vllm.ai/blog/2026-11-11-encoder-disaggregation-epd) 都介绍了独立 Encoder 资源池与既有 PD 路径的组合。分离是否有收益取决于负载差异、队列隔离、特征复用、跨实例传输和额外资源成本，而非阶段越多越好。

EPD 是**部署层**概念；Thinker / Talker / Code2Wav 是**模型执行组件**，两个维度不能混为一谈。普通 VLM 的 EPD 支持也不能直接推导出 Native Duplex 的 E/P/D 完全分离已可用。

## 9. Omni-Flow：全双工为什么不是普通 Streaming？

传统 LLM 即使逐 token 流式返回输出，当前请求的输入通常已经确定。MiniCPM-o 的不同在于，新的感知信息可以在一次持续交互中反复进入模型。

论文第 3 节将每个时间单元的视觉表示、音频表示和输出组织起来。用简化形式表示：

~~~text
g[k] = [vision[k]; audio[k]; output[k]]
context = g[1] + g[2] + ... + g[k]

Chunk 1: observe → listen
Chunk 2: observe → speak → text tokens
Chunk 3: observe → speak → text tokens
Chunk 4: observe → listen
~~~

在论文的消融实验中，1 秒时间窗口、显式边界和 Listen-Speak 控制是较好的组合。每个窗口先处理新输入，再决定输出行为，仍遵循标准因果计算。历史输出可以成为后续上下文的一部分，但最终合成的 waveform 不需要原样回灌到 Thinker。

这就把一次性 Prefill→Decode 变成持续的增量 Prefill / Decode 循环。全双工强调采集、生成与播放在交互时间上并行，并不要求在同一份 KV 上同时进行互相冲突的写操作。

另一个容易忽略的问题是生成的文本与实际播放的语音之间存在进度差。TAIL（Time-Aligned Interleaving）控制文本生成相对于语音播放的超前量，同时保留少量 look-ahead 以保证语音质量。对于实时场景，已经过时但尚未播放的内容比低吞吐本身更值得关注。

## 10. 多模态 Serving：从 EPD 到 Omni Runtime

普通 VLM 的服务链路通常是 Encoder → LLM Prefill/Decode；Omni 服务还可能出现独立 Talker、Code2Wav，图像/视频生成则可能出现 Text Encoder → DiT → VAE Decoder。现代 [vLLM-Omni 架构文档](https://docs.vllm.ai/projects/vllm-omni/en/latest/design/architecture_overview/) 将多种计算组织为 Stage DAG，由编排层管理依赖、调度和异步数据传输；[SGLang Diffusion 分离文档](https://github.com/sgl-project/sglang/blob/main/docs/docs/sglang-diffusion/disaggregation.mdx) 则展示 Encoder、Denoiser、Decoder 的独立服务方式。这里的 diffusion Decoder 是媒体重建阶段，不是 PD 中的 LLM Decode。

| 划分维度 | 例子 | 解决的问题 |
| --- | --- | --- |
| 模型功能组件 | Encoder / Thinker / Talker / DiT / VAE | 谁负责哪类计算 |
| 运行阶段 | Encode / Prefill / Decode / Denoising | 工作负载何时执行 |
| 服务部署 | E/PD、E/P/D、Omni stage pools | 阶段放在哪里、怎样传数据 |
| 并行策略 | TP、DP、EP、PP、CP | 同一阶段的计算如何分布 |
| 交互语义 | Turn-based、Streaming、Full-duplex | 输入输出如何随时间到达 |

注意 EPD 中的 E 是 Encoder，而 MoE 并行中的 EP 是 Expert Parallelism。两者无关。

### Full-duplex：Request 生命周期从直线变成环

理解第 9 节的 Omni-Flow 后，再看 Runtime 就容易得多：普通文本服务接受一个已经确定的 Prompt，然后在这个上下文上生成；全双工模型则需要把未来到达的外部输入不断追加到同一交互上下文。这不是改变自回归的概率分解，而是改变输入到达方式和请求的生命周期。

<p align="center"><a href="/assets/posts/minicpm-duplex-scheduler.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/minicpm-duplex-scheduler.svg" width="100%" alt="传统单向 Request 与 MiniCPM-o 全双工 Session 的 Scheduler、KV 管理和生命周期对照"></a></p>

*图 4 · Request 生命周期从直线到环。根据模型交互语义与上游设计重新绘制的逻辑示意，不是官方源码类图；循环代表状态推进，不意味着同一个 KV 被无序并发修改。*

~~~text
Turn-based:
    Submit prompt → Prefill → Decode × N → EOS → Finish

Full-duplex:
    Open Session → Initialize context
                         ↓
          Wait / Append new media unit
                         ↓
                 Incremental Prefill
                         ↓
                AR Decode / Decision
                   ↙             ↘
                Listen           Speak → Talker → Code2Wav
                   ↘             ↙
                   Next input unit
                         ↓
                  ... until close
~~~

传统模型本来就可以执行 Chunked Prefill、Continuous Batching、请求抢占与恢复，因此不能简单说传统 Scheduler 永远只计算一次 Prefill，或者整个 Request 对象都是只读的。真正的变化是：原先通常固定的外部输入序列，在 Native Duplex 中需要支持持续追加；一次生成结束也不再自动意味着会话结束。

| Runtime 契约 | 普通 Turn-based | Native Full-duplex |
| --- | --- | --- |
| 输入 | Prompt 通常在提交时确定 | 外部音视频、文本可增量到达 |
| 调度 | 已有 Prompt 与输出序列的计算推进 | 增量输入、生成、等待与恢复 |
| KV | 随上下文构建与生成增长，可回收或抢占 | 还需维护跨 unit 的上下文与历史保留策略 |
| 结束语义 | EOS / 长度上限通常完成本次请求 | Unit、Response、Session 有不同结束条件 |
| 输出 | 文本或媒体增量返回 | 还需关联响应、播放、取消与后续感知 |
| 资源 | 以请求和 token budget 为中心 | 还需考虑会话驻留、输入积压与实时 deadline |

这里的“直线变成环”是单个交互生命周期的变化，不是说整个推理引擎从来没有循环，也不是说每一次音频采集都一定触发一个完整的 LLM forward。输入可以缓冲，实际 unit 边界由模型和服务策略决定。

### Chunked Prefill 与 Duplex Incremental Prefill

这两个概念容易被混淆。传统 Chunked Prefill 通常将已经知道的长 Prompt 分段计算，使 Prefill 与其他请求的 Decode 更容易共享设备资源。Duplex Incremental Prefill 的输入本身还在继续形成，新采集的媒体会成为下一段上下文。

| | Chunked Prefill | Duplex Incremental Prefill |
| --- | --- | --- |
| Chunk 来源 | 已有 Prompt 的计算分片 | 后续实际到达的输入单元 |
| 主要目标 | 限制单次计算规模，改善调度 | 持续感知并推进交互 |
| 历史 KV | 构建已提交的上下文 | 跨交互单元持续更新 |
| 决策依据 | Token budget、batch、延迟目标 | 还需考虑媒体到达、当前输出和实时约束 |

两者可以复用同类 attention / prefill kernel，但不应复用一套未经验证的请求结束规则。

### vLLM-Omni 如何组织 Session、Scheduler 和 Model Runner？

参考 [Unified Full-Duplex Framework](https://docs.vllm.ai/projects/vllm-omni/en/latest/design/fullduplex/)（2026-12-01 查阅），可恢复的 Stage 0 请求由会话持有：首个输入使用 `submit_initial`，之后使用 `submit_update`。模型相关的输入规划及输出决策由 DuplexModelPlugin 提供。会话层负责协调输入、响应与播放，普通 turn-based 路径不需要承担全部 duplex 逻辑。

从系统分层看，我会把它拆为四类责任，而不是把所有改动都塞进 AR Scheduler：

| 层次 | 需要维护的契约 |
| --- | --- |
| Stream Ingress / Session | 数据到达顺序、缓冲、身份、关闭与中断 |
| Orchestration / Connector | 可恢复请求与阶段之间的条件张量、输出及生命周期 |
| AR Scheduler / KV Manager | 追加后的 token 预算、执行推进、等待恢复、缓存分配 |
| Model Runner / Worker | 模型特定位置、Embedding、采样、Graph 与设备状态 |

一次 Listen 或 chunk 结束不必销毁整个上下文。在 MiniCPM-o 的原生可恢复会话中，打断可以结束当前回复并使待播放音频失效，同时保留 Thinker 请求及历史；这是一种具体模型策略，不应推广为所有取消操作都不释放 KV。重新接收输入时，必须保证已计算 token、未计算输入和缓存位置一致。

这与单纯把 Encoder、Thinker 和 Talker 拆成不同 Stage 不同：Stage DAG 解决计算依赖；Session-aware Runtime 解决这些 Stage 如何在持续交互中保存与推进状态。

### Duplex KV Manager：容量边界不等于 Attention 可见范围

这是 MiniCPM-o 对通用运行时提出的一个很典型的 Correctness 问题。[MRv2 性能设计记录](https://docs.vllm.ai/projects/vllm-omni/en/latest/design/minicpm_o45_mrv2_performance/#duplex-allocation-bounds-and-attention-visibility) 描述了 vLLM 0.33 中的历史问题：用于限制分配规模的窗口被 MRv2 错误解释为普通 sliding-window attention 的屏蔽范围，导致尚有效的历史 block 不可见。修复将 attention mask 与容量限制分开，让 duplex manager 决定实际淘汰。

~~~text
Allocation bound       → 控制资源预算
Eviction policy        → 决定哪些历史状态应释放
Attention visibility   → 决定当前计算可以读取哪些仍有效的 KV
~~~

三者必须协同，但不是同一个变量。这与我在 SGLang 中排查 DCP KV 索引、DP Health 调度状态和 PP Stream 生命周期时形成的认识一致：调度器与设备执行之间的契约失配，可能在没有模型权重错误的情况下破坏结果。

### Talker 为什么也需要 AR Runtime？

Talker 在 MiniCPM-o 中同样采用自回归生成，只是预测的是语音编码而非文本词表。它有自己的状态、词表、采样与 KV，不应把它理解为一次普通的文本 detokenization。

| 技术 | Thinker | Talker |
| --- | --- | --- |
| 自回归目标 | 文本与控制 token | 语音 codec token |
| KV Cache | 语言模型历史 | 独立声学生成历史 |
| 输出接口 | 文本、已提交的 hidden states | 已提交的语音编码 |
| 调度压力 | Prefill、生成与上下文长度 | 频繁的短步执行、音频消费进度 |

因此语义生成与语音生成可以复用 AR Engine 的基本执行机制，但仍需要分别适配。

### K-step 与 DSpark：两种不同的 AR 加速方向

关于 N-gram、MTP、EAGLE、DFlash、DSpark 与 ReaDy 的 Draft 机制、无损验证、训练数据和 Runtime 状态契约，参见 [投机解码全景](/blog/2026/12/15/speculative-decoding-from-mtp-to-dspark/)；其中也整理了 MiniCPM-o 的 B300 DP8 训练与 Ascend 独立/全双工部署对照。

根据上游 [MiniCPM-o MRv2 profiles](https://docs.vllm.ai/projects/vllm-omni/en/latest/design/minicpm_o45_mrv2_performance/) 的 CUDA turn 配置，Talker 可以采用 K-step 连续执行；也可以配置独立 Talker DSpark Draft。前者将连续 codec frame 的计算推进放在更紧凑的执行路径上，后者用候选和验证减少目标模型的生成开销。它们不是同一种算法，即使运行时复用某些基础设施。

~~~text
普通 AR:      Schedule → Forward → Sample → Schedule → Forward → Sample

K-step:       Schedule → [Forward → Sample → Forward → Sample → ...]
                           每一步仍依赖上一帧的确认结果

DSpark:       Draft proposals → Target verification → Commit accepted prefix
                           候选可以并行验证
~~~

| | K-step | DSpark |
| --- | --- | --- |
| 主要减少的开销 | 外层调度、同步及固定执行开销 | 昂贵 Target Forward 的次数 |
| 是否依赖独立学习式 Draft | 不要求 | 要求 |
| 核心约束 | 逐步更新采样、位置与 KV | 保持目标分布、正确处理拒绝与接受 |
| 适用判断 | 每步固定开销是否显著 | 接受长度能否覆盖 Draft 与验证成本 |

截至 2026-12-01 的上述官方文档，Talker DSpark 需要对应声学模型的 Draft checkpoint，且不与 K-step 或 Native Duplex 同时使用；Thinker 的学习式 Draft 也不适用于该文档所述原生 Duplex 请求。不能把普通 Turn 支持推导为全双工支持，更不能将我训练的 Thinker Draft 直接用于 Talker。

### 从 Request State 扩展到 Session State

在常规 Serving 中，连续批处理可以把不同请求的 Prefill 和 Decode 交错执行；全双工则还需要为同一个交互 Session 保存状态，并接收新的输入单元。

我会把需要关注的状态抽象为：

~~~text
Session State =
    LLM KV Residency / Position
  + Pending Audio / Video
  + Listen / Speak State
  + Speech Decoder State
  + Audio Buffer & Playback Progress
  + Deadline Slack
~~~

这是我的系统分析抽象，不是官方固定数据结构。后续值得验证的问题包括：不同媒体负载下应分配多少计算资源；何时保留或迁移会话状态；如何避免音频积压和过期输出；以及如何在实时性约束下选择 AR 执行策略。

MiniCPM-o 是推动和验证这些通用能力的典型工作负载，不代表所有相关框架改动均由该模型独立发起。[SGLang-Omni MiniCPM-o cookbook](https://sgl-project.github.io/sglang-omni/cookbook/minicpm_o.html) 与 [vLLM-Omni MiniCPM-o recipe](https://github.com/vllm-project/vllm-omni/blob/main/recipes/OpenBMB/MiniCPM-o-4_5.md) 可用于继续阅读部署实现。本节上游设计分析与第 11 节本人在 llama.cpp-omni / Ascend 上完成的实测工作分开，不宣称我参与了这些 vLLM-Omni 改动。

### 哪些 LLM Infra 优化可以迁移？哪些需要重新设计？

这里我倾向于将技术积累分为两个层次：共用的计算机制，以及由新工作负载引入的 Runtime 语义。不是每个多模态模型都需要重新写一套 Transformer Runtime。

| 技术 | 主要迁移范围 | 需要重新验证的边界 |
| --- | --- | --- |
| Attention、GEMM、Norm、算子融合 | Encoder、Thinker、Talker、DiT 中相应算子 | mask、shape、layout、精度和 backend |
| Paged KV、Prefix Cache | AR Thinker、部分 AR Talker | 多模态内容标识、位置、各模型独立状态 |
| Continuous Batching | AR 模型的多请求执行 | 动态媒体长度、实时 Session、阶段间等待 |
| CUDA / ACL Graph | 稳定计算图的各类组件 | 动态分辨率、音频 chunk、图捕获及缓冲生命周期 |
| Speculative Decoding | 兼容的 AR 生成阶段 | 接受长度、验证成本、控制 token 与时间边界 |
| TP / DP / EP / PP / CP | 取决于对应网络架构 | 稠密或 MoE、通信拓扑、序列维度、负载特征 |
| PD / EPD / Stage Disaggregation | 异构计算组件与阶段资源池 | 数据传输、排队、缓存驻留、端到端 SLO |

例如 MiniCPM-o 的 Qwen3-8B 是稠密 Decoder-only Backbone，不应把 DeepSeek 的 MLA、MoE EP 或特定通信算子当作默认配置。DiT 通常没有与 LLM 逐 token 生成完全相同的 KV 生命周期，也不能机械地套用 PagedAttention 或 AR 投机解码。

### 从 Profiling 判断到底应该优化哪一个 Stage

对于 Infra 工程师，我更关注各组件的输入输出张量、算子结构、状态生命周期、调度粒度与测量边界，而不是要求深入掌握每一种视觉或声学模型的训练算法。

| 阶段 | 优先观察 | 可能的优化方向 |
| --- | --- | --- |
| Encoder | 媒体尺寸、帧数、encoder latency、GEMM / Attention | 动态 batching、图捕获、特征复用 |
| Thinker | Prefill / Decode、KV、TPOT、HBM、通信 | 现有 LLM Runtime 优化 |
| Talker | 语音 token rate、KV、chunk latency | AR 调度、减少同步、图与融合 |
| Code2Wav | Waveform latency、RTF、卷积与 flow 热点 | 算子融合、上采样、流水线重叠 |
| DiT | Denoising steps、latent shape、Attention / 通信 | 并行策略、batching、图与特征复用 |
| 整个 Session | 首音频、尾延迟、音频积压、deadline miss | 跨阶段资源配比、状态管理、backpressure |

Thinker 通常是以 LLM Runtime 为核心的工程师最容易深入的模块，但参数量大不代表它始终主导端到端延迟。若某一阶段占串行总耗时比例 p，局部加速 s 倍，则整体理论加速为 1 / ((1 − p) + p / s)。对于并行流水线，应改用关键路径、服务率与排队分析。

这也与我在 SGLang 中使用 Nsight 对组件归因、在 Ascend 上使用 msprof 进行阶段 profiling 的经验一致：先确定系统瓶颈，再优化局部算子，并通过同口径端到端测试验证收益。

## 11. 工程案例：从 B300 Draft 到 Ascend 910C

我的 [MiniCPM-o 4.5 / Ascend 项目](https://github.com/Phoenix3334/minicpmo45-ascend) 使用 DeepSpec 续训 DSpark Draft，并在 llama.cpp-omni / ggml-CANN 上进行部署与优化。冻结 Target 后，对 Daily-Omni、Video-MME、Seed-TTS 等 4,197 个多模态样本预计算教师特征，再在 8×B300（DP8）上训练五层 Draft；随后转换 GGUF 并接入昇腾运行时。

这里的关键不是给多模态大模型重新做预训练，而是利用目标模型特征学习更便宜的候选生成。在部署阶段则要处理 KV 位置、接受 token 提交和全双工状态对齐。

### 为什么更高的接受长度不一定意味着全双工更快？

| 测量维度 | 项目实测 | 适用范围 |
| --- | --- | --- |
| Draft 质量 | 平均接受长度 3.4923 → 3.8620 | 固定 644 个文本评估样本 |
| 独立投机解码 | 文本 k=2：1.87×；15 帧多模态：1.49× | 独立 benchmark |
| 全双工尝试 | Core RTF 3.979 → 4.460（变差） | 独立探索实验，不与最终基线混比 |
| 最终全双工配置 | Core RTF 0.6754 → 0.4829 | 同一 120 s 视频、37 chunks、4 seeds；关闭 Thinker speculation |

多模态数据训练出的 Draft，在固定文本评估集上接受长度提高，并不自动证明在全双工场景也加速。实际实时 Chunk 中生成长度较短，额外 Draft Forward、验证和 KV 同步可能无法摊薄。在本项目的探索实验中，开启投机反而让 RTF 变差，并伴随输出连续性问题；最终实时配置选择关闭 Thinker speculation，保留独立文本和多模态投机路径作为另一个工程资产。

这和我在 [DSpark SPS 与 Runtime Correctness](/blog/2026/11/24/dspark-sps-runtime-correctness/) 中讨论的硬件感知验证预算是同一类问题：算法收益必须和真实执行成本匹配。但这里还多了时间窗口和语音输出的约束。

### 从算子到 RTF：为什么要优化完整链路？

在 910C 上，我参与的优化覆盖静态前缀 KV 复用、TileLang-Ascend AOT、QK-Norm + RoPE 融合、ACL Graph，以及视觉和语音链路的执行优化。

| 指标 | 结果 | 边界 |
| --- | --- | --- |
| QK-Norm + RoPE 融合 | Decode 0.47 → 0.78 tok/s | 独立 llama-bench 算子集成测试 |
| Host launches | 18,214 → 1,301 | VPM patch-mm、融合和 ACL Graph 等组合优化，不归因于单一 kernel |
| Core RTF | 0.6754 → 0.4829（−28.5%） | 配对 120 s 全双工测试；项目记录中的 core timing boundary |
| Accuracy gates | 4/4 PASS | VideoMME、Daily-Omni、TTS SIM、TTS WER 的项目准入指标 |

RTF 是处理耗时与对应音频时长之比。对于完全串行的简化流水线，chunk cost 可以写成 Encoder + Prefill + Decode + Speech Token Generation + Waveform Synthesis 的时间之和；若阶段可重叠，实际延迟由关键路径和队列决定，不能简单相加。

本项目的 0.4829 是定义明确的 Core RTF，并非包括网络、客户端采集与真实播放在内的完整用户侧延迟。平均 RTF 低于 1 也不能保证每个时间窗口都按时完成。实时系统还应记录 chunk P95/P99、首音频延迟、播放 underrun 与打断后的残留输出。

实验配置、团队贡献、复现口径及未采用路线见[项目仓库](https://github.com/Phoenix3334/minicpmo45-ascend)。本文不将组合收益归因于单一算子，也不将独立 benchmark 的投机收益叠加到最终 RTF。

## 12. 从 Token Throughput 到实时 Session Goodput

对于文本 LLM，我通常关注 TTFT、TPOT、吞吐、KV 容量和单位成本。对于全双工模型，还需要考虑感知更新是否及时、语音是否连续、Session 是否满足 deadline。

可以把满足交互约束的 Session 数或按期完成的交互单元数作为 Goodput 的候选定义，再对 Encoder、Thinker、Talker 和 waveform 阶段进行容量估计。进一步扩展到多实例时，应评估跨阶段传输成本、KV 和语音状态的驻留，以及不同负载下的最优资源分配。这是下一步值得验证的系统问题，而非本项目已经实现的生产级 EPD 调度。

回到最初的问题：主流多模态模型在计算层面延续了熟悉的 Transformer，但在系统层面增加了新的表示、计算组件、缓存对象和时间约束。理解这些边界，才能判断应该优化 Encoder、语言模型的 Prefill/Decode、语音生成，还是整个 Session 的关键路径。

## 附录：常用术语速查

| 术语 | 全称或含义 | 所在层次 |
| --- | --- | --- |
| CV / VLM / MLLM | Computer Vision / Vision-Language Model / Multimodal LLM | 任务或模型类型 |
| ViT / CLIP | Vision Transformer / Contrastive Language-Image Pre-training | 视觉编码 / 跨模态对齐 |
| ASR / TTS | Automatic Speech Recognition / Text-to-Speech | 语音理解 / 合成任务 |
| Codec / RVQ | 编解码系统 / Residual Vector Quantization | 媒体表示 |
| VAE / DiT | Variational Autoencoder / Diffusion Transformer | Latent 编解码 / 生成网络 |
| AR / CFM | Autoregressive / Conditional Flow Matching | 生成机制 |
| Thinker / Talker / Code2Wav | 语言理解生成 / 语音表示生成 / 波形重建 | 模型功能组件 |
| EPD / DAG | Encode–Prefill–Decode / Directed Acyclic Graph | 计算阶段 / 执行依赖 |
| TAIL | Time-Aligned Interleaving | 时间对齐的语音生成 |
| TTFT / TPOT / TTFA | Time to First Token / Time per Output Token / Time to First Audio | 响应延迟 |
| RTF | Real-Time Factor | 处理耗时与对应媒体时长之比 |
| Goodput | 满足服务目标的有效吞吐 | 服务质量与容量 |

这些术语应结合上下文理解，特别是 Decoder 与 Decode、Codec 与 Tokenizer、EP 与 EPD、Streaming 与 Full-duplex：它们并不是同一层次的概念。

## 参考资料

- [ViT](https://arxiv.org/abs/2010.11929) · [CLIP](https://arxiv.org/abs/2103.00020) · [SigLIP](https://arxiv.org/abs/2303.15343) · [LLaVA](https://llava-vl.github.io/)
- [Whisper](https://github.com/openai/whisper) · [EnCodec](https://arxiv.org/abs/2210.13438) · [VAE](https://arxiv.org/abs/1312.6114) · [DiT](https://arxiv.org/abs/2212.09748)
- [Qwen3-Omni 技术报告](https://arxiv.org/abs/2509.17765) · [vLLM-Omni 架构概览](https://docs.vllm.ai/projects/vllm-omni/en/latest/design/architecture_overview/)

- [MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction](https://arxiv.org/abs/2604.27393) · OpenBMB，2026-04-30；[模型卡](https://huggingface.co/openbmb/MiniCPM-o-4_5)
- [Encoder Disaggregation in vLLM: Scaling Multimodal Serving with EPD](https://vllm.ai/blog/2026-11-11-encoder-disaggregation-epd)
- [SGLang EPD Disaggregation](https://github.com/sgl-project/sglang/blob/main/docs/docs/advanced_features/epd_disaggregation.mdx)
- [SGLang-Omni MiniCPM-o](https://sgl-project.github.io/sglang-omni/cookbook/minicpm_o.html) · [vLLM-Omni Full Duplex](https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/full_duplex_api/)
- [MiniCPM-o 4.5 on Ascend 910C · 项目实测与复现记录](https://github.com/Phoenix3334/minicpmo45-ascend)
