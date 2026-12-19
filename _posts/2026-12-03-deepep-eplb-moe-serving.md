---
layout: post
longform: true
editorial_focus: true
title: "从 MoE 训练到推理：DeepEP、EPLB 与大规模专家并行"
date: 2026-12-03 12:00:00 +0800
lang: zh-CN
summary: "理解 MoE 的训练与推理执行链、DeepEP 的 P/D 通信路径及 EPLB 的物理专家布局，结合 V4.1-Flash 实测与 Nsys/NCU 分析方法，解释负载均衡和端到端性能的关系。"
tags: [MoE, DeepEP, EPLB, LLM-Inference, Distributed-Training]
permalink: /blog/2026/12/03/deepep-eplb-moe-serving/
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 基础与项目 20 题（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">先尝试口述，再展开参考回答与追问要点。每组与每题默认收起，详细推导、对照实验与边界说明见正文。</p>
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
<p>以下回答按真实面试的叙述顺序组织。可先口述主回答，再根据追问展开关键概念或实验；具体推导见正文 <a href="#profiling">Profiling 章节</a>。</p>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>06 · 面试开场：Nsys 和 NCU 的区别？你实际怎么用？</strong></summary>
<p><strong>口述回答：</strong>我一般先从 Serving 的吞吐、TTFT、TPOT 入手，用 Nsys 对真实负载做系统级 Profiling，查看 CPU 调度、GPU Kernel 的时间线、计算通信重叠和多 Rank 的等待关系。找到主要热点后，我倾向于先抽出有代表性的调用做 Microbenchmark，固定真实输入与并行条件，再用 NCU 结合 Roofline、计算与访存吞吐、Launch 配置和 Occupancy 判断限制。这样更容易控制变量并减少采集对原始服务执行的影响。最后放回服务验证。</p>
<p><strong>追问要点：</strong>系统级定位 → 固定变量复现 → 算子级归因 → 端到端验证。Nsys 也能采集部分 GPU 硬件指标，但 NCU 的微架构分析更细。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>07 · Nsys 时间线主要关注什么？如何找到值得优化的热点？</strong></summary>
<p><strong>口述回答：</strong>我先从 CPU Scheduler、CUDA API 和 GPU Stream 看任务供应及同步，再看 Kernel 的累计时长、调用次数和分布。对于分布式模型还要对齐不同 Rank，看 NCCL 等通信与计算的重叠、等待和尾部。在 DeepSeek 的长上下文 Prefill 里，会把稳定反复出现的 MegaMoE Shape 与偶发长尾分开；在 Decode 里则会留意频繁出现的小算子与 Launch Gap。</p>
<p><strong>追问要点：</strong>GPU 有空隙 → 检查 CPU 调度与同步；时间线连续但某 Kernel 占用长 → 深入该 Kernel；通信很长 → 对齐 Rank，区分传输、等待以及是否暴露在关键路径。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>08 · Nsys 的累计 Kernel Time、GPU Busy 和 SM Active 一样吗？</strong></summary>
<p><strong>口述回答：</strong>累计 Kernel Time 是各次 Kernel 执行时长的总和，跨 Stream 并发可能重复计入同一时间段。GPU Busy 需要针对单卡对执行区间取并集，再除以观测窗口；SM Active 是更细的 SM 活动计数。比如两个 Kernel 时长为 10 μs 和 8 μs，重叠 5 μs，累计 18 μs，实际忙碌区间仅 13 μs。GPU 忙碌也可能包含内部等待，不能据此说 Tensor Core 或 HBM 已经跑满。</p>
<p><strong>追问要点：</strong>时间占比和硬件利用率分开看。端到端收益取决于关键路径，NCCL 或某个 Kernel 的累计占比不能直接乘作收益。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>09 · 为什么要 Microbenchmark？怎么从 Nsys 的结果构造它？</strong></summary>
<p><strong>口述回答：</strong>完整 Serving 里动态 Batch、路由、缓存与其他 Kernel 都在变化，单独验证一个优化比较困难。我会先从 Nsys 选累计耗时高且有代表性的调用，再用日志和源码确认 Shape、Dtype、Stride、布局等，复用官方测试或写一个独立脚本。固定输入和实现，只调整目标变量，例如 Tile、流水级数或 Pack 访问粒度，同时检查输出正确性。独立测试仍执行真实 Kernel，方便复测和参数扫描，最后还需在真实负载下确认性能。</p>
<p><strong>追问要点：</strong>Nsys 本身通常不能恢复全部输入参数。MoE 需要复现 Expert Token 分布，长上下文 Attention 需要复现长度与 KV 状态。Microbenchmark 可用 CUDA Event、Nsys 或 NCU，三者不是必须绑定的。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>10 · DeepGEMM 的 NCU 脚本是什么类型？能不能直接 Profile 完整模型？</strong></summary>
<p><strong>口述回答：</strong>MegaMoE 自带的是多卡独立 Benchmark，保留了融合算子的计算、真实跨卡通信和 Rank 协同，但不需要启动完整模型。也可以在原程序中用 Kernel Filter 定向采集 NCU，不过硬件计数器可能需要多个采集 Pass 与 Replay，影响原本的异步执行关系。因此真实服务我主要用 Nsys；分析特定 Kernel 时更倾向于可控的 Microbenchmark。早期独立 MegaMoE 测试中完成过基础 Launch 与理论 Occupancy 采集，完整的 NCU 内部指标分解没有作为已有结论。</p>
<p><strong>追问要点：</strong>不要把 NCU 说成只能模拟、也不要把多卡 Microbenchmark 当成单卡 GEMM。融合 Kernel 的通信与计算路径需要保留。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>11 · NCU 打开后先看什么？如何判断 Kernel 的瓶颈？</strong></summary>
<p><strong>口述回答：</strong>通常我先看 Speed of Light 和 Roofline，判断 SM 与存储吞吐是否接近对应的峰值，再看 Kernel 的算术强度。如果偏计算，就进一步关注 Tensor Core 的使用和矩阵规模；如果偏访存，看 DRAM、L2 的流量、缓存命中和访问效率；如果两边利用率都较低，就检查 Grid、Waves、Occupancy 以及 Scheduler 和 Warp Stall，判断并行工作是否足够、发射是否受到数据依赖或同步拖累。不同指标之间需要互相印证。</p>
<p><strong>追问要点：</strong>先建立 Compute-bound / Bandwidth-bound / Latency 相关假设，再选择相应指标。首页 Memory Throughput 不能直接等同 HBM 带宽。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>12 · Roofline 如何解释 Prefill、Decode 和算子融合？</strong></summary>
<p><strong>口述回答：</strong>算术强度是 FLOPs 除以搬运字节数，Roofline 的性能上界由峰值算力与算术强度乘带宽中较小的一项决定。Decode 的小 Batch 线性层权重复用通常较少，增加 Batch 或 Verify 位置数可能提高 GEMM 的算术强度；Prefill 的矩阵规模更大，更可能靠近计算受限区。RoPE 和 FP8 Quant 等融合则常减少中间张量读写，提高有效数据复用。实际还要看对应存储层和测得的吞吐。</p>
<p><strong>追问要点：</strong>计算更多位置可能提高算力利用率，但也会增加工作量。MoE 要按每个 Expert 的 Token 数来考虑 GEMM，不能只看全局 Batch。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>13 · Occupancy 在衡量什么？怎么计算，越高越好吗？</strong></summary>
<p><strong>口述回答：</strong>它衡量一个 SM 的驻留 Warp 数占架构最大驻留 Warp 数的比例。理论值由 Block 大小、寄存器、Shared Memory 和硬件驻留限制共同决定。例如 H100 的上限是 64 个 Warp；256 线程 Block 包含 8 个 Warp，每线程 40 个寄存器时，按 65,536 个寄存器的容量和简化分配规则最多驻留 6 个 Block，理论值为 75%。实际 Occupancy 还受 Grid 和执行过程影响。</p>
<p><strong>追问要点：</strong>Occupancy 是延迟隐藏的条件之一。同样的寄存器用量，1024 线程 Block 可能只驻留一个 Block，理论值变为 50%。减少寄存器可能失去复用或产生 Spill；大 Tile 与流水线即使降低 Occupancy 也可能缩短耗时。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>14 · Warp 的 Active、Eligible、Issued 和 Stall 怎样串起来？</strong></summary>
<p><strong>口述回答：</strong>Active 表示 Warp 已在 SM 驻留，Eligible 表示满足发射条件，Issued 表示被调度器选中执行指令。如果一个 Warp 在等访存或计算结果，调度器可以让另一个 Warp 先执行，这就是延迟隐藏。因此我会先看 Issue Active 和 Eligible Warp，确认调度器是否经常没活可发射，再按需要看 Warp Stall。高 Occupancy 仍可能因为大量 Warp 等待相同依赖而利用率很低。</p>
<p><strong>追问要点：</strong>Long Scoreboard 常指向 L1TEX 路径的访问依赖，Barrier 指向同步等待，Not Selected 可能只是其他就绪 Warp 被选择。单看 Stall 排名不足以说明性能瓶颈。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>15 · EPLB 为什么负载均衡了，服务吞吐可能还是掉？</strong></summary>
<p><strong>口述回答：</strong>早期 V4-Pro 我先对照 EPLB 的开关、静态/动态 Dispatch 与冗余，借助 Nsys 看 MegaMoE 和新增重排通信；V4.1 则进一步分离了离线布局、模拟均衡路由和在线重排。真实 64K/C32 中，Frozen r0 的 Rank CV 从 0.149 降至 0.047，MegaMoE 平均耗时下降约 4.42%，但输入吞吐只提升约 0.95%；Online 配置下降约 3.77%。</p>
<p><strong>追问要点：</strong>逻辑路由 → 物理 Rank 负载 → Tile/Padding 后的实际工作 → 计算通信 → 服务指标。还要结合重排频率和权重迁移成本。模拟均衡是诊断参照，单点数据不能当严格上界，也不能把不同测量窗口当一组因果分解。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>16 · 举一个从热点到验证的具体 Kernel 优化案例。</strong></summary>
<p><strong>口述回答：</strong>Kimi 的 DCP Pack 是个例子。我先做独立测试，发现优化前 D=128 到 D=512 的耗时接近，约 14.01 到 14.44 μs，因此固定程序数相关开销是值得优先验证的方向。调整 Pack 的程序划分后，D=512 的 Microbenchmark 约 5.35 μs；再回到真实服务用 Nsys 对比，单层 15.0 降到 6.9 μs，每步累计 0.361 降到 0.164 ms。</p>
<p><strong>追问要点：</strong>对应公开 PR #49455。先验证正确性，再比较独立算子与真实服务。重复读取 Buffer 可能命中 L2，因此 Microbench 加速不直接代表 HBM 带宽或端到端 TPS 的提升。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>17 · MegaMoE 微基准为什么要对齐 8192？它等于实际 Batch 吗？</strong></summary>
<p><strong>口述回答：</strong>公开 SGLang 与 DeepGEMM 接口中的 8192 是每 Rank Token 容量上限，参与 symmetric buffer 配置，并不等于每轮输入。我需要对齐模型维度、EP、精度、容量与实际 Token 规模，保留真实路由和通信条件，再控制变量做扫描。请求上下文长度不是算子的 M；路由后还应看每个 Expert 的实际工作量。</p>
<p><strong>追问要点：</strong>容量、工作量和 Block Size 属于不同层次。8192 是公开接口示例，不是历史命令的精准复原。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>18 · 如何保证微基准 A/B 公平？</strong></summary>
<p><strong>口述回答：</strong>先确认输入输出语义与正确性一致，固定 Shape、Dtype、Layout、路由、设备和并行环境，只改变目标变量。计时中排除初始化和编译，控制预热、GPU 同步、缓存与测量边界，重复采样。对于跨卡融合模块要比较相同计算通信范围，并关注关键 Rank。</p>
<p><strong>追问要点：</strong>未同步的 CPU 时间不代表 Kernel 执行时间；热缓存有效带宽不等于 HBM 实测带宽。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>19 · 为什么要扫描 Token 数，而非只测试一个 Shape？</strong></summary>
<p><strong>口述回答：</strong>单点只说明某个负载下的表现。改变 M 会影响权重复用、算术强度、Tile 波次和硬件效率。我会固定模型与硬件，扫描有代表性的 Token 数，观察 Latency、TFLOPS、带宽及不同实现的交叉点，再根据实际 Prefill/Decode 选择工作点。</p>
<p><strong>追问要点：</strong>负载扫描不同于 Tiling 参数搜索；MoE 还要控制每个 Expert 的负载偏斜，不能只看全局 Batch。</p>
</details>
<details class="hybrid-question" style="margin:8px 0"><summary style="cursor:pointer"><strong>20 · 为什么微基准加速了，端到端可能没有收益？</strong></summary>
<p><strong>口述回答：</strong>微基准未必完全复现线上缓存、计算通信重叠、资源竞争和请求调度。如果优化点不在关键路径，或者引入新的开销，系统收益可能较小。所以我会回到服务，用 Nsys 对照真实执行路径，重新验证正确性、TTFT、TPOT 和有效吞吐。</p>
<p><strong>追问要点：</strong>Amdahl 定律可解释局部收益上限，但不能把累计 Kernel Time 当成可串行的关键路径比例。</p>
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
<h2 id="profiling" class="focus-chapter">从 Nsys 到 NCU：如何解释推理系统的性能瓶颈</h2>
<p class="focus-chapter-deck">从真实请求出发，找到影响服务性能的执行路径，复现有代表性的 Kernel，再用硬件指标与对照实验解释原因。</p>

### 系统性能与算子性能，两者怎样联系起来？

在 SGLang 中，一个 Forward Step 包含调度、Attention、专家路由、跨卡通信以及大量 GPU Kernel。它们还可能在不同 CUDA Stream 上并行执行。端到端 TPS 下降时，仅凭某个算子耗时或 GPU 利用率，很难确定究竟是哪一部分限制了性能。

我的分析习惯是先建立真实负载下的性能基线，再将问题逐层缩小。Prefill 重点观察输入吞吐和 TTFT，Decode 更关注输出吞吐、TPOT 与尾延迟。模型、输入输出长度、请求供给、并发、并行策略和缓存配置需要保持一致，否则很难区分优化收益与工作负载变化。

~~~text
真实服务 Benchmark（TPS / TTFT / TPOT / P99）
  → Nsys 时间线与统计（CPU / GPU / 多 Rank）
  → 筛选热点及代表性 Shape
  → 复用或构造 Microbenchmark
  → NCU 分析硬件限制，设计对照实验
  → 正确性与组件性能验证
  → 回到完整服务，检验 Goodput 和关键路径收益
~~~

这条路径也解释了 Nsight Systems 与 Nsight Compute 的分工。前者观察完整系统中的执行关系，后者分析特定 Kernel 的硬件行为。Microbenchmark 则提供一个更容易控制变量的实验环境，两种工具都可以在其中使用。

### Nsys：从时间线找到值得优化的对象

打开 Nsys 报告时，我通常先看 GPU 的执行是否连续、各 Rank 是否同步推进以及计算与通信是否存在明显的等待。接着再以 Kernel 名称、调用配置、次数和耗时聚合数据。GUI 适合观察执行依赖和局部异常，SQLite/CSV 或统计脚本更适合处理大量 Forward Step、多个 Rank 和重复实验。

| 观察对象 | 主要信息 | 实际分析问题 |
| --- | --- | --- |
| CPU Threads / CUDA API | Scheduler、Launch、同步、API 耗时 | GPU 没有新任务时，CPU 是否还在构造 Batch、等待同步或提交 Kernel？ |
| GPU Timeline / Stream | Kernel 开始结束时间、间隙与跨 Stream 重叠 | Decode 是否存在大量小 Kernel 间隙？CUDA Graph 是否缩短了提交路径？ |
| Kernel Statistics | 实例数、均值、尾部、累计耗时、Launch 配置 | 哪个热点反复出现？异常长尾与稳定慢是否属于同一问题？ |
| NCCL / 多 Rank | AllReduce、All-to-All、SendRecv、各卡到达时间 | EP 通信是否拖慢 Step？慢 Rank 是否使其他 Rank 在通信阶段等待？ |
| Memcpy / NVTX | H2D、D2H、P2P 拷贝与阶段标记 | KV 迁移或数据传输处于哪个阶段？是否能被其他计算覆盖？ |
| GPU Metrics | SM Active、Tensor Active、DRAM、互联活动 | 在设备和采集设置支持时，观察连续时间段中的硬件活动变化。 |

这里需要分清两个统计口径。Kernel Duration 求和用于量化工作量或热点分布；GPU Busy 更适合对单卡执行区间取并集后除以观测窗口。例如两个 Stream 上各有一个 Kernel，耗时 10 μs 和 8 μs，重叠 5 μs，累计 Kernel Time 是 18 μs，忙碌区间只有 13 μs。即使 GPU Busy 接近 100%，仍可能存在 Kernel 内部等待，系统也可能被低效计算占据。

同样，某个 NCCL Kernel 持续很长时间，可能是实际的数据传输，也可能是较快的 Rank 提前到达后等待其他 Rank。MegaMoE 将通信与计算融合以后，独立通信 Kernel 的占比更难直接解释。可以结合多卡时间线、输入分布、硬件采样以及有明确变量的对照，逐步排除不同解释。

热点选择不能只看最大耗时。一个每层执行、每步重复的 Kernel 即使单次只有十几微秒，也可能比偶发的百微秒异常更值得优化。以早期 V4-Pro 的研究为例，长上下文 Prefill 中同一 MegaMoE 实现可能因分块和每 Rank 的 Token 数形成多个调用配置。通过 Nsys 的配置和调用次数，再结合 DeepGEMM 的配置打印，先选取稳态高频 Shape，过饱和与长尾则另行研究。这样可以避免用某一次极端调用代表整个模型。

### Microbenchmark：把问题变成可以控制的实验

完整模型运行时，动态 Batch、缓存命中、路由、调度、并行通信都会改变 Kernel 的实际负载。即使两次测试设置了相同的请求并发，每个 Step 中真正参与 Forward 的 Token 数与每个 Expert 分到的工作量也可能不同。此时单看端到端的变化，很难确认某个 Kernel 优化是否有效。

Microbenchmark 的作用是缩小实验范围。将热点 Kernel 或一个完整的计算通信模块单独调用，在相同 Shape、Dtype、Stride、布局、路由分布和实现下建立基线，再只修改要验证的变量，例如 Tile、Pipeline Stage、访问粒度或专家分布。这样有三个直接收益：

- **复现输入**：可以固定真实服务中具有代表性的计算规模，重复测量同一对象。
- **隔离变量**：例如比较两种 Pack 实现时保持输入和结果一致，或在 MoE 中固定逻辑路由，只改变专家物理布局。
- **降低测试成本**：不必为每个 Tile 或 Batch 候选重启完整模型，可以做更多参数扫描，并定向采集 NCU 指标。

具体有三种做法。已有官方测试时，优先复用算子库的 Benchmark；缺少对应测试时，依据真实调用构造独立脚本；需要保留真实上下文时，在原程序中通过 Kernel 名称和调用范围定向采集 NCU。Nsys 可以给出 Kernel 名称、Grid/Block、执行时长等信息，但通常不保存完整 Tensor 内容、Stride 或路由分布，因此需要结合源码、配置日志或必要的输入记录才能重建负载。

对 DeepGEMM 的 MegaMoE，独立 Benchmark 仍然需要多 Rank 协同执行。可以直接参考仓库中的 [test_mega_moe.py](https://github.com/deepseek-ai/DeepGEMM/blob/main/tests/test_mega_moe.py) 和 [run_ncu_mega_moe.sh](https://github.com/deepseek-ai/DeepGEMM/blob/main/scripts/run_ncu_mega_moe.sh)。它们保留了分布式融合算子的真实计算与通信路径，无需启动完整 Serving。对于单个 RoPE、量化或 Pack Kernel，则通常只需构造必要张量并调用相同的实现。

NCU 能在符合条件的完整应用中定向分析 Kernel，不过硬件计数器采集可能需要 Replay，影响原本的并发关系和测量成本。分布式 Kernel 还需要考虑各 Rank 的协同。因此，大模型场景下常用 Nsys 观察原始执行，再用 Microbenchmark 承载 NCU 的深入分析。组件计时也应关注预热、同步、缓存状态与测量窗口。重复读取同一 Buffer 的 CUDA Graph 测试可能主要受 L2 命中支持，不能直接当成 HBM 带宽测试。

#### 2026-12-19 补充：从热点定位到可复现的微基准

<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/llm-microbenchmark-workflow.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/llm-microbenchmark-workflow.svg" alt="推理性能分析闭环：服务基线、Nsys、真实负载复现、微基准、NCU 与端到端验证；实际 Token 数与最大容量的区别" loading="lazy" decoding="async"></a>
  <figcaption><span>隔离无关变量，同时保留真实算子的计算与通信条件。容量与实际输入示例仅用于理解接口。</span><a class="figure-expand" href="/assets/posts/llm-microbenchmark-workflow.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

**Benchmark 是测量性能的方法，Microbenchmark 是缩小测量范围的受控实验，Profiler 则是观察执行行为的工具。** 三者并不互相替代。

| 环节 | 要回答的问题 | 主要证据 |
| --- | --- | --- |
| Serving Benchmark | 真实业务慢不慢？ | TTFT、TPOT、吞吐、尾延迟、Goodput |
| Nsys | 时间花在哪里？ | Timeline、调用次数、稳定热点、多 Rank 等待与重叠 |
| Microbenchmark | 在什么输入条件下复现？ | Shape、精度、布局、路由、并行配置及控制变量 |
| NCU + Roofline | 算子为什么慢？距硬件上限多远？ | 算术强度、计算/存储吞吐、Occupancy 与指令发射 |
| 回到 Serving | 优化是否真正有效？ | 正确性、关键路径及端到端指标 |

长上下文 Prefill 中即使发现 MegaMoE 占据大量 GPU 执行时间，也不能立即认定实现低效：它可能承担了大量计算，已经接近当前负载的合理性能上限。**热点、硬件效率和可优化空间是三个不同概念。** 微基准将问题变成可重复的控制变量实验，而不是直接改代码后根据整机 TPS 猜测原因。

##### MegaMoE：究竟要对齐哪些参数？

以 DeepGEMM 的 [test_mega_moe.py](https://github.com/deepseek-ai/DeepGEMM/blob/main/tests/test_mega_moe.py) 为例，既有决定算什么的模型参数，也有决定算多少的运行时参数，以及内部决定怎么执行的调度参数。

| 参数类别 | 代表参数 | 对性能的影响 |
| --- | --- | --- |
| 模型结构 | hidden、intermediate_hidden、num_experts、num_topk、shared expert | Expert FFN 矩阵维度、路由工作量 |
| 实际负载 | num_tokens、Expert ID/Weight、路由偏斜 | 每轮工作量及各 Expert/Rank 的负载 |
| 运行时容量 | num_max_tokens_per_rank、symmetric buffer | 最大输入容量、缓冲区分配及可能的配置选择 |
| 分布式条件 | num_processes、实际 EP 通信组、拓扑 | Dispatch / GEMM / Combine 协同和慢 Rank |
| 精度与布局 | MMA 类型、Dtype、Scale、Stride、Layout | 计算路径与数据搬运量 |
| 内部调度 | Block M/N/K、Warp、Pipeline Stage、Shared Memory、Registers | Tiling、数据重用、流水线和硬件资源约束 |

不需要调用者手动设置全部 Tile 参数；DeepGEMM 有依据输入维度、路由规模等选择实现配置的内部启发式逻辑。系统性能分析关注在代表性真实负载下，现有算子的表现和瓶颈。

**8192 的含义。** 当前公开 SGLang 源码的 `SGLANG_OPT_DEEPGEMM_MEGA_MOE_NUM_MAX_TOKENS_PER_RANK` 默认值为 8192，独立 DeepGEMM 测试的对应参数为 `--num-max-tokens-per-rank`。两者描述每 Rank 的容量上限，参与 symmetric buffer 分配和运行时容量校验；实际本轮 Token 数由 `--num-tokens` 描述，不必等于上限。当前脚本的 0 值是特殊配置，会由容量及移除配置推导实际 Token 数，不代表直接执行零 Token。

~~~bash
# 仅示意对应参数，不是完整测试命令
# SGLang
export SGLANG_OPT_DEEPGEMM_MEGA_MOE_NUM_MAX_TOKENS_PER_RANK=8192

# DeepGEMM Microbenchmark 参数片段
--num-max-tokens-per-rank 8192 --num-tokens 4096
~~~

4096 与 8192 仅是公开接口的说明示例，不代表历史测试的实际命令或负载。完整命令还需对齐模型维度、精度、EP 规模等。请求层的 60K 上下文长度也不是 MegaMoE 的一次 M：经过 Chunked Prefill、连续批处理和并行切分之后，真实每 Rank 输入才是被测负载；路由后还需进一步观察每个 Expert 的实际 GEMM M、padding 与 Tile 波次。不能直接用请求长度除以 GPU 数量推导真实算子输入。

容量与实际输入的关系可在 [SGLang environ.py](https://github.com/sgl-project/sglang/blob/main/python/sglang/srt/environ.py) 及 [MegaMoE 调用实现](https://github.com/sgl-project/sglang/blob/main/python/sglang/srt/layers/moe/mega_moe.py) 中核对。默认值及接口可能随版本变化，应以部署的实际版本和日志为准。

##### 从普通 GEMM 理解微基准与 Parameter Sweep

下面是一个教学示例，不是 MegaMoE 实测。固定 N、K、计算精度与 GPU，只改变 M，预先分配输出，避免将张量创建混入被测调用。

~~~python
import torch
from triton.testing import do_bench

K = N = 4096
w = torch.randn((K, N), device="cuda", dtype=torch.float16)

for M in (1, 128, 1024, 8192):
    x = torch.randn((M, K), device="cuda", dtype=w.dtype)
    y = torch.empty((M, N), device="cuda", dtype=w.dtype)
    ms = do_bench(lambda: torch.mm(x, w, out=y), return_mode="median")
    tflops = (2 * M * N * K) / (ms * 1e-3) / 1e12
    print(M, ms, tflops)
~~~

这里计时单位为毫秒，理论计算量取 2MNK。Triton 的计时接口可以测量 Python 可调用的其他 GPU 算子，不要求实现为 Triton Kernel。M 增大可能提高权重复用及算术强度，使 GEMM 更靠近计算受限区，但也可能在 Tile 边界或不同后端方案之间出现性能台阶。**参数扫描研究的是性能随工作负载的变化，而不是预设某个 M 更快。** 固定 M 比较不同实现，是 A/B 对照；固定实现改变 M，是负载扩展实验。MoE 还可以固定逻辑路由只改变物理专家布局。

##### 如何避免微基准测出错误结论？

- **先有正确性。** 对齐输入、输出语义、精度和误差标准；量化还要考虑 scale。控制随机种子或复用真实输入。
- **明确计时边界。** 比较同等语义的工作范围，区分单 Kernel、完整融合模块与通信阶段；多 Rank 说明平均、最慢 Rank 或同步阶段时长。
- **预热与同步。** GPU 执行是异步的，不能用未同步的 CPU 时间简单计时。排除 JIT、初始化、分配与 Graph capture 等非目标开销；使用 CUDA Event 或成熟计时工具，多次测量并观察中位数和波动。
- **控制缓存与资源条件。** 说明是冷缓存还是稳态复用、是否启用 CUDA Graph，尽量控制频率和其他任务干扰。重复读取同一 Buffer 的有效带宽不能直接当成 HBM 实际带宽。
- **计时和诊断分开。** 先获得低干扰性能基线，再使用 NCU 定向采集硬件指标。多 Pass / Replay 可能改变原有并发关系和采集开销；不把 Profiler 本身耗时当作服务时延。

##### 如何证明算子优化转化为端到端收益？

若可串行分解的关键路径中热点占比为 f、局部加速 s，则简化 Amdahl 上界为 S = 1 / ((1 − f) + f / s)。例如 f=50%、s=2，理论整体加速仅为 1.33 倍。真实服务还存在多 Stream、多 Rank 的重叠及关键路径变化，不能直接把 Nsys 的累计 Kernel 时间占比当成 f。

Inverse RoPE + FP8 Quant 的顺序融合也是这一方法的应用：先对比融合前后的正确性和独立耗时，确认中间 HBM 读写及 Kernel Launch 是否减少；再回到真实模型验证 Step latency、TTFT、TPOT 与有效吞吐。局部优化是证据链的一部分，不是最终结论。

##### 微基准官方阅读资料

- [NVIDIA Benchmarking Guidelines](https://nvidia.github.io/CompileIQ/v1.1/benchmarking.html)：NVBench、CUDA Events、Python 计时与 Profiling 的适用边界。
- [NVBench Benchmark Documentation](https://github.com/NVIDIA/nvbench/blob/main/docs/benchmarks.md)：参数扫描、计时与吞吐指标。
- [Triton GEMM Tutorial — Benchmark](https://triton-lang.org/main/getting-started/tutorials/03-matrix-multiplication.html#benchmark)：矩阵形状扫描与 TFLOPS 对照。
- [PyTorch Benchmark](https://docs.pytorch.org/tutorials/recipes/recipes/benchmark.html)：预热、同步、重复测量。
- [CUDA Best Practices Guide — Performance Metrics](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#performance-metrics)：GPU 计时与带宽。
- [SGLang JIT Kernel 开发指南](https://github.com/sgl-project/sglang/blob/main/.agents/skills/add-jit-kernel/SKILL.md)：正确性、缓存条件与 CI 性能回归。

### NCU：从 Roofline 建立假设，再看具体指标

Nsight Compute 的价值在于把 Kernel 的耗时进一步联系到计算管线、访存、资源分配和指令发射。实际分析时，没有必要对每一个 Kernel 都完整采集所有计数器。我会先看总体瓶颈，再根据算子的功能选择相关模块。

| NCU 模块 | 主要指标 | 用途 |
| --- | --- | --- |
| Speed of Light / Roofline | SM Throughput、Memory Throughput、Arithmetic Intensity | 初步判断计算、带宽限制以及距离理论性能上界的差距 |
| Launch Statistics | Grid、Block、Waves per SM、Registers/Thread、Shared Memory | 判断工作量是否足以覆盖 SM，以及每 Block 的资源成本 |
| Occupancy | Theoretical / Achieved Occupancy、各资源限制 | 判断能驻留多少 Warp 以及理论与实际执行的差距 |
| Scheduler Statistics / Warp State | Active、Eligible、Issued、Issue Active、Stall Reasons | 判断指令发射是否缺少就绪 Warp，进一步分析访存依赖或同步等待 |
| Memory Workload Analysis | DRAM / L2 流量与吞吐、命中率、Sectors/Request、Shared Memory Bank Conflict | 判断搬运量、数据复用、访存合并与实际带宽 |
| Compute Workload / Source | Tensor 管线、指令分布、Local Memory 与 Spill 线索 | 确认计算资源的使用方式，必要时结合源码、编译信息深入分析 |

**Roofline 与算术强度。** 算术强度（Arithmetic Intensity）描述每搬运一个字节的数据能完成多少次浮点运算。以对应存储层的带宽 BW 和计算峰值 P_peak 表示，简化模型为：

~~~text
AI = FLOPs / Bytes
P_attainable ≤ min(P_peak, AI × BW)
~~~

当 AI 较低时，理论性能可能受到带宽限制；当 AI 足够高时，峰值算力成为上限。例如 Decode 线性层的 Batch 较小时，读取大量权重只做较少计算；Prefill 或增加有效 Batch 后，权重被更多位置复用，GEMM 更可能进入计算受限区域。逐元素算子融合则常通过减少中间张量落入显存来降低实际搬运量。

Roofline 表明潜在的优化方向。实际性能如果离两个上限都很远，还需要排查 Grid 规模、访存延迟、指令依赖、同步和资源竞争。NCU 首页的 Memory Throughput 涉及存储系统相关管线，判断 HBM 是否饱和应进一步看 DRAM 指标。对于 Expert GEMM，还应使用每个专家实际收到的 Token 数理解矩阵规模。

#### SM、Warp 与 Occupancy

Kernel 的 Grid 由若干 Block 组成，Block 分配到 SM，NVIDIA GPU 的每个 Warp 通常包含 32 个线程。SM 可以同时驻留多个 Block；每个 Block 需要寄存器、Shared Memory 和 Warp 等资源。可同时驻留的 Block 数受这些资源上限及硬件 Block 数限制。

以 H100 的理论配置为例，一个 SM 最多 64 个 Warp、65,536 个 32-bit 寄存器。假设每 Block 256 个线程、每线程 40 个寄存器，且其他限制不更严格：

~~~text
Warps per Block = 256 / 32 = 8
Registers per Block = 256 × 40 = 10,240
Resident Blocks = floor(65,536 / 10,240) = 6
Theoretical Occupancy = 6 × 8 / 64 = 75%
~~~

如果每 Block 改为 1024 个线程，同样的寄存器用量下只能驻留一个 Block，对应 32 个 Warp，理论 Occupancy 为 50%。这说明资源分配和 Block 取整会产生台阶；实际分配还受寄存器粒度及架构限制，应以工具结果为准。

理论 Occupancy 由配置和资源约束决定，Achieved Occupancy 则反映执行过程中实际驻留情况。Grid 规模不足、尾部波次和工作量分布都可能造成实际值低于理论值。Occupancy 的价值在于给 Warp Scheduler 提供隐藏延迟的机会。一个 Warp 等待访存时，调度器可以发射其他准备好的 Warp 的指令。Active Warp 表示已驻留，Eligible Warp 表示满足发射条件，Issued Warp 表示被选中发射。若 Active 很多而 Eligible 很少，且 Issue Active 偏低，才更需要查看 Stall 原因，例如数据依赖或同步等待。

高 Occupancy 也不保证高吞吐。GEMM 为了实现大 Tile、数据复用和多级 Pipeline，可能主动使用更多寄存器和 Shared Memory；即使理论 Occupancy 下降，Kernel 仍可能更快。压低寄存器也可能造成 Spill，或者受到 Shared Memory 的另一个限制而无法增加驻留 Block。最终更重要的是有效计算、数据搬运效率和执行时间。

#### GPU 利用率为什么不能只看一个数字？

| 指标 | 描述的对象 |
| --- | --- |
| GPU Util / GPU Busy | 采样或统计窗口内 GPU 存在执行活动的时间 |
| SM Active（Nsys） | SM 存在驻留 Warp 的周期比例 |
| Occupancy（NCU） | SM 的 Warp 驻留程度 |
| Issue Active / Eligible Warps（NCU） | 调度器发射指令的活动和就绪程度 |
| Tensor Active / Tensor Throughput | Tensor 计算管线的实际活动或吞吐 |
| DRAM Throughput | 显存数据读写吞吐 |
| MFU | 有效模型 FLOPs 相对所选硬件计算峰值的比例 |

这些指标处于不同层次，数值可以同时出现 GPU Busy 很高、Occupancy 较低、Tensor 活动很低且 DRAM 繁忙的情况。也可能出现 SM Active 很高但 Tensor、链路和存储吞吐偏低的阶段，提示需要进一步分析等待或控制逻辑。硬件采样与计数器可用性取决于设备和工具版本，不能凭一个活动指标直接判定具体源码阶段。

### 应用一：从 V4-Pro 的热点到 V4.1-Flash 的 EPLB 归因

早期 V4-Pro 的研究主要关注 EPLB 开关、冗余专家与 Dispatch 配置对吞吐的影响。Nsys 可以找到 MegaMoE 热点，以及专家重排带来的通信和执行等待；独立的 DeepGEMM 多卡测试则便于进一步考察融合算子的资源约束与不同负载下的表现。但如果只比较“开 EPLB 与关 EPLB”，布局收益、路由差异、在线规划和权重迁移会被混合在一起。

V4.1 的后续实验将问题拆得更细。真实 64K/C32 对照中，Frozen static r0 的 Rank CV 从 0.149 降至 0.047，MegaMoE 平均耗时从 7512 μs 降至 7180 μs，服务输入吞吐仅提升 0.95%；模拟均衡路由约提升 1.01%，离线布局配合 dynamic dispatch/r32 约提升 1.02%，在线 EPLB 则降低 3.77%。

这几组实验各自回答不同的问题。Frozen 布局旨在观察稳定物理布局的收益，模拟均衡提供受控路由分布下的性能参照，Online 则包含布局更新等运行时成本。CV、实际 Tile 工作量、组件耗时、通信时间和端到端吞吐需要分别测量。这里的多层指标来自各自的统计窗口，模拟均衡也会改变模型路由，不能将其视为严格的性能上界或可部署策略。

### 应用二：Kimi DCP Pack 的单算子与服务验证

一个更直接的 Microbenchmark 案例来自 [SGLang PR #49455](https://github.com/sgl-project/sglang/pull/49455)。对 DCP All-to-All 的 Pack Kernel，先关注实际访问布局和程序划分方式，再设计只改变数据维度的测试。

公开 PR 中的优化前 CUDA Graph Replay 测试发现，D=128 与 D=512 的单层耗时分别约为 14.01 μs、14.44 μs。数据维度变化较大，但耗时接近，因此优先研究 program 数量和调度开销等固定成本，比直接假设 HBM 带宽饱和更有依据。将 Pack 的工作组织调整为按 peer 的发送槽位处理后，D=512 的独立测试降至约 5.35 μs，并覆盖不同 Dtype、Shape 的正确性验证。回到服务 Nsys 对照，单层 Pack 从 15.0 μs 降至 6.9 μs，每步相关累计时间从 0.361 ms 降至 0.164 ms。

这正体现了性能分析的关键过程：先用对照确认优化假设，再在真实调用环境中观察收益。独立测试重复读取相同 Buffer，缓存条件与服务不同，因此两者的绝对耗时有差异很正常。Pack 局部收益也需要继续结合通信、Step 延迟和完整服务吞吐评估。

日常使用 AI 整理 Profile、生成 SQL 或 Python 统计脚本、解释计数器时，我更关注实验设计和判断依据是否成立。哪些指标能够支持假设，哪些只能提供排查线索，哪些需要重新采集数据，最终必须能用实际对照和正确性测试说明。

相关工具可参考 [Nsight Systems User Guide](https://docs.nvidia.com/nsight-systems/UserGuide/index.html)、[Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html) 与 [Hopper Tuning Guide](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html)。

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
- [NVIDIA Nsight Systems User Guide](https://docs.nvidia.com/nsight-systems/UserGuide/index.html) · [Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html) · [Hopper Tuning Guide](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html)
- [SGLang PR #49455 — DCP pack optimization](https://github.com/sgl-project/sglang/pull/49455)

实验边界：V4.1 部分仅使用 RFC 的已公开数值，DCP Pack 案例取自公开 PR #49455，早期 V4-Pro 仅作方法回顾。两次 V4.1 实验的部署版本、统计窗口与测量口径分别保留。未公开原始日志、容器摘要和未确认的内部配置不作为可复现证据；所有机制示意图为原创重绘。
