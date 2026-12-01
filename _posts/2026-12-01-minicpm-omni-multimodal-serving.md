---
layout: post
title: "从 Encoder 到 Omni-Flow：以 MiniCPM-o 4.5 理解多模态推理系统"
date: 2026-12-01 20:00:00 +0800
lang: zh-CN
summary: "从 CV 特征提取、Qwen3 Decoder-only Backbone 和 EPD 分离出发，理解 MiniCPM-o 4.5 的全双工多模态建模，并结合 B300 Draft 续训与 Ascend 910C 实测讨论 Runtime、RTF 和投机解码的适用边界。"
tags: [Multimodal, MiniCPM-o, EPD, Omni-Flow, Ascend, Inference]
---

此前做医疗 AI 原型时，我用 YOLO、ResNet 和 Transformer 处理视觉信息，再将结构化分析结果交给语言模型生成报告。后来在 MiniCPM-o 4.5 的跨平台部署项目中，我再次遇到 Vision Encoder、Qwen3 和语音生成模块，却发现相似的计算组件构成了很不一样的运行时。

在百度的 SGLang 推理工作中，我更多关注 Prefill、Decode、KV Cache、并行通信与调度；MiniCPM-o 则让我把这些概念延伸到持续到达的音视频输入和实时语音输出。本文想回答三个问题：多模态为什么需要 Encoder？EPD 与 Omni Stage 的区别是什么？为什么一个更快的语言模型 Decode 不一定带来更好的全双工体验？

<p align="center"><a href="/assets/posts/minicpm-omni-runtime.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/minicpm-omni-runtime.svg" width="100%" alt="从多模态编码、EPD 数据边界到 Omni-Flow 持续交互的逻辑架构"></a></p>

*图 1 · 多模态推理的计算组件、数据边界与 Session 循环。为便于解释而绘制，不是特定框架的物理部署拓扑。*

## 1. 为什么多模态模型需要 Encoder？

文本模型的输入不是自然语言字符串本身，而是 Tokenizer 产生的 token ID，再经过 Embedding Lookup 得到向量。图像和音频也需要某种可供模型使用的表示，但直接把像素或波形逐个当成语言 token，既缺少合适的特征归纳偏置，也会产生很长的序列。

主流视觉语言模型（VLM）通常采用 Vision Encoder，例如 ViT。图像被划分为 Patch，映射成向量，再经 Transformer 建模空间关系。通过 Projector、Merger 或 Resampler，将视觉特征对齐到语言模型的隐藏维度，并控制送进 LLM 的 token 数。

~~~text
Image → Patch Embedding → ViT → Resampler / Projector → Visual Embeddings
Text  → Tokenizer → Embedding Lookup                  → Text Embeddings
                                                         ↓
                                             Decoder-only LLM
                                           Prefill → Decode → Text
~~~

Encoder 不一定是 Transformer，也可以是 CNN 或其他网络。ViT 的 Attention 通常是双向的；Qwen 的 Decoder-only Backbone 则采用因果建模。两者都可能包含 Attention、FFN、Norm 和 GEMM，但输入依赖与执行方式不同。ViT 一般不需要逐 token 的自回归 KV Cache，LLM 则需要在生成时复用历史 KV。

### 从我的医疗 CV 项目理解特征接口

在 [ThermoPulse](/#medical) 中，红外热图经过 YOLOv11 定位与 ResNet18 / Transformer 特征处理，使用 CUDA / TensorRT 执行视觉网络，结构化热学与视觉结果再进入经过医学 CPT / SFT 的 Qwen3-8B。这个系统级组合没有证据表明视觉 embedding 被直接注入 LLM，因此不能把它等同于端到端 VLM。

| 维度 | ThermoPulse（系统级融合） | MiniCPM-o（模型级融合） |
| --- | --- | --- |
| 感知 | ROI、视觉和热学特征 | 通用视觉、音频特征 |
| 接口 | 结构化分析结果 | 连续多模态 embedding |
| LLM | 基于分析结果生成报告 | 在多模态上下文中生成 |
| 工程重点 | CV 执行、数据接口 | Encoder、LLM、语音阶段协同 |

两者都需要将原始信号转成有意义的表示；差别在于信息以什么形式进入语言模型，以及训练能否通过连续连接联合优化。

## 2. MiniCPM-o 4.5：理解模型而非重新发明 Transformer

根据 [MiniCPM-o 4.5 技术报告](https://arxiv.org/html/2604.27393v1) 第 2 节，它采用约 9B 参数的全模态架构：

| 组件 | 作用 | 公开报告中的配置 |
| --- | --- | --- |
| Vision Encoder | 图像与视频特征 | SigLIP ViT + Resampler；每个图像 slice 从 1024 压缩至 64 tokens |
| Audio Encoder | 流式音频特征 | Whisper Medium + Projector；约 50 → 10 tokens/s |
| Thinker | 理解、控制与文本生成 | Qwen3-8B |
| Speech Token Decoder | 文本及上下文特征到语音 token | 轻量自回归语音模型 |
| Waveform Decoder | 语音 token 到波形 | Streaming Flow Matching / waveform synthesis |

这些压缩发生在 LLM 之前。视觉 token 数与分辨率、切片和帧数有关；音频 token 数与时长有关。因此 Encoder 不只是一个前处理模块，它还改变了后续 Prefill 长度、KV 占用与传输开销。

语音生成也没有让 8B Backbone 承担所有高频声学 token。它主要生成文本和相应 hidden states，较小的下游语音模型负责声学序列。这种计算分工使语言推理与语音合成可以分别优化。

这里讨论的是典型 Encoder-based MLLM，并不是所有多模态模型都使用同一种接口。例如视觉生成中的 DiT 往往处理 latent 上的去噪过程，不应机械地等同于 LLM 自回归 Decode。

## 3. 从 PD 到 EPD：模型组件与部署阶段的区别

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

## 4. Omni-Flow：全双工为什么不是普通 Streaming？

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

## 5. 全双工 Runtime：从 Request 到 Session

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

这是我的系统分析抽象，不是官方固定数据结构。调度不仅要提高 GPU 利用率，还要处理输入到达、输出积压、取消与打断，以及已生成文本、hidden states、语音 token 之间的一致性。

截至 2026-12-01，[SGLang-Omni MiniCPM-o cookbook](https://sgl-project.github.io/sglang-omni/cookbook/minicpm_o.html) 和 [vLLM-Omni Full Duplex API](https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/full_duplex_api/) 已提供该模型的实时会话接口；[vLLM-Omni recipe](https://github.com/vllm-project/vllm-omni/blob/main/recipes/OpenBMB/MiniCPM-o-4_5.md) 描述了 Thinker、Talker、Code2Wav 的执行分工。这里引用的是上游公开实现，不是我在这些框架上完成的全双工 benchmark。

## 6. 工程案例：从 B300 Draft 到 Ascend 910C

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

## 7. 从 Token Throughput 到实时 Session Goodput

对于文本 LLM，我通常关注 TTFT、TPOT、吞吐、KV 容量和单位成本。对于全双工模型，还需要考虑感知更新是否及时、语音是否连续、Session 是否满足 deadline。

可以把满足交互约束的 Session 数或按期完成的交互单元数作为 Goodput 的候选定义，再对 Encoder、Thinker、Talker 和 waveform 阶段进行容量估计。进一步扩展到多实例时，应评估跨阶段传输成本、KV 和语音状态的驻留，以及不同负载下的最优资源分配。这是下一步值得验证的系统问题，而非本项目已经实现的生产级 EPD 调度。

回到最初的问题：主流多模态模型在计算层面延续了熟悉的 Transformer，但在系统层面增加了新的表示、计算组件、缓存对象和时间约束。理解这些边界，才能判断应该优化 Encoder、语言模型的 Prefill/Decode、语音生成，还是整个 Session 的关键路径。

## 参考资料

- [MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction](https://arxiv.org/abs/2604.27393) · OpenBMB，2026-04-30；[模型卡](https://huggingface.co/openbmb/MiniCPM-o-4_5)
- [Encoder Disaggregation in vLLM: Scaling Multimodal Serving with EPD](https://vllm.ai/blog/2026-11-11-encoder-disaggregation-epd)
- [SGLang EPD Disaggregation](https://github.com/sgl-project/sglang/blob/main/docs/docs/advanced_features/epd_disaggregation.mdx)
- [SGLang-Omni MiniCPM-o](https://sgl-project.github.io/sglang-omni/cookbook/minicpm_o.html) · [vLLM-Omni Full Duplex](https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/full_duplex_api/)
- [MiniCPM-o 4.5 on Ascend 910C · 项目实测与复现记录](https://github.com/Phoenix3334/minicpmo45-ascend)
