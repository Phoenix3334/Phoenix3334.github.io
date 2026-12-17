---
layout: post
longform: true
editorial_focus: true
title: "从 MoE 训练到推理：DeepEP、EPLB 与大规模专家并行"
date: 2026-12-03 12:00:00 +0800
lang: zh-CN
summary: "理解 MoE 的训练与推理执行链、DeepEP 的 P/D 通信路径及 EPLB 的物理专家布局，并以 V4.1-Flash 实测分析负载均衡与端到端性能的关系。"
tags: [MoE, DeepEP, EPLB, LLM-Inference, Distributed-Training]
permalink: /blog/2026/12/03/deepep-eplb-moe-serving/
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 基础与项目 16 题（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">先尝试口述再展开参考回答；每组、每题均默认收起。详细推导与实验边界见原正文。</p>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>专家并行与通信</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · EP Dispatch / Combine 传的是什么？与 P/D 传输的 KV 一样吗？</strong></summary>
<p><strong>参考回答：</strong>EP 按路由把本层 token hidden states 送往物理专家，并将专家计算结果汇聚回原 token；P/D 传的是跨阶段继续生成所需的请求历史状态。二者的粒度、生命周期和通信模式不同。</p>
<figure style="margin:12px 0"><a href="/assets/posts/moe-serving-overview.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/moe-serving-overview.svg" width="100%" alt="复习示意图：moe-serving-overview" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · DeepEP Normal 与 Low-Latency 路径怎么理解？</strong></summary>
<p><strong>参考回答：</strong>Normal 偏大批量吞吐与通信效率，Low-Latency 偏小批量、低时延的执行；实际由 backend、拓扑、shape 和调度决定，并非所有 P 必然 Normal、D 必然 Low-Latency。</p>
<figure style="margin:12px 0"><a href="/assets/posts/deepep-normal-low-latency.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/deepep-normal-low-latency.svg" width="100%" alt="复习示意图：deepep-normal-low-latency" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · EPLB placement、replica、dispatch 是什么关系？</strong></summary>
<p><strong>参考回答：</strong>Placement 决定专家驻留位置；replica 用相同权重的物理副本分摊热点；dispatch 选择可用副本。Frozen/online、static/dynamic、冗余数是独立实验轴，r0 也可以重排均衡。</p>
<figure style="margin:12px 0"><a href="/assets/posts/eplb-placement-replication.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/eplb-placement-replication.svg" width="100%" alt="复习示意图：eplb-placement-replication" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>真实实验</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · 为什么 rank CV 下降不一定意味着端到端更快？</strong></summary>
<p><strong>参考回答：</strong>CV 只是负载分布指标，实际还受 padding、M-block、慢 rank、A2A、GEMM 和重排权重影响。V4.1-Flash 真实 64K/C32 的 frozen r0 相对基线约 +0.95%；在线重排成本可能反超收益，不能外推到所有 EP。</p>
<figure style="margin:12px 0"><a href="/assets/posts/eplb-v41-metric-chain.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/eplb-v41-metric-chain.svg" width="100%" alt="复习示意图：eplb-v41-metric-chain" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · DeepEP、EPLB、MegaMoE 各优化哪一层？</strong></summary>
<p><strong>参考回答：</strong>DeepEP 优化专家通信，EPLB 优化逻辑专家到物理实例的布局，MegaMoE 优化 dispatch、GEMM、activation、combine 的协同执行。按关键路径与实际 SLO 选择，而不是全部开启。</p>
<figure style="margin:12px 0"><a href="/assets/posts/moe-megamoe-fusion.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/moe-megamoe-fusion.svg" width="100%" alt="复习示意图：moe-megamoe-fusion" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>Profiling 与实验设计</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>基础 1 · Nsys、NCU 和 Microbenchmark 分别是什么？</strong></summary>
<p><strong>参考回答：</strong>Nsys 记录 CPU、GPU 和通信的时间线，帮助定位执行间隙、热点以及计算通信重叠。NCU 分析选定 Kernel 的硬件执行情况，例如寄存器、共享内存、调度器和存储吞吐。Microbenchmark 是隔离目标工作负载的测试方法，可用 CUDA Event 计时，也可配合 Nsys 或 NCU。三者可以配合使用。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>基础 2 · SM、Block 和 Warp 的关系是什么？</strong></summary>
<p><strong>参考回答：</strong>GPU 由多个 SM 组成，Kernel 的 Grid 包含多个 Block，Block 被分配到 SM 驻留并执行。在 NVIDIA GPU 上，一个 Warp 通常由 32 个线程组成，是调度器发射指令的基本单位。一个 SM 可以驻留多个 Block 和 Warp，具体数量受到硬件上限、寄存器及共享内存等资源约束。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>基础 3 · Occupancy 是什么，为什么不是越高越好？</strong></summary>
<p><strong>参考回答：</strong>Occupancy 衡量 SM 的驻留 Warp 数与硬件允许的最大驻留 Warp 数之比。理论值由 Block 大小、寄存器、共享内存等限制共同决定，实际值则反映执行过程中的平均驻留情况。以 H100 为例，一个 SM 最多 64 个 Warp，若资源限制使它只能驻留一个 512 线程 Block，即 16 个 Warp，理论 Occupancy 为 25%。更多驻留 Warp 有助于隐藏访存和指令延迟，但不能保证执行效率。大 Tile、流水线和数据复用有时会占用更多资源，使 Occupancy 下降却让 Kernel 更快。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>基础 4 · Active、Eligible、Issued 和 Warp Stall 有什么关系？</strong></summary>
<p><strong>参考回答：</strong>Active Warp 已驻留在 SM，Eligible Warp 的依赖已满足、可以被调度，Issued Warp 则在当前周期被选中发射指令。Warp 可能等待访存、计算依赖或同步。分析时先看调度器是否缺少可发射 Warp，再看 Stall 原因。Occupancy 高只表示驻留 Warp 多，不能证明它们都在执行有效计算。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>基础 5 · Roofline、带宽和算术强度怎么判断瓶颈？</strong></summary>
<p><strong>参考回答：</strong>算术强度是计算量与数据搬运量之比，Roofline 用算术强度、带宽和峰值算力估计性能上界。低算术强度的算子可能受访存带宽限制，提高数据复用或减少中间张量读写可能有效。高算术强度的 GEMM 可能更接近计算吞吐上限。实际还要看对应存储层、访存延迟、输入规模和硬件利用率，不能仅凭理论模型定论。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>工具概览 1 · Nsys 具体看什么，怎么判断？</strong></summary>
<p><strong>面试简答：</strong>我先用 Nsys 在真实负载下看 CPU 调度、GPU Kernel 时间线和通信重叠，找出空闲、热点与 Rank 之间的等待，再结合 Kernel 累计耗时和调用次数筛选值得深入的对象。分析时会结合时间线判断关键路径，最后以真实 Benchmark 验证。</p>
<table><thead><tr><th>观察项</th><th>怎么看</th><th>推理场景与判断</th></tr></thead><tbody>
<tr><td>CPU / CUDA API</td><td>CPU 线程、Launch、同步调用和 API 耗时</td><td>GPU 有空隙时，检查 Scheduler 是否及时提交任务，以及是否存在频繁同步。API 耗时高不自动说明 CPU 计算慢，可能包含等待。</td></tr>
<tr><td>GPU Timeline / Stream</td><td>Kernel 的开始结束时间、Stream 和空隙</td><td>Decode 中小 Kernel 密集且有 Launch Gap 时，考虑 CUDA Graph 或算子融合；要结合 CPU 时间线和依赖确认原因。</td></tr>
<tr><td>Kernel 统计</td><td>总耗时、调用次数、平均及分布，按名称和配置区分</td><td>优先考虑频繁调用、累计耗时高且有代表性的 Kernel；异常长尾单独排查。跨 Stream 的耗时相加可能重复计算重叠。</td></tr>
<tr><td>通信与多卡</td><td>NCCL、各 Rank 时间线、计算通信重叠</td><td>EP All-to-All 或 EPLB 权重迁移是否暴露在关键路径，某个 Rank 是否到达较晚。NCCL 时间长也可能包含等待。</td></tr>
<tr><td>内存拷贝与 NVTX</td><td>H2D / D2H / D2D，及业务阶段标记</td><td>分析 KV 传输和拷贝是否与计算重叠，用标记把 Kernel 对应到 Prefill、Decode 或具体层。</td></tr>
<tr><td>GPU Metrics</td><td>设备支持时采样 SM、Tensor 和 DRAM 活动随时间变化</td><td>帮助发现阶段变化和空闲，采样间隔会影响短 Kernel 的可见性；SM Active 高不等于 Tensor Core 算力跑满。</td></tr>
</tbody></table>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>工具概览 2 · NCU 具体看什么，怎么判断？</strong></summary>
<p><strong>面试简答：</strong>我会先通过 Speed of Light 和 Roofline 判断热点 Kernel 是偏计算、偏访存，还是整体利用率偏低，然后结合 Launch、Occupancy、Scheduler 和 Memory Workload 找可能的限制。具体优化方向需要再通过对照实验和端到端测试验证。</p>
<table><thead><tr><th>观察项</th><th>怎么看</th><th>可能的分析方向</th></tr></thead><tbody>
<tr><td>Speed of Light / Roofline</td><td>SM 与 Memory 吞吐，算术强度对应的性能位置</td><td>GEMM 关注计算管线，RoPE 或 Pack 关注数据搬运。首页 Memory Throughput 不直接等于 HBM 带宽，要进一步看 DRAM、L2。</td></tr>
<tr><td>Launch Statistics</td><td>Grid、Block、寄存器、Shared Memory、Waves</td><td>Grid 太小可能覆盖不了所有 SM；寄存器或共享内存较高可能限制驻留。结合实际 Shape 判断。</td></tr>
<tr><td>Occupancy</td><td>理论和实际驻留 Warp 占比，以及资源限制项</td><td>低占用可能降低延迟隐藏能力。融合与流水线也会增加资源消耗，需结合耗时和调度器判断。</td></tr>
<tr><td>Scheduler / Warp Stall</td><td>Active、Eligible、Issued，以及访存依赖、同步等等待</td><td>可发射 Warp 少且发射空闲时，再看等待原因。Stall 采样是定位线索，需要结合代码与其他指标。</td></tr>
<tr><td>Memory Workload</td><td>DRAM / L2 吞吐、缓存命中、访存合并、Shared Memory 冲突</td><td>检查 Pack 访问粒度、数据复用或融合前后流量变化。带宽低也可能是延迟、并行度或其他限制。</td></tr>
<tr><td>指令与寄存器</td><td>Tensor 管线活动、指令分布和可能的 Spill</td><td>分析 GEMM 是否有效使用矩阵计算管线，或融合后的寄存器压力。Local Memory 访问需要结合编译结果判断是否由 Spill 引起。</td></tr>
</tbody></table>
<p><strong>关于 AI 辅助：</strong>可以用 AI 汇总报告、生成统计脚本和提出排查假设。自己需要确认采集口径、负载代表性、指标含义和前后对照，并用实际数据验证结论。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>06 · Nsys 和 NCU 怎么配合？</strong></summary>
<p><strong>参考回答：</strong>先在真实负载下用 Nsys 看 CPU 调度、GPU 时间线、通信重叠和各 Rank 的表现，再结合 Kernel 调用次数、累计耗时及代表性配置筛选热点。针对值得优化的 Kernel，用 NCU 观察资源使用、计算和访存等指标。最后回到服务压测验证收益。Kernel 时间之和可能包含跨 Stream 重叠，不能直接当作端到端关键路径时间。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>07 · 为什么要做 Microbenchmark？</strong></summary>
<p><strong>参考回答：</strong>独立测试让我们固定 Shape、Dtype、布局和路由分布，隔离变量，方便重复实验和参数扫描。可以复用 DeepGEMM 的多卡测试，或针对真实调用构造测试。Nsys 通常不能恢复完整 Tensor 输入，需要结合运行日志、源码和配置打印。独立测试仍执行真实 Kernel，但缓存、竞争和路由可能与服务不同，因此需要回到真实负载复验。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>08 · V4.1 的 EPLB 实验如何说明性能归因？</strong></summary>
<p><strong>参考回答：</strong>在 V4.1-Flash 真实 64K、C32 工作负载下，以同一基线比较，模拟均衡路由约 +1.01%，离线 frozen r0 约 +0.95%，离线布局加 dynamic dispatch 与 r32 约 +1.02%，在线 EPLB 约 -3.77%。模拟均衡是参考对照，不能直接作为可部署策略。这个实验说明应分别衡量布局收益、路由分布和在线重排成本，具体结论限于当时的负载和配置。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>09 · 如何从单算子收益走到服务验证？</strong></summary>
<p><strong>参考回答：</strong>在 Kimi DCP Pack 优化中，先用独立测试对照参考实现，覆盖不同数据类型和形状，再用真实服务的 Nsys 稳态窗口比较。该次实测中单层 Pack 约从 15.0 μs 降到 6.9 μs，按 24 层累计约从 0.361 ms 降到 0.164 ms。这是 Pack 耗时的改善，端到端吞吐和延迟仍应独立测量。</p>
</details>
</div>
</details>
</div>
</details>
<!-- infra-review-end -->


<div class="focus-lead">
  <p>从模型结构、训练并行到专家通信与 Serving，本文重点解释 <strong>DeepEP 的 P/D 路径、EPLB 的专家布局，以及为什么负载均衡不等于端到端加速。</strong></p>
</div>

<nav class="focus-jumps" aria-label="快速跳转">
  <a href="#part-i">训练基础</a><a href="#part-ii">DeepEP / P-D</a><a href="#part-iii">EPLB / MegaMoE</a><a href="#part-iv">V4.1 实测</a><a href="#profiling">Profiling</a><a href="#part-v">部署选型</a>
</nav>

本文从模型结构与训练并行出发，说明 EP 为何需要 All-to-All，再解释 DeepEP 的两种通信路径、EPLB 的物理专家布局及 MegaMoE 的融合执行。训练基础参考 Hugging Face / Nanotron 的 [Ultra-Scale Playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook?section=gradient_accumulation)，训练部分为技术综述而非本人的大规模 MoE 训练实测。DeepEP V1 与 V2 分开讨论。


<figure class="technical-figure overview-figure">
  <a class="figure-image" href="/assets/posts/moe-training-serving-overview-research.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/moe-training-serving-overview-research.svg" alt="MoE 系统总览：模型和并行组、训练与推理生命周期、EPLB 控制面、DeepEP 与 MegaMoE 执行路径、硬件通信及 V4.1 性能验证" decoding="async"></a>
  <figcaption><span class="figure-number">总览图</span><span>从模型结构到服务指标：沿计算、通信与控制三个维度理解 MoE。后续各章分别展开。</span><a class="figure-expand" href="/assets/posts/moe-training-serving-overview-research.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a><a class="figure-expand" href="/assets/posts/moe-training-serving-map.svg" target="_blank" rel="noopener noreferrer">详细架构图 ↗</a></figcaption>
</figure>

<div class="focus-kicker">01 / FOUNDATIONS</div>
<h2 id="part-i" class="focus-chapter">训练基础：为什么 MoE 需要 EP</h2>
<p class="focus-chapter-deck">训练切分参数、激活与梯度；EP 切分专家权重，但每个 microbatch 仍需要完整的专家前后向通信。</p>

### 1. 模型结构：MoE 为什么需要分布式系统？

标准 Transformer Block 包含 Attention 与 FFN。Dense FFN 的所有 Token 经过同一组权重；MoE 则由 Router 根据 Token 的 Hidden States 选择 Top-K 个 Routed Experts。

~~~text
y(x) = sum_{e in TopK(x)} g_e(x) * Expert_e(x)
       + SharedExpert(x)   # 仅适用于包含共享专家的模型
~~~

典型 SwiGLU 专家可写成 down(SiLU(gate(x)) × up(x))。Router 输出 Expert IDs 和路由权重；Top-K 中的不同专家分别执行计算，输出按权重归并。训练中 Router 的评分、归一化、辅助均衡机制等随模型而异。

总参数量与每 Token 激活参数量不是同一概念。设每个 routed expert 有 S_e 个参数、专家总数为 E，Top-K 为 K，则每层 routed expert 总参数约 E×S_e，而每 Token 访问约 K×S_e 个专家参数（忽略重复利用、共享专家及实际权重访问方式）。因此 MoE 可以扩展模型容量而不让单 Token 理论计算量按 E 等比例增长，但全部专家权重仍需在集群中驻留。

这里要区分 Activated Parameters 和 Activation Tensors：前者是参与计算的权重集合，后者是 Forward 过程中实际流动的中间数据。PP 传递 Stage 边界的 Hidden States；EP 则按 Token-expert 路由展开并聚合 Hidden States，专家内部还会产生 SwiGLU 的 Gate/Up 等中间张量。固定专家总数和模型结构时，降低 Top-K 不改变常驻权重或同结构 KV Cache 的逻辑容量，但可以减少专家临时张量及逻辑通信数据量。实际峰值显存仍取决于分块、融合、Padding、Rank 负载与预分配。完整 Shape 推导、显存生命周期和 SVG 见 [MoE Activation：从 Hidden States 到显存生命周期](/blog/2026/11/20/ffn-swiglu-deepseekmoe-megamoe/)。

Expert Parallelism（EP）将不同专家分布在不同设备。假设有 384 个 Routed Experts，不考虑 Expert TP、共享专家和冗余，并均匀放置：

| EP Size | 每 Rank 专家数 |
| ---: | ---: |
| 4 | 96 |
| 8 | 48 |
| 16 | 24 |
| 32 | 12 |
| 64 | 6 |
| 128 | 3 |

EP 扩大意味着每卡权重驻留下降，但通信域扩大、专家计算粒度与 Rank 负载分布也发生变化。EP 不是越大越好。

### 2. 从 Ultra-Scale Playbook 理解训练并行

训练首先面临模型参数、梯度、Optimizer State、Activation 和临时 Buffer 的显存需求；还要解决 Forward、Backward 和参数更新的执行效率。不同并行策略实际上在切分不同的张量或计算轴。

| 策略 | 切分维度 | 常见通信 | 主要作用 |
| --- | --- | --- | --- |
| DP | Batch / 数据样本 | 梯度 AllReduce 或 ReduceScatter | 扩展训练吞吐 |
| TP | Hidden / 权重矩阵维度 | AllReduce、AllGather、ReduceScatter | 切分单层矩阵计算 |
| SP | 与 TP 配合的序列维度激活 | AllGather / ReduceScatter | 减少部分激活冗余 |
| CP | Context / 长序列 | KV 或 attention 中间结果的交换 | 降低长上下文单卡负担 |
| PP | Transformer 层 | 相邻 Stage P2P | 切分层间权重与计算 |
| EP | MoE Expert | 动态 Token All-to-All | 切分专家权重和计算 |

SP/CP 的具体含义依实现而异；这里采用 Megatron 风格的常见区分。训练时的 DP 是参数副本上的数据并行，而 Serving 的 DP Attention 可以管理独立的请求与 KV Cache，不意味着每步执行训练式梯度同步。

#### 2.1 Gradient Accumulation：为什么不能直接把 Global Batch 塞进显存？

如果一个 DP replica 每次 Forward/Backward 处理 b 个样本，累积 G 个 microbatch 后执行一次 Optimizer Step，DP 副本数为 D，则全局样本批量通常为：

~~~text
Global Batch Size = b × G × D
~~~

例如 b=2、G=16、D=8，Global Batch Size=256。EP、TP、PP 内合作处理同一份或按组分发的数据，不能不加区分地把 GPU 总数乘进公式。对于可变长或 packed sequence，应同时报告每次更新的有效 Token 数，而非只看样本数。

梯度累积的实质是：对 G 个 microbatch 分别执行 Forward/Backward，将梯度按正确的 loss normalization 累积，再统一更新权重。它可以在显存受限时达到较大的有效 Batch，但没有取消每个 microbatch 的专家通信或计算。通过 no_sync 或框架的相应调度机制，可以在适用条件下推迟 DP 梯度同步，减少冗余同步；ZeRO、FSDP 等分片策略则需要遵守各自的通信及梯度生命周期约束。

Gradient Accumulation 与 PP 的 microbatch 也不是同一个抽象层：前者控制一次参数更新聚合多少梯度，后者通过流水线调度让各 stage 尽量持续工作。二者经常共同使用。以理想均匀 stage 的 GPipe 为例，M 个 microbatch、P 个 stage 时，流水效率可粗略写为 M/(M+P-1)；实际还受 1F1B、交错调度、激活重计算和 stage imbalance 影响。

#### 2.2 ZeRO、FSDP 与训练显存

以一组参数量为 N 的普通 BF16 训练副本为例，若使用 BF16 权重和梯度、FP32 master weights 以及 FP32 Adam 一阶、二阶状态，一个常见粗略估算是 2+2+4+4+4=16 字节/参数。实际依实现、精度、优化器、状态 offload 和梯度累积格式而变，且不包括激活等其他内存。

| 策略 | 主要分片对象 |
| --- | --- |
| ZeRO-1 | Optimizer State |
| ZeRO-2 | Optimizer State + Gradient |
| ZeRO-3 | Optimizer State + Gradient + Parameter |

ZeRO 通过分片降低 DP 副本上的冗余，但 Stage 3 等策略需要在计算前后进行参数聚合、释放和梯度分片，不能理解为无通信的显存优化。FSDP 也属于参数/梯度/状态分片路线，接口与实现并不完全等同于 ZeRO。

EP 切分的是专家权重；ZeRO/FSDP 切分的是同一逻辑参数集合的训练状态。MoE 中 Dense 参数与 Expert 参数可能使用不同的 DP 同步组。两个 Rank 持有不同专家时，不应把它们当作同一参数的副本直接 AllReduce 梯度。只有持有相同逻辑参数的 replica 才需要相应的梯度同步或分片。

#### 2.3 组合并行：为什么 DP × TP × PP × EP 不总等于 World Size？

在简单正交 mesh 中，可以用各维度大小的乘积描述总进程数；但 EP 经常与 Dense DP 域重叠，或被实现为 DP 域的子组。MoE 层和 Dense 层的 process group 构造也可能不同。不能机械地把所有参数相乘。

例如在 8 卡上，Dense 部分可以使用 8 个数据处理 Rank，而 MoE 部分建立 EP8 域：不同 Rank 处理不同输入，但在 MoE 层跨 Rank 交换 Token。同一组设备同时扮演不同并行角色。若再建立多个 EP replica，就需要区分 expert-data-parallel group 与 dense-data-parallel group。具体配置必须根据 Megatron、DeepSpeed、Nanotron 或推理框架的并行组定义验证。

### 3. MoE 训练：Forward 和 Backward 分别如何通信？

训练中的 EP 同样需要 Token Dispatch、Expert GEMM 与 Combine，但额外存在反向计算和梯度通信。

<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/moe-training-inference.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/moe-training-inference.svg" loading="lazy" decoding="async" alt="MoE 训练的前向和反向专家通信及梯度累积，与仅前向的推理对照"></a>
  <figcaption><span class="figure-number">图 1</span><span>训练与推理的 EP 执行链路（简化示意）。</span><a class="figure-expand" href="/assets/posts/moe-training-inference.svg" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>

对于典型 token-dispatch 架构，MoE 前向有两次逻辑通信：Dispatch 将输入激活送至专家，Combine 将专家输出送回源 Rank。反向中，Combine 的 backward 将输出梯度送到对应专家，专家执行 dX/dW，Dispatch 的 backward 将输入梯度回传并归并。因此一个 MoE 层一个 microbatch 可涉及四次对应的逻辑专家数据交换，不代表物理实现必须恰好启动四个 collective Kernel；融合、重计算、路由权重梯度、共享专家和 TP 等都会改变实际 trace。

梯度累积 G 次并不会让 EP All-to-All 只运行一次。每个 microbatch 都需要完成其前后向数据依赖；能够延迟或合并的是适用的 replica 梯度同步。Activation Checkpointing 可能重新执行部分 Forward，因此还可能带来额外通信和计算。

#### 3.1 训练的 Router Load Balance 与推理 EPLB 不同

训练中负载不均衡还关系到专家学习是否充分：少数专家可能过载，其他专家训练信号不足。常见处理包括 Auxiliary Load Balancing Loss、专家容量约束、token dropping 或 dropless 路由，以及 DeepSeek-V3 的 auxiliary-loss-free bias balancing 等。

以 Switch 风格的简化辅助损失为例，f_i 是实际路由比例、p_i 是平均路由概率，可以使用与 E×sum_i(f_i×p_i) 相关的损失促进均衡；具体归一化和 Top-K 定义依模型。DeepSeek-V3 则使用路由偏置调节专家选择，以降低传统强辅助损失对模型主任务的干扰，同时仍有其特定的训练平衡设计。参见 [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437)。

| 机制 | 是否改变逻辑专家选择 | 是否涉及训练 |
| --- | --- | --- |
| Auxiliary loss / router bias | 可能改变 | 通常在训练中 |
| Capacity / token dropping | 可能改变有效执行 | 依模型和训练策略 |
| Serving EPLB placement | 否 | 通常仅部署 |
| Serving replica dispatch | 否，使用相同权重的物理副本 | 通常仅部署 |
| Synthetic balanced router | 是 | 本文仅作性能诊断，不是上线优化 |

训练中的专家冗余若对应同一个可训练参数，还必须保证副本梯度与参数更新一致，不能直接照搬推理的专家复制机制。

#### 3.2 训练与推理为什么共享 DeepEP，却不使用同一套优化目标？

训练常关注有效训练 Token/s、MFU、step time、收敛质量和分布式扩展效率；推理更关注 TTFT、TPOT、Goodput、显存容量与稳定性。训练需要保存或重计算激活、计算梯度、更新参数；推理无需梯度和优化器状态，却需要长期管理 KV Cache、序列状态及请求生命周期。

训练的 forward / backward Token Batch 较大，通常偏向高吞吐通信；推理 Prefill 具有相似的大批量前向特征，而 Decode 往往更加延迟敏感。不能只因为同样叫 EP，就假设训练、Prefill、Decode 的最佳通信路径相同。

<div class="focus-kicker">02 / COMMUNICATION</div>
<h2 id="part-ii" class="focus-chapter">DeepEP：P/D 为什么采用不同通信路径</h2>
<p class="focus-chapter-deck">关键是工作负载差异：Prefill 通常更看重带宽与节点局部性，Decode 更看重单步通信延迟。KV 迁移与 MoE A2A 是不同的数据路径。</p>

### 4. DP Attention + EP：Serving 的实际执行链路

现代 MoE 推理框架可以在 Attention 阶段使用数据并行，在 MoE 阶段使用专家并行。Attention-DP Rank 管理自己的请求和 KV Cache；Router 决定 Token 的专家选择；EP 通信将激活重新分发至专家所在 Rank，最终回到原始请求所在 Rank。

~~~text
Scheduler / Request DPLB
 -> DP Attention
 -> Router / Top-K
 -> logical expert IDs + weights
 -> EPLB logical-to-physical mapping / replica selection
 -> Dispatch / All-to-All
 -> Expert Grouped GEMM + activation
 -> Combine / return + weighted reduction
 -> Next Transformer Layer
~~~

EP 域内参与者需要遵守通信契约，即使某个 Rank 当步没有本地有效请求，也不能随意跳过必要的 collective。DP Attention 可以独立处理不同请求，不代表 EP MoE 可以完全独立推进。

| 机制 | 均衡或优化对象 |
| --- | --- |
| DPLB | 请求、序列和 Attention/KV 负载 |
| EPLB | 专家物理布局和副本选择 |
| DeepEP | 专家激活与结果的数据通信 |
| DeepGEMM | 专家矩阵计算 |
| MegaMoE | 专家通信与计算的融合执行 |

请求数相同不等于 Attention 工作量相同；Attention 负载相同不等于 Router 输出的专家分布相同。DPLB 与 EPLB 分别作用于不同层次。[PR #35721](https://github.com/sgl-project/sglang/pull/35721) 涉及 DP 请求路由状态隔离；本文关注的 RFC #44697 则涉及专家执行负载。

<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/moe-serving-overview.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/moe-serving-overview.svg" loading="lazy" decoding="async" alt="Prefill 和 Decode 独立资源池中的 DP Attention、Router、EPLB、DeepEP 及专家计算，中间传输 KV"></a>
  <figcaption><span class="figure-number">图 2</span><span>P/D 分离后的 MoE Serving 全景；采用经典 DeepEP V1 模式。</span><a class="figure-expand" href="/assets/posts/moe-serving-overview.svg" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>


### 5. 通信基础：All-to-All、Scale-up、Scale-out

一次 MoE Dispatch 根据 Top-K 发送激活，并将接收数据组织成专家计算所需的布局。Combine 回传专家结果并按路由权重归并。

如果 N 个 Token、hidden size H、每元素 b 字节、Top-K 为 K，不考虑元数据、量化 scale、本地命中与去重，Dispatch 激活体积的粗略上限量级为 N×K×H×b。它不是实际网络字节数：同 Rank 或同节点的重复 Token 可以共享数据，FP8 可以减少传输字节，Combine 的数据类型与聚合方式也可能不同。

Scale-up 是 NVLink/NVSwitch 等高速互连域；Scale-out 是超出该域后的 InfiniBand、RoCE 等网络互连。传统单机通常对应较小的 NVLink 域，而 NVL72 等机架级系统扩大了高速域，不能用物理机箱数量直接定义通信边界。

| 底层概念 | 含义 |
| --- | --- |
| QP / WQE | RDMA 队列与工作请求描述 |
| Doorbell / CQ | 通知设备处理任务及记录完成 |
| GPUDirect RDMA | NIC 直接访问已注册的 GPU 内存 |
| IBGDA | GPU 发起 InfiniBand 通信的相关能力 |
| NVSHMEM | GPU 对称内存与通信原语运行时 |
| Symmetric memory | 各参与 Rank 建立对应可寻址的内存区域 |
| Signal / Notify | 协调数据到达、可见性与接收完成 |
| Buffer | 保存激活、结果、元数据和同步状态 |

设备侧发起并不意味着通信不占 GPU 资源。搬运、轮询和协同仍可能消耗 SM、寄存器、HBM 带宽和功耗。通信库要解决的是如何减少这些成本并维持正确的内存顺序，而非仅追求网络峰值带宽。

### 6. DeepEP V1 Normal：面向大 Token Batch 的高吞吐路径
{: .focus-section }

[DeepEP](https://github.com/deepseek-ai/DeepEP) 是 DeepSeek 开源的高性能通信库。经典 V1 提供针对不同场景设计的 Normal 与 Low-Latency 路径。

假设源节点上的一个 Token 路由到同一远端节点的三个不同 GPU。若直接向三个目标发送，可能在慢链路上重复传输三份激活。Normal 跨机路径可在目标节点粒度去重：先通过 RDMA 向远端节点的对应 Rank 发送，再利用节点内 NVLink 转发到目标 GPU；Combine 反向传输和归并。

<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/deepep-normal-low-latency.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/deepep-normal-low-latency.svg" loading="lazy" decoding="async" alt="Normal 采用跨节点去重及 NVLink 转发，Low-Latency 直接向目标 Rank 发送"></a>
  <figcaption><span class="figure-number">图 3</span><span>经典 V1 的跨节点通信路径。</span><a class="figure-expand" href="/assets/posts/deepep-normal-low-latency.svg" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>


#### 6.1 Layout、Notify 与流水线

经典 get_dispatch_layout 等接口根据 Top-K 获得每 Rank、每 RDMA Rank/节点及每专家的 Token 数。通信元数据帮助建立接收偏移与空间，Notify 协调相关状态。实际 RDMA Sender、Forwarder、Receiver 等角色可采用 Warp 分工及流水处理。

Normal 常与 Contiguous Grouped GEMM 配合：将有效 Token 按专家组织，利用 offset、对齐和 padding 信息执行 GEMM。通信布局如果与计算布局不匹配，可能产生额外数据重排和访存。

### 7. DeepEP V1 Low-Latency：面向 Decode 的低延迟路径
{: .focus-section }

普通 Decode 中每个活跃请求每步推进一个 Token，通信启动和同步成本会在每层、每个生成 Step 重复出现。经典 Low-Latency 以直接 RDMA 为重要设计，减少中间转发；可能增加跨机数据副本，但降低通信关键路径上的协议与转发开销。

预分配固定容量 Buffer、设备侧信号以及 Masked Grouped GEMM 有利于 CUDA Graph。有效 Token 数动态变化，底层缓冲区容量和地址应满足 replay 契约。Masked layout 不代表所有 padding 都必须执行完整计算；取决于 backend 的 tile 调度和有效区域处理。

简化的 α-β 通信模型：

~~~text
T_comm ≈ n × alpha + V / B_eff
~~~

Prefill 的 V 往往较大，更关注慢链路冗余与有效带宽；Decode 的单步消息通常较小，更关注启动、同步和尾延迟。真实系统还涉及拥塞、多链路并行及通算重叠。

| 维度 | V1 Normal | V1 Low-Latency |
| --- | --- | --- |
| 典型负载 | Prefill / 训练大批量 | Decode |
| 优先目标 | Bandwidth | Latency |
| 跨机路径 | RDMA 去重 + NVLink 转发 | 直接通信为主 |
| 常见计算布局 | Contiguous | Masked |
| Buffer | 围绕实际负载组织 | 固定容量 |
| 服务指标 | Input TPS、TTFT | Output TPS、TPOT |

这不是强制对应关系。大 Decode Batch、小 Prefill Chunk 或不同拓扑可能改变性能交叉点。

### 8. P/D 分离：计算、并行策略与通信模式的解耦

[SGLang 96 卡 H100 大规模 EP 部署文章](https://www.lmsys.org/blog/2025-05-05-large-scale-ep/)给出了独立 Prefill 与 Decode 池的参考架构，示意图采用 3 个 Prefill 节点及 9 个 Decode 节点。资源配比不是固定规则，需依业务的输入/输出长度、缓存命中、阶段吞吐与延迟目标计算。

独立资源池可以使用不同 GPU 数、TP/DP/EP 组合及 MoE 后端。P 内部的 Hidden States A2A、D 内部的 Hidden States A2A，以及 P→D 的 KV Cache Transfer，是三条不同路径。KV 迁移的是请求状态，而 EP 迁移的是当前层的激活/结果。

更大的 Decode EP 可以降低每卡专家权重驻留，并在特定 batch/激活分布下减少单步需要访问的专家权重，但也可能增加通信与尾延迟；不能把更大 EP 的收益简化成必然提高 TPS。

<div class="focus-kicker">03 / LOAD BALANCING & EXECUTION</div>
<h2 id="part-iii" class="focus-chapter">EPLB：如何消除慢 Rank</h2>
<p class="focus-chapter-deck">Placement、Replication、Replica Dispatch 是三个独立机制；MegaMoE 优化的是执行路径，而非专家逻辑路由。</p>

### 9. EPLB：通信效率高，不代表专家负载均衡
{: .focus-section }

假设 8 个专家的 Token assignment 分别为 800、600、400、300、200、200、100、100。在 4 卡顺序布局下，Rank 负载为 1400、700、400、200；平均 675，最重 Rank 约为平均值的 2.07 倍。

MoE Layer 可能受慢 Rank 制约。单看平均算力或者平均网络带宽会掩盖热点。EPLB（Expert Parallelism Load Balancer）的关键是分离 Logical Expert 与 Physical Expert。

- Logical Expert：模型 Router 选择的专家语义 ID。
- Physical Expert：实际驻留在某个 GPU 的权重实例。
- Replica：相同逻辑专家的物理权重副本。

EPLB 可保持逻辑专家选择与权重不变，仅调整物理映射。理论上保持模型函数语义，但不同 kernel、归并顺序等可能引入浮点差异，不能保证逐位相同。

#### 9.1 Placement：r0 也能均衡

将热专家与冷专家搭配，Rank 负载可以变成 900、700、600、500，最大值从 1400 降至 900，不增加额外专家权重。这就是 r0（零冗余专家）仍能做 EPLB 的原因。

#### 9.2 Replication：拆分无法仅靠重排消除的热点

如果一个专家的负载 800 已经超过平均 Rank 负载 675，即使其他专家全部移走，也无法完全均衡。可以复制该专家到另一个 GPU，并对相同权重的副本分流。理想均匀情况下，两个副本各承担 400。

<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/eplb-placement-replication.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/eplb-placement-replication.svg" loading="lazy" decoding="async" alt="八个专家重排后的 Rank 负载，以及热点逻辑专家的物理副本"></a>
  <figcaption><span class="figure-number">图 4</span><span>专家重排和复制是不同的优化手段；负载为示意数据。</span><a class="figure-expand" href="/assets/posts/eplb-placement-replication.svg" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>


冗余不是免费的。若每层全域增加 R 个物理专家、均匀分布在 P 个 EP Rank，L 层、每个专家权重及量化元数据占 S_e 字节：

~~~text
额外每 Rank 权重驻留 ≈ (R / P) × L × S_e
~~~

忽略临时 Buffer 和其他开销。如果 HBM 预算固定，冗余专家可能压缩 KV Cache 容量与最大并发。实际配置还须满足物理槽位的整除、布局、后端兼容性等约束。

### 10. DeepSeek EPLB 算法：复制 + 装箱

[DeepSeek EPLB](https://github.com/deepseek-ai/EPLB) 参考实现使用启发式负载均衡。设逻辑专家历史负载 w_i，副本数 r_i，理想单位副本负载 w_i/r_i。一个直观贪心算法如下：

~~~python
replicas = [1] * num_experts
for _ in range(num_redundant_experts):
    i = max(range(num_experts),
            key=lambda i: load[i] / replicas[i])
    replicas[i] += 1
~~~

之后将物理专家分配到设备，在等量槽位、拓扑等约束下最小化预测的最重 Rank 负载：

~~~text
minimize max_g sum_{p assigned to g} estimated_load[p]
~~~

实际算法不是全局精确最优求解；副本均匀分流也是估计假设。关键元数据包括 physical-to-logical、logical-to-physical 和 replica count，分别描述物理槽位对应的逻辑专家、逻辑专家对应的副本集合与数量。

#### 10.1 Hierarchical 与 Global

Hierarchical EPLB 先将 expert groups 放置到节点，再在节点内复制热点专家并装箱到 GPU。适合能够利用 Group-Limited Routing 的拓扑：同一组专家保持节点局部性，可以配合 Normal 路径减少跨节点激活传输。

Global EPLB 在更大的 EP 域内复制并放置专家，不优先保持 expert group 的节点局部性，搜索空间更大，但可能牺牲通信局部性。在大 EP Decode 中经常关注这种全局均衡思路。

参考实现根据 expert group、node 数量及相关整除条件选择策略，并不是根据 P/D 标签机械决定。Normal/Low-Latency 是通信模式；Hierarchical/Global 是布局算法；P/D 是 Serving 阶段。三者相互影响但不等同。

### 11. SGLang 工程实现：三个独立的控制轴
{: .focus-section }

| 控制轴 | 配置 | 控制内容 |
| --- | --- | --- |
| Placement | Frozen / Online | 是否在服务过程中更新专家权重位置 |
| Replica dispatch | Static / Dynamic | 在已存在的物理副本中如何选择 |
| Redundancy | r0 / r8 / r32 | 额外物理专家槽位 |

Frozen 布局可以配 Dynamic Dispatch，Online EPLB 也可以配 Static Dispatch。Static Dispatch 不是专家布局永久不变；Dynamic Dispatch 也不是周期性迁移专家权重。

Frozen 模式先用代表性负载收集每层专家分布，计算布局，启动时加载，服务期间保持固定。Online 模式持续记录统计，在指定时机计算新布局，搬运专家权重并更新映射，随后继续执行。必须协调各 Rank、Stream、映射版本与权重一致性。

常见 SGLang 参数如下，具体版本和 backend 支持以源码为准：

| 参数 | 作用 |
| --- | --- |
| --ep-size | EP 域规模 |
| --enable-eplb | 在线 EPLB |
| --ep-num-redundant-experts | 额外物理专家 |
| --init-expert-location | 初始布局或相关文件 |
| --ep-dispatch-algorithm | 物理专家选择策略 |
| --eplb-algorithm | 布局算法 |
| --eplb-rebalance-num-iterations | 重平衡周期 |
| --expert-distribution-recorder-mode | 统计模式 |
| --expert-distribution-recorder-buffer-size | 统计缓冲窗口 |

源码入口：[SGLang EPLB 模块](https://github.com/sgl-project/sglang/tree/main/python/sglang/srt/eplb)、[Expert Distribution Recorder](https://github.com/sgl-project/sglang/blob/main/python/sglang/srt/eplb/expert_distribution.py)。[PR #48404](https://github.com/sgl-project/sglang/pull/48404) 是实际工程例子：不兼容的 recorder 模式在 rebalance 时可能触发异常，因此在启动阶段验证参数兼容性。正确性优先于性能优化。

### 12. 小 EP、大 EP 与负载粒度

假设每 Rank 放 m 个专家，专家负载相互独立、均值和方差相近，则近似有：

~~~text
CV_rank ≈ CV_expert / sqrt(m)
m = num_experts / EP_size
~~~

这解释了为什么 EP4 下的 96 个专家可能具有较强的负载平滑机会，而大 EP 下少数热点更容易主导 Rank。真实路由具有专家相关性，固定总 Token 数也会引入约束；不能将该式当作普适定律。

大 EP 的 EPLB 潜在价值可能更高，尤其是热点 Rank 直接影响跨节点同步与 Decode TPOT 时。但大 EP 的网络代价和冗余占比也可能更高。例如同样每 GPU 增加一个专家，EP4 的 96→97 只增加约 1.04% routed expert 权重，而 EP128 的 3→4 增加约 33.3%；这不是整个模型显存的增幅。

Decode 还有一个重要反例：在权重访存主导的场景，路由集中可能减少活跃专家数量，降低每步权重加载量。更均匀的专家路由未必更快，甚至可能增加 HBM 访问。训练模型质量意义上的均衡、推理计算均衡与系统成本均衡不是同一个目标。

### 13. DeepGEMM、MegaMoE、TBO 与 SBO

独立执行路径通常为：

~~~text
DeepEP Dispatch -> Expert GEMM 1 -> SwiGLU
                -> Expert GEMM 2 -> DeepEP Combine
~~~

[DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) 提供高效矩阵计算及相关 grouped GEMM。MegaMoE 则将 Dispatch、Linear 1、SwiGLU、Linear 2 与 Combine 组织进一个 mega-kernel，在受支持的高速互连域内细粒度地重叠数据移动和 Tensor Core 计算。

<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/moe-megamoe-fusion.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/moe-megamoe-fusion.svg" loading="lazy" decoding="async" alt="独立 DeepEP 与 Grouped GEMM 路径和 MegaMoE 内部通信计算流水对照"></a>
  <figcaption><span class="figure-number">图 5</span><span>通算分离与融合的区别；时间线是示意而非实际 Nsight trace。</span><a class="figure-expand" href="/assets/posts/moe-megamoe-fusion.svg" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>


DeepEP 是通信库，MegaMoE 是融合执行 Kernel，并不处于完全相同的抽象层。MegaMoE 也不是只能小 EP：它的适用范围取决于实现支持的通信域、硬件和 Kernel 约束。NVLink 域扩大后，支持的 EP 规模可能变化；不能仅根据 NVL72 的物理互连规模就断定某个具体软件版本支持 EP72。

TBO（Two-Batch Overlap）在多个 microbatch 间交错通信和计算；SBO（Single-Batch Overlap）利用单 batch 内异步依赖和流水；融合 Kernel 则可以进一步将重叠推进到更细的 tile 或 Warp 粒度。具体实现不一定采用同样的 Stream 与分块方式。通信和计算还会争夺 SM、HBM、寄存器和功耗，因此重叠不保证加速。

Nsight 中独立 NCCL Kernel 占比下降，不代表通信消失。融合 Kernel 内部可能存在网络等待、同步和访存停顿，单个 Kernel 的 elapsed time 也不能等同于纯 GEMM 时间。

<div class="focus-kicker">04 / MEASUREMENT & EVIDENCE</div>
<h2 id="part-iv" class="focus-chapter">V4.1 实测：负载均衡不等于吞吐提升</h2>
<p class="focus-chapter-deck">本篇核心实验：保留两次独立测试及其口径，沿 logical routing、physical load、padded work、kernel time 到 Serving 逐层验证。</p>

<div class="focus-evidence" aria-label="核心实验结果">
  <div><span>Rank-count CV</span><strong>−68.5%</strong><small>0.149 → 0.047</small></div>
  <div><span>MegaMoE 平均耗时</span><strong>−4.42%</strong><small>7512 → 7180 μs</small></div>
  <div><span>Input throughput</span><strong>+0.95%</strong><small>369,749 → 373,261 tok/s</small></div>
</div>

*V4.1-Flash · Frozen static r0 · [SGLang RFC #44697](https://github.com/sgl-project/sglang/issues/44697) · 11 月 5 日独立观测；不是严格的因果分解。*


### 14. V4.1-Flash 实验：两次独立的公开证据
{: .focus-section }

以下数据取自我在 [RFC #44697](https://github.com/sgl-project/sglang/issues/44697) 发布的 2026-11-04、2026-11-05 两次研究记录。它们不是一个合并实验，也不是当前 main 的验证。

#### 14.1 11 月 4 日：九组真实 Token 物理布局对照

v0.5.23 deployment build，同一台八卡主机上的 4 GPUs，TP4 / EP4 / attention-DP4，MegaMoE，CUDA 13.0，真实 ShareGPT 长对话约 64K，C32，output length 1，每组 512 请求；这是 Prefill-dominated ordinary serving，并非真实的双节点 PD 分离。吞吐为 aggregate input tokens/s。

| Layout | Dispatch | 冗余槽位 | Input tok/s | vs baseline |
| --- | --- | ---: | ---: | ---: |
| Default | Default | 0 | 365,166 | ref |
| Frozen | static | 0 | 367,597 | +0.67% |
| Frozen | static | 8 | 368,512 | +0.92% |
| Frozen | dynamic | 0 | 367,468 | +0.63% |
| Frozen | dynamic | 8 | 367,781 | +0.72% |
| Online RI=50 | static | 0 | 348,666 | -4.52% |
| Online RI=50 | static | 8 | 347,992 | -4.70% |
| Online RI=50 | dynamic | 0 | 351,142 | -3.84% |
| Online RI=50 | dynamic | 8 | 350,433 | -4.03% |

在线真实 Token 各组报告了 20 次重排。Frozen 的名义提升在 0.6–0.9%，Online 则低 3.8–4.7%。每组单次 timing，没有配对重复试验的置信区间，不能证明 static/dynamic 的微小差异显著。

较早 random-token campaign 中，64K/C32 基线为 346,800，Frozen static r0/r8 均为 370,600（+6.86%），Online RI=50 static r0/r8 为 351,800/354,600（+1.44%/+2.25%）。随机和真实 Token 的内容来源、客户端准备与统计口径不同，不能把两者相除作为纯内容因素的因果消融。随机流量适合压力探索，不能直接代表生产分布。

#### 14.2 Count-balanced 不等于 Cost-balanced

同一次真实 Token 研究还有单独的 instrumented campaign：96 请求，选取 48 个 steady-state passes，BLOCK_M=192 的 padded-work proxy。吞吐来自独立 timing campaign。

| 配置 | Logical CV mean | Rank CV mean | Padded M-block max/mean proxy | Timing input tok/s |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 1.805 | 0.148 | 1.207 | 365,166 |
| Frozen static r0 | 1.748 | 0.050 | 1.062 | 367,597 |
| Frozen static r8 | 1.806 | 0.153 | 1.218 | 368,512 |

如果 backend 独立按 B 个 Token 对每个专家 M 维度取整，可以定义：

~~~text
P[layer,rank] = sum_{e on rank} ceil(N[layer,e]/B) × B
padding_ratio = P / max(raw_rank_token_count, 1)
~~~

这只是 padded-work proxy，真实 backend 可能采用不同 packing、masking 或 tile 调度。应优先读取实际块计数。r0 显著改善 Rank CV 和 block proxy，但对应吞吐只增加 0.67%。r8 在该采样中的统计量反而未明显改善，需要实际 replica hit counts 才能解释其机制。

在线 recorder 与 EPLB 的统计 dump 模式在该部署中不兼容，未得到有效 online per-pass CV，不能用 frozen 的 CV 或估算填补缺失值。

#### 14.3 11 月 5 日：模拟均衡与真实物理布局
{: .focus-section }

另一组 v0.5.22-derived deployment recipe 相关研究，4 GPU、TP4 / EP4 / attention-DP4、ShareGPT 约 64K、C32、output length 1。参考 recipe 使用 MegaMoE、CUDA 13.0、global chunk 131072（每 attention-DP rank 32768）、radix cache disabled。真实 follow-up 的 GPU SKU、精确 source SHA、容器 digest 与逐参数对应关系未完整记录，不能把它和 11 月 4 日数据作为跨版本消融；参考 recipe 的 fake-PD 不测量真实跨节点 KV transfer。

| Arm | Input tok/s | vs base | Median TTFT (s) | Rank CV mean/max | MegaMoE mean (μs) |
| --- | ---: | ---: | ---: | --- | ---: |
| Production baseline | 369,749 | ref | 5.63 | 0.149 / 0.305 | 7,512 |
| Frozen static r0 | 373,261 | +0.95% | 5.57 | 0.047 / 0.118 | 7,180 |
| Frozen dynamic r32 | 373,524 | +1.02% | 5.57 | 0.033 / 0.059 | 7,171 |
| Frozen static r8 | 374,196 | +1.20% | 5.56 | 0.153 / 0.378 | 未报告 |
| Online static r0 | 355,815 | -3.77% | 5.86 | 未验证 | 7,504 |
| Synthetic balanced | 373,467 | +1.01% | 5.567 | 不合并统计 | 未报告 |

<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/eplb-v41-throughput.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/eplb-v41-throughput.svg" loading="lazy" decoding="async" alt="V4.1-Flash 六种配置输入吞吐及相对基线变化"></a>
  <figcaption><span class="figure-number">图 6</span><span>11 月 5 日 follow-up；模拟均衡仅作诊断，单点吞吐并非显著性检验。</span><a class="figure-expand" href="/assets/posts/eplb-v41-throughput.svg" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>


<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/eplb-v41-metric-chain.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/eplb-v41-metric-chain.svg" loading="lazy" decoding="async" alt="Rank CV、MegaMoE 组件耗时和端到端吞吐三种指标的变化"></a>
  <figcaption><span class="figure-number">图 7</span><span>从 count balance 到 component time 再到 serving throughput。</span><a class="figure-expand" href="/assets/posts/eplb-v41-metric-chain.svg" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>


值得注意的不是 r8 的单点排名，而是三层指标的变化幅度：Frozen static r0 的 Rank CV 下降约 68.5%，报告的 MegaMoE 平均耗时下降 4.42%，端到端吞吐却只增加 0.95%。它们来自不同观测，不可直接套 Amdahl 定律反推 MoE 时间占比。

r32 同时改变 dispatch 与 redundancy，不能单独识别 32 个副本或 Dynamic Dispatch 的贡献。Synthetic balanced 路由改变逻辑专家选择，输出不具有模型质量意义，只能作为对特定路由分布的性能敏感性诊断，不是严格上界。其 +1.01% 的观测不能证明没有其他优化空间。

独立 GPU timeline 报告的四卡 no-traced-activity fraction 约 0.32–0.37%，采样窗口未观察到大于 100 μs 的可见空闲间隔；这不等于 99.6% Tensor Core 利用率，也不排除 Kernel 内等待。另一个 main MegaMoE kernel elapsed duration 图（BLOCK_M=240）中，random_base 约 8.1–8.7 ms，real_base 约 6.9–7.5 ms，real_uniform 约 5.9–7.0 ms。它们包含内部等待，不能当作纯 GEMM 耗时，也不能与前述 BLOCK_M=192 proxy 混为一组。

### 15. 在线 EPLB 什么时候值得做？
{: .focus-section }

设新的布局每 Step 节省 ΔT，下一次重排前可使用 N 步，每步记录开销为 t_rec，布局规划、权重搬运和同步成本分别为 t_plan、t_move、t_sync：

~~~text
N × (ΔT - t_rec) > t_plan + t_move + t_sync
~~~

如果每步净收益为正，简化的回收周期为：

~~~text
N_break_even = (t_plan+t_move+t_sync)/(ΔT-t_rec)
~~~

真实 Runtime 可能部分重叠这些成本，因此要测量 exposed critical-path overhead，不能直接把所有 Kernel duration 相加。若热度波动很快，新布局在回收前就失效，频繁迁移可能负优化。11 月 4 日在线测试观察到 rebalance 相关 SendRecv 工作，维护与通信成本是合理的候选解释，但没有匹配的 RI sweep 和关键路径拆分，不能将全部下降归因于它。

可以采用多时间尺度控制：每 Step 做副本选择，每个统计窗口估计热度，较慢周期更新物理布局，更长期才改变 EP Size、P/D Ratio 或 GPU 资源配置。以 Goodput、尾延迟和容量为目标，比单纯按固定间隔追求 CV 最小更合理。

### 16. 性能分析：从专家热度到 Serving Goodput

完整的测量链应该是：

~~~text
Logical router distribution
 -> Physical placement / replica dispatch
 -> Per-rank token count + active expert count
 -> Backend tile/padded work + weight traffic
 -> Rank-local MoE duration / straggler
 -> Dispatch/Combine communication + overlap
 -> Forward critical path
 -> TTFT / TPOT / throughput / Goodput / capacity
~~~

| 层次 | 关键指标 |
| --- | --- |
| Logical | expert count、CV、active expert number |
| Physical | replica hit count、每 Rank token count、max/mean |
| Backend | tile/block work、padding ratio、活跃权重访问 |
| 通信 | A2A bytes/messages、rank send/recv、dispatch/combine duration |
| GPU | rank-local elapsed time、SM/Tensor Core、HBM、频率、功耗 |
| Runtime | scheduler supply、rearrangements、迁移及同步 |
| Serving | input/output TPS、TTFT、TPOT P99、E2E、Goodput、KV 容量 |

CV 下降但 tile work 不变：raw counts 可能不是成本模型。Tile work 下降但 A2A 增长：需要通信感知布局。组件耗时降低但 E2E 不变：检查 attention、scheduler、供给和其他关键路径。SM 利用率高也不必然是最优，功耗墙可能使时钟降低。

建议用固定 frozen input_ids、相同请求供给策略与 cache policy、相同并行拓扑和引擎版本，分开 timing pass 与 profiling pass，进行重复配对 A/B。在线 layout 必须保存每个统计窗口对应的 mapping，而不是用最终 map 回溯历史；带副本时逻辑计数也不能代替物理执行计数。

### 17. Speculative Decoding、CUDA Graph 与通信容量契约

普通自回归每请求每步通常推进一个 Token；投机解码的 Target Verify 可能同时处理多个位置。若某种固定长度验证模式每请求验证 K+1 个位置，B 个请求对应 B×(K+1) 个位置。B=128、K=5 时为 768；这只是简化的总验证位置数，实际每 Rank dispatch 数要根据 DP 划分、算法、padding 和 graph bucket 判断。

DeepEP V1 Low-Latency 中类似 num_max_dispatch_tokens_per_rank 的容量参数约束的是实际单 Rank 输入，而不是全局请求并发。Graph capture/replay、对称内存、expert receive capacity、Buffer 生命周期和异步 Stream 的契约必须同时满足。

这种 Runtime 耦合也解释了为什么非均匀 speculative verify 可能暴露底层 Kernel 或通信正确性问题，但不能仅因为某个问题在投机路径中出现就归因于投机算法本身。参见 [DSpark 与 Runtime Correctness](/blog/2026/11/24/dspark-sps-runtime-correctness/)。

<div class="focus-kicker">PROFILING / SYSTEM TO KERNEL</div>
<h2 id="profiling" class="focus-chapter">从 Nsys 到 NCU：怎样把性能问题定位到算子</h2>
<p class="focus-chapter-deck">以真实负载确定优化目标，用独立测试控制变量，再回到服务验证收益。</p>

### 先用 Benchmark 明确问题

先固定模型、输入输出长度、并发和并行配置，记录吞吐、TTFT、TPOT 与尾延迟。Prefill 和 Decode 的计算规模与访存行为不同，需要分别选择有代表性的负载。工具采集也会增加开销，性能结论应回到不带 profiler 的重复测试确认。

### Nsys：观察完整执行过程

Nsight Systems 把 CPU、CUDA API、GPU Stream、Kernel 和通信放在时间线上，适合回答时间花在哪里，以及不同任务有没有重叠。

| 观察对象 | 关注什么 | 可以提出什么假设 |
| --- | --- | --- |
| CPU 与 CUDA API | 调度、Launch 和同步调用 | GPU 空隙是否与提交延迟或同步等待有关 |
| GPU Stream | Kernel 时长、空隙、不同 Stream 重叠 | Decode 小算子是否存在明显 Launch Gap |
| Kernel 统计 | 调用次数、单次和累计耗时 | 哪些频繁出现的算子值得优化 |
| NCCL 与多 Rank | 通信时间、跨卡到达时间、计算通信重叠 | 通信是否处于关键路径，是否有慢 Rank |
| 内存拷贝与 NVTX | 数据传输和模型阶段标记 | KV 传输是否被覆盖，热点属于哪一层 |
| GPU Metrics | 支持时采样 SM、Tensor、DRAM 等活动 | 某时间段的硬件活动如何变化 |

Kernel 时间相加可能包含跨 Stream 重叠，不能直接等同于端到端耗时。NCCL Kernel 较长也可能包含等待其他 Rank。GPU Util 或 SM Active 较高，只能说明设备或 SM 存在活动，仍需要结合 Tensor 和带宽判断有效工作。

### 用 Microbenchmark 隔离变量

从 Nsys 的调用频率、累计耗时、配置和时间线筛选代表性热点，再结合模型调用代码、配置打印或必要的运行时记录确定输入 Shape、Dtype、布局和路由分布。普通 Nsys trace 通常不能还原完整输入张量或专家路由。

独立测试可以复用 DeepGEMM 的多卡测试，也可以按实际调用构造。它在真实 GPU 上执行目标 Kernel，让输入和配置更可控，便于正确性验证、重复测量和参数扫描。独立环境的缓存、竞争和路由可能与线上不同，因此组件收益需要回到完整服务复验。

### NCU：分析 Kernel 内部

Nsight Compute 分析选定 Kernel 的硬件执行情况。先从总体吞吐建立假设，再选择相关指标深入。

| 模块 | 主要看什么 | 如何使用 |
| --- | --- | --- |
| Speed of Light / Roofline | SM、存储吞吐和算术强度 | 初步判断偏计算、偏访存，或两者利用率都不高 |
| Launch Statistics | Grid、Block、寄存器、Shared Memory、Waves | 检查并行规模以及资源约束 |
| Occupancy | 理论和实际驻留 Warp 的比例 | 结合资源限制判断隐藏延迟的能力 |
| Scheduler / Warp Stall | 可发射 Warp、发射活动、依赖和同步等待 | 调度器缺少可执行工作时，进一步定位等待原因 |
| Memory Workload | DRAM、L2、缓存命中、访问合并及共享内存冲突 | 分析搬运量、数据复用和访问效率 |
| 指令与寄存器 | Tensor 管线、指令分布和可能的 Spill | 判断计算管线使用及寄存器压力 |

Roofline 中的算术强度是计算量与对应数据搬运量之比。GEMM 增大计算规模后可能提高权重复用，Pack 和逐元素算子则常需要关注访存。首页的 Memory Throughput 不直接等于 HBM 带宽，具体还要看 DRAM 与 L2 指标。工具结果提供分析线索，仍需通过对照测试验证原因。

Occupancy 描述的是驻留 Warp 数量。以 H100 为例，一个 SM 最多驻留 64 个 Warp。如果资源只允许一个 512 线程 Block 驻留，即 16 个 Warp，理论 Occupancy 为 25%。更多驻留 Warp 可以帮助隐藏延迟，但大 Tile、数据复用和流水线也会消耗寄存器与共享内存，因此要结合实际耗时、调度器和吞吐共同判断。

### 回到 EPLB 与实际收益

V4.1-Flash 的真实 64K、C32 对照中，模拟均衡路由约 +1.01%，离线 frozen r0 约 +0.95%，离线布局配合 dynamic dispatch 和 r32 约 +1.02%，在线 EPLB 约 -3.77%。这些结果属于当时的负载与配置，模拟均衡是参考对照。分析时需要分别评估专家分布、布局收益以及在线重排开销，不能只根据负载更均衡判断服务一定更快。

独立算子验证也可以和服务测量互相印证。Kimi 的 DCP Pack 测试先比较正确性与不同形状，再在服务稳态窗口用 Nsys 观察，单层 Pack 由约 15.0 μs 降至 6.9 μs。这个数字描述的是 Pack 的改善，端到端延迟和吞吐需要单独测量。

实际分析可以借助 AI 整理 trace、编写统计脚本和提出假设。实验口径、输入代表性、指标含义与结果复核仍需由分析者确认。

<div class="focus-kicker">05 / SYSTEM DESIGN</div>
<h2 id="part-v" class="focus-chapter">部署选型：从组件优化到系统收益</h2>
<p class="focus-chapter-deck">结合实际通信域、显存预算、P/D 工作负载及 SLO，选择 EP、通信后端与重平衡策略。</p>

### 18. DeepEP V2 与更大通信域

本文前面的 Normal/Low-Latency 专用路径描述针对经典 V1，不应该直接视为 V2 当前 API。

[DeepEP 上游 README](https://github.com/deepseek-ai/DeepEP) 记录了 V2 对 EP 的重构，支持更大的 scale-up / scale-out 域，采用轻量 NCCL Gin 后端。后续又将 ElasticBuffer 拆分为 EPBuffer、EngramBuffer、PPBuffer 和 BucketBuffer，共享 BufferBase 生命周期。新接口、底层通信运行时与旧 NVSHMEM Buffer API 应分别理解。

| 维度 | V1 | V2 演进 |
| --- | --- | --- |
| 通信底座 | NVSHMEM / IBGDA 等 | NCCL Gin 等 |
| EP 接口 | Normal / LL 专用接口 | 重构后的 EP 接口 |
| Buffer | 旧 Buffer | ElasticBuffer → EPBuffer 等 |
| 方向 | 分场景通信优化 | 更大通信域、轻量设备通信及资源效率 |

接口统一不意味着 P/D 工作负载变得相同。实际选择仍需基于 Token 数量、硬件、路由局部性、Graph 约束和服务目标。训练框架也在采用新后端，例如 [DeepSpeed AutoEP](https://github.com/deepspeedai/DeepSpeed/blob/master/docs/code-docs/source/autoep.rst) 文档描述了 DeepEP V2 的相关支持和版本要求，不能假设所有 DeepSpeed 或 Nanotron 版本均已集成。

### 19. 生产选型：什么时候使用大 EP、EPLB 或 MegaMoE？

| 场景 | 优先分析项 |
| --- | --- |
| 单机小 EP Prefill | Grouped GEMM/MegaMoE、chunk size、真实 workload 的 frozen placement 收益 |
| 跨节点大 EP Prefill | 通信带宽、层级转发、group locality、拓扑感知 EPLB |
| 跨节点大 EP Decode | TPOT、slowest rank、低延迟通信、CUDA Graph、热点副本与权重访存 |
| Rack-scale NVLink | 实际软件支持的通信域、融合 Kernel、对称内存、GPU 间资源竞争 |
| MoE training | 前后向 A2A、expert/dense DP group、梯度同步、microbatch 与 pipeline bubble |

[DeepInfer 的公开部署问答](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)也展示了生产环境中 Wide-EP、EPLB、P/D 调度等共同优化的思路。对于 Prefill 和 Decode 应独立配置重排窗口、冗余预算与通信后端，并在实际硬件及 workload 下验证。不能把本文小 EP 的约 1% 收益外推到大 EP。

从服务经济性看，冗余专家的价值需要以满足 SLO 的实际 Goodput 衡量。如果通过额外 HBM 获得较低 TPOT，却降低了可容纳的活跃请求数，就需要在并发、吞吐和成本中重新寻找最优工作点。P/D 资源比也应以阶段请求服务率推算，而不是直接相除两种 TPS。参见 [从推理压测到 TCO（二）](/blog/2026/12/02/deepseek-serving-tco/)。

### 20. 总结：从训练并行到 Runtime-State-Aware Serving

训练的核心是把参数、数据、激活、梯度与优化器状态正确地分配给并行组。推理继承了模型执行所需的专家通信，但取消了 backward 与 optimizer step，转而管理请求、KV Cache、并发与时延预算。两者共享底层矩阵和通信能力，却具有不同的时间尺度与目标函数。

MoE Serving 的完整优化链不是“开 DeepEP、开 EPLB、开 MegaMoE”这么简单。我们需要知道逻辑专家热度如何经物理映射变成 Rank 工作量，再如何经 backend 的 tile、通信和同步转化为关键路径耗时。

对于后续 Runtime-State-Aware Scheduling，我更关注 KV Residency、Recurrent State Occupancy、Expert Load、Communication Pressure、Speculation State 和 Hardware Utilization 如何共同预测运行成本。EPLB 是其中一个可调整的慢时间尺度控制机制，而非所有负载不均衡问题的万能解。

最终的判断标准是：**优化是否在正确性与模型语义约束下，降低了真实工作负载的关键路径成本，并转化为更高的有效吞吐、更低的尾延迟或更好的资源经济性。**

## References / 延伸阅读

- [Hugging Face / Nanotron — The Ultra-Scale Playbook: Training LLMs on GPU Clusters](https://huggingface.co/spaces/nanotron/ultrascale-playbook?section=gradient_accumulation)
- [Hugging Face — Mixture of Experts Explained](https://huggingface.co/blog/moe)
- [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437)
- [DeepEP](https://github.com/deepseek-ai/DeepEP) · [EPLB](https://github.com/deepseek-ai/EPLB) · [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)
- [SGLang — Deploying DeepSeek with PD Disaggregation and Large-Scale Expert Parallelism on 96 H100 GPUs](https://www.lmsys.org/blog/2025-05-05-large-scale-ep/)
- [SGLang RFC #44697 — Routing imbalance profiling](https://github.com/sgl-project/sglang/issues/44697)
- [SGLang PR #48404 — EPLB recorder compatibility](https://github.com/sgl-project/sglang/pull/48404)
- [MLSys 2026 — Demystifying the Mixture of Experts Serving Tax](https://mlsys.org/virtual/2026/oral/3764)
- [DeepInfer — Inference Deployment Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)
- [DeepSpeed AutoEP](https://github.com/deepspeedai/DeepSpeed/blob/master/docs/code-docs/source/autoep.rst)

实验边界：本文仅使用 RFC 的已公开数值。两次 V4.1 实验的部署版本、统计窗口与测量口径分别保留。未公开原始日志、容器摘要和未确认的内部配置不作为可复现证据；所有机制示意图为原创重绘。
