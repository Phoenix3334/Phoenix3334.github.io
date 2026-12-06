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

<div class="focus-lead">
  <p>AI 推理的核心问题正在从<strong>如何让一颗 GPU 跑得更快</strong>，扩展到<strong>如何让计算、存储和通信资源在给定 SLO 下协同产生更多有效 Token</strong>。异构计算是系统形态，Runtime 是组织资源的方法，算力效能是最终目标。</p>
</div>

<nav class="focus-jumps" aria-label="快速跳转">
  <a href="#heterogeneous">异构计算基础</a><a href="#architecture">架构演进</a><a href="#roofline">存储墙</a><a href="#afd">Attention–FFN</a><a href="#interconnect">异构互连</a><a href="#memory">存储分层</a><a href="#runtime">Runtime</a><a href="#efficiency">算力效能</a><a href="#codesign">Co-design</a>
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
