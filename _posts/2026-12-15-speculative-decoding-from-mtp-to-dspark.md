---
layout: post
longform: true
editorial_focus: true
title: "投机解码全景：从 N-gram、MTP、EAGLE 到 DFlash2、DSpark 与 ReaDy"
date: 2026-12-15 10:00:00 +0800
last_modified_at: 2026-12-28 00:00:00 +0800
lang: zh-CN
summary: "从自回归瓶颈、无损接受与验证机制出发，系统整理检索式、自投机、原生多 Token 预测、特征条件 Draft、并行与半自回归 Draft，并结合 SGLang SPS、Kimi Hybrid State 与 MiniCPM-o 的训练部署案例，讨论真实硬件上的收益和正确性边界。"
tags: [Speculative-Decoding, MTP, EAGLE, DFlash, DFlash2, DSpark, SGLang, AI-Infra]
permalink: /blog/2026/12/15/speculative-decoding-from-mtp-to-dspark/
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 16 个问题（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">先尝试口述再展开参考回答；每组、每题均默认收起。优先掌握共同机制、算法区别、性能与两个项目案例，详细推导和证据边界见正文。</p>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>算法原理与路线</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · 投机解码为什么能加速？</strong></summary>
<p><strong>参考回答：</strong>普通 Decode 每一步需要完整 Target Forward，低并发时权重访存很难摊薄。Draft 先低成本提出多个候选，Target 一次计算这些已知位置的条件分布，提交连续接受的前缀与修正/bonus token，减少串行 Forward 次数。Verify 的实际计算量并不必然和单 Token Decode 相同。</p>
<figure style="margin:12px 0"><a href="/assets/posts/speculative-verify-commit.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-verify-commit.svg" width="100%" alt="面试复习示意图" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · 投机解码是不是一定需要独立小模型？</strong></summary>
<p><strong>参考回答：</strong>不是。按候选来源分：N-gram/Suffix 检索历史；LayerSkip/Lookahead 使用 Target 自身；MTP/Medusa 使用预测模块；Standalone 用独立小模型；EAGLE 利用 Target 特征；DFlash2/DSpark 将重型 Draft 并行化。Tree、Linear、Ragged 是验证布局，不是互斥的 Drafter 分类。</p>
<figure style="margin:12px 0"><a href="/assets/posts/speculative-draft-taxonomy.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-draft-taxonomy.svg" width="100%" alt="面试复习示意图" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · MTP、Medusa、EAGLE 的区别？</strong></summary>
<p><strong>参考回答：</strong>DeepSeek 风格 MTP 通常通过联合训练的附加模块，结合 Hidden 与前一 Token Embedding 条件预测；Medusa 从同一 Hidden 并行预测多个未来位置，经典多头缺少显式顺序依赖，Hydra 对此做改进。EAGLE 利用 Target 特征，EAGLE-2 动态选树，EAGLE-3 融合多层特征并直接预测 Token。MTP 模块数不等于运行时 K。</p>

</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · DFlash、DFlash2、DSpark 各自优化什么？</strong></summary>
<p><strong>参考回答：</strong>DFlash 用一次 Block Diffusion Backbone Forward 生成多个位置。DFlash2 在并行 Backbone 中加强局部信息交互，并对 Top-K 候选做低秩相邻关系评分，轻量选择连贯路径。DSpark 则在并行 Backbone 后使用轻量顺序 Head 条件修正 Logits，并用 Confidence 与 SPS 决定验证长度。共同目标是减少重型串行 Draft 的成本。</p>
<figure style="margin:12px 0"><a href="/assets/posts/speculative-parallel-drafting.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-parallel-drafting.svg" width="100%" alt="面试复习示意图" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · N-gram、Suffix 与 Radix Cache 有什么区别？</strong></summary>
<p><strong>参考回答：</strong>N-gram 匹配当前末尾与历史片段，取后续 Token 作 Draft；Suffix 可利用最长后缀匹配、频率统计及跨请求历史。Radix Cache 复用已计算前缀的 KV，属于 Prefill 优化。N 是匹配长度，不等于预测 K；找不到匹配就回退。</p>

</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>06 · Target 怎么验证候选，为什么保持分布？</strong></summary>
<p><strong>参考回答：</strong>Greedy 验证连续匹配前缀，首个拒绝处修正，错误候选的后缀无效。经典随机采样以 min(1,p/q) 接受，从归一化 max(0,p−q) 分布修正。严格验证保持目标分布，并不保证随机采样同种子逐 Token 一致；实际量化、采样与状态回滚也需要回归。</p>
<figure style="margin:12px 0"><a href="/assets/posts/speculative-verify-commit.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-verify-commit.svg" width="100%" alt="面试复习示意图" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>07 · 理论无损、Batch Invariance 和 LosslessBench 分别验证什么？</strong></summary>
<p><strong>参考回答：</strong>标准拒绝采样的无损是输出概率分布不变；Greedy 在相同目标数值与正确执行时应逐 Token 相同。Batch Invariance 要求同一请求不受 Batch 大小或位置等影响，主要解决浮点计算路径与复现问题；LosslessBench 则衡量前端、创作、Agent、代码、安全等真实任务的质量。三层契约不同，接受率高也不意味着质量一定不变。</p>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>08 · 为什么开启 EAGLE-3 后答案可能变长？如何定位？</strong></summary>
<p><strong>参考回答：</strong>理论上严格 SD 不应系统性改变输出长度分布。实际 Verify 将 S 从 1 扩为多个位置，改变 GEMM、Attention 和 Reduce 的形状，舍入差异可能翻转接近的 Logit；若 EOS 或思考结束标记发生变化，整个生成轨迹也会变化。也要排查采样、拒绝验证、停止条件及状态提交。先做固定版本同精度 Greedy A/B，检查首个分叉 Token、同前缀 logits、EOS 与输出长度，再对照实际 Batch 和支持的 Batch Invariance 路径。随机采样需要比较多次样本的分布，不能只比较同 seed 的单个答案。</p>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>性能、调度与压测</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>09 · 为什么接受率高不一定快？K 越大越好吗？</strong></summary>
<p><strong>参考回答：</strong>单请求近似 Speedup=E[A]×T_AR/T_step，A 是每轮有效提交量。K=3→7，使常见固定窗口 Verify 从 4→8 个位置；GEMM 可提高权重复用，但进入计算受限区后耗时增加；多 Query Attention 可能跨越 Tile 边界，MoE 通信和临时状态也可能增大。接受前缀的生存概率随位置递减，所以应扫描 K、并发和上下文找工作点。</p>

</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>10 · 为什么低并发能获得数倍加速，而高并发往往只有有限收益？</strong></summary>
<p><strong>参考回答：</strong>Decode 通常是 S=1，低并发下 GEMM 的 M≈B，权重访存难以摊薄；投机验证把每条请求的 S 扩展为多个位置，利用尚未充分使用的算力。Continuous Batching 则扩大 B，两者都增加一次模型调用处理的有效位置数。高负载时计算、历史 KV 读取、MoE 通信及显存容量可能趋于饱和，额外验证会挤占真实请求资源。此前压测观察到低并发数倍、千级客户端并发约 1.x 倍的收益量级，但不是普适结论。Dynamic SD 可按实际 Batch 调 K，Adaptive Verification 则按候选前缀存活概率和硬件预算裁剪验证。应结合 Coverage、真实提交长度、完整 step time、有效吞吐和 SLO 判断。</p>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>11 · DSpark 的 SPS、Confidence 和 Compact Verify 如何配合？</strong></summary>
<p><strong>参考回答：</strong>Confidence 给出条件接受概率，累乘为前缀存活概率；SPS 是实测的不同验证规模下每秒 step 数。调度器用期望有效提交量乘 SPS 估计吞吐，给每条请求选择验证长度，Compact Ragged 按有效长度打包。TP 计划、Graph bucket、metadata 和 Kernel 的契约必须一致。</p>

</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>12 · PD 分离为什么单压 Decode？Fake Decode 的接受长度怎么用？</strong></summary>
<p><strong>参考回答：</strong>Fake Decode 模拟请求长度、KV 占用和 Decode 执行压力，隔离真实 Prefill 与 KV 传输成本。由于缺少真实语义一致 KV，草稿接受率不能代表生产请求；模拟接受长度是在受控提交量下评估容量、TPS、TPOT，不是评估模型预测准确率。必须核对实际输出长度、停止条件与测试口径。</p>

</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>13 · 怎么设计投机解码性能实验？</strong></summary>
<p><strong>参考回答：</strong>以相同 Target、模型精度、并行策略、Graph 与数据为 baseline，关闭/开启 Spec 配对；扫描 K、ISL/OSL、并发、真实 running batch，记录 Draft latency、Verify step time、实际接受/提交量、TPS、TTFT/TPOT、显存、成功率和 SLO Goodput。先 nsys 定位关键路径，再用 microbench/NCU 分解具体 Kernel；不直接用随机输入或 fake acceptance 代表业务接受率。</p>

</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>项目与技术趋势</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>14 · MiniCPM-o 为什么训练了 DSpark，后来又考虑 N-gram？</strong></summary>
<p><strong>参考回答：</strong>冻结 Qwen3-8B Target，提取多层 Hidden，离线缓存后以 GPU DP8 适配 Draft；独立文本接收长度提升，Ascend 独立 k2/k3/k7 加速分别约 1.87×/1.80×/1.75×。全双工短 Chunk、视觉/语音阶段和状态一致性改变端到端关键路径；最终实时配置未启用 Thinker DSpark，N-gram 是低开销备选，未确认它解决了所有精度或同步问题。</p>
<figure style="margin:12px 0"><a href="/assets/posts/speculative-minicpm-training-serving.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-minicpm-training-serving.svg" width="100%" alt="面试复习示意图" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>15 · Hybrid Attention 的 speculative rollback 和 ReaDy 是什么？</strong></summary>
<p><strong>参考回答：</strong>普通 KV 可回收未接受后缀；KDA/GDN 原地更新的 Recurrent State 须恢复接受边界或 replay。ReaDy 在并行 Backbone 和顺序 Head 基础上读取 Target 已提交的 Recurrent State，提高 Draft 的上下文信息量；不是所有生产后端都已有支持。</p>

</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>16 · DFlash2/DSpark 会像 MTP 一样原生内置吗？</strong></summary>
<p><strong>参考回答：</strong>很可能出现更多随官方 checkpoint 发布的并行 Drafter；DeepSeek-V4-Flash-0731 已附带投机模块。但随 checkpoint 交付、共享权重与预训练联合优化是不同概念。是否替换 MTP 要看质量、额外显存、低/高并发收益、训练与 Runtime 兼容性，不能以单场景的加速倍率做普遍判断。</p>

</details>
</div>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>一分钟完整口述</strong></summary>
<p>投机解码的核心是 Draft–Verify–Commit，先低成本生成候选，再由 Target 一次并行验证，减少完整模型的串行 Forward。候选来源可以是历史检索（N-gram/Suffix）、原生预测模块（MTP）、Target 特征（EAGLE），也可以是整块并行和半自回归 Drafter（DFlash2/DSpark）。我在 SGLang 做过 DSpark 和 Fake Decode 压测、SPS/Compact Verify 与 CUDA Graph 的正确性排查，也使用 DeepSpec 对 MiniCPM-o 的 Qwen3-8B Backbone 做过离线特征缓存与 Draft 训练。实际收益不能只看接受率，而要看每轮提交量、Draft/Verify 的关键路径、GEMM/Attention、通信、显存和 SLO。算法最后必须落实到正确而高效的 Runtime 执行。</p>
</details>
</div>
</details>
<!-- infra-review-end -->


<div class="focus-lead">
  <p>投机解码并不是小模型替代大模型，也不是所有未来 Token 都在一轮中被无条件生成。它是<strong>低成本提出候选、目标模型验证、提交有效前缀，并维护运行时状态一致性</strong>的一套执行机制。</p>
</div>
<nav class="focus-jumps" aria-label="快速跳转">
  <a href="#part-i">基本原理</a><a href="#part-ii">算法路线</a><a href="#part-iii">Draft 训练</a><a href="#part-iv">Runtime 与硬件</a><a href="#part-v">项目案例与压测</a><a href="#part-vi">原生内置趋势</a>
</nav>

本文是对已有 [DSpark SPS 与 CUDA Kernel 竞态排障](/blog/2026/11/24/dspark-sps-runtime-correctness/) 的补充，而不是替代。上一篇重点在实际故障和 Correctness；这里先把不同投机解码方法放入统一的模型、训练、运行时和性能体系。文中示例除特别注明外均为分析模型，非实测；框架支持随版本、模型与后端变化，不能从论文直接推导部署兼容性。

<div class="focus-kicker">01 / DRAFT AND VERIFY</div>
<h2 id="part-i" class="focus-chapter">为什么普通 Decode 慢，投机解码却可以并行？</h2>

### 1. 自回归的串行依赖

普通 Decoder-only LLM 对已知前缀 x₁…xₜ 计算下一个 Token 的条件分布。第 t+2 个位置要依赖第 t+1 个位置，因此不能把多个未知 Token 当作相互独立的分类任务。低并发 Decode 中，每轮可能为很少的 Token 读取大量权重及历史 KV，算力常未充分利用。高并发和长上下文则可能分别受 GEMM、Attention 或通信限制，不能一概说 Decode 永远是 Memory-bound。

Prefill 与 Verify 看起来相似：输入已经给定，可以在因果 Mask 下并行计算多个位置。投机解码先猜出一个候选序列，再把这个序列作为已知输入给 Target 计算条件分布。这不会消除真实生成序列的因果约束，但可减少串行执行完整 Target Forward 的次数。

<figure class="technical-figure">
  <a href="/assets/posts/speculative-verify-commit.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-verify-commit.svg" width="100%" alt="Draft 候选、Target 验证、首个拒绝边界、提交及状态维护" loading="lazy" decoding="async"></a>
  <figcaption>图 1 · Greedy 验证示意，第三个候选被拒绝，后续候选失效；不是实际 Token Trace。<a href="/assets/posts/speculative-verify-commit.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

### 2. Greedy 验证与无损随机采样

假设 Draft 提出 K 个候选。Target 一次计算对应位置的条件分布，Greedy 模式从第一个候选开始依次检查；首个不一致位置由 Target 修正，后续候选不再有效。若全部接受，常见算法还会从最后一个位置的 Target 分布产生 bonus token。Anchor、已提交 Token 与 Query 的计数因实现而异。

随机采样不能只看 Argmax。[Leviathan et al. (ICML 2023)](https://proceedings.mlr.press/v202/leviathan23a.html) 的经典无损投机采样算法，在相同前缀条件下，设目标分布为 p、Draft 提议分布为 q，对 y ~ q：

~~~text
accept_prob(y) = min(1, p(y) / q(y))
reject 后的修正分布 r(v) = max(0, p(v) - q(v)) / Σ_v max(0, p(v) - q(v))
~~~

接受贡献为 min(p(v),q(v))，拒绝后补足剩余概率质量，因此最终分布为 p。单位置接受概率为 Σ min(p,q) = 1 - TV(p,q)，这也解释了为什么 Draft 的训练目标要尽可能贴近 Target 的生成分布，而不只是提高一般语言建模准确率。

**无损是关于目标分布的保证，不是任何实现、任何配置下都能逐 Token 完全一致。** Greedy 在正确实现及数值行为一致时应保持结果一致；随机采样即使分布相同，相同随机种子也未必生成相同序列。启用近似接受策略、量化、不同 Sampling Processor、浮点误差或错误状态提交时，需单独验证正确性。对确定性检索候选、树状候选和并行 Draft，还需要与实际提议分布或验证规则匹配，不能机械套用独立 AR Draft 的公式。

#### 工程上的 Lossless：从 Token 到任务质量

2026-12-18 补充：[LosslessBench](https://lilyzh.ng/writing/losslessbench/) 把投机解码的正确性讨论从数理、代码等传统 benchmark 扩展到前端设计、长篇创作、Agent 工作流、安全判断和代码任务。它值得作为推理框架质量回归的补充，但不能把这几种「无损」混为一谈。

| 验证层次 | 想要保证的性质 | 典型检查 |
| --- | --- | --- |
| 算法无损（Distribution preserving） | 严格验证后输出分布与同一 Target 一致 | Reject sampler 的概率证明与采样统计测试 |
| Greedy 一致性 | 相同前缀、目标数值与解码规则下，输出 Token 一致 | Spec OFF/ON 的 Token ID 对照、首次分叉 |
| Batch Invariance | 对一个固定请求，改变 Batch 大小、组成或请求位置不会改变确定性结果 | 固定目标与采样设置，改变实际 Batch / 调度方式 |
| 任务质量（LosslessBench） | 加速后仍能完成真实业务的语义、功能、安全等目标 | 成功率、评审分数、可执行性、工具调用轨迹 |

前三层也不是同义词：正确的无损随机采样可以消耗不同的随机数，单个输出不一样并不能反证分布相同；而 Greedy 没有随机采样依赖，若出现分叉就要追查实际计算与验证。Batch Invariance 是一种复现性契约，不能单凭它证明 Reject Sampler 或 KV/State 回滚的正确性。

LosslessBench 报告的 Qwen3-8B 对照中，DFlash 配置相较普通 Decode 的前端与长篇创作评分下降，而 Agent 工作流评分反而升高、安全判断保持不变；例如该报告的前端指标为 54.5 → 45.5，创作指标为 70 → 30。报告还展示了同一任务下输出长度及工具调用轨迹的变化。这些是作者的特定设置与样本结果，不是本人的复测，也不是已证实的 DFlash 普遍质量下降。[作者的后续计划](https://lilyzh.ng/writing/losslessbench/) 仍包括隔离单个加速开关和测量 Token 概率变化，因此不能将差异全部归因于 Draft 权重或 Batch Invariance。

**接受率 / 接受长度只测 Draft 与 Target 的一致程度及候选利用率，不是回答的正确率。** 较低的接受长度只要被严格验证正确处理，就应增加计算成本，而不是改变理想目标分布。在经典随机接受规则、固定前缀与有效 p/q 条件下，单位置接受概率与 TV 距离相关；跨请求、跨域或经过截断的平均 AL 则不能直接当作 Target 输出分布之间的距离。

#### 为什么 Verify 可能改变 Greedy 输出，甚至让回答变长？

普通 Decode 的新增 Hidden States 近似 [B, 1, H]，典型固定长度 Verify 近似 [B, K+1, H]，实际也可能是 Ragged。GEMM 的 M、Attention Query 维度、Tile / Split-KV 选择、归约顺序乃至 MoE 路由执行路径都可能改变。浮点运算并非严格满足结合律，因此即使权重相同，实际 Logits 也可能存在细微数值差异。

~~~text
同一个有效前缀
  ├─ AR Decode:   [B, 1, H]      → logits_AR
  └─ Spec Verify: [B, K+1, H]    → logits_Verify
                          ↓
       若两个候选分数十分接近，Argmax 可能翻转
                          ↓
       后续上下文变化，EOS / 思考结束位置也可能变化
                          ↓
       文本长度、工具调用次数、任务完成情况可能分叉
~~~

这是一条可能的因果链，不是每个异常的已确认根因。若 EOS、停止标识、采样处理、Reject Sampler 或 KV/Recurrent State 回滚本身存在实现错误，也可能导致输出变长或变短。不能根据某次 EAGLE-3 输出更长就断言其算法有损，也不能默认 Batch Invariance 能覆盖所有 Verify 与 AR 的数值差异。严格采样在数学上保持完整输出长度分布（停止规则一致）；观察到跨大量请求的系统性长度变化，应将其视为待排查的回归信号。

vLLM 的[投机解码无损性说明](https://docs.vllm.ai/en/latest/features/speculative_decoding/#lossless-guarantees-of-speculative-decoding) 区分理论保证、算法测试与 Logprob 稳定性，并明确指出浮点精度与 Batch 变化可能引入差异。[Batch Invariance 文档](https://docs.vllm.ai/en/latest/features/batch_invariance/) 的目标是使确定性输出不受 Batch 大小和排列影响，代价可能是额外运行成本或禁用部分优化；该能力依赖具体版本、模型、硬件和后端，不能将一个环境变量等同于所有 Spec 路径均已验证。标准 Reject Sampler 与显式放宽接受条件的近似策略也必须分开评价。

#### 如何做可以提交给 vLLM 的 Correctness Repro？

| 对照 | 目的 | 指标 |
| --- | --- | --- |
| C1，Greedy，SD OFF vs ON | 隔离投机执行路径 | Token ID、首个分叉位置、EOS / finish reason、输出长度 |
| 相同已知前缀，AR vs Verify | 避免不同生成历史污染比较 | Target logits / logprobs、Top-2 margin、Mask / Position / KV 对齐 |
| 同一请求固定或改变实际 Running Batch、组成、位置 | 判断 Batch / 调度影响 | 输出一致率、首次分叉、数值偏差 |
| 支持时 Batch Invariance OFF vs ON，再重复以上对照 | 分离确定性计算路径影响 | 分叉是否消失，性能代价 |
| 随机采样，多 seed / 多次独立采样 | 检查输出分布与长度是否系统偏移 | Token-level 分布统计、输出长度分布、任务成功率及置信区间 |
| LosslessBench 等真实负载 | 判断质量与端到端服务影响 | 任务评分、功能通过率、工具轨迹、输出长度、每任务耗时 |

固定 Target/Draft checkpoint、框架 commit、精度、Sampling Processor、并行拓扑、Graph、Attention backend、Prompt、EOS/stop 和 max tokens；区分实际输出长度与设定最大长度。优先缩小 Greedy 的首个可复现分叉，再逐项切换变量、必要时定位验证 logits 或状态提交，最后回到跨域业务评测。提交 Issue 时附最小脚本、环境版本、首个分叉位置和可重复结果，而不是仅附一次 LLM-as-Judge 分数变化。

这也解释了为何服务评估不仅看 TPS / TPOT：若生成轨迹系统性变长，即使每 Token 延迟改善，也可能增加单请求端到端耗时和单位任务成本。**标准投机解码并不要求用质量换速度；真正的取舍发生在浮点执行、可复现性、额外验证成本或明确采用的近似接受策略上。**

### 3. 为什么 Acceptance Rate 不等于 Speedup？

约定：

- K：额外候选 Token 数，不包含 Anchor。
- L：本轮实际接受的候选数。
- A：本轮实际提交的 Token 数；经典线性验证在没有 EOS、长度限制等截断时 A=L+1。
- AR = 总接受候选数 / 总提议候选数。
- AL：平均接受长度。不同实现可能包含或不包含 Target 修正/bonus token，比较前必须确认口径。
- Coverage：以请求级 Decode 轮次为分母，实际产生非空候选的轮次占比；不能用服务端请求数或仅统计有候选的轮次替代。

例如 N-gram 在重复片段存在时可能很准，但大量轮次找不到匹配。设 C 为 Coverage，E[L | draft] 为有候选轮次的平均接受候选数，则在经典线性验证、无截断且每轮至少提交一个 Target token 的条件下：

~~~text
E[A_all] = 1 + C × E[L | draft]
~~~

因此高接受率并不保证全请求的平均推进量高。固定 K 且每轮都提出 K 个候选时，可以用 1+K×AR 换算平均提交长度；动态长度、树验证、零候选轮次与停止截断须按实测统计处理。对于树形方案，还要区分树深度、总验证节点数和最终接受路径长度。

设第 j 个候选在前 j−1 个均接受的条件下被接受的概率为 cⱼ，则：

~~~text
P(L ≥ j) = c₁ c₂ ... cⱼ
E[A] = 1 + Σ_{j=1..K} P(L ≥ j)
~~~

若条件接受概率都等于 0.75，K=7 时，预计提交约 3.60 Token，而不是 7×0.75+1。连续前缀接受使远端候选的有效收益衰减。这个乘积是条件概率的链式展开，不要求各位置独立。若仅作为教学示例取所有条件接受概率为 0.8，K=4 时 E[A]≈3.36，K=8 时 E[A]≈4.33；候选数翻倍，有效提交量只增加约 29%。新增第 j 个候选的期望贡献是前 j 个全部接受的概率，真实最优长度取决于这一收益是否能覆盖额外验证成本。

单请求简化模型：

~~~text
Speedup ≈ E[A] × T_AR / (T_draft + T_verify + T_runtime)
~~~

其中 T_AR 是关闭投机解码后的单步耗时。假设 10ms、期望提交 3.60 Token，而 Draft、Verify 和 Runtime 总耗时 14.5ms，则预计加速约 2.49×。如果总成本增加到 40ms，则约 0.90×。这些是示例，不是某个模型实测。多请求异步服务应以实际总提交 Token / wall-clock time 为准；有重叠时应使用真实关键路径耗时，避免重复相加。

<div class="focus-kicker">02 / DRAFT TAXONOMY</div>
<h2 id="part-ii" class="focus-chapter">完整技术路线：不是每种投机解码都需要小模型</h2>

<figure class="technical-figure">
  <a href="/assets/posts/speculative-draft-taxonomy.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-draft-taxonomy.svg" width="100%" alt="检索、自投机、预测头、独立网络、并行与半自回归 Draft 的分类" loading="lazy" decoding="async"></a>
  <figcaption>图 2 · 先问候选从哪里来，再问候选如何生成。分类并非互斥，也不是固定的优劣排名。<a href="/assets/posts/speculative-draft-taxonomy.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

| 方法 | 候选来源 | 典型生成方式 | 额外开销与边界 |
| --- | --- | --- | --- |
| N-gram | 当前请求历史 | Token 序列匹配 | 无额外神经网络；依赖重复 |
| SuffixDecoding | 当前/历史请求后缀索引 | 检索及自适应候选 | 索引内存、生命周期及隔离 |
| Lookahead | Target 自身的 Jacobi 迭代 | 并行更新与验证 | 不需辅助模型，但有额外 Target 计算 |
| LayerSkip | Target 浅层 | 自回归 early exit | 需要适合提前退出的模型 |
| Blockwise Parallel | 多位置预测 | 并行预测与回退 | 依赖具体预测器与评分模型 |
| Medusa / Hydra | Target Hidden + 多预测头 | 并行预测 / 条件依赖预测 | 多头训练及树验证开销 |
| MTP | 模型内置或附加预测模块 | DeepSeek 风格为条件串行 | 模块数不等于运行时 K |
| Standalone Draft / DistillSpec | 独立小模型 | 逐 Token AR；可蒸馏适配 Target | 权重、Draft KV、串行 Forward |
| PARD | 独立并行 Draft 模型 | 多位置并行 | 需要配套草稿权重与执行支持 |
| EAGLE / EAGLE-2 / EAGLE-3 | Target 特征 | AR / Tree Draft | 特征契约与树预算 |
| ReDrafter | Target 特征 + 轻量 RNN | 递推预测、候选树 | 顺序预测及树验证成本 |
| P-EAGLE | Target 特征 | 并行 Draft | 块内依赖及预测质量 |
| DFlash | Target 特征 + mask block | Block diffusion 并行 Draft | 特征投影、Draft KV、块长 |
| DFlash2 | DFlash Backbone + 动态卷积与路径选择器 | 并行候选打分、轻量路径选择 | 候选集合、选择成本及块内连贯性 |
| DSpark | 并行 Backbone + Markov Head | 半自回归 | Confidence 校准、验证调度 |
| ReaDy | Hidden + HLA Recurrent State | 状态增强半自回归 | State reader、状态读取与同步 |

### 4. N-gram、SuffixDecoding、Lookahead：无需额外神经网络

N-gram 在已有 Token 序列中查找与当前末尾相匹配的片段，并取历史片段后面的 Token 作为候选。例：

~~~text
History: ... GPU has high memory bandwidth ...
Current: ... another GPU has
Match:       GPU has
Draft:       high memory bandwidth
~~~

N 是匹配长度，K 是预测的候选长度，两者不是同一参数。找不到匹配时应回到正常 Decode；找到匹配也必须由 Target 验证。实际成本包括 CPU/GPU 检索、索引更新、数据搬运和验证。代码编辑、模板、工具调用或重复文本可能受益，不代表自由创作也有高接受率。

[SuffixDecoding](https://suffix-decoding.github.io/) 将这种思路扩展到后缀索引，可以利用当前及先前请求的重复序列，自适应决定候选长度与分支。它与 RadixAttention 的区别很重要：Radix Cache 查找过去已计算的前缀 KV，Suffix 查找可能的未来 Token。前者优化 Prefill，后者优化 Decode，二者可以共存。跨请求索引还须遵守租户隔离、数据保留与内存预算。

[Lookahead Decoding (ICML 2024)](https://proceedings.mlr.press/v235/fu24a.html) 则借助 Target 的并行 Jacobi 更新产生和积累候选 N-gram，在同一模型执行中安排预测与验证。它不需要独立 Draft 网络或外部检索库，但增加了 Target 计算，收益取决于可用算力和验证效率。它和纯历史检索不是同一算法。

### 5. 主模型自己 Draft：LayerSkip、Medusa 和 MTP

[LayerSkip](https://arxiv.org/abs/2404.16710) 将浅层作为 Early Exit Draft，使用剩余层验证并修正，并尽可能复用已经计算的中间结果。专门的 Layer Dropout 与 Early Exit 训练使中间层输出具备预测能力。任意原始模型直接截断若干层并不能保证候选质量。

[Medusa](https://arxiv.org/abs/2401.10774) 通过额外的并行预测头，从同一 Target Hidden State 预测不同的未来位置，可构造 Tree Attention 候选。经典独立预测头不显式以刚采样的前一未来 Token 为条件，因此远端预测的条件依赖相对弱。Medusa 头可以后训练添加，某些验证策略是近似的，不能把整个方法无条件称为严格分布无损。

MTP（Multi-Token Prediction）首先是一类训练目标，随后也可以为推理提供 Draft。早期 [Blockwise Parallel Decoding (2018)](https://proceedings.neurips.cc/paper_files/paper/2018/hash/c4127b9194fe8562c64dc0f5bf2c93bc-Abstract.html) 已探索多位置并行预测和回退；[DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437) 采用的是具有显式顺序依赖的 MTP 模块，而不是简单复制多个相互独立的 LM Head。

~~~text
h_t = Target Backbone(x_1 ... x_t)             [B,H]
x_{t+1} = sample(Shared Head(h_t))
e_{t+1} = Embedding(x_{t+1})                   [B,H]

MTP input = concat(RMSNorm(h_t), RMSNorm(e_{t+1}))  [B,2H]
z = Linear(MTP input)                         [B,H]
h'_t = MTP Transformer Block(z)                [B,H]
p_{t+2} = Shared Output Head(h'_t)              [B,V]
~~~

这是单位置推理的概念 Shape；训练中各位置可以并行执行 Teacher Forcing，Transformer Block 仍有自身的序列/位置与状态约束。主模型监督 xₜ₊₁，MTP 额外监督更远位置；通常将附加 Loss 加权与原始 NTP Loss 共同优化。推理时可不使用该模块，或者将其作为 Drafter。已训练 MTP 模块的数量、运行时递归步数、实际候选长度、每轮提交 Token 数是四个不同的概念。某些 Runtime 可递归复用一个 MTP 模块，但是否支持及是否有收益需要检查 checkpoint 和实现。

MTP 与 Medusa 的关键区别，不是“都有多个头”，而是 DeepSeek 风格 MTP 在每一步显式结合前一 Token 和 Hidden State，Medusa 经典预测头则并行读取同一状态。[Hydra](https://arxiv.org/abs/2402.05109) 在 Medusa 预测头基础上引入显式顺序条件依赖，是理解并行预测与自回归依赖取舍的早期参考。

### 6. 独立 Draft 与 EAGLE 系列：从 Token 到特征条件预测

经典 Standalone 方案利用独立的小语言模型逐步生成 K 个候选，通常需要兼容 Tokenizer/Vocabulary（不同 Tokenizer 的实现需要额外对齐）。独立 Drafter 可能有独立 KV、Embedding、LM Head 和权重搬运；优势是可单独训练、部署和选择模型。

EAGLE 将 Target 已有的高层 Hidden Feature 引入 Drafter，降低从 Token 序列重新建模的成本。EAGLE-2 动态构建更有价值的候选树；[EAGLE-3](https://arxiv.org/abs/2503.01840) 使用融合的多层特征、直接 Token 预测与 training-time test，减少训练和推理分布差异，不再要求下一步特征必须拟合 Target 高层特征。虽然候选树同一深度的节点可并行，沿同一路径的 Draft 仍有串行依赖。

[ReDrafter](https://arxiv.org/abs/2403.09919) 则用 Target Hidden 驱动轻量 RNN 草稿模型，利用蒸馏训练与候选树验证减少重复前缀计算。它与后来的 DSpark 一样关注如何保留序列依赖而控制 Draft 成本，但并非同一架构。

Tree Verify 的核心是 Mask 只允许候选节点读取自己的祖先路径及真实前缀，不能读取兄弟分支的未来信息；运行时需要构建 Tree Position、Parent、KV Slot 和最终接受路径的映射。树节点数量与最深预测长度不相等。

### 7. P-EAGLE、PARD、DFlash：并行生成整个 Block

P-EAGLE 是 EAGLE 系列的并行 Draft 思路；[PARD](https://docs.vllm.ai/en/stable/features/speculative_decoding/parallel_draft_model/) 则代表独立 Draft 模型的并行预测路线（相关配置随 vLLM 版本变化）。[vLLM 的并行 Draft 综述](https://vllm-project.github.io/2026/07/28/speculators-parallel-drafting.html) 将其与 DFlash、DSpark 一起比较。经典自回归 Drafter 要执行多轮 Forward；并行 Drafter 希望用一次重型 Forward 产生多个未来位置的候选。

[DFlash](https://arxiv.org/abs/2602.06036) 使用轻量 Block Diffusion Drafter，结合 Target 辅助特征与待预测块的 Mask Token，一次生成多个候选位置。SGLang 的相关工程实践使用 Target 特征投影/KV injection，并维护 Draft 侧的上下文访问。并行生成不等于 Target 被换成 diffusion 模型，也不意味着无需 Target Verify。

~~~text
Target auxiliary hidden features → projection / context KV
                                  ↘
anchor + masked positions → lightweight block drafter
                                  ↓
                  logits at candidate positions
                                  ↓
                       target verification
~~~

DFlash 的 Block Size 与 Anchor 计数因具体实现而异。一次 Block Forward 降低了顺序 Draft 成本，但块内采样出的实际 Token 未必能及时反馈给同一轮后续位置，这正是半自回归路线试图改善的地方。参考 [SGLang DFlash / Spec V2](https://www.lmsys.org/blog/2026-06-15-next-generation-speculative-decoding-dflash-v2/)。

#### DFlash2：不要为了块内依赖重新串行执行重型 Draft

[DFlash 2: Keep Drafting Parallel](https://inco.ai/blog/dflash2/) 在 DFlash 的一次 Block Forward 基础上增加了两项设计：

- **Grouped Dynamic Convolution**：在 Draft Backbone 内进行局部信息交互，改善块内后续位置的预测。
- **Low-rank Path Selector**：保留每个位置的多个候选，通过低秩评分表达相邻 Token 的匹配关系，再选择一条连贯的候选路径。相邻关系可以并行打分，不需要再次执行完整 Backbone 或 LM Head；最终沿路径选择仍有较轻的顺序操作。

DFlash2 不是让 Target 验证变成扩散生成，亦不是把所有候选树节点都提交给 Target。其目标是低成本提高有效前缀长度，仍由正确的 Target Verify 决定最终提交。参见 [SpecForge DFlash2 架构说明](https://sgl-project.github.io/SpecForge/concepts/DFlash2.html)；它沿用 DFlash 的特征采集和训练策略，DFlash2 是 Draft 架构的变化。

<figure class="technical-figure">
  <a href="/assets/posts/speculative-parallel-drafting.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-parallel-drafting.svg" width="100%" alt="MTP 串行条件预测、DFlash2 并行候选与路径选择、DSpark 并行 Backbone 与轻量顺序 Head" loading="lazy" decoding="async"></a>
  <figcaption>图 2a · 三类 Draft 的依赖结构示意。Target Verify 仍是共同后续阶段。<a href="/assets/posts/speculative-parallel-drafting.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

### 8. DSpark：半自回归与硬件感知

[DSpark](https://arxiv.org/abs/2607.05147) 不是完全串行，也不是完全并行。它将成本较高的 Backbone 并行运行，得到各位置基础 Logits，再由轻量 Markov Head 按前一个采样 Token 修正下一位置：

~~~text
parallel backbone → base logits g_1, g_2, ... g_K
y_1 = sample(g_1 + correction(previous_token))
y_2 = sample(g_2 + correction(y_1))
...
~~~

该伪代码仅表示依赖关系，具体 Head、Anchor、温度和张量布局由模型实现决定。真正有创新价值的是将重型计算与廉价顺序条件拆开，使候选质量与 Draft latency 可以同时优化。

Confidence Head 预测每个位置的条件接受概率，累乘得到前缀存活概率。SPS（Steps Per Second）则建模不同验证规模下的硬件 step rate；目标是让有限的 Target Verify 预算获得更多期望提交 Token。

~~~text
R: 活跃请求数
l_i: 第 i 个请求额外候选验证数
V = R + Σ_i l_i                  # 简化的验证位置总数
tau = R + Σ_i Σ_{j=1..l_i} P(L_i ≥ j)
objective ≈ tau × SPS(V)
~~~

Ragged Verify 可以为不同请求选择不同长度，比统一固定 K 更灵活；实际还受到 Graph Bucket、Padding、GPU/NPU 架构、并行拓扑、调度时序与通信的约束。详细 SPS profiler、真实故障与 Kernel Correctness 见 [DSpark 专题](/blog/2026/11/24/dspark-sps-runtime-correctness/)。

#### 从算法到工程选型

| 路线 | 草稿计算 | 块内依赖 | 验证策略 |
| --- | --- | --- | --- |
| DeepSeek 风格 MTP | 附加模块条件预测，多步时通常串行 | 上一步 Token 与 Hidden | 取决于 Runtime |
| EAGLE-3 | 轻量特征条件 AR | 路径内条件依赖 | Linear/Tree Verify |
| DFlash | 一次重型 Block Forward | 未完全利用同轮实际采样 Token | 取决于 Runtime |
| DFlash2 | 一次重型 Block Forward + 轻量选择 | 动态卷积 + 相邻候选评分与路径选择 | 取决于 Runtime |
| DSpark | 一次重型 Block Forward + 轻量顺序 Head | 前一 Token 条件修正 | 可用 Confidence + SPS 自适应验证 |

不要将“候选产生方式”“是否随 Target 权重交付”“是否采用动态验证预算”混作同一个维度。N-gram、Suffix 等没有额外神经网络的方法依然可能在重复任务和资源受限环境中更合适。

### 9. ReaDy：从 Hidden State 到 Recurrent State

[ReaDy](https://arxiv.org/abs/2610.20503) / [StartLuxLabs/ReaDy](https://github.com/StartLuxLabs/ReaDy) 面向 Hybrid Linear Attention（HLA）模型，在 DSpark 风格的并行 Backbone 和顺序预测头基础上，用轻量 reader 从 Target 的 Recurrent State 中为不同位置获取动态上下文。其两阶段适配涉及 reader 与 Drafter 的训练。

这里的 Recurrent State 不是每 Token Hidden State 的另一种名字，而是 KDA/GDN 等递推层保留的历史状态。它的固定形状状态具有不同的存储、读写与恢复语义；让 Draft 使用这些状态可能提高预测质量，但也引入数据读取、跨 Rank 布局与一致性成本。不能由论文设计直接断言已经支持 Kimi K3 的所有生产 Backend，也不能认为状态增强的额外访存必然划算。相关内存模型见 [Attention 专题](/blog/2026/11/19/attention-from-gqa-to-kimi-k31/) 和 [Hybrid Runtime State Transfer](/blog/2026/12/07/hybrid-runtime-state-transfer/)。

<div class="focus-kicker">03 / TRAINING AND DATA</div>
<h2 id="part-iii" class="focus-chapter">Draft 是怎么训练出来的？</h2>

### 10. Draft 训练不同于给 Target 做 SFT

MTP 可在 Target 原始训练中联合优化；独立 Draft 或特征条件 Draft 可以冻结 Target，训练小模型或附加模块。N-gram、Suffix 不需要神经网络训练，LayerSkip 则需要支持提前退出的权重。模型结构、训练目标、候选生成策略和验证方式是不同的研究维度。

[DistillSpec](https://arxiv.org/abs/2310.08461) 通过知识蒸馏让 Drafter 更贴近 Target 分布，以提高接受效率。具体训练可能采用 CE、KL/其他蒸馏损失、对不同位置加权、Markov Head Loss 或 Confidence Loss；不能给所有方法套用相同的损失函数。

| 工具体系 | 角色 |
| --- | --- |
| [SpecForge](https://github.com/sgl-project/SpecForge) | Draft 训练框架，支持多种策略与特征采集方式 |
| [DeepSpec](https://github.com/deepseek-ai/DeepSpec) | DeepSeek 的 Draft 训练、适配与评测工具及相关权重 |
| [TorchSpec](https://github.com/lightseekorg/torchspec) | PyTorch-native Draft 训练基础设施 |
| [AngelSpec](https://github.com/Tencent/AngelSpec) | 多架构 Draft 训练与分离式流水线 |
| [ASpec](https://github.com/inclusionAI/ASpec) | 高吞吐 Draft 训练框架 |

这些是训练基础设施，不是与 DFlash、DSpark 同层次的 Draft 算法。具体兼容矩阵以对应版本和模型配置为准。

### 11. Online Teacher vs Offline Teacher Feature Cache

| | Online / coupled | Offline feature cache |
| --- | --- | --- |
| Target 特征 | 训练时生成 | 预先抽取并持久化 |
| 数据复用 | 通常需要重新前向或服务化缓存 | 同一特征契约下可反复读取 |
| 成本 | Teacher GPU 计算与调度 | 存储容量、D2H 和数据读取 |
| 适用 | 数据动态变化、在线蒸馏 | 固定 Target / 数据下快速迭代 |
| 约束 | Teacher/Student 资源匹配 | 版本、层号、Tokenizer、位置与格式一致 |

若取 L_f 层 Hidden，每层 H 维、每个元素 b 字节、总 token 数 N：

~~~text
feature bytes = N × L_f × H × b
~~~

例如 5 层 × 4096 × BF16 对应每 Token 40 KiB；约 214.5 万 Token 的纯特征约 81.8 GiB。实际缓存还包含 Token、位置、Rollout、其他训练字段与存储开销。这里的 Hidden 是模型中间 Activation 被持久化后的训练数据，不是 Attention KV Cache。

训练数据质量要结合 Target 的真实生成分布、应用任务与位置难度。离线 AL/AR 改善只是候选质量指标，最终还需要实际推理端口、精度与设备性能回归。

<div class="focus-kicker">04 / RUNTIME AND HARDWARE</div>
<h2 id="part-iv" class="focus-chapter">为什么投机解码最终是一个 Runtime 问题？</h2>

### 12. 从 B×S×H 到 Verify 的 Token Layout

B 是活跃请求数，S 是每请求输入长度，H 是 Hidden Size。未分块的等长 Prefill 约处理 B×S 个位置；普通 AR Decode 约处理 B 个位置；简单线性投机验证若包含每请求一个 Anchor 与 K 个额外位置，则约 B×(K+1) 个位置；Ragged 约 B+Σ K_i；树状布局按真实候选节点计数。具体实现可能使用不同的 Anchor-first 计数、缓存边界及 Graph Padding。

这会同时改变 GEMM 的 M 维度、Activation 容量、MoE Router、专家 Dispatch/Combine 数据量、Attention Query 长度和工作区预算。因此发生在 Decode 阶段的 Target Verify 可能调用 Extend/Prefill 型 Attention Kernel，并不是只重复运行普通单 Token Decode。

| 模块 | 投机路径额外契约 |
| --- | --- |
| Scheduler | 请求各自的候选长度、EOS、Token Budget、并发 |
| CUDA / ACL Graph | Bucket、有效长度、预分配 buffer、metadata 刷新及 fallback |
| Target KV | 临时位置、提交边界、无效页回收 |
| Draft KV / Feature Cache | 新接受状态与下轮预测同步 |
| Recurrent State | 不能仅截断长度；恢复正确 checkpoint 或 replay |
| MoE / EP | Verify Token 规模、Rank 容量、All-to-All、Padding |
| TP / DP-A / DCP | 同一并行组的计划一致性、历史分片与元数据 |
| PP / PD | Hidden / KV / Hybrid State 传输、首轮 Draft 初始化 |
| Omni | Token、Hidden、position、控制标识、语音 chunk 的一致提交 |

普通 KV 可通过逻辑有效长度和分配器管理拒绝的后缀；KDA/GDN 的 Recurrent State 会被后续输入原地更新，不能仅改变 token count 就恢复历史。实际实现可使用中间状态 checkpoint、临时状态、接受边界选择或 replay。Prefix Cache、PD 迁移和 speculative rollback 应分别验证。

### 13. 显存、硬件与并发的耦合

~~~text
HBM budget =
  target resident weights + draft weights
  + target KV / recurrent state
  + draft KV / feature buffers
  + activation / workspace / communication buffers
  + graph pools + other runtime allocations
~~~

逻辑张量容量不是 allocator 的 reserved memory，也不一定是峰值。MoE 的 Top-K 改变每轮专家计算和逻辑动态数据量，不会自动减少所有专家的常驻权重；EP/TP 分布、Buffer 预分配、路由偏斜及融合影响实际每 Rank 峰值。参见 [FFN / MoE Activation 专题](/blog/2026/11/20/ffn-swiglu-deepseekmoe-megamoe/)。

低并发时 Verify 往往能摊薄权重访存，增加每轮提交数量；高并发时原有 Batch 已使设备接近计算、通信或带宽上限，Verify 可能显著增大 step time，而且 Draft 权重和状态可能挤占 KV capacity，从而降低最大有效并发。

这与此前 P/D 压测的认识一致。Decode 的三个基本方向是：提高实际 running batch B、提高每轮平均提交 A、降低 step time。CUDA Graph 是基础机制但其覆盖与开销也需要调优。

**Continuous Batching 与投机解码实际上从两个维度提升 Decode 的算术强度。** 普通 Decode 的 S≈1，增加活跃请求 B 可以在同一次 GEMM 中分摊权重读取；投机解码则增加每请求的验证位置 S≈K+1，让 GEMM 的 M 维从约 B 变为约 B×(K+1)。两者并非完全等价：新增候选可能被拒绝，而真实请求位置通常会产生有效输出；Attention 的历史 KV 访问、MoE 路由与通信也受形状和上下文影响。

此前压测观察到，单并发能够取得数倍加速，而千级客户端并发下收益常收窄至 1.x 倍量级。这里是定性经验，不是统一硬件、模型与工作负载下的完整复测报告，也不能把客户端并发数直接当作 GPU 的 running batch。高并发场景需记录实际在跑的序列数、每轮有效位置数、KV 容量以及抢占/重算；如果草稿权重、KV 或临时状态减少了可接纳的请求，单请求 TPOT 即使改善，系统吞吐也可能变差。

~~~text
Output TPS ≈ B × E[A] / T_step
~~~

不规则、异步执行时应使用所有请求的实际提交量和真实经过时间，不能把单请求 TPOT 与集群吞吐混为一谈。追求的是满足 TTFT/TPOT SLO 的最大 Goodput 和较低单位成本，不是单独最大化接受率。

#### 草稿越长，验证为什么未必更划算？

在固定窗口的线性验证实现中，若 K 不含 Anchor，K=3 → 7 会使每请求验证位置数由 4 → 8。单请求在低并发时可能更充分地重用模型权重，但候选增加也同时改变了 Target 的实际计算形状。

| 成本项 | K 增大后的变化 |
| --- | --- |
| GEMM | 增大 M 维，最初摊薄权重访存；进入计算受限区后，继续增加位置会提高执行时间。 |
| Attention | 多 Query 可重用历史 KV；若 Query 维填满所用 Kernel 的计算 Tile，进一步增加位置可能带来更多计算波次。长上下文需尤其关注 KV 访存。 |
| MoE / EP | 路由、Dispatch、Combine 和 All-to-All 的有效数据规模可能增加，具体取决于路由和并行布局。 |
| Memory / Runtime | 更多 Draft/Verify 状态、Activation、KV 临时槽及 Graph 工作区可能压缩可承载请求数。 |
| 有效输出 | 接受必须是连续前缀；远端位置的实际提交概率递减，K 增大不会必然线性提高提交量。 |

这不是说 K=3 一定比 K=7 好；K 的最佳值需要结合并发、上下文、模型和 Kernel 测量。DSpark 的 confidence-scheduled verify 正是针对额外位置的边际收益做预算选择。

一个可复用的选点原则是：比较增加 K 前后的有效提交量与完整关键路径耗时，只有提交量的相对增幅超过轮耗时的相对增幅，单请求速度才会继续提高；多请求场景还需要看 B 与 SLO Goodput 是否受到影响。

面试时应从端到端 TPS / TPOT 先定位瓶颈，再用 Nsight Systems 看 Draft、Verify、Attention、通信的关键路径；针对选定 Kernel 用 Microbenchmark / Nsight Compute 测形状变化、算术强度与实际耗时，不宜将某个固定 Tile 大小当成所有后端的阈值。

#### 从固定 K 到运行时自适应预算

| 策略 | 决策粒度 | 关注点 |
| --- | --- | --- |
| Static SD | 全局固定 K | 简单，适合稳定工作点；负载改变后可能不再最优 |
| Dynamic SD | 当前 Batch 的活跃序列数 | 低负载给更多候选，高负载按配置缩短 K，必要时回退普通 Decode |
| Adaptive Verification | 每个请求、每个候选位置 | 按前缀存活概率和当前验证预算裁剪低收益位置 |

[vLLM Dynamic Speculative Decoding](https://docs.vllm.ai/en/latest/features/speculative_decoding/dynamic_speculative_decoding/) 文档中的 `num_speculative_tokens_per_batch_size` 用区间表配置 Batch 大小与 K 的映射；它是负载感知的候选长度策略，区间应由实际压测决定，而非通用阈值。[Adaptive Verification](https://docs.vllm.ai/en/latest/features/speculative_decoding/adaptive_verification/) 则根据各位置累计接受概率在全局预算内选择验证位置。DSpark 的 Confidence 和 SPS 将类似的决策进一步联系到请求特征和实测硬件 step rate（见第 8 节）。

要区分减少 Draft 长度和只裁剪 Verify：后者未必能节省已经执行的 Draft 成本。实际版本、并行方式、Graph 与支持的方法组合应查安装版本的文档和启动校验，不直接套用跨版本的参数配置。

#### 量化、上下文与流式输出的边界

- **量化**：只量化 Draft，在验证与采样满足正确性条件时不应改变 Target 所定义的分布，但可能改变接受情况和耗时；量化 Target 则改变数值基准，应与同一量化 Target 的 spec OFF 对照。对读取 Target Hidden 的 EAGLE/MTP 等方法，还应检查特征分布变化。量化降低权重流量后，原本可由投机摊薄的访存成本也可能变少，两者收益不应直接相乘。
- **上下文与容量**：历史 KV 越长，普通全注意力每个验证 Query 的 Attention 工作量越大；有效 KV 复用会降低实际读取增量，但临时候选 KV、Draft cache、Graph buffer 或 Hybrid Recurrent State 仍可能压缩容量。长上下文不等于必无收益，应检查真实后端、显存峰值及抢占。
- **流式输出**：一次提交多个 Token 可降低平均 TPOT，但同轮输出可能集中到达；下一轮的 Draft/Verify 又可能带来更明显的间隔。语音等实时场景需要同时观察 chunk 级延迟、ITL 尾分位以及端到端体验，而不只看平均值。

### 14. 运行时参数如何读？

| 参数概念 | 含义 |
| --- | --- |
| speculative method / algorithm | 选择 Drafter 与执行路径 |
| draft checkpoint | 与目标模型匹配的附加权重（如需要） |
| num_steps | 递归预测步数；并行 block 方法可能固定为 1 |
| draft tokens / block size | 最大候选或验证窗口；是否包括 Anchor 视实现 |
| eagle top-k | 候选树分支宽度，不是 MoE Router Top-K |
| running requests / max-num-seqs | 实际/配置的并发容量 |
| graph batch / verify tier | 设备图执行的预捕获规格 |
| confidence / SPS / adaptive budget | 自适应预测与验证长度策略 |

[SGLang Releases](https://github.com/sgl-project/sglang/releases)、[vLLM Speculative Decoding 文档](https://docs.vllm.ai/en/latest/features/speculative_decoding/) 与 [vLLM-Ascend 文档](https://docs.vllm.ai/projects/ascend/en/main/user_guide/feature_guide/speculative_decoding.html) 是检查兼容性的入口。不要将 SGLang 与 vLLM 的参数一一硬映射，不要默认任意 Draft checkpoint 可用于其他 Target；也不要将 vLLM-Ascend、llama.cpp-omni、自研 NPU 端口的支持情况混用。PD/DCP/EP、量化、Graph 与 Sampling 支持需在安装版本中确认。

<div class="focus-kicker">05 / BENCHMARK AND ENGINEERING</div>
<h2 id="part-v" class="focus-chapter">从实际项目到一套可复现的评测方法</h2>

### 15. MiniCPM-o 4.5：为什么 Draft 训练很快，数据准备反而耗时？

在我的 [MiniCPM-o / Ascend 910C 项目](https://github.com/Phoenix3334/minicpmo45-ascend) 中，Target 的 LLM Backbone 为 Qwen3-8B。我使用 DeepSpec 的 DSpark 路线进行 Draft 适配，冻结 MiniCPM-o，提取 5 层 Hidden States（层号 1、9、17、25、33，按项目记录的索引约定）作为训练条件。训练采用 GPU 八卡数据并行；Stage 11 从 Stage 10 权重 warmstart。已有 Qwen3 Draft 初始化的具体 provenance 以对应训练配置为准，不将所有阶段都描述为从公开原始 checkpoint 直接开始。

<figure class="technical-figure">
  <a href="/assets/posts/speculative-minicpm-training-serving.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-minicpm-training-serving.svg" width="100%" alt="冻结 Target、离线特征缓存、GPU 数据并行训练、独立评测与 Ascend 910C 全双工部署决策" loading="lazy" decoding="async"></a>
  <figcaption>图 3 · 根据公开项目记录整理的训推链路，各数值属于不同测试阶段，不能直接合并计算全系统收益。<a href="/assets/posts/speculative-minicpm-training-serving.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

| 项目 | 公开记录 |
| --- | --- |
| 离线数据 | 4,197 样本；约 214.5 万缓存 Token |
| 特征 | 5×4096 = 20,480 维 / Token |
| Teacher Cache | 98.21 GiB；生成约 113.8 min |
| 训练 | GPU DP8；150 optimizer steps；有效 Batch 32 |
| 受控文本评测 | 644 样本；记录的 AL 3.4923 → 3.8620，约 +10.6% |
| Ascend 910C 独立文本 | k=2：1.87×；k=3：1.80×；k=7：1.75× |
| 独立多模态 | 15-frame 测试约 1.49× |
| 实时全双工 | DSpark 接入后 core RTF 3.979 → 4.460，约恶化 12%，输出碎片化 |

数据准备包含 Target Forward / Rollout、特征提取与序列化；训练本身较快，但没有分阶段计时证据时不应进一步断言某个子步骤占比最高。Stage 11 的接受长度提高，也不代表在任意请求、任意 NPU Runtime 中都更快。

上述 k=2 / 3 / 7 的独立文本结果，也直接说明增加候选长度不一定提高加速比。这里的 k 是项目对应运行时参数，不能机械等同于其他框架的 Block Size。该实验未单独隔离每个 Kernel 的瓶颈，因此只将它作为端到端选型证据。

DSpark 只优化 Thinker 的 AR Decode，不直接优化全部 Vision/Audio Encoder、Talker 或 Token2Wav。实时全双工场景的短 Chunk 使额外 Draft/Verify 成本难以摊销；仅优化局部也会受整体关键路径限制。**局部收益小与出现负收益是两个问题。** 输出碎片化可能涉及 Token、Hidden State、Chunk、KV 和 SPEAK/LISTEN 状态的提交边界，但未完成根因定位，不能简单说是训练精度差、TTS 一定不同步或者 N-gram 一定修复了该问题。

最终公开记录中 DSpark 保留为独立文本/长生成资产，最终 0.4829 RTF 的实时配置未启用 Thinker DSpark。轻量 N-gram 是后续尝试方向；其最终具体启动配置需要独立核实。多模态执行体系见 [MiniCPM-o 与 EPD/Omni Runtime](/blog/2026/12/01/minicpm-omni-multimodal-serving/)。

### 16. SGLang：从 DSpark SPS 压测到 Kernel Correctness

我在 GPU 上测试 DeepSeek-V4-Pro DSpark 的 SPS/Compact Verify 时，报告了 TP8 CUDA Graph 相关的非法显存访问（[Issue #31023](https://github.com/sgl-project/sglang/issues/31023) 与 [#33356](https://github.com/sgl-project/sglang/issues/33356)）。最终调查区分了控制面预算一致性、CUDA Graph 初始化边界及真实 Ragged 输入下的 c128 planner 共享内存竞态。

在同一 GPU session 的最小复现中，原始方案产生 13,111 / 30,000 个越界 plan，增加 barrier 或删除冗余初始化的方案均为 0 / 30,000。最终 no-init 补丁由 [PR #32467](https://github.com/sgl-project/sglang/pull/32467) 作者实现；我的贡献是报告、复现、因果对照、Kernel 验证与 Review，不是最终补丁作者。该结果仅对应公开记录的输入和运行环境，详见 [排障专题](/blog/2026/11/24/dspark-sps-runtime-correctness/)。

这个案例体现了投机解码的系统性质：算法决定的验证长度变得不规则，Runtime 将不规则性传递给调度、通信、图执行与 Kernel；原本潜伏的并发错误可能由新 Shape 触发，但触发机制不是算法本身有错。

#### Fake Decode：为什么模拟接受长度？

PD 分离测试中，Fake Decode 以虚拟 KV 交付隔离真实 Prefill 和网络传输，让 Decode 执行处于指定的输入长度、并发和 KV 容量压力下。Draft/Verify 的真实计算路径可运行，但由于没有来自真实 Prompt 的语义一致 KV，接受率不能直接用作模型能力证据。

模拟接受长度用于控制每轮提交量，回答“假定平均接受长度为 A，Decode 能提供多大 TPS/TPOT 与容量”，而不是“Draft 在真实请求里有多准”。实验应把启用投机与模拟接受设为独立变量，并核对实际输出长度（EOS/stop）、基准吞吐口径、失败率和排队情况。EAGLE 3-1-4 是历史 SGLang 测试中的步数、树 Top-K 与 Draft/Verify 窗口配置缩写，不表示每轮必然提交四个 Token；Anchor 与 bonus token 的计数按版本确认。

### 17. 一套公平的 Speculative Decoding Benchmark

| 实验维度 | 建议做法 |
| --- | --- |
| 基线 | 相同 Target、精度、硬件拓扑、版本、Graph 和并行策略；spec OFF |
| 候选 | N-gram / MTP / EAGLE / DFlash / DSpark 中选择实际支持的 checkpoint 和配置 |
| Workload | 固定 ISL/OSL、输入、Sampling、到达率；区分代码、Agent、多轮、自由生成、多模态 |
| Sweep | 并发、K、Tree Budget、Graph Bucket、SPS；记录真实 running batch |
| Draft | Draft latency、AR、AL（是否含额外 token）、Coverage、各位置 survival、额外显存 |
| Verify | Target step time、候选总节点数、实际/填充行数、Kernel & communication profile |
| Serving | Output TPS、TTFT/TPOT/ITL 分位、流式停顿、Goodput、KV 容量、抢占/重算、失败率、TCO |
| Correctness | Greedy 对照、采样分布/质量、状态提交、回滚、EOS、Graph 与多卡一致性 |

先测低并发的单请求机制，再扫描容量与 SLO 工作点。固定并发的 Closed-loop 与固定到达率的 Open-loop 应分别解释。Profile 与计时分离，多次配对 A/B；性能变化不应归因于未隔离的硬件、量化或 cache 配置差异。如果只测试 acceptance，不能推导性能；如果只测试平均吞吐，也不能证明生产可用。参见 [Benchmark 与 Token 成本](/blog/2026/11/19/benchmark-capacity-token-cost/) 和 [CI/CD 与 Agent 质量门禁](/blog/2026/11/20/from-issue-pr-to-cicd-review/)。

### 18. 面试与研究：统一成四个问题

- 候选来源：检索、主模型内部模块、独立小模型、Target 特征或 Recurrent State？
- 候选生成：串行 AR、并行 Block、树状搜索、半自回归，还是自适应混合？
- 验证与状态：是否保持目标分布，如何处理拒绝、KV、Recurrent State、异步生命周期？
- 硬件和调度：每轮提交量、Draft/Verify 成本、并发容量与 SLO 是否真正改善？

对于 EAGLE、MTP、DFlash、DFlash2、DSpark：EAGLE 主要用特征条件的 AR Draft；DeepSeek 风格 MTP 利用原生的附加预测模块；DFlash 通过 Block Diffusion 并行生成候选，DFlash2 进一步用动态卷积与轻量候选路径选择维持块内连贯性；DSpark 将并行重型计算、轻量 Markov 依赖、Confidence 与硬件感知验证预算结合起来。它们共享 Draft–Verify–Commit 的基本思路，但生成机制和验证实现不完全相同。N-gram 则说明候选来源甚至不需要神经网络。

**投机解码真正要优化的是受正确性与服务约束的单位时间有效提交 Token，而不是把 K 或接受率单独推到最大。**

<div class="focus-kicker">06 / NATIVE DRAFTING</div>
<h2 id="part-vi" class="focus-chapter">趋势：DFlash2、DSpark 会像 MTP 一样被原生内置吗？</h2>

2026-12-18 更新：我认为会有越来越多模型将与 Target 配套的 Drafter 一并发布，尤其是并行与半自回归方案，但不能直接推断它们必然替代 MTP。

目前已有实例：[DeepSeek-V4-Flash-0731](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731) 官方模型卡说明该 checkpoint 附带投机解码模块，结构与 DeepSeek-V4-Flash-DSpark 一致；[DSpark 论文](https://arxiv.org/abs/2607.05147) 亦报告了相同吞吐等级下的生产流量交互速度改善。前者证明配套模块随官方权重交付已经可行，但不等于证明该模块必然参加了从头预训练的联合优化。

需要区分三件事：**随 checkpoint 交付**、**共享 Target 的部分权重与 Feature**、**与 Target 训练目标联合优化**。它们能减少部署摩擦或改善模型适配程度，但不是同义词。

对 Infra 而言，对比原生 MTP 和配套 DFlash2/DSpark 时更关心：

- 低并发：是否降低 Draft 延迟、TPOT 和首轮初始化开销。
- 高并发：增加 Verify 负载后，是否仍能保持相同 SLO 下的吞吐与容量。
- 工程：额外权重、状态与特征接口；不同并行拓扑、Attention 后端、Graph、量化和采样支持。
- 训练：原生模块是否真正提高与 Target 的分布一致性，以及目标版本更新时适配成本。
- 业务：代码或 Agent 的重复输出能否用 N-gram/Suffix 更轻地达到收益；实时多模态能否避免额外状态同步负担。

并行 Drafter 具备降低重型 Draft 串行延迟的结构优势，DSpark 类调度又可以控制验证浪费。但模型和 workload 不同，某个场景下第三方报告的加速率不能直接当成通用排序或我的复测结果。长期可能更常见的是不同模型携带自己的投机模块，同时 Engine 根据 workload 和负载选择是否启用、采用何种方法以及验证多长。


## 2026-12-28 更新：从 BSH 张量到 MaaS 的真实收益边界

今天进一步从 MaaS（Model as a Service）的部署角度思考投机解码。此前讨论的是 GPU 如何利用多个验证位置，这次的问题是：**既然增加 Batch Size 也能提高权重复用，为什么线上服务仍然值得投入 Draft Model 的训练和 Runtime 适配？**

### B 与 S 是两种不同来源的并行性

以 Dense Linear 为例，Hidden States 的逻辑形状为 [B, S, H]，其中 B 是本轮实际活跃请求数，S 是每个请求本轮处理的新增位置数（不是历史上下文长度），H 是隐藏维度。展平后 GEMM 的 M = B × S，K = H，N 为输出维度。不规则 Verify 则应以实际打包的位置总数为准。

| 执行方式（示意） | B | S | GEMM M |
| --- | ---: | ---: | ---: |
| 普通 Decode | 4 | 1 | 4 |
| 增大普通 Decode Batch | 32 | 1 | 32 |
| 同一批请求进行投机 Verify | 4 | 8 | 32 |

<figure class="technical-figure">
  <a href="/assets/posts/speculative-maas-bsh.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/speculative-maas-bsh.svg" width="100%" alt="请求级并行 B 与验证位置并行 S 的对照，以及实际提交量与线上 SLO 约束" loading="lazy" decoding="async"></a>
  <figcaption>新增图 · 两种方式可以得到相同的 Dense GEMM M，但请求数、有效输出、Attention 与状态管理成本不同；示意而非实测。<a href="/assets/posts/speculative-maas-bsh.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

在单次权重读取占主导、暂不计 Activation 及其他访存的 BF16 GEMM 简化模型中，算术强度约为 2MHN / (2HN) = M FLOPs/Byte；增加 B 或 S 都有机会利用原先闲置的 Tensor Core。但相同 M 不意味着相同的端到端性能：增大 B 是增加真实请求，增大 S 是增加同一请求的候选位置，可能有拒绝浪费，亦改变 Attention 的 Query 布局、MoE 路由和缓存提交成本。

### 为什么不能只靠提高 B？

离线饱和压测可以主动增加客户端并发寻找最大 TPS；在线服务的实际 running batch 却受到到达率、请求长度分布、排队延迟、KV 容量、调度和 TTFT/TPOT SLO 的共同约束。不能把客户端并发、配置的最大 Batch Size 和单个 Decode Step 的实际 B 当作同一个量。

因此，MaaS 不一定一直工作在 GPU 的饱和吞吐点。在流量较低、每用户生成速度要求较高时，系统可以通过 S 从已有请求中挖掘 Token 级并行性，而不是为了填满 B 让用户等待更多请求。负载升高后，额外候选又可能与真实请求争抢计算、显存和通信预算，因此需要考虑缩短验证长度或回退普通 Decode。

不存在普遍适用的“Batch Size 20 以下开投机、以上关闭”的分界；应在不同到达率、请求长度和目标 SLO 下测出当前模型与硬件的收益区间。流式 API 还需同时观察 ITL 尾延迟：一次提交多个 Token 不代表每个输出间隔都变短。

### 算法侧的改进如何变成生产收益？

DeepSeek 风格 MTP 原生模块部署摩擦较低，EAGLE-3 利用 Target 特征进行串行 Draft；DFlash 将重型 Draft Backbone 并行化，DSpark / DFlash2 再用轻量 Token 依赖或候选选择改善长草稿的连贯性。它们的共同目标不是为了并行而并行，而是降低提出候选的成本，并增加验证后实际提交的 Token。

即使未来 Target 本身支持更强的并行生成，投机机制也未必消失。关键不是“小模型一定更快”，而是候选生成、验证及调度的总成本能否被有效提交量摊薄。若 Target 原生生成已经足够高效，额外 Draft 也可能失去优势。

用一个理想化的线性草稿模型说明 Acceptance 的价值：K=7，假设各位置在此前缀已经接受的条件下，接受概率均为 p，且每轮有一个 Target 修正或 bonus Token，则期望提交量为 1 + p + p² + … + p⁷。p 从 70% 增至 80%（提升 10 个百分点）时，期望提交量约从 3.14 增至 4.16（约 +32%）。这是概率模型的示例，不是实际 Draft 的接受率或端到端加速数据；真实位置概率、生成域、EOS 以及额外开销会改变结论。

[DSpark 论文](https://arxiv.org/abs/2607.05147) 报告在 DeepSeek-V4 生产流量中，相较 MTP-1，在相当的系统吞吐下用户生成速度提高 60%–85%。这说明评价 Drafter 不只有单请求加速倍率，也可以比较相同吞吐下的交互速度，或相同交互速度要求下的有效吞吐。该结果属于论文作者的部署条件，不是本人复测，亦不能推出 DFlash2 替换 MTP 普遍有 10% 吞吐收益。

### 从性能优化到算力成本

假设相同业务、模型质量和 SLO 下，每 GPU 有效吞吐提升 10%，且集群可线性缩容，则原来 10,000 张 GPU 的工作量理论上只需约 9,091 张 GPU，即减少约 9.1% 的 GPU 需求。这只是单位产出换算，未计入 Draft 的额外显存、训练和适配成本、冗余及流量波动。

因此评估一个新的投机方案，最好同时记录：

- 算法：各位置条件接受概率、平均有效提交长度、Coverage。
- Runtime：Draft 与 Verify 的完整关键路径、真实 B 与验证位置总数、Graph、KV/SSM 状态及额外显存。
- 服务：不同到达率下的 Output TPS、每用户 TPS、TTFT/TPOT/ITL 尾分位、SLO Goodput 与单位服务成本。

**Roofline 解释硬件上限，Microbenchmark 解释局部执行效率，真实流量下的 SLO 约束则决定这些收益能否转化为 MaaS 的算力产出。** 投机解码既是 Draft 模型的算法问题，也是运行时的计算资源分配问题；未来值得关注的是如何随负载、硬件与候选置信度动态选取投机预算，而不是仅在一个固定 Batch 上追求最高 Acceptance 或 TPS。

## 参考资料与相关笔记

- [Fast Inference from Transformers via Speculative Decoding (ICML 2023)](https://proceedings.mlr.press/v202/leviathan23a.html)
- [Blockwise Parallel Decoding (NeurIPS 2018)](https://proceedings.neurips.cc/paper_files/paper/2018/hash/c4127b9194fe8562c64dc0f5bf2c93bc-Abstract.html)
- [DeepSeek-V3 Technical Report / MTP](https://arxiv.org/abs/2412.19437) · [Medusa](https://arxiv.org/abs/2401.10774) · [LayerSkip](https://arxiv.org/abs/2404.16710)
- [Lookahead Decoding](https://proceedings.mlr.press/v235/fu24a.html) · [SuffixDecoding](https://suffix-decoding.github.io/) · [DistillSpec](https://arxiv.org/abs/2310.08461)
- [EAGLE-3](https://arxiv.org/abs/2503.01840) · [DFlash](https://arxiv.org/abs/2602.06036) · [DFlash2](https://inco.ai/blog/dflash2/) · [SpecForge DFlash2](https://sgl-project.github.io/SpecForge/concepts/DFlash2.html) · [DSpark](https://arxiv.org/abs/2607.05147) · [ReaDy](https://arxiv.org/abs/2610.20503)
- [Hydra](https://arxiv.org/abs/2402.05109) · [ReDrafter](https://arxiv.org/abs/2403.09919) · [PARD](https://docs.vllm.ai/en/stable/features/speculative_decoding/parallel_draft_model/) · [DeepSeek-V4-Flash-0731](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731)
- [LosslessBench（Lily Zhang, 2026-07-28）](https://lilyzh.ng/writing/losslessbench/) · [评测数据集](https://huggingface.co/datasets/lilyzhng/lossless_bench) · [vLLM Batch Invariance](https://docs.vllm.ai/en/latest/features/batch_invariance/) · [vLLM Reproducibility](https://docs.vllm.ai/en/stable/usage/reproducibility/)
- 性能边界补充阅读：《AIInfra推理优化(17)：投机解码的收益边界》（据提供的文章摘录整理，原始链接待核实）；[vLLM Dynamic SD](https://docs.vllm.ai/en/latest/features/speculative_decoding/dynamic_speculative_decoding/) · [Adaptive Verification](https://docs.vllm.ai/en/latest/features/speculative_decoding/adaptive_verification/)
- [vLLM Parallel All the Way Down](https://vllm-project.github.io/2026/07/28/speculators-parallel-drafting.html) · [vLLM Speculative Decoding](https://docs.vllm.ai/en/latest/features/speculative_decoding/)
- [SGLang DFlash / Spec V2](https://www.lmsys.org/blog/2026-06-15-next-generation-speculative-decoding-dflash-v2/) · [DSpark 工程实践](https://www.lmsys.org/blog/2026-07-06-dspark-sglang/)
- [个人项目：MiniCPM-o / Ascend](https://github.com/Phoenix3334/minicpmo45-ascend) · [SGLang DSpark 排障](https://github.com/sgl-project/sglang/issues/31023)

*本篇覆盖主流机制和本人相关工程经验，不是穷尽所有 2026 年论文的排行榜，也没有对全部路线做统一硬件复测。*
