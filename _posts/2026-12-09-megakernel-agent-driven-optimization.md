---
layout: post
longform: true
editorial_focus: true
title: "从 MegaMoE 到 Megakernel：融合边界、GPU 调度与 Agent 驱动优化"
date: 2026-12-09 00:00:00 +0800
last_modified_at: 2026-12-18 00:00:00 +0800
lang: zh-CN
summary: "从 CUDA Graph、PDL 与 Warp Specialization 理解 Megakernel 的收益和边界，比较 Together Compiler、SGLang、Mirage 和 VibeSys，并讨论多 Agent 算子优化如何接入 CI/CD 与可复现性能评测。"
tags: [Megakernel, MegaMoE, CUDA, PDL, Agent, CI-CD, AI-Infra]
permalink: /blog/2026/12/09/megakernel-agent-driven-optimization/
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 6 个问题（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">先尝试口述再展开参考回答；每组、每题均默认收起。详细推导与实验边界见原正文。</p>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>昨天面试 · Kernel 融合</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · 顺序融合、横向融合、Multi-stream 的区别？</strong></summary>
<p><strong>参考回答：</strong>顺序融合消除 producer→consumer 中间物化，例如 #43786；横向融合合并独立小任务以减少 launch 等成本；multi-stream 让独立工作并行，在真实依赖点同步。三者不能混为一谈。</p>
<figure style="margin:12px 0"><a href="/assets/posts/dsv4-inverse-rope-fp8-fusion.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/dsv4-inverse-rope-fp8-fusion.svg" width="100%" alt="复习示意图：dsv4-inverse-rope-fp8-fusion" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · CUDA Graph、PDL、Megakernel 是不是同一个优化？</strong></summary>
<p><strong>参考回答：</strong>Graph 减少 host 重复提交但 kernel 仍独立；PDL 允许依赖 kernel 的独立准备提前开始，真正消费前需同步；Megakernel 改变融合边界和内部调度，仍有寄存器、barrier 等成本。</p>

</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · MegaMoE 的收益来源是什么？</strong></summary>
<p><strong>参考回答：</strong>将 EP dispatch、专家两次 GEMM、SwiGLU、combine 组织为细粒度协作执行，通信没有消失，而是尽可能不在关键路径。路由偏斜、padding、带宽和尾部等待仍需测量。</p>
<figure style="margin:12px 0"><a href="/assets/posts/moe-megamoe-fusion.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/moe-megamoe-fusion.svg" width="100%" alt="复习示意图：moe-megamoe-fusion" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>Agent 优化与评测</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · Agent 自动写算子如何保证结果靠谱？</strong></summary>
<p><strong>参考回答：</strong>固定 reference、shape/dtype/layout、精度门槛、硬件和 baseline，隔离候选；真实设备上编译、correctness、重复 A/B、profile，记录失败及不确定状态。Agent 搜索和独立 CI/review 分离。</p>
<figure style="margin:12px 0"><a href="/assets/posts/megakernel-agent-evaluation.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/megakernel-agent-evaluation.svg" width="100%" alt="复习示意图：megakernel-agent-evaluation" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · 为什么不能单纯追求最大的 Megakernel？</strong></summary>
<p><strong>参考回答：</strong>算子资源偏好不同，融合可能增加寄存器、SMEM、指令缓存和 barrier 压力；应以 workload、并发、SLO、关键路径选融合边界，而不是按 kernel 数量排名。</p>

</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>06 · Megakernel 的同步正确性如何验证？Lean 能替代真机测试吗？</strong></summary>
<p><strong>参考回答：</strong>融合将跨 Kernel 的依赖转移到 Kernel 内部，Warp Specialization、TMA、共享内存槽位复用等都会引入更细粒度的同步约束。除了 Reference、边界 Shape、Graph 与压力回归，还可在工具覆盖时用 Lachesis / Lean 对 PTX 模型内的关键同步或功能性质进行形式证明；模型仍需真机 Litmus Test 验证，性能也必须实测。详见 <a href="/blog/2026/11/20/from-issue-pr-to-cicd-review/#lean-formal-verification">CI/CD 专题 2026-12-18 更新</a>。</p>
<p><strong>追问要点：</strong>用形式证明补充正确性门禁，不把它当作性能证据，也不声称已在本人项目部署。</p>
</details>

</div>
</details>
</div>
</details>
<!-- infra-review-end -->


<div class="focus-lead">
  <p>减少 Kernel Launch 并不必然意味着更快的模型推理；真正的问题是<strong>如何在数据依赖、硬件资源和负载约束下选择融合边界，以及如何可靠地验证 Agent 找到的优化方案。</strong></p>
</div>

<nav class="focus-jumps" aria-label="快速跳转">
  <a href="#part-i">融合原理</a><a href="#part-ii">GPU 调度</a><a href="#part-iii">业界路线</a><a href="#part-iv">Agent 与 CI/CD</a><a href="#part-v">实验与系统设计</a>
</nav>

2025 年以来，Megakernel 的研究试图将原本分散在多个 GPU Kernel 中的工作合并，甚至在单次 Launch 中执行整个模型的 Forward。2026 年 11 月，Together AI、SGLang 和 VibeSys 陆续公布了不同方向的实践：有的缩小融合范围，有的针对低延迟 Decode 深度融合，也有的让 AI Agent 自动探索实现。

它们并不矛盾。**融合是手段，关键路径、资源利用率以及可交付性才是优化目标。**

这篇文章延续我的两篇笔记：[从 MoE 训练到推理：DeepEP、EPLB 与大规模专家并行](/blog/2026/12/03/deepep-eplb-moe-serving/) 和 [AI Infra 的 CI/CD：从 Issue、PR 到 Agent 质量门禁](/blog/2026/11/20/from-issue-pr-to-cicd-review/)。文中的公开 benchmark 均注明来源；实验框架及 Agent 门禁是个人设计思路，不代表实习公司的内部实现，也不是本人开发全模型 Megakernel 的声明。

<figure class="technical-figure overview-figure">
  <a class="figure-image" href="/assets/posts/megakernel-agent-evaluation.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/megakernel-agent-evaluation.svg" alt="从多 Kernel、模块融合、层级 Megakernel 到 Agent 搜索与 CI/CD 质量门禁的总览" decoding="async"></a>
  <figcaption><span class="figure-number">总览图</span><span>上层选择执行粒度，下层用独立证据验证候选；两者构成性能工程闭环。</span><a class="figure-expand" href="/assets/posts/megakernel-agent-evaluation.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

<div class="focus-kicker">01 / FUSION BOUNDARIES</div>
<h2 id="part-i" class="focus-chapter">从算子融合到 MegaMoE：究竟融合了什么？</h2>

### 1. Kernel 不等于 Operator

Operator 是模型计算图中的逻辑操作，Kernel 是 GPU 上一次调度执行的程序。一个 Operator 可能由多个 Kernel 实现，一个 Kernel 也可能覆盖多个 Operator。

~~~text
Multi-kernel:  Norm | QKV | Attention | Router | Dispatch | Experts | Combine
Local fusion:  Norm + QKV | Attention | Router | Dispatch | Experts | Combine
Module fusion: Norm + QKV | Attention | Router | [Dispatch + Experts + Combine]
Layer fusion:  [Norm + Attention + MoE + Communication] | Next layer
Model fusion:  [Layer 1 ... Layer N] | Subsequent decode step
~~~

这里仅表示可能的边界，不代表任何模型必须采用上述切分方式。常见的 elementwise fusion 将生产者的输出直接交给消费者，避免完整中间张量写回 HBM；而更大的 Megakernel 往往还需要显式管理任务切分、资源分配和依赖。

Persistent Kernel 是另一维度：CTA 在一段较长的执行过程中持续处理任务，而非每个任务都重新启动 Kernel。它可以服务 Megakernel，也可以仅用于单一算子；并非所有融合 Kernel 都是 Persistent Kernel。

### 2. MegaMoE：为什么通算融合比简单减少 Launch 更有意义？

MoE 的 Expert Parallelism 将专家分布在不同设备上。路由后的 Token 需要 Dispatch 到目标专家，完成两次专家 GEMM 与激活，再经过 Combine 回到原 Token 归属。

传统 DeepEP + Grouped GEMM 通常以独立 Kernel 协作，也可通过分块、Stream 等方式实现重叠。MegaMoE 进一步将专家计算与通信纳入融合执行路径，使已经就绪的 Token Tile 不必等待全部分发完成即可进入计算。

<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/moe-megamoe-fusion.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/moe-megamoe-fusion.svg" alt="DeepEP 与 Grouped GEMM 的通算分离路径和 MegaMoE 的融合流水" loading="lazy" decoding="async"></a>
  <figcaption><span class="figure-number">图 1</span><span>复用 MoE 专题中的通算融合示意，非实际 Nsight trace。</span><a class="figure-expand" href="/assets/posts/moe-megamoe-fusion.svg" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>

典型设计中，不同 Warp 或 Warp Group 分别承担数据搬运、MMA、Epilogue 或通信工作。以 Hopper / Blackwell 为例，TMA 等异步数据搬运机制可与 Tensor Core 计算形成流水；实际职责划分取决于具体实现。

关键是把“等待整个阶段结束”的粗粒度依赖，替换为“等待某个数据块就绪”的细粒度依赖。通信并未消失，而是尽可能离开关键路径。专家分布、Padding、路由偏斜及链路带宽仍然会影响尾部等待。

在此前的 [MoE 专题](/blog/2026/12/03/deepep-eplb-moe-serving/) 中，我记录过 V4.1-Flash 的专家布局实验：在对应 64K/C32 Prefill 场景，冻结布局使 rank-count CV 从 0.149 降至 0.047，输入吞吐提升约 0.95%。这个案例并不是 Megakernel 与 Multi-kernel 的 A/B，而是说明**负载均衡、局部 Kernel 时间与整体性能必须分别测量**。公开实验边界见 [SGLang RFC #44697](https://github.com/sgl-project/sglang/issues/44697)。

<div class="focus-kicker">02 / GPU EXECUTION</div>
<h2 id="part-ii" class="focus-chapter">CUDA Graph 与 PDL：为什么不一定需要全模型融合？</h2>

### 3. 将不同优化机制分开

| 机制 | 主要解决的问题 | 不会自动解决的问题 |
| --- | --- | --- |
| CUDA Graph | Host 重复提交、GPU 执行编排开销 | 中间张量 HBM 读写、算子资源冲突 |
| PDL | 相邻依赖 Kernel 的启动空泡、可提前执行的准备工作 | 真正的数据依赖、任意跨卡同步 |
| Operator Fusion | 中间结果物化与重复访存 | 全局调度和跨设备通信 |
| Warp Specialization | 搬运、计算与通信流水 | 不均匀任务和所有 Barrier |
| Megakernel | 多阶段 Launch 与细粒度交接 | 寄存器压力、指令缓存、复杂同步及维护成本 |

CUDA Graph 将一组可捕获的操作构建为图，Replay 时复用执行关系。它不是算子融合；图里的多个 Kernel 仍可能分别执行。

PDL（Programmatic Dependent Launch）则允许同一 CUDA Stream 内的依赖 Kernel 在前驱结束前启动。下游可先做独立工作，在读取上游依赖数据之前再等待。NVIDIA 文档指出该机制从 Compute Capability 9.0 起可用，是否真正重叠取决于硬件资源及调度条件。

~~~cpp
// 示意：需配套 cudaLaunchKernelEx 的 PDL launch attribute，
// 省略 launch configuration、错误处理及实际计算。
__global__ void producer() {
    // produce data or perform independent work
    cudaTriggerProgrammaticLaunchCompletion();
    // remaining work
}

__global__ void consumer() {
    // prepare independent data
    cudaGridDependencySynchronize();
    // safely consume producer output
}
~~~

参考：[NVIDIA CUDA Programming Guide — PDL](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/programmatic-dependent-launch.html)。

### 4. Kernel 间同步与 Kernel 内同步

Together AI 在 2026 年 11 月的[技术文章](https://www.together.ai/blog/road-to-together-compiler)中给出了如下微基准（单位 ns）：

| 执行或同步机制 | H100 | GPU |
| --- | ---: | ---: |
| 普通 Launch | 2077 | 2496 |
| CUDA Graph | 1051 | 915 |
| PDL | 731 | 814 |
| CUDA Graph + PDL | 645 | 642 |
| Cooperative grid.sync() | 1043 | 1281 |
| Megakernel 内 Grid Sync | 646 | 795 |

这些数值来自其特定测试定义，不是所有业务的固定开销。它们揭示了一个问题：如果每个融合阶段仍要等待全 Grid 完成，外部 Launch 开销可能只是变成内部 Barrier 开销。

还需要考虑不同阶段的资源偏好。GEMM 追求 Tensor Core 利用率，Attention 常受 KV 访存与归约制约，而通信侧又需要搬运、同步与链路资源。让全部阶段共享一个资源配置可能降低 Occupancy 或导致寄存器 Spill。指令缓存压力、Wave Quantization 和长尾 CTA 也会影响关键路径。

### 5. 一个更实用的性能模型

设一个 decode step 的执行依赖图为 G。对各计算、通信及交接节点建立耗时模型，端到端延迟至少受到关键路径和共享资源容量的约束。

~~~text
T_step ≳ max(T_critical_path, resource capacity lower bounds)

Fusion benefit ≈ saved launch + saved materialization + extra overlap
               - added synchronization - resource interference
               - spill / instruction-cache / scheduling overhead
~~~

这是分析框架，不是可以直接逐项相加的精确公式。各项存在重叠，应通过同一负载下的 Nsight Systems / Compute、显存流量和端到端结果进行归因，避免重复计数。

小 Batch Decode 中，每一步计算量较小、访存和调度空泡往往更突出。长上下文 Prefill 或大 Batch Decode 则可能更多受 GEMM、Attention、HBM、路由 Padding 和跨卡通信制约。两者的最优融合边界未必相同。

<div class="focus-kicker">03 / INDUSTRY PRACTICE</div>
<h2 id="part-iii" class="focus-chapter">Together、SGLang、Mirage 与 VibeSys：四种探索</h2>

### 6. Together Compiler：从全模型融合到持续优化

Together AI 报告其早期全模型 Megakernel 很难扩展到更多模型和业务配置。在 H100 的 Llama 1B 实验中，默认编译器 Kernel 配合 CUDA Graph 与 PDL 已恢复其手写方案约 98% 的性能；在 GPU 的 Llama 3.2 1B 测试中，进一步使用 Agent 驱动的 Together Compiler 获得如下结果：

| GPU · Llama 3.2 1B | Decode throughput |
| --- | ---: |
| CUDA Graph + PDL | 1,249 tok/s |
| 手写 Megakernel | 1,649 tok/s |
| Together Compiler | 2,118 tok/s |

最后一项比手写实现高约 28%。不要把 H100 的 98% 误用到 GPU 上；这两组实验不能说明所有模型都应取消 Megakernel。其启示是：优化框架应能持续改进多个 Kernel 与融合片段，而非锁定一种执行形态。[来源：Together AI，2026-11-16](https://www.together.ai/blog/road-to-together-compiler)。

### 7. SGLang：面向低延迟 Decode 的 Layer-level Megakernel

[SGLang 的 Muse Spark Open 优化](https://www.lmsys.org/blog/2026-11-05-muse-spark-open-ultrafast/)报告，在 8 GPUs、GSM8K、一次一个请求的测试下，每层 Attention + MoE 融合配合其他优化使 Decode 从 517 tok/s 提升到 1,109 tok/s（约 2.14×）。这是整个方案的收益，不能全部归因于单一融合操作。

方案重点是细粒度硬件资源调度：专职 Warp、权重预取、不同作用域的同步和 Draft/Verify 优化等。保留 Layer 边界也有助于控制单个 Kernel 的规模。它说明极低延迟场景仍可能值得投入手写融合；大并发 Serving 需要独立测试。

### 8. Mirage：把调度计划编译进融合片段

[Mirage 2026 年秋季 Roadmap #773](https://github.com/mirage-project/mirage/issues/773)提出按模型片段生成 Persistent Kernel，在编译期确定 SM 任务、顺序以及结果交接，再作为 Library Kernel 通过 CUDA Graph 与 PDL 接入 Serving Engine。

这是一条静态调度和分段融合的路线规划，而不是所有目标已经完成的声明。相比复杂的动态设备内 Runtime，这种设计可减少内部调度成本，但仍需处理动态负载、模型变化和不同架构的资源差异。

### 9. VibeSys：让 Agent 探索跨硬件实现

[University of Washington SyFI Lab 的 VibeSys](https://syfi.cs.washington.edu/blog/2026-11-30-megakernels/)尝试用协作 Agent 生成并优化 Megakernel，涵盖 NVIDIA、AMD 和 AWS 等平台。在其六种工作负载上，相对所选非 Agent 基线的几何平均加速分别为 GPU 1.69×、MI350X 2.20×、Trainium2 1.65×。

但同一文章也报告了反例：在 4 GPUs、Batch 1 的 DeepSeek-V4.1-Flash 上，Agent 方案只有专用 sgl-nvidia-mega 基线吞吐的 0.25×，也只有 stock SGLang 的 0.34×。这提醒我们，多卡通信与复杂 MoE 的优化仍不能仅依赖代码生成能力。

| 路线 | 主要搜索或设计空间 | 主要挑战 |
| --- | --- | --- |
| Together Compiler | 多 Kernel 与融合片段持续优化 | 通用性、优化预算、回归 |
| SGLang Layer Megakernel | 特定模型逐层深度融合 | 模型适配、并发覆盖 |
| Mirage | 编译期 SM 任务与数据交接 | 动态负载和静态计划适配 |
| VibeSys | Agent 搜索 Kernel 与跨硬件实现 | 通信正确性、搜索效率、稳定收益 |

<div class="focus-kicker">04 / AGENT × EVALUATION</div>
<h2 id="part-iv" class="focus-chapter">Agent 写算子之后，为什么 CI/CD 更重要？</h2>

### 10. 将代码生成与质量判定解耦

我在此前的 [AI Infra 的 CI/CD：从 Issue、PR 到 Agent 质量门禁](/blog/2026/11/20/from-issue-pr-to-cicd-review/) 中讨论过一个核心观点：AI Coding 扩大候选实现的生产能力，Evaluation Infrastructure 决定这些候选是否可信。

Kernel 优化尤其如此。生成一个能运行的 CUDA/Triton/TileLang 实现，与生成一个可以在多个模型、精度、Shape、CUDA Graph 模式和多卡环境中安全运行的实现，是两件不同的事。

下面是一种建议的多 Agent 体系，并非 Together 或 VibeSys 的原样架构：

| 角色 | 输入与职责 | 输出证据 |
| --- | --- | --- |
| Planner Agent | 读取 Issue、代码与目标 SLO，锁定 baseline | 假设、搜索空间、风险等级 |
| Profiler Agent | 分析 Nsight trace、访存、Occupancy、通信等待 | 瓶颈报告与可定位时间线 |
| Worker Agents | 分别探索融合边界、Tile、Warp、Pipeline、量化或通信 | 隔离分支、Patch、编译产物 |
| Evaluation Runner | 在独立环境执行固定验证协议 | 数值报告、性能分布、日志 |
| Review Agent / Human | 结合证据审查正确性、维护性和适用范围 | 审查意见与合入决策 |

Worker 不应自行修改评测标准来提高得分；需要保留固定的正确性 Oracle、受控 Benchmark Manifest 和独立的留出测试。评估 Agent 可以协助诊断，但结果由测试程序及有权限的审查者判定。

### 11. 准入、准出和线上灰度

<figure class="technical-figure">
  <a class="figure-image" href="/assets/posts/cicd-issue-pr-review-overview.svg?v=20261204b" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cicd-issue-pr-review-overview.svg?v=20261204b" alt="Issue、PR、CI、Review、Merge 与部署的工程协作链路" loading="lazy" decoding="async"></a>
  <figcaption><span class="figure-number">图 2</span><span>复用 CI/CD 专题中的工程协作链路；Agent 搜索是候选生产过程，不是发布审批。</span><a class="figure-expand" href="/assets/posts/cicd-issue-pr-review-overview.svg?v=20261204b" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>

| 门禁 | 检查内容 |
| --- | --- |
| G0 · 准入 | Issue 可复现；记录基线 SHA、硬件拓扑、模型版本、精度和目标负载 |
| G1 · 构建 | 编译、Lint、依赖与 ABI、目标架构兼容性 |
| G2 · 正确性 | 参考实现对比、NaN/Inf、边界 Shape、量化误差、并发及 Graph Replay |
| G3 · 系统正确性 | 多卡通信、Barrier / Stream 生命周期、超时、死锁与长期压力 |
| G4 · 性能 | 固定 workload 的 A/B；TTFT、TPOT、P99、吞吐、显存与 SLO Goodput |
| G5 · 交付 | Review、版本化镜像、灰度、指标监控、Fallback 和回滚 |

快速 CPU 测试不能替代真实 GPU 测试，单卡也不能替代多卡通信回归。高风险变更应触发相应硬件与拓扑的验证；资源不足时，结果必须标为未验证，而不是默认为通过。

在我的 SGLang 开源工作中，[DP Health 路由修复 #35721](https://github.com/sgl-project/sglang/pull/35721) 和 [PP Stream 生命周期修复 #47614](https://github.com/sgl-project/sglang/pull/47614) 分别涉及调度状态隔离和异步执行正确性。这类缺陷说明：模型能够持续输出 Token，也不代表调度或数值结果正确。它们是运行时工程案例，不是 Agent 自动生成 Megakernel 的实验。

**2026-12-18 更新 · 形式化正确性门禁：** 对 Warp Specialization、TMA、Shared Memory 复用等高风险路径，常规数值和压力测试还可结合 PTX Litmus Test，以及在适用时采用 Lean / Lachesis 的形式化证明。具体的模型可信边界、Evaluator 分层、验证状态和面试问题，见 [CI/CD 专题第 11.6 节](/blog/2026/11/20/from-issue-pr-to-cicd-review/#lean-formal-verification)。形式证明不是性能验证，也不是已部署的自动化流程。

### 12. 为什么 Agent 不应只优化一个吞吐数字？

如果只给 Agent 一个 tokens/s 奖励，它可能过拟合某个 Batch、牺牲数值精度、跳过同步、忽略真实路由或者改变实际 workload。这样的“加速”不能进入生产。

建议将优化建模为带约束的搜索：

~~~text
maximize  goodput / cost     or     minimize p99_TPOT
subject to:
  numerical_error <= agreed_tolerance
  p99_TTFT <= target
  p99_TPOT <= target
  memory_peak <= budget
  supported_shapes and graph replay pass
  no known race, hang, or regression in the required test matrix
~~~

目标和阈值应在搜索前定义；具体 SLO 和容差由业务与模型决定，不是通用常数。对每个候选保留完整 Patch、Profile、测试日志、失败原因与环境信息。失败候选也是证据，应反馈给下一轮搜索。

一个最小可复现的 Manifest 可以是：

~~~yaml
# 示例结构，不代表某次实测或内部 CI 配置
baseline_sha: "<commit>"
candidate_sha: "<commit>"
model_revision: "<model revision>"
environment:
  image_digest: "<digest>"
  gpu: "<sku>"
  topology: "<NVLink / RDMA>"
  driver_cuda: "<versions>"
workload:
  phase: decode
  batch_sizes: [1, 8, 32, 128]
  context_lengths: [4096, 32768]
  precision: "<dtype and quantization>"
  routing_trace: "<fixed input or trace>"
  graph: [on, off]
validation:
  reference: "<reference implementation>"
  tolerances: "<agreed thresholds>"
  warmup_runs: "<count>"
  repetitions: "<count>"
  metrics: [ttft, tpot, goodput, memory_peak, error_rate]
~~~

YAML 中 on/off 在部分解析器会被转换为布尔值，实际项目应使用明确的 schema（或带引号的字符串）。Profiler 的诊断结果与正常性能跑分应分开，避免 Profiling 本身改变测量结果。性能门禁还应考虑重复测量方差、环境抖动和统计置信度。

### 12.1 昇腾侧的对应路线：CANNBot AutoResearch 与 RSI

在 GPU Agent 优化之外，昇腾社区也在探索通过 Cost Model、真实 NPU 评测、设备租约、逐 case 精度/性能门禁与 Git 实验轨迹构建的候选搜索闭环。已在 [AI Infra CI/CD 专题第 11 节](/blog/2026/11/20/from-issue-pr-to-cicd-review/) 补充 CANNBot 的官方调优与五类社区插件对照、DSH 本地/远端工作台、晋升策略以及本人 Inverse RoPE + FP8 Fusion PR 的数值/性能验收边界。

这不是用 Agent 取代硬件知识或 CI，而是让候选探索与独立评测分权。GPU 的 Warp/TMA/PDL 与 Ascend 的 UB/L1/DMA/流水线策略不同，但两者可以共享搜索预算、固定裁判、失败归档和可信交付的工程结构。

<div class="focus-kicker">05 / SYSTEM DESIGN</div>
<h2 id="part-v" class="focus-chapter">如何选择最优融合边界？</h2>

### 13. 从实际负载出发，而不是从 Kernel 数量出发

| Workload / 瓶颈 | 优先评估 | 必须检查 |
| --- | --- | --- |
| 小 Batch / 低延迟 Decode | Graph + PDL、局部或 Layer 融合 | 单用户 TPOT、空泡与指令缓存 |
| 长上下文 Prefill | 成熟 GEMM/Attention 后端、分块流水 | HBM、Tensor Core、TTFT |
| 多卡 MoE / 通信长尾 | MegaMoE、DeepEP、专家布局 | A2A 尾延迟、Padding、未隐藏等待 |
| 高并发 Serving | 动态 Batch、内存容量与分段融合 | SLO Goodput、OOM、P99 |
| 多模型、多硬件 | 编译器与 Agent 搜索、成熟库回退 | 兼容矩阵、维护成本、部署稳定性 |

建议实验按 Eager baseline → CUDA Graph → PDL → 局部融合 → Layer Megakernel 的顺序构建受控对照（不是每种机制都可用或必须累加）。固定模型与权重、并行布局、精度、请求序列和投机解码配置；分别测试 C1、不同 Batch 与真实服务并发。Batch Size 和请求 Concurrency 不可直接等同。

使用 Nsight Systems 定位 Launch 间隙、跨卡等待及端到端关键路径，使用 Nsight Compute 分析选定 Kernel 的 DRAM 流量、Occupancy、寄存器和 Tensor Core 活跃度。报告绝对指标、配置、方差与失效条件，而不只报告峰值倍数。

### 14. 从 GPU Kernel 到 Serving TCO

在 Serving 系统中，最快的单 Kernel 或最高的孤立吞吐未必带来最低成本。若以满足延迟 SLO 的输出 Token 作为分母，可使用如下简化口径：

~~~text
Cost per million qualifying output tokens
  = deployment cost per hour × 1,000,000
    / qualifying output tokens per hour
~~~

部署成本需明确是否含 Prefill/Decode 两池、冗余、网络、能源以及固定成本；优化不能通过忽略不满足 SLO 的请求或改变有效输出统计方式获益。

从 Hardware-Software Co-design 的角度，模型结构、硬件能力、负载和 Runtime State 共同影响执行策略。编译器与 Agent 可以离线搜索候选，Runtime 在经过验证的候选集合中选择适配实现。反馈给硬件的则是实际数据搬运、同步、带宽、计算资源及负载模式证据，而不是孤立的 FLOPS 数字。

**未来值得研究的不只是怎样写出更大的 Megakernel，而是怎样在有限的搜索预算内找到适合特定负载的融合边界，并用可靠的评测体系持续验证它。**

## 参考资料与相关文章

- Together AI, 2026-11-16: [The road to Together Compiler](https://www.together.ai/blog/road-to-together-compiler).
- LMSYS / SGLang, 2026-11: [Muse Spark Open Ultrafast](https://www.lmsys.org/blog/2026-11-05-muse-spark-open-ultrafast/).
- Mirage, 2026-09: [Developer Roadmap for 26 Fall](https://github.com/mirage-project/mirage/issues/773).
- SyFI Lab, 2026-11-30: [Democratizing Megakernels for Any Workload with VibeSys](https://syfi.cs.washington.edu/blog/2026-11-30-megakernels/).
- NVIDIA: [Programmatic Dependent Launch and Synchronization](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/programmatic-dependent-launch.html).
- DeepSeek: [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM), [DeepEP](https://github.com/deepseek-ai/DeepEP).
- 站内：[从 MoE 训练到推理：DeepEP、EPLB 与大规模专家并行](/blog/2026/12/03/deepep-eplb-moe-serving/)、[AI Infra 的 CI/CD：从 Issue、PR 到 Agent 质量门禁](/blog/2026/11/20/from-issue-pr-to-cicd-review/)。
