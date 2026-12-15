---
layout: post
longform: true
editorial_focus: true
title: "AI 异构计算全景：从 GPU、NPU 到 SRAM ASIC 的推理架构与算力效能"
date: 2026-12-06 21:30:00 +0800
lang: zh-CN
summary: "从 GPU SIMT、NPU 张量数据流到 SRAM 中心型 ASIC，系统理解异构计算、P/D 与 Attention–FFN 分离、存储分层、异构互连、任务映射、Runtime 调度及软硬件协同设计。"
tags: [AI-Infra, Heterogeneous-Computing, LLM-Inference, Runtime, TCO]
permalink: /blog/2026/12/06/heterogeneous-inference-efficiency/
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 5 个问题（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">先尝试口述再展开参考回答；每组、每题均默认收起。详细推导与实验边界见原正文。</p>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>昨天面试 · 硬件与性能</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · Hopper 与 Blackwell 上为什么同模型可能差距很大？</strong></summary>
<p><strong>参考回答：</strong>区分理论峰值、HBM 带宽/容量、低精度 MMA/scale 格式、Attention/GEMM backend、互联以及 runtime。Hopper 并非不支持 FP8；CUDA UE8M0 FP8 wo_a 特定路径与 Hopper FP32 scale 路径应独立核对。固定 workload 后用 profile 定位。</p>
<figure style="margin:12px 0"><a href="/assets/posts/heterogeneous-computing-architecture-map.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/heterogeneous-computing-architecture-map.svg" width="100%" alt="复习示意图：heterogeneous-computing-architecture-map" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · Roofline 如何判断 memory-bound 或 compute-bound？</strong></summary>
<p><strong>参考回答：</strong>I=FLOPs/Bytes；硬件平衡点=P_peak/BW。低于平衡点理论受带宽约束，高于则可能受算力约束；实际还受 launch、访问模式、利用率、同步和通信。P/D 标签不能替代实测。</p>

</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · FP8 的 scale 与融合精度有什么关系？</strong></summary>
<p><strong>参考回答：</strong>常见 E4M3FN 以 amax/448 定标，实际编码、分组与舍入依 backend。#43786 必须保留原 BF16 舍入与 packed UE8M0；权重 FP8 不意味着 activation 或 KV 都是 FP8。</p>
<figure style="margin:12px 0"><a href="/assets/posts/dsv4-fp8-quant-rounding.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/dsv4-fp8-quant-rounding.svg" width="100%" alt="复习示意图：dsv4-fp8-quant-rounding" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>系统与协同设计</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · 为什么异构 PD 或 AFD 不只是换硬件？</strong></summary>
<p><strong>参考回答：</strong>P/D 资源池针对输入计算与输出生成，AFD 将 Attention 与 FFN 分开以匹配状态、权重与硬件。拆分需要计入状态/激活传输、调度、容量与网络关键路径，按 SLO Goodput 优化。</p>
<figure style="margin:12px 0"><a href="/assets/posts/heterogeneous-inference-efficiency-overview.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/heterogeneous-inference-efficiency-overview.svg" width="100%" alt="复习示意图：heterogeneous-inference-efficiency-overview" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · 如何将推理优化反馈到硬件设计？</strong></summary>
<p><strong>参考回答：</strong>先建立可校准性能模型，用真实 profile 识别 HBM/SRAM、计算单元、通信与状态容量瓶颈，再做 what-if 与敏感性分析，评估制造、功耗和成本约束。软件适配不自动等于软硬件协同设计。</p>

</details>
</div>
</details>
</div>
</details>
<!-- infra-review-end -->


<div class="focus-lead">
  <p>AI 推理的核心问题正在从<strong>如何让一颗 GPU 跑得更快</strong>，扩展到<strong>如何让计算、存储和通信资源在给定 SLO 下协同产生更多有效 Token</strong>。异构计算是系统形态，Runtime 是组织资源的方法，算力效能是最终目标。</p>
</div>

<nav class="focus-jumps" aria-label="快速跳转">
  <a href="#heterogeneous">异构计算基础</a><a href="#architecture">架构演进</a><a href="#roofline">存储墙</a><a href="#afd">Attention–FFN</a><a href="#interconnect">异构互连</a><a href="#memory">存储分层</a><a href="#runtime">Runtime</a><a href="#efficiency">算力效能</a><a href="#codesign">Co-design</a><a href="#interview">面试自测</a>
</nav>

2026 年 12 月 1 日，AWS 发布 Trainium3SR，NVIDIA 与 Cerebras 公布联合推理架构。两项公告都把专用计算架构引入推理阶段分工。这不是 P/D 分离的起点，而是既有软件架构与硬件架构开始更紧密结合的一个实例。

本文以异构计算为主线：先理解硬件架构和数据流，再分析模型任务如何映射到不同设备，最后讨论存储、互连、Runtime 与算力效能。不讨论半导体股票或预测芯片销量。公开产品信息截至 2026 年 12 月 6 日；厂商性能数字均为其披露的特定结果，不是本文的独立实测。

<figure class="technical-figure overview-figure">
  <a class="figure-image" href="/assets/posts/heterogeneous-inference-efficiency-overview.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/heterogeneous-inference-efficiency-overview.svg" alt="聚合推理、异构 P/D、Attention FFN 分离及 Runtime 对计算、存储、互连资源的协调" decoding="async"></a>
  <figcaption><span class="figure-number">架构总览</span><span>从任务分离走向资源协同：分离不是目的，满足 SLO 的有效产出才是目标。</span><a class="figure-expand" href="/assets/posts/heterogeneous-inference-efficiency-overview.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

<div class="focus-kicker">00 / HETEROGENEOUS COMPUTING FOUNDATIONS</div>
<h2 id="heterogeneous" class="focus-chapter">异构计算的全貌：不同架构为什么能够协同</h2>
<p class="focus-chapter-deck">异构计算不是简单地把 GPU、NPU 和 ASIC 放在一个机房，而是根据任务特征选择不同的计算单元、数据布局与执行方式。</p>

### A. 从 CPU + GPU 到 AI 专用架构

CPU 擅长复杂控制流、操作系统与低延迟通用任务；GPU 通过大规模并行线程与专用矩阵单元提高吞吐；NPU、TPU、Trainium 等针对张量运算设计数据流和存储层级；LPU、WSE 等进一步探索低延迟执行或大规模片上数据驻留。它们的差别不仅在算力，也在控制方式、并行粒度、存储组织、可编程性和互连。

| 架构类别 | 典型执行特征 | 存储与数据移动 | 适合的任务特征 |
| --- | --- | --- | --- |
| CPU | 多核、乱序、分支预测、SIMD | 多级 cache、主机 DRAM | 控制、调度、Tokenizer、I/O |
| GPU | SIMT、Warp、矩阵加速单元 | Register、Shared Memory、L2、HBM/GDDR | 大规模并行、动态形状、通用张量计算 |
| Ascend NPU | Cube、Vector、Scalar、MTE | 软件显式管理片上 Buffer 与搬运 | 矩阵/向量混合执行、流水化计算 |
| TPU | MXU 脉动阵列、Vector/Scalar | 片上 Buffer、HBM、芯片间互连 | 高复用张量计算与集群训练/推理 |
| AWS Trainium | Tensor、Vector、Scalar、GPSIMD | SBUF、HBM、NeuronLink | 编译映射的张量工作负载 |
| Groq LPU | 编译器规划的低延迟数据流 | 大量片上 SRAM、专用互连 | 权重驻留、低延迟 FFN/Decode |
| Cerebras WSE | 晶圆级分布式计算核与片上网络 | 大规模分布式 SRAM | 高局部性、可映射的流水计算 |

这些名称不构成互斥的分类：ASIC 是芯片实现类别，NPU/TPU/LPU 是功能或架构定位，WSE 描述晶圆级集成尺度；GPU 本身也有大量专用硬件。各代产品差异较大，表格只概括公开的典型设计。

<figure class="technical-figure overview-figure">
  <a class="figure-image" href="/assets/posts/heterogeneous-computing-architecture-map.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/heterogeneous-computing-architecture-map.svg" alt="GPU SIMT、NPU 张量数据流和 SRAM 中心计算架构比较，从算子到集群的异构任务映射" decoding="async"></a>
  <figcaption><span class="figure-number">异构计算基础</span><span>从核内执行单元，到不同设备之间的任务分工，再到集群级资源池化。</span><a class="figure-expand" href="/assets/posts/heterogeneous-computing-architecture-map.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

### B. 三种执行思想：SIMT、Systolic Array 与编译器规划数据流

**GPU SIMT**：线程以 Warp 为单位组织执行；硬件调度多个可运行 Warp，用并行性隐藏访存延迟。Tensor Core 加速矩阵运算，其他指令处理地址计算、归约、非线性等。CUDA kernel 可以通过 tiling、shared memory、异步搬运和 warp specialization 改善数据复用及计算/搬运重叠。它的灵活性适用于变化较大的 Serving workload，但动态控制、访存和同步也可能带来开销。

**张量数据流 / Systolic Array**：以 TPU MXU 为例，操作数在处理单元阵列中流动，乘加结果按预定数据流累积，降低重复访存。Ascend 的 Cube/Vector/Scalar/MTE 和 Trainium 的 Tensor/Vector/Scalar/GPSIMD 则体现矩阵、向量、控制和数据搬运的专门分工；不能把所有 NPU 都简单等同于同一种 systolic array。

**SRAM 中心型与编译器规划**：Groq LPX 将计算和数据传输进行更确定性的编译规划，尽量降低运行时资源仲裁带来的延迟波动。Cerebras 则以晶圆级计算核、分布式 SRAM 和片上 fabric 扩大数据局部性。两者都重视数据移动，但组织方式与执行模型并不相同。

以 Ascend 算子为例，可以用双缓冲将数据搬运与计算交错执行：

~~~text
time  ─────────────────────────────────────────────>

MTE copy-in     tile0    tile1    tile2    tile3
Cube / Vector            tile0    tile1    tile2    tile3
MTE copy-out                      tile0    tile1    tile2    tile3
~~~

在理想稳定流水线中，单 tile 的周期接近 max(T_in, T_compute, T_out)，而不是三者之和；真实结果仍受共享资源竞争、同步和启动/排空开销限制。GPU 上的异步 copy、warp specialization 也遵循类似思想，但硬件接口与同步机制不同。由此可以看到：异构思想在芯片内部就已经存在，不需要等待 GPU 与 ASIC 跨节点组合才出现。

架构资料：[CUDA SIMT](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html)、[Google TPU architecture](https://docs.cloud.google.com/tpu/docs/system-architecture-tpu-vm)、[Ascend C 基础架构](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/83RC1/opdevg/Ascendcopdevg/atlas_ascendc_10_00031.html)、[AWS NeuronCore-v4](https://awsdocs-neuron.readthedocs-hosted.com/en/latest/about-neuron/arch/neuron-hardware/neuron-core-v4.html)。

### C. 异构性的四个尺度

| 尺度 | 分工方式 | 优化方法 |
| --- | --- | --- |
| 核内 | 矩阵、向量、标量、搬运引擎 | Tiling、融合、流水线 |
| 设备间 | CPU + GPU/NPU、GPU + DPU | Offload、异步执行 |
| 模型执行 | Encoder/Prefill/Decode、Attention/FFN、Draft/Target | Stage mapping、并行、状态交接 |
| 集群级 | GPU/NPU/ASIC、存储池、网络资源池 | Placement、Routing、资源配比 |

GPU/NPU 在同一个集群中不一定需要共同运行同一个请求；异构调度也可以把不同模型、不同 SLA 和不同业务分别放到适合的资源池。跨硬件协作有三种常见粒度：请求级选择、模型阶段级切分、模型算子/模块级切分。粒度越细，潜在局部效率收益越高，但通信和调度成本通常越难控制。

### D. 软件栈如何把同一个模型映射到不同硬件？

~~~text
PyTorch / model graph
        ↓
Serving engine / distributed runtime (SGLang, vLLM...)
        ↓
Backend dispatch / graph compiler / kernel libraries
        ↓
CUDA / CANN / Neuron / XLA / dedicated compiler
        ↓
GPU SM / NPU AI Core / TPU MXU / dedicated accelerators
~~~

上层模型语义可以保持一致，但后端的 tensor layout、量化格式、kernel、通信实现和同步机制未必兼容。跨平台移植通常不是把 CUDA kernel 原样搬到 NPU，而是重新选择数据布局、tile 尺寸、计算/搬运分工和对应的集合通信后端。例如，CUDA 的 NCCL 与昇腾 HCCL 是不同的软件栈；跨厂商 P/D 还需要兼容 KV 的布局、dtype、位置编码、模型版本和传输协议。

统一 IR、编译器和框架可以降低移植成本，却无法抹平物理硬件差异。因此可移植性与硬件特化需要共同设计。

<div class="focus-kicker">01 / ARCHITECTURE</div>
<h2 id="architecture" class="focus-chapter">从同构 P/D 到异构 P/D</h2>
<p class="focus-chapter-deck">任务的计算特征与资源需求不同，分离允许独立选择设备、并行策略与资源配比。</p>

### 1. P/D 分离早于专用推理芯片

Prefill 读取输入序列并建立模型上下文；Decode 利用已建立的状态逐步生成输出。在聚合式 Serving 中，两者共享执行资源，较大的 Prefill 可能阻塞正在生成的请求；Chunked Prefill 可以缓解这种干扰，但也引入 chunk size、batch 和调度策略的权衡。

[DistServe（OSDI 2024）](https://www.usenix.org/conference/osdi24/presentation/zhong-yinmin) 将两阶段放在不同 GPU 上，分别优化并行策略与资源数量，并依据网络带宽决定部署位置。论文报告在其测试条件下最多承载 7.4 倍请求，或满足 12.6 倍更严格的 SLO，同时超过 90% 请求满足延迟约束。不能将该结果视为所有业务上的固定倍数。

[Splitwise](https://arxiv.org/abs/2311.18677) 也研究了阶段特征、硬件选择及成本优化。因此，异构分工的思路并非 2026 年首次提出；变化在于专用 SRAM 架构进入公开的机架级产品和部署方案。

| 方案 | 计算分工 | 跨边界数据 | 调度重点 |
| --- | --- | --- | --- |
| Aggregated | 同一 Engine 处理 P/D | 本地状态访问 | 批处理、阶段干扰 |
| 同构 P/D | GPU 池分别处理 P/D | KV Cache / 模型状态 | 阶段配比、KV 亲和 |
| 异构 P/D | 不同计算架构分别处理 P/D | 状态转换与迁移 | 硬件选择、资源匹配 |
| AFD | Attention 与 FFN 分别执行 | 每层 Activation | 同步、流水线与互连 |

这些是可选的部署方式，不是所有系统都必须逐一经历的阶段。

### 2. 两个产品信号与一个技术路线

| 公开方案 | 已披露设计 | 状态与限制 |
| --- | --- | --- |
| AWS Trainium3SR | Trainium3 与 SRAM 型专用芯片配合；Ergo 最高 2,200 output tok/s | 2026-12-01 发布，有限预览；不是跨模型吞吐对比 |
| NVIDIA × Cerebras | GB300 NVL72 Prefill、CS-3 Decode，Dynamo 编排，KVPortal 经 RoCE RDMA 传输 KV | 2026-12-01 公布参考设计；Rubin/CS-4/CS-5 为路线图 |
| Rubin × Groq 3 LPX | 支持 P/D、Attention–FFN 分离等配置 | 不同配置具有不同数据流，不能认为所有 Decode 都在 LPX 上 |

来源：[AWS Trainium3SR 公告](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)、[NVIDIA/Cerebras 公告](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference)、[Groq LPX 技术说明](https://developer.nvidia.com/blog/how-nvidia-groq-3-lpx-unlocks-ultrafast-interactivity-at-long-context-on-nvidia-vera-rubin)。

这些案例共同表明：硬件不必同时擅长所有计算。通用加速器仍然承担大量计算与大容量状态管理，专用架构则可以针对特定延迟、带宽或能效目标优化。

<div class="focus-kicker">02 / COMPUTE VS MEMORY</div>
<h2 id="roofline" class="focus-chapter">Roofline：为什么 FLOPS 不等于生成速度</h2>

### 3. 从算术强度理解阶段特征

Roofline 的基本关系是：

~~~text
P_actual <= min(P_peak, BW_effective × Arithmetic_Intensity)
Arithmetic_Intensity = FLOPs / Bytes_moved
~~~

设一个线性层计算 Y = XW，X 的形状为 [B, K]，W 的形状为 [K, N]，权重元素占 s 字节。仅考虑权重流量时：

~~~text
FLOPs ≈ 2 × B × K × N
Weight bytes ≈ K × N × s
AI_weight_only ≈ 2 × B / s    (FLOPs/Byte)
~~~

B 是一次矩阵乘法的有效 Token 行数，而不是服务请求总数。Prefill 通常有大量 Token 行，权重可被多个行复用；低 Batch Decode 则可能接近 GEMV。此时继续提高峰值 FLOPS，收益不一定明显。

但这个分析忽略 activation、KV、量化元数据和通信，也假设权重只读一次。不能仅根据阶段名称判断瓶颈：长上下文 Prefill 的 Attention、高 Batch Decode、MoE Expert GEMM 都可能进入不同的 Roofline 区域。

### 4. 一笔简单的带宽账

假设 70B Dense 模型采用 FP8，权重约 70 GB。单请求、每生成一步完整读取一次权重，且聚合有效带宽为 8 TB/s：

~~~text
T_weight = 70 GB / 8,000 GB/s = 8.75 ms
R_weight_bound ≈ 1 / 0.00875 = 114.3 tok/s
~~~

若 8 TB/s 是峰值带宽，利用率为 80%，则理想上限降至 91.4 tok/s。这里使用十进制 GB/TB，不计 KV 和计算等其他开销。

| Workload | 需要重点观测的瓶颈 |
| --- | --- |
| 低 Batch、短上下文 Decode | 权重访问、kernel launch |
| 高 Batch Decode | 权重复用、GEMM、显存访问 |
| 长上下文 Decode | KV 读取、Attention、缓存容量 |
| MoE Decode | 专家权重、负载倾斜、A2A |
| Speculative Decode | Draft 成本、Verify、接受率、额外状态 |

对于 MoE，需要区分总参数与激活参数；一个 Batch 内各 Token 可能命中不同专家，实际权重流量不能简单由单 Token 激活参数推导。

SRAM 计算架构的优势在于高带宽和低访问延迟，以及通过数据驻留减少外部访问。但 SRAM 密度和面积成本制约其容量。若权重不能驻留，需要进一步切分、调度或跨芯片通信。片上 SRAM 聚合带宽与单 GPU HBM 带宽并不是同口径指标，不能直接按带宽倍率推导性能。

### E. 不同架构究竟在优化哪一段数据移动？

Cerebras WSE-3 的公开规格包括 90 万计算核、44 GB 片上 SRAM 和约 21 PB/s 的片上聚合带宽。晶圆级集成把大量分布式计算与存储放在一片硅上，但 44 GB 仍不是无限容量：例如前述 70B FP8 权重约 70 GB，单个 WSE 的片上 SRAM 无法容纳全部权重及工作状态。实际部署需要结合权重精度、模型切分、跨系统映射与其他资源设计。

来源：[Cerebras WSE-3 规格](https://www.cerebras.ai/press-release/cerebras-announces-third-generation-wafer-scale-engine)、[Cerebras SEC S-1/A](https://www.sec.gov/Archives/edgar/data/2021728/000162828026029503/cerebras-sx1amay2026.htm)。

| 方案 | 主要优化对象 | 不能忽略的代价 |
| --- | --- | --- |
| GPU/HBM | 大容量权重、KV、通用执行 | HBM 访问、动态调度和并行通信 |
| Groq LPX | 固定 FFN 权重、低延迟数据流 | SRAM 容量、编译约束、与 GPU 的交换 |
| Cerebras WSE | 片上数据局部性、晶圆级通信 | 跨晶圆/系统部署、模型容量与映射 |
| Trainium3SR | 与 Trainium3 组合的高速生成 | 专用芯片参数与成本仍未完全公开 |

厂商指标的分母必须一致：单晶圆内部所有 SRAM 端口的聚合带宽，不等于单 GPU 对 HBM 的接口带宽，更不等于一个模型可持续获得的有效带宽。要比较系统，应该统一模型精度、服务负载、SLO、设备数量、功耗与成本。

<div class="focus-kicker">03 / FINER-GRAINED DISAGGREGATION</div>
<h2 id="afd" class="focus-chapter">Attention–FFN 分离：让权重与状态驻留在不同位置</h2>

### 5. 为什么 Attention 与 FFN 也可以分开？

Transformer 的 Attention 使用随上下文增长的 KV Cache；FFN 使用相对固定的权重，MoE 的 Router 还会引入随负载变化的专家访问分布。因此，二者在内存容量、权重驻留和通信上有不同需求。

以一种公开 AFD 方案为例，GPU 负责 Decode Attention 与 KV 管理，SRAM 加速器负责 FFN/MoE：

~~~text
GPU / HBM                          SRAM accelerator
   Attention(layer l)
        |--- activation ---------> FFN / MoE(layer l)
        |<-- output activation ----|
   Attention(layer l+1)
        |--- activation ---------> FFN / MoE(layer l+1)
        ...
~~~

相比 P/D 边界的一次逻辑状态交接，AFD 在 Decode 的层级执行中反复交换中间数据。实际传输次数与布局、残差处理、并行与流水线设计有关。

设 64 层，每层两次逻辑传输，每次有 5 μs 无法被隐藏的固定延迟：

~~~text
Unhidden fixed latency = 64 × 2 × 5 μs = 0.64 ms / step

One-way activation payload ≈ B × hidden_size × bytes_per_element
~~~

若 B=32、hidden size=8192、BF16 activation，一次逻辑传输约 512 KiB；64 层双向总计约 64 MiB/step（假设完整传输，无 TP 分片、无压缩，不包含 MoE dispatch 等额外流量）。固定延迟之外还需要计算 payload / BW、排队和同步成本。不同 Batch 间流水线可以提升吞吐，但不能保证消除同一 Token 的依赖链。

因此 AFD 的收益条件不是“SRAM 更快”这么简单：

~~~text
Saved compute / memory-access time
    > exposed transfer + synchronization + scheduling overhead
~~~

NVIDIA 对 [Groq 3 LPX 的技术说明](https://developer.nvidia.com/blog/inside-nvidia-groq-3-lpx-the-low-latency-inference-accelerator-for-the-nvidia-vera-rubin-platform) 描述了此类分工。而 NVIDIA/Cerebras 公告中的 AFD、NVLink Fusion 和 MGX 属于进一步探索，不应混同为当前参考设计已采用的技术。

### 6. 与 EP、DeepEP、EPLB 的关系

AFD 将 Attention 与 FFN 的执行资源解耦；EP 将专家权重分布到不同设备。二者是不同维度，可以组合，但会让通信拓扑更复杂。

- DP 负载均衡：决定请求进入哪个引擎。
- EPLB：决定逻辑专家的物理布局、副本与分流。
- DeepEP：承担专家 Token dispatch/combine 的数据面通信。
- AFD：决定 Attention 与 FFN 是否在不同计算资源上执行。

本博客的 [DeepEP、EPLB 与大规模专家并行](/blog/2026/12/03/deepep-eplb-moe-serving/) 已讨论专家负载均衡、通信和计算效率之间的关系。不能只根据专家负载方差推导端到端收益；同样，也不能只依据专用硬件峰值带宽判断异构拆分的价值。

<div class="focus-kicker">03B / INTERCONNECT & TASK MAPPING</div>
<h2 id="interconnect" class="focus-chapter">异构互连与任务映射：拆分之后如何真正跑起来</h2>

### F. Scale-up 与 Scale-out 是不同层次的互连问题

| 层次 | 典型技术 | 在推理系统中的任务 |
| --- | --- | --- |
| 芯片内部 | NoC、Mesh、专用数据通路 | 计算核间传输、片上 SRAM 访问 |
| Scale-up | NVLink/NVSwitch、NeuronLink、其他专用 fabric | TP、EP、设备级协同 |
| Scale-out | InfiniBand、Ethernet/RoCE、RDMA | 跨机 P/D、EP、上下文传输 |
| 主机/内存 | PCIe、CXL | Host offload、设备接入、内存扩展 |

物理互连、通信协议与软件库不是同一个概念。例如 RDMA 是远程直接内存访问机制，RoCE 是在以太网上实现 RDMA 的技术，NCCL/DeepEP 是上层通信软件；NIXL 提供面向推理数据传输的抽象。NVLink Fusion 则是面向自定义计算芯片集成的架构方案，不代表任意 GPU/NPU/ASIC 天然能够互通。

### G. 任务分离的代价模型

把模型图表示为 DAG：节点是算子或阶段，边是中间数据依赖。异构映射为每个节点选择设备，并确定 tensor layout、并行方式与数据传输。

~~~text
T_node(i, device) ≈ max(FLOPs_i / P_effective,
                         Bytes_i / BW_effective)
                   + T_launch + T_sync

T_edge(i, j) ≈ T_queue + T_setup + Bytes_ij / BW_link
               + T_layout_convert
~~~

对于一次请求，端到端延迟由依赖图关键路径决定，而不是简单将所有设备的执行时间相加；对于流水线稳态吞吐，则需要关注各阶段的容量与最慢阶段。通信计算 overlap 只有在资源和依赖允许时才成立，不能把所有通信时间默认隐藏掉。

一个任务迁移到专用设备，需要满足近似条件：

~~~text
T_local - T_remote_compute > T_transfer + T_convert + T_sync
~~~

若存在设备排队、容量压力或成本差异，应扩展成多目标调度问题。高吞吐、低延迟和低成本不必然拥有同一个最优设备分配。

### H. 异构并行与配比：不是 GPU 越多越好

设平均输入长度为 2000 token，平均输出长度为 500 token，某 Prefill worker 处理能力为 40,000 input tok/s，某 Decode worker 为 5,000 output tok/s（教学假设），则两侧单 worker 的近似请求容量分别为 20 req/s 和 10 req/s。

~~~text
Prefill capacity ≈ n_P × 40000 / 2000 = 20 n_P req/s
Decode  capacity ≈ n_D × 5000 / 500   = 10 n_D req/s

Pipeline request capacity <= min(20 n_P, 10 n_D)
~~~

理论稳态配比为 n_P:n_D = 1:2，而非 1:1。若用户输出变长或上下文显著增长，比例还会改变。真实容量需用 batching 曲线、TTFT/TPOT SLO、流量突发与缓存命中率重新估计。

TP/PP/EP/DP 可以与异构分工组合，但其适配约束不同：

| 并行方式 | 异构场景中的重点 |
| --- | --- |
| TP | 频繁集合通信与同一层内同步；避免慢设备拖累整个 TP group |
| PP | 阶段延迟、流水线气泡、跨设备 activation |
| DP | 独立引擎可配置不同硬件，进行容量感知路由 |
| EP | 专家容量、物理布局、异构 dispatch/combine |
| DCP | 长上下文状态分片、Attention 通信及布局转换 |
| P/D、AFD | 阶段或模块资源匹配、跨边界状态传输 |

因此同构通信组内部通常优先追求性能可预测性，而异构资源可以首先通过 DP、阶段级或模块级边界组合。细粒度混合设备并行并非不可行，但要有通信、同步和编译器支持。

### I. 多模态、推测解码与 Agent：异构计算不止 P/D

多模态系统中的 Encoder、LLM、音频生成模块可能有不同执行特征，形成 E/P/D 或独立媒体处理池。Speculative Decoding 可以由小模型 Draft 与大模型 Target 组成不同资源配置，但必须考虑接受率、额外状态和跨设备验证开销。Agent 的多次模型调用、工具执行与长上下文复用，也可以让 CPU、加速器和存储系统形成更复杂的执行图。

这里的统一原则是：根据任务的计算强度、状态大小、数据依赖、延迟预算、硬件可用性和切换成本选择适合的执行位置，而非机械地把每个模块迁移到不同设备。

<div class="focus-kicker">04 / MEMORY HIERARCHY</div>
<h2 id="memory" class="focus-chapter">从显存管理到分层上下文管理</h2>

### 7. KV Cache 是运行时状态，而不只是静态数据

标准 GQA 模型的未压缩 KV Cache 可近似写为：

~~~text
KV bytes = 2 × L × T × H_kv × D_head × bytes_per_element
~~~

L 是存储 KV 的层数，T 是上下文长度，H_kv 是 KV head 数量。以 64 层、8 个 KV heads、head dim 128、BF16、128K（131072）Token 为例，单序列的逻辑 KV 容量约 32 GiB。TP、DCP 等策略可以改变单卡容量；MLA、滑窗、量化和线性注意力会改变该公式适用的状态布局。

若 P/D 之间传输完整的 32 GiB，在理想有效 100 GB/s 链路上，数据传输本身至少约 344 ms。前缀复用、增量传输、分块流水线和布局匹配可以降低暴露在关键路径上的时间。

| 层级 | 适合承载的对象（示例） | 主要约束 |
| --- | --- | --- |
| SRAM | 热点权重、低延迟局部状态 | 容量、面积 |
| HBM | 活跃 KV、模型权重、activation | 容量、带宽、成本 |
| 主机 DRAM | 可复用但不活跃的 KV | 访问和搬运延迟 |
| CXL 扩展内存 | 内存扩展或池化探索 | 协议、拓扑和实际带宽 |
| NVMe SSD | 冷上下文、长期缓存 | 访问延迟、写放大、耐久度 |

CXL 是互连协议，并非存储介质；表格也不是要求所有数据逐级迁移。

[NVIDIA BlueField-4 CMX](https://developer.nvidia.com/blog/introducing-nvidia-bluefield-4-powered-inference-context-memory-storage-platform-for-the-next-frontier-of-ai/) 将可复用上下文引入共享存储层级，通过 Dynamo 的上下文管理及 NIXL 协调传输。价值在于避免不必要的重复 Prefill，而非让所有 Decode Attention 直接访问 SSD。

### 8. 缓存迁移还是重新计算？

对同一 Prefix，Runtime 可在满足兼容性和正确性的前提下比较：

~~~text
T_fetch = T_lookup + T_queue + T_transfer + T_restore
T_recompute = T_prefill_queue + T_prefill_compute

Reuse if T_fetch < T_recompute
    AND target memory / bandwidth is sufficient
    AND request still meets its SLO
~~~

真实决策还应考虑缓存占用对其他请求的机会成本、预测误差、数据格式转换及隐私隔离。状态卸载并不必然降低延迟；它可能以增加单次访问成本换取总体容量与命中率。



**延伸阅读：**[从 KV Cache 到 Hybrid Runtime State：混合 Attention 的 P/D 分离、状态迁移与一致性](/blog/2026/12/07/hybrid-runtime-state-transfer/)。结合 Kimi K3/K3.1 与 vLLM Ascend Mooncake 公开案例，讨论非对称并行下的组件寻址、所有权映射、Chunked Prefill 快照、迁移协议与面试系统设计题。

<div class="focus-kicker">05 / RUNTIME & SCHEDULING</div>
<h2 id="runtime" class="focus-chapter">Runtime：如何把异构资源组织成一个系统</h2>

### 9. 控制面、数据面、执行面

异构推理不是一个单独的 kernel 优化问题。以系统视角拆分：

| 层次 | 职责 | 示例 |
| --- | --- | --- |
| Control plane | Admission、Routing、SLO、扩缩容 | Dynamo、Serving Scheduler |
| State / data plane | KV 管理、状态传输、通信 | NIXL、RDMA、NCCL、DeepEP |
| Execution plane | 并行执行、算子调度、图执行 | SGLang、vLLM、CUDA / CANN |
| Hardware | 实际计算与数据驻留 | GPU、NPU、ASIC、HBM、SRAM |

这些只是功能归类，具体软件组件可能跨多个层次。关键是控制面的决策必须建立在数据面与执行面的实际状态上。

### 10. Runtime-State-Aware Scheduling

我关注的是长上下文 MoE Serving 中的可预测性能：同一个并发量、同一组静态参数，并不意味着每个时间窗口内的 KV 占用、专家负载和通信成本相同。

可以构造以下概念性状态向量：

~~~text
S(t) = {
  workload:    queue length, input/output length, SLO,
  memory:      KV residency, free blocks, recurrent state,
  expert:      per-rank load, hotspot, replica placement,
  network:     exposed A2A time, transfer queue, link pressure,
  speculation: acceptance length, draft/verify cost,
  hardware:    utilization, effective BW, power
}
~~~

调度器在不同时间尺度做决策：

| 时间尺度 | 决策 | 代价 |
| --- | --- | --- |
| 每请求 | 路由、准入、Prefix 亲和 | 路由计算、排队 |
| 每批次 | Batch、Chunk、Decode slot | 动态形状与执行开销 |
| 较慢周期 | 专家布局、缓存迁移、P/D 比例 | 权重迁移、状态同步 |
| 容量规划 | 设备类型、并行策略、资源池大小 | 采购、部署与切换成本 |

快路径应尽可能轻量，较重的性能估计和资源调整可放在慢控制回路，并通过 hysteresis、冷却周期和回退策略避免抖动。

### 11. 从公开工程实践理解问题

过去的推理框架工作让我认识到，算力损失未必来自硬件算力不足。

| 公开工作 | 系统问题 | 效能含义 |
| --- | --- | --- |
| [SGLang #35721](https://github.com/sgl-project/sglang/pull/35721) | 隔离健康检查与用户路由状态 | 正确的负载分配是稳定吞吐的前提 |
| [SGLang #47614](https://github.com/sgl-project/sglang/pull/47614) | 跨 CUDA Stream 的 tensor 生命周期 | 异步优化必须保证执行正确性 |
| [SGLang #43786](https://github.com/sgl-project/sglang/pull/43786) | inverse RoPE 与 FP8 量化融合 | 减少额外数据流动和算子边界 |
| [SGLang #48404](https://github.com/sgl-project/sglang/pull/48404) | EPLB 配置兼容性检查 | 避免系统带着无效配置进入运行期 |

上述为公开上游贡献，并非对本文所述异构 ASIC 的实测。在异构环境中还会出现格式兼容、设备故障、状态恢复等额外问题，需要同样严谨的受控实验与正确性验证。

<div class="focus-kicker">06 / EFFICIENCY & ECONOMICS</div>
<h2 id="efficiency" class="focus-chapter">算力效能：从利用率走到 Goodput 与 TCO</h2>

### 12. 指标必须与业务目标绑定

GPU utilization 高，可能只是硬件长期忙碌；它不保证执行的是有价值的计算，也不保证用户延迟达标。

| 指标 | 回答的问题 |
| --- | --- |
| TTFT P50/P99 | 用户等待第一个 Token 多久 |
| ITL / TPOT | 生成过程是否流畅 |
| Request goodput | 每秒满足约定 SLO 的请求数 |
| SLO-qualified output throughput | 满足 SLO 的请求每秒贡献多少输出 Token |
| Tokens/J | 单位能量产出 |
| Cost per million tokens | 单位有效输出的系统成本 |

这里区分请求 goodput 与有效 Token 吞吐。下文以满足给定 TTFT/TPOT 约束的请求所产生的输出 Token 作为有效产出，记为 Q_good。

~~~text
Q_good = sum(output tokens from SLO-qualified requests) / time

Energy efficiency = Q_good / P_total_watts       # tokens/J
Cost per M tokens = C_hour × 1,000,000 / (3600 × Q_good)
~~~

C_hour 应包含测算口径内的全部资源：GPU/NPU/ASIC、网络、存储、折旧、电力与运维等。若使用云租赁价格，不应再重复计入已包含的折旧或电费。

### 13. 一个教学用的异构 TCO 对照

下面是假设数据，用于说明方法；不代表任何厂商或真实设备的价格、功耗及性能。比较使用同一模型、输入输出分布、精度和 SLO。

| 指标 | 同构基线 | 异构方案 |
| --- | ---: | ---: |
| 原始输出吞吐 (tok/s) | 20,000 | 24,000 |
| 有效输出吞吐 Q_good (tok/s) | 14,000 | 21,000 |
| 总功率 (kW) | 20 | 18 |
| 总小时成本 (USD/h) | 100 | 125 |
| 有效 Tokens/J | 0.700 | 1.167 |
| USD / M 有效输出 Token | 1.984 | 1.653 |

异构方案成本虽然增加 25%，有效输出吞吐却增加 50%，使单位有效 Token 成本降低约 16.7%。能效提高约 66.7%。

一般而言，若要降低单位有效 Token 成本：

~~~text
Q_good,new / Q_good,old > C_hour,new / C_hour,old
~~~

这也是为什么单纯比较 TFLOPS、采购价格或某个单用户速度远远不够。必须把资源闲置、阶段配比、SLO 达成率和通信开销放在同一张账上。

<div class="focus-kicker">07 / HARDWARE–SOFTWARE CO-DESIGN</div>
<h2 id="codesign" class="focus-chapter">从硬件感知优化到软硬件协同设计</h2>

### 14. 软件适配硬件不是协同设计的全部

Hardware-aware optimization 的主要方向是：给定硬件能力，寻找更好的执行计划。Hardware–Software Co-design 则进一步利用真实 Workload 的反馈，探索硬件和软件设计空间的联合优化。

| 软件侧观测 | 可反馈给硬件设计的问题 |
| --- | --- |
| Decode 权重读取长期占主导 | SRAM 容量、存储带宽、权重数据流 |
| 长上下文 Attention 占主导 | HBM 容量、KV 数据布局与内存接口 |
| MoE A2A 暴露时间过高 | Scale-up/Scale-out 拓扑与通信原语 |
| 细粒度任务 launch/sync 开销高 | 执行控制器、异步流水线与同步机制 |
| Prefill/Decode 利用率严重失衡 | 异构设备配比、机架级资源规划 |

这些是待研究的设计假设，不是已验证的新芯片设计结论。SRAM/Logic 3D 集成、Memory Chiplet、混合键合、CXL 池化及光互连等可能改变设计空间，但实际价值取决于制造、功耗、容量、拓扑与软件支持。

### 15. 一个可验证的研究路径

我的研究兴趣集中在 Runtime-State-Aware Scheduling for Predictable Long-Context MoE LLM Serving。近期可从现有 GPU/NPU 平台与开源框架开展研究，而不要求获得尚不可用的专用 SRAM ASIC。

| 阶段 | 实验问题 | 验证方法 |
| --- | --- | --- |
| Workload characterization | 性能波动由哪些 runtime state 引起？ | Trace replay、Profiling、受控 A/B |
| State-aware scheduling | 状态感知策略是否改善 tail latency 与 goodput？ | 静态配置、启发式、状态感知策略对照 |
| Heterogeneous extension | 不同设备、缓存层级和拓扑如何改变最优决策？ | 可访问硬件测试；其他配置用校准模型模拟 |
| Co-design exploration | 哪些硬件参数对系统效能最敏感？ | Sensitivity analysis、what-if simulation |

控制变量至少应包括模型版本、精度、工作负载、并行策略、SLO 和硬件配置。除平均吞吐外报告 TTFT/TPOT P99、有效吞吐、功耗、成本及波动；独立验证输出正确性。若只有模拟，需明确区分模型预测与真实测量。

## 结语

异构计算是计算与存储资源的组织方式，Runtime 是跨层协调的核心，算力效能是评价系统的目标函数。我的长期兴趣并不是将 GPU 替换成某一种固定芯片，而是理解真实推理负载如何映射到计算、存储和互连资源，并以可测量的反馈指导系统优化与未来硬件设计。

从 kernel fusion、通信优化、负载均衡，到异构资源调度与推理经济性，真正贯穿这些工作的，是在保证正确性和服务质量的前提下，提高单位成本的有效计算产出。

<div class="focus-kicker">08 / INTERVIEW & SELF-STUDY</div>
<h2 id="interview" class="focus-chapter">异构计算与 AI Infra 面试自测</h2>
<p class="focus-chapter-deck">基于正文与公开工程案例整理的复习题，共 31 道。不是任何公司的官方题库。先尝试用自己的语言回答，再展开参考答案和追问。</p>

<style>
.hetero-interview-group{display:grid;gap:9px;margin:12px 0 26px}
.hetero-interview-item{background:var(--paper,#fff);border:1px solid #d8dfe1;border-radius:8px;overflow:hidden}
.hetero-interview-item>summary{display:flex;align-items:baseline;gap:10px;cursor:pointer;padding:13px 14px;font-weight:650;line-height:1.6;list-style:none}
.hetero-interview-item>summary::-webkit-details-marker{display:none}
.hetero-interview-item>summary::after{content:"+";margin-left:auto;color:#197f79;font-size:19px;font-weight:500;flex-shrink:0}
.hetero-interview-item[open]>summary::after{content:"−"}
.hetero-interview-item[open]>summary{border-bottom:1px solid #d8dfe1;background:rgba(25,127,121,.045)}
.hetero-interview-item>summary:focus-visible{outline:2px solid #197f79;outline-offset:-2px}
.hetero-q-number{font-size:12px;color:#197f79;font-variant-numeric:tabular-nums;font-weight:750;flex-shrink:0}
.hetero-answer{padding:8px 16px 12px}
.hetero-answer p{margin:10px 0!important;line-height:1.8;font-size:.96em}
.hetero-interview-controls{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0 18px}
.hetero-interview-controls button{font:inherit;font-size:13px;color:inherit;background:var(--paper,#fff);padding:7px 12px;border:1px solid #d8dfe1;border-radius:5px;cursor:pointer}
.hetero-interview-controls button:focus-visible{outline:2px solid #197f79}
</style>

<div class="hetero-interview-controls" aria-label="面试题展开控制">
<button type="button" id="hetero-expand">展开全部答案</button>
<button type="button" id="hetero-collapse">折叠全部答案</button>
</div>
<script>
(function(){var a=document.getElementById("hetero-expand"),b=document.getElementById("hetero-collapse");function setAll(v){document.querySelectorAll(".hetero-interview-item").forEach(function(d){d.open=v;});}if(a)a.addEventListener("click",function(){setAll(true);});if(b)b.addEventListener("click",function(){setAll(false);});})();
</script>

<h3 id="interview-1">01 / 体系结构与异构计算</h3>
<div class="hetero-interview-group">
<details class="hetero-interview-item" id="interview-q1">
<summary><span class="hetero-q-number">01</span><span>什么是异构计算？与并行计算、分布式计算有什么区别？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>异构计算强调根据任务特征将工作分配给不同架构或执行单元；并行计算强调同时执行，分布式计算强调跨独立节点协作。三者可以重叠。例如 GPU/NPU 集群的 P/D 分离同时具有异构、并行和分布式属性。即使单颗 NPU 内 Cube、Vector 和 MTE 分工，也体现异构执行思想。</p><p><strong>工程切入：</strong>结合 Ascend 算子与 NVIDIA Serving 实践，先从芯片内分工讲到集群分工。</p><p><strong>可能追问：</strong>异构是否一定更快？不一定。只有局部加速或资源复用收益超过迁移、布局转换、同步、排队与维护成本才值得。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q2">
<summary><span class="hetero-q-number">02</span><span>CPU、GPU、NPU、TPU、ASIC 的区别是什么？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>CPU 侧重低延迟控制与通用指令执行；GPU 以 SIMT 大规模并行和专用矩阵单元提供吞吐；NPU/TPU 面向张量数据流，通常更依赖特定存储层次和编译映射。ASIC 是实现类别，不与 GPU/NPU 等功能分类严格互斥。LPU/WSE 则分别体现低延迟编译规划执行和晶圆级计算组织的设计思路。</p><p><strong>工程切入：</strong>结合正文架构对比图；不要将国产 NPU 简单说成低配 GPU。</p><p><strong>可能追问：</strong>为什么同一个模型在两种硬件上需要不同的 Kernel？执行粒度、片上容量、访存布局、硬件指令与同步机制不同，最优 tile 和流水方式也不同。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q3">
<summary><span class="hetero-q-number">03</span><span>SIMT 与 SIMD、Systolic Array 有什么区别？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>SIMD 通常是单指令作用于多个数据元素；SIMT 以多个逻辑线程组织并行，在 GPU 上以 Warp 为调度单位，允许线程具有独立状态；分支分歧可能降低有效执行效率。Systolic Array 通过处理单元之间规律传递操作数和局部累加获得数据复用。三者处于不同抽象层级，不是互斥分类。</p><p><strong>工程切入：</strong>CUDA Warp 与 Ascend Cube/Vector 的对比。</p><p><strong>可能追问：</strong>Tensor Core 是否等于整颗 GPU？不是。矩阵单元只执行支持的矩阵操作，还需要访存、控制、非线性与归约等其他单元。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q4">
<summary><span class="hetero-q-number">04</span><span>GPU Warp 调度与 Ascend AI Core 执行有什么不同？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>NVIDIA GPU 通过多个可驻留 Warp 和硬件调度隐藏延迟；Ascend C 常通过显式 tile、片上 buffer、队列及 MTE 搬运组织 Cube/Vector 与数据流。两者都可以通过流水和复用降低暴露的访存成本，但不能将 Warp 和 AI Core 一一对应。</p><p><strong>工程切入：</strong>Cholesky 双缓冲、CUDA/CANN 后端适配。</p><p><strong>可能追问：</strong>如何选择 tile？同时考虑片上资源、对齐、访存连续性、矩阵硬件形状、并行度和尾块处理，再用实际 Profiling 验证。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q5">
<summary><span class="hetero-q-number">05</span><span>为什么 Groq、Cerebras 与普通 GPU 都能做推理，却采用不同架构？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>普通 GPU 兼顾多类工作负载与容量，SRAM 中心型设计更强调权重局部性、低延迟数据移动或确定性执行。Groq 的编译规划数据流与 Cerebras 的晶圆级分布式 SRAM 不是同一种微架构。容量、拓扑、模型映射、编译成本及业务负载决定实际适用范围。</p><p><strong>工程切入：</strong>联系 P/D 和 AFD，不必背所有产品规格。</p><p><strong>可能追问：</strong>44 GB SRAM 能否容纳 70B FP8？仅权重约 70 GB，单个 44 GB 片上空间不足，且仍需其他工作状态。</p></div>
</details>
</div>

<h3 id="interview-2">02 / 算子、访存与性能工程</h3>
<div class="hetero-interview-group">
<details class="hetero-interview-item" id="interview-q6">
<summary><span class="hetero-q-number">06</span><span>如何利用 Roofline 判断算子是 Compute Bound 还是 Memory Bound？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>比较实际算术强度 I=FLOPs/Bytes 与硬件的临界强度 P_peak/BW。如果 I 较低，理论上受带宽限制；如果较高，可能受计算限制。实际还要观察有效带宽、Tensor Core 利用率、访存模式、occupancy、同步与 launch，不能只看理论 Roofline。</p><p><strong>工程切入：</strong>用 nsys 找热点，再用 ncu 或 msprof 分析具体算子。</p><p><strong>可能追问：</strong>为什么低算术强度算子也可能没跑满带宽？访存不连续、并行度不足、延迟、指令依赖等都可能限制有效带宽。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q7">
<summary><span class="hetero-q-number">07</span><span>双缓冲为什么能加速？CUDA 上有类似技术吗？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>使用两个或多个 buffer，让第 k 个 tile 计算时预取第 k+1 个 tile。理想稳定流水线周期从搬运加计算降至两者最大值；需要独立资源、正确同步、足够片上空间。CUDA 的异步拷贝、流水线与 warp specialization 也可以实现类似重叠。</p><p><strong>工程切入：</strong>Ascend Cholesky 与 MTE 双缓冲。</p><p><strong>可能追问：</strong>为什么可能负优化？多 buffer 占用更多片上容量，导致 tile 变小、并行度降低、同步变多，或原本就不受搬运限制。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q8">
<summary><span class="hetero-q-number">08</span><span>算子融合为什么可能提升性能？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>融合减少中间 Tensor 的全局内存写回与重新读取，减少 launch 和同步，并允许生产者与消费者共享寄存器或片上 buffer；但会增加寄存器压力、改变 occupancy 和调度灵活性。</p><p><strong>工程切入：</strong>公开 SGLang #43786 inverse RoPE + FP8 量化；QK-norm + RoPE 可作为另一种融合思路。</p><p><strong>可能追问：</strong>融合如何证明正确？对比基线数值、边界形状、dtype、舍入、scale 格式及图执行路径，最后测试端到端指标。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q9">
<summary><span class="hetero-q-number">09</span><span>FP8 量化的 scale 是什么？为什么要关注舍入？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>一种常见约定是 scale=amax/qmax，q=cast(x/scale)，反量化为 q×scale；E4M3FN 的最大有限正值为 448。实际实现可能存逆 scale 或受硬件格式、分块粒度限制。融合时必须维持原路径的 cast/rounding 顺序与 scale 布局，否则可能改变数值结果。</p><p><strong>工程切入：</strong>公开 #43786 的 inverse RoPE 和 UE8M0 scale 路径；以 PR 实际实现为准。</p><p><strong>可能追问：</strong>权重 FP8 是否意味着 KV 和 activation 都是 FP8？不是，它们可分别选择精度。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q10">
<summary><span class="hetero-q-number">10</span><span>如何分析一个端到端性能下降问题？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>先确认模型、精度、配置、镜像、硬件和 workload 一致；检查吞吐、TTFT、TPOT、队列、batch、GPU/通信等指标，定位异常时间窗口；再以 nsys timeline 和 ncu/msprof 缩小到阶段或算子。提出可证伪假设、控制变量做 A/B，最后做正确性与回归测试。</p><p><strong>工程切入：</strong>公开 DP Health 修复 #35721；从调度状态与吞吐关系入手。</p><p><strong>可能追问：</strong>如何区分相关性和因果？隔离单变量、加入反向对照、重复实验，观察机制对应的中间指标。</p></div>
</details>
</div>

<h3 id="interview-3">03 / 存储、Attention 与模型结构</h3>
<div class="hetero-interview-group">
<details class="hetero-interview-item" id="interview-q11">
<summary><span class="hetero-q-number">11</span><span>SRAM、HBM、DDR、SSD 的本质区别是什么？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>SRAM 由片上存储单元实现，低延迟但密度低、面积成本较高；HBM 是堆叠 DRAM，强调高带宽和容量；DDR 是通用 DRAM 接口体系；SSD 使用 NAND 等非易失存储，容量大、随机访问延迟远高于片上存储。适合不同访问模式。CXL 是互连协议，不是存储介质。</p><p><strong>工程切入：</strong>联系权重驻留、活跃 KV、冷 Prefix Cache。</p><p><strong>可能追问：</strong>为什么不能用 SSD 直接替代 HBM？活跃 attention 对带宽、访问延迟和访问粒度有更严苛要求，SSD 适合经过调度的冷数据。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q12">
<summary><span class="hetero-q-number">12</span><span>MHA、GQA、MQA、MLA、Sparse Attention 对算力和显存有什么影响？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>MHA 每个 query head 有对应 KV head；GQA/MQA 减少 KV head 数，主要降低 KV 容量与访问量，不直接减少保持同一 query heads 和访问范围时的 attention score 运算。MLA 通过低维 latent 压缩 KV，实际执行 FLOPs 依赖实现。Sparse/Sliding Window 直接减少参与 attention 的历史位置，可能降低 Attention FLOPs 与访问量。</p><p><strong>工程切入：</strong>长上下文 Serving、DCP、DeepSeek 注意力变体。</p><p><strong>可能追问：</strong>线性注意力呢？通常使用递推或其他线性复杂度机制，可能保存固定大小的 recurrent state；具体模型仍可能混合全注意力层。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q13">
<summary><span class="hetero-q-number">13</span><span>如何计算 KV Cache 容量？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>标准未压缩 KV：2×层数×序列长度×KV heads×head dim×每元素字节。64 层、8 个 KV heads、128 head dim、BF16、128K Token，约 32 GiB/序列。TP/DCP 影响单设备分片；模型结构、量化与 allocator 碎片影响实际占用。</p><p><strong>工程切入：</strong>先区分权重显存、KV 显存、activation、workspace、CUDA Graph 等常驻或临时空间。</p><p><strong>可能追问：</strong>为什么有空闲显存仍会 OOM？还需考虑 allocator 预算、碎片、瞬时峰值、保留空间和额外 Draft/recurrent state。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q14">
<summary><span class="hetero-q-number">14</span><span>为什么 Prefix Cache、KV Offload 与异构计算有关？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>它们让 Runtime 在多个存储层级决定状态驻留与迁移，或者选择重算。缓存复用收益应比较 lookup、排队、传输、恢复与重算的代价，还要考虑目标设备容量和 SLO；缓存命中并不一定降低端到端延迟。</p><p><strong>工程切入：</strong>P/D 路由、长上下文 KV residency、Agent 上下文。</p><p><strong>可能追问：</strong>如何设计 eviction？综合复用概率、状态大小、恢复成本、数据热度和当前容量压力，而不是仅用 LRU。</p></div>
</details>
</div>

<h3 id="interview-4">04 / 分布式、通信与并行</h3>
<div class="hetero-interview-group">
<details class="hetero-interview-item" id="interview-q15">
<summary><span class="hetero-q-number">15</span><span>TP、DP、PP、EP、DCP 分别解决什么问题？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>TP 切分层内张量计算；DP 使用独立请求或数据分片执行副本；PP 将模型层切成流水阶段；EP 切分专家权重并路由 Token；DCP 按上下文维度分布 Decode Attention 的状态或计算。实现之间可组合，具体通信与分片方式以框架版本为准。</p><p><strong>工程切入：</strong>SGLang 的 TP/DP Attention/EP/DCP、PP Stream 公开工作。</p><p><strong>可能追问：</strong>为什么不能一味增大 TP？通信频率、同步、切分后局部 GEMM 形状和拓扑都影响收益。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q16">
<summary><span class="hetero-q-number">16</span><span>DP Load Balancing 与 EPLB 有什么区别？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>DPLB 在请求或批次粒度平衡 DP 引擎的计算和内存压力，可能兼顾 Prefix 亲和；EPLB 在逻辑专家和物理专家之间进行布局、复制或副本路由，缓解 per-rank expert load imbalance。二者不同粒度，可能相互影响。</p><p><strong>工程切入：</strong>公开 #35721 与 #48404；参考本站 DeepEP/EPLB 专题。</p><p><strong>可能追问：</strong>为什么 EPLB 更均衡却可能更慢？迁移、路由、通信、padding、GEMM 形状与本地性都会影响实际端到端耗时。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q17">
<summary><span class="hetero-q-number">17</span><span>NCCL、DeepEP、NIXL、NVLink、RDMA 是同一类东西吗？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>NVLink 是设备互连技术；RDMA 是直接访问远程内存的机制；NCCL 提供集合通信，DeepEP 针对 MoE dispatch/combine，NIXL 抽象推理数据传输。上层库通过底层硬件和协议完成具体传输，不能混为一谈。</p><p><strong>工程切入：</strong>通信拓扑、DCP A2A 与 NVLS。</p><p><strong>可能追问：</strong>NVLS 是否用于任意 All-to-All？不是。NVLS 对支持的 NVLink/NVSwitch 拓扑和集合通信路径提供硬件辅助，实际是否启用及收益依赖操作和版本。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q18">
<summary><span class="hetero-q-number">18</span><span>MoE All-to-All 为什么可能成为瓶颈？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>Router 产生 Top-K 专家选择，将 token activation dispatch 到目标专家设备，计算后 combine 回来。负载倾斜、跨节点通信、消息碎片、padding、同步与慢 Rank 会延长关键路径。Prefill 更关注吞吐，低 Batch Decode 更关注延迟，但具体通信方案需要测量。</p><p><strong>工程切入：</strong>参考本站 DeepEP/EPLB 博客与公开贡献。</p><p><strong>可能追问：</strong>如何优化？专家布局与副本、消息聚合、拓扑感知路由、通信计算重叠，并比较真实负载下的 SLO goodput。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q19">
<summary><span class="hetero-q-number">19</span><span>CUDA Stream 异步执行为什么会出现正确性问题？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>不同 Stream 没有自动建立所有执行依赖；Tensor 的 Python/C++ 引用生命周期与 GPU 异步使用时间也不同。需要事件/等待保证执行顺序，并通过正确的 allocator 生命周期机制（例如适当的 record_stream）避免显存过早复用。</p><p><strong>工程切入：</strong>公开 #47614：跨 Stream 接收 Tensor 的生命周期修复。</p><p><strong>可能追问：</strong>record_stream 能否替代 wait_stream？不能。前者涉及 allocator 生命周期，后者建立执行依赖；二者解决不同问题。</p></div>
</details>
</div>

<h3 id="interview-5">05 / P/D、AFD 与异构 Runtime</h3>
<div class="hetero-interview-group">
<details class="hetero-interview-item" id="interview-q20">
<summary><span class="hetero-q-number">20</span><span>为什么 Prefill 通常 Compute Bound，Decode 通常 Memory Bound？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>Prefill 的大量 token 行能共享权重读取，通常提升 GEMM 算术强度；低 Batch Decode 每步输出很少 Token，权重与 KV 读取更容易成为瓶颈。但长上下文 Prefill、高 Batch Decode、MoE 等会改变这一判断。</p><p><strong>工程切入：</strong>用 70B FP8、8 TB/s 的权重带宽估算说明约 114 tok/s 的理想上界。</p><p><strong>可能追问：</strong>为什么这不是实际生成速度？还忽略 KV、计算、通信、有效带宽、量化 metadata 与运行时开销。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q21">
<summary><span class="hetero-q-number">21</span><span>P/D 分离为什么不一定带来性能提升？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>可以隔离阶段干扰，并独立配置并行、资源配比与扩缩容；但要付出 KV/状态传输、格式匹配、路由、排队与资源闲置的成本。短输入、小负载、网络不足或 P/D 配比不合适时，聚合式 Serving 可能更优。</p><p><strong>工程切入：</strong>DistServe 与异构 P/D；参考正文容量配比示例。</p><p><strong>可能追问：</strong>路由应该如何设计？Prefill 兼顾输入长度和缓存亲和；Decode 关注活跃序列、KV 预算、输出长度估计和 SLO。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q22">
<summary><span class="hetero-q-number">22</span><span>Attention–FFN 分离和 P/D 分离有什么本质区别？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>P/D 按推理阶段切分，跨边界主要传输上下文状态；AFD 按层内模块分工，Attention 侧持有 KV，FFN/MoE 侧持有相应权重，可能每层交换中间 activation。后者对细粒度延迟、带宽和同步更敏感。</p><p><strong>工程切入：</strong>从 GPU HBM + SRAM 专用计算解释硬件匹配；参考正文 64 层通信示例。</p><p><strong>可能追问：</strong>能不能直接把所有 FFN 放到 ASIC？需要考虑模型容量、量化格式、编译支持、专家布局、每层数据传输与负载。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q23">
<summary><span class="hetero-q-number">23</span><span>设计一个 GPU/NPU/ASIC 异构推理集群，你会怎么做？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>先明确模型、请求分布、TTFT/TPOT SLO 和成本预算，建立各后端 capacity/latency 曲线；优先尝试请求级或阶段级划分，必要时才细化到模块级。设计统一路由、KV 布局兼容、链路拓扑、准入与故障回退；通过同负载 A/B 对比同构基线。</p><p><strong>工程切入：</strong>将问题拆成 Control plane、Data plane、Execution plane；不假设不同厂商的通信后端天然互通。</p><p><strong>可能追问：</strong>如果一侧故障怎么办？健康检查与用户路由隔离，停止准入、回收或重建状态、切换兼容资源，并检查输出正确性。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q24">
<summary><span class="hetero-q-number">24</span><span>如何设计 Runtime-State-Aware Scheduling？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>定义可低成本采集的状态：队列、输入输出长度、KV residency、expert load、通信压力、硬件利用率等。快路径用于 admission/routing/batching，慢路径用于配比、缓存迁移与专家布局。预测必须考虑误差，使用滞回、冷却、回退避免抖动。目标可设为在容量、正确性与 SLO 约束下最大化 goodput 或降低单位有效 Token 成本。</p><p><strong>工程切入：</strong>这是研究设计，不是已经实现的统一异构 Scheduler。</p><p><strong>可能追问：</strong>怎么证明有效？固定 workload 与硬件，比较静态配置、简单启发式和新策略，报告 P99、SLO goodput、额外开销及消融结果。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q25">
<summary><span class="hetero-q-number">25</span><span>异构调度与普通 GPU 集群调度有什么差别？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>异构资源的性能不是单一可互换的 GPU 数量；同一任务在不同后端的算力、带宽、容量、精度与执行支持都可能不同。调度需要任务—设备性能模型、拓扑与状态迁移代价。异构集群可按请求池或阶段分配，不一定让不同设备共同执行一次 kernel。</p><p><strong>工程切入：</strong>联系跨平台算子与资源配比。</p><p><strong>可能追问：</strong>如何避免慢设备拖累？优先以独立副本或阶段边界隔离，联合估计服务率、队列和 SLO，再按容量路由。</p></div>
</details>
</div>

<h3 id="interview-6">06 / 算力效能、TCO 与研究设计</h3>
<div class="hetero-interview-group">
<details class="hetero-interview-item" id="interview-q26">
<summary><span class="hetero-q-number">26</span><span>GPU 利用率高就意味着算力效能高吗？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>不一定。GPU busy 或 SM activity 反映资源活动，不直接表示有效计算比例。无效 padding、通信等待、重算、失败请求、高尾延迟都可能降低真实产出。应同时观察吞吐、SLO 达成率、队列、有效 token、能耗和成本。</p><p><strong>工程切入：</strong>Grafana/Profiling 与公开 DP Health 排障经历。</p><p><strong>可能追问：</strong>如何定义利用率？区分设备忙碌时间、SM active、算术单元利用率、显存带宽利用率与业务资源占用，明确采样窗口。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q27">
<summary><span class="hetero-q-number">27</span><span>TTFT、TPOT、ITL、Goodput 分别是什么？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>TTFT 是首 Token 延迟；ITL 是相邻输出 Token 的间隔；TPOT 通常是首 Token 后的平均每 Token 时间，具体 benchmark 口径应说明。Request goodput 指单位时间满足 SLO 的请求数；有效输出吞吐可定义为满足 SLO 请求的输出 Token/s。</p><p><strong>工程切入：</strong>在同负载下同时报告 P50/P99 和 SLO 合格吞吐。</p><p><strong>可能追问：</strong>为何平均 TPOT 不够？短时停顿可能被平均值掩盖，需结合 ITL 分布和尾部延迟。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q28">
<summary><span class="hetero-q-number">28</span><span>如何计算一百万 Token 的成本？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>在统一计费边界下，单位有效输出成本 = 每小时总成本 × 1,000,000 / (3600 × SLO 合格输出 tok/s)。成本需包含纳入口径的计算、互连、存储、电力和运维；避免云租赁价格与折旧电费重复计算。</p><p><strong>工程切入：</strong>正文 TCO 对照案例为教学假设。</p><p><strong>可能追问：</strong>采购便宜的卡一定更好吗？不一定，还要考虑吞吐、SLO、部署数量、能耗、利用率与维护成本。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q29">
<summary><span class="hetero-q-number">29</span><span>如何为一个长上下文 MoE 服务做容量规划？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>先按模型权重、KV、activation、workspace、图执行及 Draft 状态分解显存；用真实请求长度分布估计服务时间与活跃并发；扫描 batch、并行与 P/D 配比，构建 SLO 约束下容量曲线。再考虑流量峰值、容灾冗余与扩容触发。</p><p><strong>工程切入：</strong>联系 DCP、KV residency、DSpark 的容量与性能权衡。</p><p><strong>可能追问：</strong>扩容依据是什么？观察持续排队、SLO 违约率、显存压力和 goodput 饱和等联合指标，不依赖单一利用率阈值。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q30">
<summary><span class="hetero-q-number">30</span><span>Hardware-aware Optimization 与 Hardware–Software Co-design 有什么区别？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>前者是在硬件已给定时优化软件映射；后者联合探索硬件和软件设计参数，用真实 workload 的反馈判断计算单元、缓存容量、带宽、拓扑和执行机制是否需要改变。仅做 CUDA/NPU 适配不能自动宣称完成硬件协同设计。</p><p><strong>工程切入：</strong>长期研究方向可从 Roofline、性能模型与敏感性分析入手。</p><p><strong>可能追问：</strong>怎样指导下一代硬件？通过可校准的模型和受控实验，对 SRAM/HBM 容量、带宽、互连延迟等参数做 what-if 分析，并说明制造和功耗约束。</p></div>
</details>
<details class="hetero-interview-item" id="interview-q31">
<summary><span class="hetero-q-number">31</span><span>如何在面试中介绍自己的异构计算定位？</span></summary>
<div class="hetero-answer"><p><strong>核心回答：</strong>我关注的是高效 AI 推理系统，过去从 GPU/NPU 算子和推理 Runtime 的实践出发，逐渐认识到瓶颈来自计算、存储和通信的协同。希望进一步研究运行时如何根据 workload 与硬件状态进行资源调度，在保证正确性和 SLO 的前提下提高算力效能，并用真实负载反馈探索未来硬件设计。</p><p><strong>工程切入：</strong>用已公开的贡献说明工程能力；把异构 ASIC 调度和 Co-design 明确为后续研究兴趣。</p><p><strong>可能追问：</strong>如果被问是否做过 SRAM ASIC 或芯片设计，应如实说明目前的实践平台和研究边界，不将行业案例写成个人经历。</p></div>
</details>
</div>

<p><strong>复习顺序：</strong>先讲清定义与机制，再能写出一笔容量或性能账，最后用公开项目说明如何定位、验证与权衡。回答没有亲自做过的硬件时，应区分架构理解、公开数据和个人实测。</p>

## 参考资料

- [DistServe — OSDI 2024](https://www.usenix.org/conference/osdi24/presentation/zhong-yinmin)
- [Splitwise — Efficient Generative LLM Inference Using Phase Splitting](https://arxiv.org/abs/2311.18677)
- [AWS — Trainium3SR announcement, 2026-12-01](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)
- [NVIDIA × Cerebras — disaggregated inference, 2026-12-01](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference)
- [Cerebras — Disaggregated inference](https://www.cerebras.ai/blog/disaggregated-inference)
- [NVIDIA — Inside Groq 3 LPX](https://developer.nvidia.com/blog/inside-nvidia-groq-3-lpx-the-low-latency-inference-accelerator-for-the-nvidia-vera-rubin-platform)
- [NVIDIA — Groq 3 LPX long-context inference configurations](https://developer.nvidia.com/blog/how-nvidia-groq-3-lpx-unlocks-ultrafast-interactivity-at-long-context-on-nvidia-vera-rubin)
- [NVIDIA — BlueField-4 CMX](https://developer.nvidia.com/blog/introducing-nvidia-bluefield-4-powered-inference-context-memory-storage-platform-for-the-next-frontier-of-ai/)
- [本站：DeepEP、EPLB 与大规模专家并行](/blog/2026/12/03/deepep-eplb-moe-serving/)
