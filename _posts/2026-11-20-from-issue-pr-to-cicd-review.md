---
layout: post
title: "AI Infra 的 CI/CD：从 Issue、PR 到 Agent 质量门禁"
date: 2026-11-20 09:00:00 +0800
last_modified_at: 2026-12-18 00:00:00 +0800
lang: zh-CN
summary: "从 SGLang 开源协作、GPU CI 与 Agent 门禁，到 DVC、Argo、Kubeflow、MLflow、KServe 的模型生命周期；讨论三类流水线如何共享 GPU 调度、独立评测、版本和交付基础设施，并补充 Lean / Lachesis 形式化验证。"
tags: [AI-Infra, CI-CD, SGLang, Testing, Agent, GPU, MLOps]
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 10 个问题（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">先尝试口述再展开参考回答；每组、每题均默认收起。详细推导与实验边界见原正文。</p>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>昨天面试 · 算子评测</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · 如何评判一个算子开发结果的精度和性能？</strong></summary>
<p><strong>参考回答：</strong>先回答 evaluator，而非仅 CI：锁定可信 reference、shape/dtype/layout、容差、边界输入；对照 kernel latency、带宽/FLOPs 与 profile；最后真实 serving A/B，验证分布式、Graph、稳定性与 SLO。复用现有 benchmark 不等于不需要理解裁判。</p>
<figure style="margin:12px 0"><a href="/assets/posts/cicd-test-evidence-layers.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cicd-test-evidence-layers.svg" width="100%" alt="复习示意图：cicd-test-evidence-layers" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · 你在 #43786 怎么做精度和性能验证？</strong></summary>
<p><strong>参考回答：</strong>保留 BF16 rounding 与 UE8M0 scale 布局，检查 FP8 byte、packed scale、stride，覆盖 8 种 T、2 种 G，graph replay 更新输入。最终 GPU CI 7/7；历史 GPU backport 60K/C16 input TPS +1.61%，TTFT −1.54%，最终重构未重新实测完整服务。</p>
<figure style="margin:12px 0"><a href="/assets/posts/dsv4-inverse-rope-fp8-fusion.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/dsv4-inverse-rope-fp8-fusion.svg" width="100%" alt="复习示意图：dsv4-inverse-rope-fp8-fusion" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · 怎么让 Git、Benchmark 和 Markdown 成为 Agent 优化流程？</strong></summary>
<p><strong>参考回答：</strong>固定 evaluator 与设备预算，Git 隔离候选、父代与 baseline；真实设备上 build→correctness→重复 benchmark，保存 raw log/JSON，Markdown 记录假设、结果和失败原因。按预设门禁 KEEP/DISCARD/FAIL/INCONCLUSIVE；最终由独立 CI 与人工 Review 决定合入。</p>
<figure style="margin:12px 0"><a href="/assets/posts/cannbot-kernel-search-harness.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cannbot-kernel-search-harness.svg" width="100%" alt="复习示意图：cannbot-kernel-search-harness" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>CI/CD 与工程正确性</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · 为什么 mock/一次绿色测试不够？</strong></summary>
<p><strong>参考回答：</strong>CPU unit test 适合状态机与边界；CUDA/NPU、stream 生命周期、collective、Graph 需要真实设备回归。固定失败触发条件、最小复现、对照补丁与重复运行，避免把无 fault 的不匹配 workload 当充分证据。</p>
<figure style="margin:12px 0"><a href="/assets/posts/cicd-issue-pr-review-overview.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cicd-issue-pr-review-overview.svg" width="100%" alt="复习示意图：cicd-issue-pr-review-overview" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · Model CI/CD 和 System CI/CD、Agent Harness 的区别？</strong></summary>
<p><strong>参考回答：</strong>Model CI/CD 产物是 checkpoint/模型权重，验证质量与服务兼容；System CI/CD 产物是 patch/二进制/镜像，验证数值、分布式、稳定性与性能；Harness 搜索候选但不能替代独立 gate。三者共享版本、GPU、评测及日志基础设施。</p>
<figure style="margin:12px 0"><a href="/assets/posts/cicd-model-system-agent-pipelines.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cicd-model-system-agent-pipelines.svg" width="100%" alt="复习示意图：cicd-model-system-agent-pipelines" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>2026-12-18 更新 · Lean 形式化验证与算子 CI/CD</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>06 · Lean 和 Lachesis 分别是什么？为什么选择 PTX？</strong></summary>
<p><strong>参考回答：</strong>Lean 是定理证明器和函数式语言，检查形式证明；Lachesis 用 Lean 建立 PTX 的线程、访存、同步等语义。CUDA/Triton 等会生成 PTX，所以可以在接近硬件的公开指令层研究并证明特定 Kernel 的性质，而非简单对源代码跑几次样例。</p>
<p><strong>追问要点：</strong>形式证明不等于执行 kernel，也不是 ptxas 或 GPU 模拟测试；证明针对模型和前提成立。</p>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>07 · 算子的精度测试、压力测试和形式化验证有什么区别？</strong></summary>
<p><strong>参考回答：</strong>精度测试对照 Reference 检查输出与布局；压力测试增加 Shape、并发及异步时序的观测覆盖；形式证明尝试在给定模型允许的全部执行中证明一个明确性质。真机跑很多次没有错误，不能自动推出无竞态。</p>
<p><strong>追问要点：</strong>Litmus Test 是小型硬件语义实验，不是性能 Microbenchmark；要设计能够确实触发坏结果的对照。</p>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>08 · TMA、Barrier 和 Proxy Fence 为什么涉及算子正确性？</strong></summary>
<p><strong>参考回答：</strong>双缓冲中消费者读取一个 Shared Memory 槽位，生产者异步准备另一个。复用槽位时必须确保旧读已完成；TMA 与普通线程可能走不同内存访问路径，仅有线程交接信号未必保证安全覆盖，需要根据 PTX 指令、Scope 和 Proxy 语义建立次序。</p>
<p><strong>追问要点：</strong>区别 Barrier、Release/Acquire、Proxy Fence；不要把加同步当万能修复，额外同步可能损失并行重叠。</p>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>09 · 如何把 Lean 放进 Agent 算子优化的 CI/CD？</strong></summary>
<p><strong>参考回答：</strong>我会先固定 Reference、数值容差、同步不变量和 workload；常规候选先做编译、精度及边界测试，高风险同步修改再增加按支持范围选择的证明与 Litmus Test，最后由 GPU Benchmark、Serving A/B 及独立 Review 裁决。Agent 搜索可以辅助生成证明，但不能改验收规范。</p>
<p><strong>追问要点：</strong>明确 PROVED / COUNTEREXAMPLE / UNPROVED / UNSUPPORTED，记录代码、模型、PTX 和证明版本；这是建议方案，并非已部署经验。</p>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>10 · Lean 已经证明 Kernel 正确了，为什么还要用 GPU 跑测试？</strong></summary>
<p><strong>参考回答：</strong>Lean 检查的是定理能否从模型和前提推出，不保证模型已完整描述真实硬件。新架构、PTX 到机器码的编译、未覆盖指令、数值或输入前提都可能限制证明范围。因此仍需用 Litmus Test 校准模型、用真实设备做回归，并分别测量性能。</p>
<p><strong>追问要点：</strong>形式化证明不是吞吐、延迟或跨平台兼容性的证明；不能把超时或未支持标成通过。</p>
</details>
</div>
</details>

</div>
</details>
<!-- infra-review-end -->


AI Coding 让代码生成越来越快，但在训练与推理系统中，一段代码能够编译、通过单测，并不意味着它在真实 GPU 上正确，更不意味着它能提高端到端吞吐。

参与 SGLang 的开源贡献后，我逐渐意识到：从 Issue、PR、CI、Review 到版本发布，真正贯穿始终的是一条**可复现、可追踪、可验收的证据链**。当多个 Agent 同时生成算子优化方案时，这条链路的重要性进一步上升。

> **AI Coding 扩大候选实现的生产能力；CI/CD 保障交付过程；Evaluation Infrastructure 决定我们能否可靠地判断候选实现的质量。**

本文于 2026 年 12 月 4 日、12 月 9 日、12 月 18 日更新，参考得物技术关于准入准出 Agent 的公开实践，并结合 SGLang 公开 Issue/PR 讨论训推系统的工程挑战。文中的 Agent 架构是个人设想，不代表实习所在公司的内部实现。

<p align="center"><a href="/assets/posts/cicd-issue-pr-review-overview.svg?v=20261204b"><img src="/assets/posts/cicd-issue-pr-review-overview.svg?v=20261204b" width="100%" alt="Issue、PR、CI、Review、Merge 与部署的工程协作链路"></a></p>

*图 1 · 工程协作全貌。CI 和 Review 可以并行，Merge 不等于上线。*

## 01 · 从 Issue 到上线：CI/CD 在哪里？

| 环节 | 解决的问题 |
| --- | --- |
| Issue / Reproduce | 问题是什么？如何重现？ |
| Git Branch / Commit | 变更基于哪个版本？如何追踪？ |
| PR / Code Review | 修改机制、风险及证据是否合理？ |
| CI | 自动执行构建、Lint、单测与集成回归 |
| Merge / Release | 合入目标分支，生成版本化产物 |
| CD | 持续交付或部署，包含环境验证及必要审批 |
| Observability | 监控指标、日志、定位回归并反馈 |

Git 负责版本控制；GitHub 提供协作与自动化平台；GitHub Actions 等工具负责编排 Workflow、Job 和 Runner。Runner 才是实际执行构建、测试或压测的机器。配置一个 GPU Job 并不会自动获得 GPU 资源。

CI（Continuous Integration）关注持续集成与回归；CD 可以指 Continuous Delivery（持续交付，保留发布审批），也可以指 Continuous Deployment（满足门禁后自动部署）。在 AI Infra 中，开源 PR CI 与下游镜像构建、多机部署、生产灰度往往是不同环节。

**CI 通过 ≠ Review 完成 ≠ Merge ≠ Release ≠ 生产上线。** 所有证据都应对应具体 Head SHA；环境、模型权重或依赖变化时，也要判断历史结果能否复用。

延伸阅读：[Git 官方文档](https://git-scm.com/doc)、[GitHub Actions](https://docs.github.com/en/actions)、[SGLang PR Test 工作流](https://github.com/sgl-project/sglang/blob/main/.github/workflows/pr-test.yml)。

## 02 · 为什么训推系统的 CI 更难？

传统业务同样存在复杂的分布式状态与性能风险，但在训练、推理领域，真实加速器、通信拓扑和动态负载直接参与正确性及性能的形成，验证成本更加突出。

| 维度 | 训练（Training） | 推理（Serving） |
| --- | --- | --- |
| 数值正确性 | Forward、Backward、梯度、Loss | Logits、输出误差、生成语义 |
| 系统状态 | 参数、优化器、梯度、Checkpoint | KV Cache、循环状态、Expert Load、调度 |
| 性能 | MFU、tokens/s、step time | TTFT、TPOT、吞吐、Goodput |
| 分布式风险 | Collective、并行切分、恢复 | TP/DP/EP/PP/DCP、异步执行与通信 |
| 长期验证 | 收敛、恢复、长期稳定性 | 长上下文、高并发、SLO、OOM |

单算子数值对齐不能证明长时间训练收敛；一次正常生成也不能排除 GPU 异步执行中的偶发错误。局部 Kernel 提速更不能直接等价为模型吞吐提升。

测试空间还会随配置组合膨胀：

- 模型架构、精度与量化方式；
- GPU/NPU、驱动、CUDA/CANN 和通信库；
- 并行策略、拓扑、CUDA Graph、算子后端；
- Batch、并发、序列长度、请求分布及重复次数。

假设 3 种模型 × 4 种硬件 × 5 种并行配置 × 6 个并发档位 × 4 个长度档位 × 4 次重复，就有 **5,760 次实验**。若每次占用 8 卡、运行 10 分钟，合计约 7,680 卡时，尚未计入模型加载和排队。这只是成本模型，不是实际集群数据。

因此不能让每一个 PR 都执行全量笛卡尔积。关键是识别风险、选择有代表性的测试，并明确未覆盖的适用边界。

## 03 · 四个公开 SGLang 案例：什么才算有效证据？

| 公开案例 | 风险 | 有效验证方式 |
| --- | --- | --- |
| [#35721](https://github.com/sgl-project/sglang/pull/35721) · DP Health | 共享路由状态导致偶发负载失衡 | 状态不变量、Health ON/OFF 与修复前后对照、多轮重复 |
| [#47614](https://github.com/sgl-project/sglang/pull/47614) · PP Stream | 跨 Stream Tensor 生命周期导致静默输出错误 | 真实 GPU、异步 PP 与输出正确性回归 |
| [#48404](https://github.com/sgl-project/sglang/pull/48404) · EPLB | 参数组合启动后才暴露不兼容 | 非法组合拒绝、合法组合运行、跨平台回归 |
| [#49455](https://github.com/sgl-project/sglang/pull/49455) · DCP A2A | 局部打包开销与全局收益不一致 | Kernel 数值对齐、Profiler、E2E 对照 |

### 偶发问题：一次绿色不够

DP Health 的问题来自健康检查影响用户请求的共享路由状态。只跑一次吞吐测试，很可能恰好落在正常区间。更有说服力的是隔离变量、比较修复前后与 Health 开关的交互效应，同时检查 Rank 负载和多次运行的波动。

详见 [Issue #35241](https://github.com/sgl-project/sglang/issues/35241) 与 [DP Health 排障复盘](/blog/2026/11/18/dp-health-routing-bug/)。

### 异步正确性：Mock 不能代替真实 GPU

PP Stream 修复使用 `record_stream` 告知 Caching Allocator，Tensor 的 Storage 仍被另一条 Stream 使用，从而约束内存复用时机。它本身不负责建立 Stream 间执行依赖。[Reviewer 对 Mock-only 测试的反馈](https://github.com/sgl-project/sglang/pull/47614#issuecomment-6567604516) 说明：证明 API 被调用，并不能证明真实异步竞态得到修复。

详见 [PP Stream 生命周期复盘](/blog/2026/11/18/pp-stream-lifetime-bug/)。

### 性能归因：Microbenchmark 不等于 Macrobenchmark

DCP A2A Packing 的优化减少细粒度 Triton Program 启动。公开 PR 中，目标场景下单层打包耗时约从 15.0 降到 6.9 μs，但 E2E 吞吐变化仍在当时的运行波动内。这种结果应如实报告：**局部开销下降有证据，整体吞吐提升尚无稳定证据。**

这四类问题分别对应状态不变量、真实设备语义、配置兼容性和性能归因。测试不仅是确认新实现能运行，还应证明旧缺陷能被检出、正常路径没有被误伤。

## 04 · 分层 CI：把有限的 GPU 预算用在高风险路径

<p align="center"><a href="/assets/posts/cicd-test-evidence-layers.svg?v=20261204b"><img src="/assets/posts/cicd-test-evidence-layers.svg?v=20261204b" width="100%" alt="静态检查、单测、GPU 集成测试、端到端及性能验证的证据分层"></a></p>

*图 2 · 不同测试提供不同证据，低成本测试不能代替真实设备验证。*

| 阶段 | 典型检查 | 建议触发时机 |
| --- | --- | --- |
| L1 · CPU CI | Lint、Unit Test、参数校验、Build | 每次 PR 更新 |
| L2 · Device CI | Kernel 对齐、边界 Shape、显存、CUDA Graph | 设备相关 Diff |
| L3 · E2E CI | TTFT、TPOT、吞吐、生成质量、显存 | Runtime 或性能关键变更 |
| L4 · Extended Regression | 多机、多模型、长时间、训练收敛或恢复 | Nightly、高风险变更、Release |
| L5 · CD / Canary | 真实流量、SLO、监控、回滚 | 发布及灰度阶段 |

这是建议的分层策略，并非 SGLang 或其他公司的实际 CI 配置。层级越高通常越昂贵，具体哪些测试必须在合入前完成，应由风险与项目策略决定。

例如只改 DPC 路由状态，可以优先运行 CPU 单测与针对性调度回归；修改跨 Stream 内存管理，应进入 GPU 异步执行测试；修改 MoE 通信路径，则需要覆盖相关 EP 配置、拓扑、负载不均衡及性能回归。

这里还要区分 CI 状态：测试断言失败、Runner 超时、缺少授权、主动跳过、尚未执行，含义不同。基础设施故障需要重新取得有效证据，而不能直接算作代码缺陷或测试通过。证据应绑定代码 SHA、镜像或依赖版本、硬件拓扑、模型及工作负载。

## 05 · 得物 qa-gate 的启发：准入与准出

得物技术在 2026 年 12 月 2 日发表的[《AI时代的CI/CD：准入准出Agent的工程实现与演进》](https://shuwu5.cn/article/8192.html) 中，介绍了将评审经验转化为可组合门禁的 qa-gate：按变更匹配检查，区分执行异常与实际风险，并记录修复及复跑结果。准入识别风险，准出核验交付材料；门禁本身只提供判断和建议，不直接修改代码。

这套思想迁移到 AI Infra，重点不是让 LLM 取代 CI Runner，而是让它帮助识别需要验证的系统行为。

| | 准入 Admission Gate | 准出 Release Gate |
| --- | --- | --- |
| 核心问题 | 这次改动可能破坏什么？ | 已有证据是否足够交付？ |
| 输入 | Diff、调用链、领域规则、历史缺陷 | 测试记录、Profiler、Benchmark、版本 |
| Agent 职责 | 风险分析、建议测试选择 | 核查证据缺口、解释阻断 |
| 确定性依据 | 静态检查、策略、测试要求 | 断言、统计判据、审批规则 |

以 PP Stream 为例，历史缺陷可以沉淀成一条领域检查：当 Diff 涉及跨 Stream 消费 Tensor 时，检查同步及 Storage 生命周期，并要求适当的 GPU 回归。准入给出测试计划，Runner 负责执行，准出核对执行结果与实际代码版本。

**Risk-aware Test Selection（风险感知测试选择）** 是这种模式在训推系统中的重要价值。Agent 可以补充测试建议，但不能擅自降低强制覆盖要求、修改阈值或跳过失败项。

## 06 · 多 Agent 算子迭代：Evaluator 比 Coding Agent 更难

在 Triton、TileLang、CUDA 等算子开发中，多个 Agent 可以并行探索 Tiling、Fusion、Warp 配置或流水线方案。如果采用 RSI（Recursive Self-Improvement）式反馈迭代，系统需要持续产生、测试、筛选并修正候选实现。

<p align="center"><a href="/assets/posts/cicd-agent-evaluator-loop.svg?v=20261204b"><img src="/assets/posts/cicd-agent-evaluator-loop.svg?v=20261204b" width="100%" alt="多 Agent 候选生成、准入门禁、GPU Evaluator、准出验收与反馈闭环"></a></p>

*图 3 · 建议的 Agentic CI/CD 架构。候选生成与证据判断解耦；门禁失败进入下一轮修复，而不是直接发布。*

Evaluator 至少需要四类约束：

| 验证项 | 要防止什么 |
| --- | --- |
| Correctness | 数值精度退化、越界、错误输出 |
| Coverage | 只针对固定 Shape 优化、Graph 或异构配置失效 |
| Performance | 测量噪声、局部加速却导致 E2E 退化 |
| Resource / Stability | 以额外显存、通信或不稳定执行换取局部收益 |

训练端还应检查反向梯度、优化器状态以及适当规模的收敛回归；推理端还要考虑请求分布、尾延迟、KV Cache 容量与 SLO。性能候选应在一致环境中与 Baseline 对照，重复测量并区分噪声和稳定收益，必要时使用独立保留的测试负载。

门禁策略及 Reference 实现应与候选开发隔离；测试记录可关联 Commit、配置、结果与日志。若强制检查缺失，状态应为 INCOMPLETE 或等价的未验收状态，而不是 PASS。Agent 生成的总结可以帮助阅读，但不能替代 Runner 的真实结果。

长期来看，缺陷记录、误报、漏报、性能回归与线上反馈可以用于改善风险规则和测试选择。这是受版本、审核和回归约束的工程演进，而不是让 Agent 自行修改验收标准。

## 07 · 从写代码到构建 Evaluation Infrastructure

训推系统 CI/CD 的核心对象不只是源码，还有模型、硬件、运行时状态、实验预算和发布产物。一个完整的闭环需要连接代码协作平台、流水线、GPU 资源池、Benchmark、Profiling、证据存储以及线上可观测性。

AI 能帮助写实现、生成测试和分析日志，但贡献者仍需要解释 Diff、理解系统机制、选择正确的实验变量，并对结果和边界负责。尤其对性能工程而言，不能把 GPU 利用率、Kernel Latency 或某个固定并发下的吞吐当作唯一的优化目标。

**当代码越来越容易生成时，可靠的评估机制反而成为系统优化的关键基础设施。**


## 08 · 公开案例：生产级 GPU CI 如何搭建？

前面的内容讨论了为什么要验证、验证哪些风险。下面进一步讨论实际基础设施的建设。建议先读 vLLM 的生产级 CI 复盘，再对照 SGLang 的分层测试和 KernelAgent 的独立评测。以下案例是各项目公开实践，不是本人搭建或运营过的完整生产系统。

| 公开资料 | 值得研究的实现 | 对应基础设施层 |
| --- | --- | --- |
| [vLLM · Keeping vLLM Production Quality](https://vllm-project.github.io/2026/07/16/keeping-vllm-production-quality.html) | Buildkite、GPU 资源池、构建缓存、性能回归及发布 | CI Control Plane / Runner / Observability |
| [vLLM ci-infra](https://github.com/vllm-project/ci-infra) | 基础设施配置与自动化 | Infrastructure as Code |
| [SGLang CI Migration #8845](https://github.com/sgl-project/sglang/issues/8845) · [PR Workflow](https://github.com/sgl-project/sglang/blob/main/.github/workflows/pr-test.yml) | 按风险与资源需求分层测试、减少 PR 反馈时间 | Test Selection / GPU Scheduling |
| [FlashInfer CI & Performance Regression #65](https://github.com/flashinfer-ai/flashinfer/issues/65) · [Contribution Guide](https://github.com/flashinfer-ai/flashinfer/blob/main/CONTRIBUTING.md) | 算子库正确性与性能回归的建设讨论 | Kernel Evaluation |
| [PyTorch KernelAgent](https://github.com/meta-pytorch/KernelAgent) · [技术博客](https://pytorch.org/blog/kernelagent-hardware-guided-gpu-kernel-optimization-via-multi-agent-orchestration/) | 硬件反馈、多 Agent 探索、独立评测及跑分资源互斥 | Agent Optimization |
| [Atrex-Bench](https://github.com/alibaba/atrex-bench) | AI 生成 Kernel 的基准评测 | Benchmark Infrastructure |

注意：Issue 中的目标和建议不等于已经落地的配置；仓库与博客会持续变化，应以目标版本的工作流为准。

### 8.1 · CI 本身也是一个分布式调度系统

<figure class="technical-figure">
  <a href="/assets/posts/cicd-gpu-infra-architecture.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cicd-gpu-infra-architecture.svg" width="100%" alt="GPU CI 控制面、异构 Runner、独立评测与交付链路" loading="lazy" decoding="async"></a>
  <figcaption>图 4 · 参考公开项目抽象的建议架构，不是 vLLM 或 SGLang 的实际部署拓扑。<a href="/assets/posts/cicd-gpu-infra-architecture.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

在 vLLM 的公开实践中，Buildkite 编排任务，异构 GPU Runner 负责执行测试，缓存机制减少重复编译，CI 和性能 Dashboard 分别观察基础设施与产品性能。轻量设备测试可利用适合的 MIG 切分或共享资源，严肃性能评测则应隔离资源竞争。

| Serving Infra | CI Infra |
| --- | --- |
| Request Scheduler | Pipeline / Job Scheduler |
| GPU Worker | GPU Runner |
| Hardware-aware Routing | Runner Labels / Queue |
| KV Cache / Prefix Reuse | 镜像与编译缓存（仅类比资源复用，不是相同机制） |
| SLO / Goodput | PR feedback time / valid test completion |
| TCO | GPU-hours / cost per validated change |

因此，CI 也需要管理 GPU 资源、任务优先级、排队、失败重试、弹性扩缩和成本。更完整的系统应区分基础设施失败（如 Runner 失联）与产品回归（如断言失败），不能通过无条件重试掩盖 flaky test。

公开观测入口：[vLLM CI Dashboard](https://ci.vllm.ai/) · [vLLM Performance Dashboard](https://perf.vllm.ai/) · [SGLang CI Stats](https://github.com/sgl-project/sglang-ci-stats)。

## 09 · 从零搭建：GitHub Actions + GPU Runner

### 9.1 · 最小可用技术栈

不需要从 Kubernetes 开始。先在私有可信仓库和独立 Linux GPU 机器中跑通单卡正确性与性能回归，再扩展到分布式和弹性资源池。

| 层 | MVP | 扩展方案 |
| --- | --- | --- |
| CI 编排 | GitHub Actions | Buildkite / GitLab CI |
| Runner | 独立 Linux GPU 主机 | 临时隔离 Runner / Kubernetes GPU Job |
| 环境 | 固定 CUDA/PyTorch 容器 | 镜像 Digest、Registry、编译缓存 |
| Correctness | Pytest + PyTorch Reference | 多架构、Graph、多机测试矩阵 |
| Performance | CUDA Event / Triton Benchmark | Nsight、Serving Benchmark、性能历史库 |
| Evidence | JSON、JUnit、CI Artifacts | 对象存储 + ClickHouse / Grafana |
| CD | 版本化镜像 + 人工审批 | Canary、Helm / Argo CD、自动回滚 |

### 9.2 · 仓库与执行环境

~~~text
gpu-kernel-eval-infra/
  .github/workflows/
    cpu-pr.yml
    gpu-test.yml
    nightly.yml
    release.yml
  kernels/             # 候选与基线实现
  tests/               # correctness / graph / async / distributed
  benchmarks/          # microbench / serving / comparison
  configs/             # workload manifest / gate policy
  agents/              # planner / profiler / worker
  scripts/             # environment collection / profiling
  Dockerfile
  README.md
~~~

上述是建议目录，不是已发布的可运行项目。实施时先编写 Reference、测试和固定 workload，再接入 CI，避免先写 Pipeline 却没有有效的验收标准。

在独立 Linux GPU 机器上安装兼容的驱动、Docker（若采用容器）、NVIDIA Container Toolkit 和固定版本依赖，先运行 nvidia-smi 并验证 PyTorch CUDA 可用。然后在可信私有仓库 Settings → Actions → Runners → New self-hosted runner 获取注册命令，为 Runner 添加 gpu 标签。具体注册流程见 [GitHub 官方文档](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/adding-self-hosted-runners)。

**安全边界：不要将个人常用电脑、含内部凭据的服务器或公司机器注册到公开仓库，不要在持久化自托管 Runner 上执行不可信 PR。** 生产中使用隔离、短生命周期的执行环境、最小权限 Token、受保护分支以及审核后的触发机制；Agent 无权修改 Runner 管理策略、发布凭据或独立评测基准。

### 9.3 · 第一个 GPU CI Workflow

下面是教学模板：在受信任的私有仓库、预装依赖的独立 GPU Runner 上，由维护者手动触发。需要先实现列出的测试和 benchmark 脚本；它不是开箱即用的生产工作流。

~~~yaml
name: GPU Kernel Validation
on:
  workflow_dispatch:
permissions:
  contents: read
concurrency:
  group: dedicated-gpu-benchmark
  cancel-in-progress: false
jobs:
  validate:
    runs-on: [self-hosted, linux, gpu]
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - name: Environment
        run: |
          mkdir -p results
          nvidia-smi | tee results/gpu.txt
          git rev-parse HEAD > results/commit.txt
          python -c "import torch; assert torch.cuda.is_available()"
      - name: Correctness
        run: pytest tests/test_correctness.py tests/test_cuda_graph.py tests/test_async.py --junitxml=results/test.xml
      - name: Benchmark
        run: python benchmarks/benchmark_kernel.py --output results/benchmark.json
      - name: Performance gate
        run: python benchmarks/compare_baseline.py
      - name: Preserve evidence
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: gpu-test-results
          path: results/
~~~

这里的 concurrency 仅约束相同仓库中共享 group 的 Actions 运行，并不能保证整台 GPU 独占。跨仓库、跨进程或多 Agent 测量需要独立的资源租约、调度器或 Benchmark Lock。生产环境还应审核并固定第三方 Action 到可信 commit SHA，避免依赖可移动版本标签。

## 10 · PDL / Megakernel：如何构造实际验收矩阵？

详见配套文章 [从 MegaMoE 到 Megakernel：融合边界、GPU 调度与 Agent 驱动优化](/blog/2026/12/09/megakernel-agent-driven-optimization/)。PDL 允许依赖 Kernel 提前执行独立工作，但不消除数据依赖；若 Host 启用了 PDL 而设备侧依赖同步未生效，可能出现静默错误。可参考 [SGLang #20043](https://github.com/sgl-project/sglang/issues/20043) 的公开问题报告，而不是把它与 PP Stream 内存生命周期问题混为一谈。

| 测试层 | 最低验证内容 |
| --- | --- |
| Reference | 对比可信实现；多随机种子、边界 Shape、NaN/Inf、按 dtype 定义容差 |
| Async | PDL ON/OFF、Graph Capture/Replay、多 Stream 压力与依赖同步 |
| Distributed | 多 Rank、通信拓扑、偏斜负载、超时及长稳 |
| Microbenchmark | 同设备同配置的 CUDA Event 延迟、重复测量与方差 |
| Serving | TTFT、TPOT、P99、有效吞吐、峰值显存、错误率及 SLO |
| Compatibility | 不支持的硬件、精度或 Shape 明确报错或受控 fallback |

[NVIDIA Compute Sanitizer](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html) 可接入高风险测试或 Nightly：

~~~bash
compute-sanitizer --tool memcheck --error-exitcode 1 python tests/reproduce.py
compute-sanitizer --tool racecheck --error-exitcode 1 python tests/reproduce.py
compute-sanitizer --tool synccheck --error-exitcode 1 python tests/reproduce.py
compute-sanitizer --tool initcheck --error-exitcode 1 python tests/reproduce.py
~~~

memcheck 关注非法内存访问，racecheck 主要关注 Shared Memory hazard，synccheck 检查线程同步用法，initcheck 检测未初始化的设备全局内存访问。它们不是跨 Kernel、跨 GPU 数据依赖的完整证明，仍需真实异步执行和通信测试。Sanitizer 带来的运行开销也不应计入正常 benchmark。

### 10.1 · 性能门禁不是只比较两个数字

固定模型版本、输入、精度、GPU 型号与拓扑、驱动、镜像 Digest、Graph 模式、Warmup 和采样方法。对于微基准，用正确的 GPU 计时及同步方式避免只测到 CPU enqueue；对于 Serving，报告请求分布、并发和实际输出长度。

~~~text
speedup = median(baseline_latency) / median(candidate_latency)

PASS = correctness_pass
       AND required_coverage_complete
       AND performance_policy_pass
       AND resource_limits_pass
~~~

性能阈值要根据基线噪声与业务目标预先制定。比如允许不超过 2% 的退化只是一个示例，不能在所有负载上一概采用。基线和候选宜交错重复测量；不确定的结果标记为 INCONCLUSIVE 并复测，而不是强行归为 PASS。未跑测试、基础设施错误、数值失败与性能回归应有独立状态。

## 11 · Agent Evaluation Infrastructure：内外双循环

<figure class="technical-figure">
  <a href="/assets/posts/megakernel-agent-evaluation.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/megakernel-agent-evaluation.svg" width="100%" alt="多粒度融合与 Agent 搜索、正确性及性能门禁" loading="lazy" decoding="async"></a>
  <figcaption>图 5 · 复用 Megakernel 专题总览，连接 Kernel 优化和 CI/CD。<a href="/assets/posts/megakernel-agent-evaluation.svg" target="_blank" rel="noopener noreferrer">查看原图 ↗</a></figcaption>
</figure>

KernelAgent 的公开实践强调硬件 Profiling 反馈及独立评测。借鉴其思路，可以把工程体系分成两套闭环：

| | Inner Loop：候选搜索 | Outer Loop：可信交付 |
| --- | --- | --- |
| 输入 | Baseline、Profiler、优化假设 | 候选 Patch、目标 SHA、验收策略 |
| 执行 | Planner / Worker / Profiler / Evaluator | PR CI、独立回归、Review、CD |
| 目标 | 寻找更好的合法实现 | 防止搜索过拟合和系统级退化 |
| 输出 | 候选、运行证据及失败原因 | 已审核版本、发布产物与监控证据 |

Worker Agent 可以探索 Tile、Warp、Fusion 和通信策略，但不能修改 Reference、隐藏失败或自行放宽验收阈值。Evaluator 应在隔离环境使用维护者控制的测试版本，保留不暴露给搜索过程的测试负载，使用独占 GPU 或统一调度锁，并为每个候选记录 GPU-hours 和结果。

结合 Atrex-Bench 等公开算子评测项目，可以进一步研究真实 workload 覆盖与跨 DSL、跨硬件的适配；不能把某个算子 Benchmark 的收益直接宣称为完整模型收益。

### 11.1 · 建设路线与验收产物

| 阶段 | 交付物 | 验收标准 |
| --- | --- | --- |
| M1 | RMSNorm / Softmax / RoPE 单卡 Reference 与候选 | 正确性测试能检出故意植入的错误 |
| M2 | GPU Runner、固定镜像及 benchmark | 基线可复现，失败阻断，Artifact 可追溯 |
| M3 | Profiler + Agent 搜索闭环 | 候选分支隔离、预算可控、评测独立 |
| M4 | PDL / Graph / 多卡回归 | 能覆盖依赖同步、内存生命周期及通信风险 |
| M5 | Serving 性能历史与灰度发布 | SLO、资源成本、回滚与版本证据完整 |

最终优化的不是 CI Job 数量，而是单位 GPU 成本下可靠交付的优化数量。这个系统本身也可以用排队时间、Runner 利用率、有效回归发现率、Flaky Test 率和单位候选评测成本来衡量。



### 11.2 · 昇腾 CANNBot：从固定 DAG 到预算约束的自进化搜索

读完《昇腾系列 157：从固定流水线到自进化——拆解 CANNBot 社区的 5 个算子自动优化插件与 DSH 工作台》，我发现它提供了一个与上述内外双循环相吻合的 NPU 侧工程案例。公开入口为 [CANNBot 应用仓](https://gitcode.com/cann/cannbot)；[社区插件目录说明（dsh 分支快照）](https://gitcode.com/zhou-qilong/cannbot/blob/dsh/docs/community-plugins.md) 和 [AutoResearch 原始合入 PR #653](https://gitcode.com/cann/cannbot-skills/pull/653) 可辅助理解。插件迁移与实现仍在演进，以下是阅读笔记与个人抽象，不是本人已部署该系统的声明。

<figure class="technical-figure">
  <a href="/assets/posts/cannbot-kernel-search-harness.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cannbot-kernel-search-harness.svg" width="100%" alt="算子候选搜索、独立设备评测、版本晋升、CI 交付和 DSH 控制面" loading="lazy" decoding="async"></a>
  <figcaption>图 5a · 固定验收契约包围动态搜索循环，内层选出候选，外层负责交付。个人重新绘制的工程示意。<a href="/assets/posts/cannbot-kernel-search-harness.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

| 路线 | 主要责任 | 搜索或执行方式 |
| --- | --- | --- |
| ops-perf-optimize（官方） | 稳定调优与工程交付 | 基线、工程剥离、诊断、实施验证、工程恢复；精度与逐 case 防退化 |
| kernel-target-driven-rsi | 有约束的递归自改进 | Math / Dataflow / Tiling 搜索；Cost Model 剪枝，真实设备复测后晋升 |
| autoresearch | 轻量多轮实验编排 | Plan → Edit → Eval → Keep / Discard / Fail；隔离设备租约 |
| collaborative-agent-kernel-evolution（CAKE2） | 协作式 Ascend C 搜索 | 将方案、实现与评估职责拆开 |
| ascendc-ops-perf-evolution | 原生 Ascend C 性能迭代 | 多轮探索候选 |
| triton-auto-evolve / triton-optimizer | Triton-Ascend 调优 | DSL 级搜索与迭代 |

表中 RSI、五阶段划分及 DSH 细节主要依据上述系列文章的阅读材料；AutoResearch 的远端评测、正确性校验、多轮状态管理可在 #653 中交叉核查。未对五个插件逐一运行验证，也不将插件数量当作当前版本的固定事实。所谓“自进化”是候选实现的迭代搜索，不意味着 Agent 模型权重在每次实验中自行更新，更不意味着已找到全局最优或 SOTA。

### 11.3 · 让 Git、Benchmark 和 Markdown 成为搜索基础设施

对于成熟算子仓库，不必每轮重新编写一套精度脚本或 benchmark。先锁定维护者认可的 Reference、输入分布、shape、dtype、layout、容差、目标设备和评测协议，再让 Agent 重用它们进行迭代。Git 管理候选与父代版本，JSON/原始日志提供机器可读证据，Markdown 汇总假设、结果、失败原因和后续动作，而非替代原始测量。

~~~text
baseline + frozen evaluator + device budget
    -> profile / plan -> edit isolated candidate -> build
    -> correctness + repeated on-device benchmark
    -> KEEP | DISCARD | FAIL | INCONCLUSIVE
    -> record artifacts and reasons -> replan or stop
    -> independent PR CI / review / release
~~~

Cost Model 可以估计 DMA 对齐、UB/L1 容量、Tiling、搬运与计算的重叠；先排除明显不可行或低价值的候选，再消耗 NPU/GPU 时间。预测与实测之间的误差用于校准模型，但不能让预测得分替代上板结果。设备租约负责避免搜索任务相互抢卡；环境、温度、频率、预热和重复次数仍需要控制。

**晋升规则应在搜索前冻结。** 例如以配对延迟的相对改善为指标，要求精度与覆盖全部通过、改善超过预设 margin 且复测证据稳定，同时任何必测 case 不得超出允许退化范围；仅均值提高但关键 shape 退化的候选不能自动晋升。未执行的测试、编译/基础设施失败、数值错误、性能无收益、结果不稳定应区分状态。候选晋升仅更新特定 workload / 架构范围的最佳版本指针；不删除失败记录，也不直接等同于 merge 或上线。

CANN-Bench 的硬件锚定评分可以作为候选排名的参考；如果目标是接近芯片极限，还应结合真实 workload、算子延迟、带宽与计算利用率。没有统一的测试协议、有效硬件上界和对照实现，就不能根据某个分数宣称 SOTA。

### 11.4 · DSH 工作台：控制面与设备执行面

阅读材料中的 DSH（DeepSeek Harness 工作台）案例将本地交互与远端 Linux/NPU 环境分离：SSH 连接后部署匹配版本的服务端，远端任务状态独立于桌面连接；工作流目录与工作流包分离，完整性校验及原子版本切换用于管理安装与回退。Python 编排器维护 DAG 依赖、重试、回退与裁决，节点可由原生子 Agent 执行。这里的细节为文章所述实现，不是本人测试过的 DSH 部署配置。

这种分层和 GPU Runner / Slurm / K8s 的思路相通：控制面选择实验、持有租约和保存证据，执行面绑定真实设备完成编译与评测。包 Hash 校验只能确认内容与预期摘要一致，不等于来源天然可信；仍需要可信发布渠道、权限隔离和审查。设备侧失败或断线也必须明确任务状态，不能视为成功。

### 11.5 · 回到实际 PR：算子精度与性能到底怎样验收？

以我已合入的 [SGLang #43786：Inverse RoPE + FP8 wo_a Activation Quantization](https://github.com/sgl-project/sglang/pull/43786) 为例，融合目标不是重新设计算法，而是减少中间 BF16 Activation 的全局内存读写与一次 Launch。必须保留 BF16 舍入边界及 UE8M0 Packed Scale 布局。

| 验收层 | 该案例的证据 |
| --- | --- |
| 数值与布局 | 对比原生产路径 FP8 code、packed scale 与 stride，覆盖 8 种 token 数及 2 种 group 数 |
| Runtime | CUDA Graph capture 后更新输入再 replay；避免静态捕获旧值 |
| 上游 Kernel CI | GPU 对应测试文件 7/7 通过 |
| Serving A/B | 历史 8 GPUs backport，60k input / 1 output、C16，input TPS +1.61%、median TTFT 均值 -1.54% |
| 证据边界 | 历史 backport 早于最终重构，最终合入实现未独立复测完整模型性能；一次早期 greedy baseline 差异未定位 |

这也解释了面试中“如何评判算子精度和性能”的两层答案：先交代 Evaluation 的具体契约（参考实现、数值/布局、GPU 时间与 E2E 回归），再交代 Harness 如何复用现成测试、隔离候选、自动验收、记录实验和回滚。无需每轮手算误差或重写脚本，但必须知道现有裁判覆盖什么、不覆盖什么。

### 11.6 · 2026-12-18 更新：从算子测试到形式化验证（Lean / Lachesis） {#lean-formal-verification}

随着 Agent 能够不断生成新的 CUDA、Triton 或其他 DSL 实现，Evaluator 除了判断精度和性能，还要回答一个更难的问题：**一个算子是否在某些罕见的并发执行顺序下静默返回错误结果？** 常规 GPU 回归只能观察实际发生过的执行，扩大测试规模能够提高发现概率，但不能直接证明所有合法执行都正确。

根据该文译文，2026 年 12 月 15 日，Bo Peng 的 [Lachesis: Proving GPU kernels in Lean (Part 1)](https://p-b-p-b.github.io/blog/2026/lachesis-part-1/) 介绍了一种形式化验证（Formal Verification）路线。这里的 [Lean](https://lean-lang.org/) 是一门函数式编程语言和交互式定理证明器，其小型证明检查器（Lean kernel，注意不是 GPU Kernel）检查证明是否符合形式逻辑；[Lachesis](https://github.com/builtin-pb/lachesis) 则是作者用 Lean 写成的 PTX 语义模型。

#### 11.6.1 · Lean 到底验证什么？

在 CUDA / Triton / CUTLASS 编译到 PTX 的路径中，PTX 是接近硬件且有公开语义说明的虚拟指令集。Lachesis 对线程、共享内存、同步、内存次序及部分异步硬件操作建立形式规则。针对支持的指令和给定的输入、Shape、Launch 约束，可以尝试证明程序在模型允许的执行中没有数据竞争、故障或死锁，并且输出符合指定的数学性质（浮点内容还需要明确误差界）。

| 验证手段 | 主要回答的问题 | 证据边界 |
| --- | --- | --- |
| Reference / Accuracy Test | 输出数值、量化编码和 Layout 是否符合契约？ | 已测试输入与容差 |
| Stress / Regression Test | 并发、Graph、边界 Shape 下是否复现错误？ | 实际采样到的执行 |
| Litmus Test | 硬件是否允许某种细粒度的内存与同步行为？ | 设备、编译配置及观察到的时序 |
| Formal Verification（Lean） | 在给定模型和前提下，能否证明合法执行满足安全性及功能性质？ | 形式模型、定理假设、所支持的操作 |
| Benchmark / Profiling | 候选是否更快，瓶颈转移到哪里？ | 工作负载及测量环境 |

常规测试主要尝试发现反例；形式化证明试图在已声明的前提下排除某类反例。例如一个 PTX 同步模型可能允许多个访存次序，而证明需要覆盖其中每一种与定理假设一致的执行，而不是只检查一组随机输入。

#### 11.6.2 · 为什么流水线与异步硬件特别适合讨论正确性？

以双缓冲（Double Buffering）为例，消费者读取 Shared Memory 中的 Tile 0 时，生产者可以填充另一个槽位。复用第一个槽位前，必须保证消费者的相关读取已经完成。GPU 的 TMA（Tensor Memory Accelerator）可以通过独立于普通线程访存的访问路径异步搬运数据：仅依赖表示普通线程交接的同步信号，未必足以保证 TMA 不会提前覆盖仍在消费的数据。

~~~text
正确：Consumer 完成读取 → 必要的同步 / Fence → TMA 重填该槽位
竞态：Consumer 仍有未完成的读取 ──┐
                                  ├─ 同一槽位可能被提前覆盖
      TMA 已经开始下一轮写入 ─────┘
~~~

这里要区分三个概念：Barrier 组织参与者的交接，Release/Acquire 在适当的 Scope 下建立内存次序，Proxy Fence 用于不同内存访问路径之间的必要定序。具体需要哪个同步原语，取决于指令、访问路径和 Scope，不能靠无条件增加 `__syncthreads()` 或 Fence 代替正确的同步设计。过强同步也可能破坏原本期望的计算与搬运重叠。

这一类问题与我此前的 [SGLang PP Stream 生命周期竞态](/blog/2026/11/18/pp-stream-lifetime-bug/) 有相通的工程教训：执行顺序和数据生命周期都不能由“程序这次跑完了”推断。但两者不在同一层：PP 案例是 CUDA Stream 与 Allocator 生命周期，Lachesis 文章讨论的是 PTX Kernel 内的内存语义；前者不是已用 Lean 证明的案例。

#### 11.6.3 · 真机测试为什么仍然重要？

PTX 手册不总能消除新硬件内存次序的歧义。作者用可控的小程序（Litmus Test）在真实 GPU 上反复运行，扰动执行时序，并通过移除同步的对照变体确认坏结果确实可以暴露，再比较模型是否允许硬件观察到的行为。文章称模型本体约 1,900 行 Lean（不含注释和证明），在多代 GPU 上进行了大量此类测试，并在相关算子、库及硬件文档中发现问题。

这里存在两条不同的证据链：

- **Model validation：** PTX 手册、真机 Litmus Test、对照实验及跨架构回归，用来约束形式模型是否贴合真实设备。
- **Program verification：** 使用 Lean 对特定 Kernel 的性质进行证明，检查证明是否确实能由模型和声明的假设推出。

模型若比真实硬件承诺更强的同步次序，就可能错误地排除实际能够发生的坏行为；若模型过于保守，则实际正确的实现也可能无法在模型下得到证明。有限真机测试不能证明模型完备；此外，PTX 到机器码的编译路径也属于验证边界。文章明确披露了模型尚未覆盖的部分指令和已知局限。Part 1 主要是模型构建与验证，并预告后续 FlashAttention-4 的证明；本文不把预告当作已完成的公开证据。

#### 11.6.4 · 如何将形式化验证放进 Agent 算子 CI/CD？

以下是基于前文 Evaluator / Harness 的建议设计，不是 Lachesis 已经集成到本人的 CI 或任何公司内部系统的声明。

~~~text
Agent candidate / fixed specification
    -> build + risk classification
    -> reference / numerical / layout checks
    -> high-risk synchronization path:
         formal proof (when supported) + targeted litmus / hardware checks
    -> repeated benchmark + serving regression
    -> independent release gate / review
~~~

首先固定正确性规范（Reference、容差、别名/生命周期约束、同步不变量和支持范围），再按 Diff 风险选择门禁。普通逐元素、Layout 或量化融合优先运行数值与边界回归；TMA、Barrier、Warp Specialization、Shared Memory 槽位复用等高风险变更可以增加专项 Litmus Test，并在验证工具覆盖时引入形式化证明。Lean 检查证明，GPU Runner 检验模型与真实行为及实际性能，独立 Review 结合证据做准出决策。

| 形式验证状态（建议） | CI / Harness 处置 |
| --- | --- |
| PROVED | 在明确的模型、定理和 assumptions 下通过；仍运行其他必测项 |
| COUNTEREXAMPLE | 模型中存在反例；阻止晋升并检查代码、规范或模型 |
| UNPROVED / TIMEOUT | 证明未完成或预算耗尽，不等于程序有 Bug，更不能算通过 |
| UNSUPPORTED | 指令、模型或输入域不受支持；不得宣称已形式验证，按策略阻断或转独立人工与设备验证 |

证据应关联 candidate SHA、实际生成的 PTX 或其摘要、形式模型和证明版本、工具链、目标架构、定理前提及原始测试记录。Agent 可以帮助生成候选、测试和证明，但不能通过缩小输入域、放松规范或引入未经审查的公理来改变裁判。

**Formal Verification 是 Correctness Gate 的补充，不是 Performance Gate，也不能取代真实设备回归。** 对 AI Infra 来说，代码生成能力越强，独立的正确性规范、可复现硬件评测和可靠的交付门禁就越重要。

## 12 · Model CI/CD：从数据到训练、评测和部署

此前主要讨论 Runtime、Kernel 与通信库的 CI。模型生产流水线则以权重为产物：数据变化，即使代码不变，也可能需要重新训练。这里借鉴《AI Infra 学习记录 Day35：CI/CD for ML》提供的 Llama-3-8B 客服 SFT 场景，以下为重新整理的工程设计，非实测或内部系统。

<figure class="technical-figure">
  <a href="/assets/posts/cicd-model-system-agent-pipelines.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cicd-model-system-agent-pipelines.svg" width="100%" alt="Model CI/CD、System CI/CD、Agent Harness 三类流水线及共享基础设施" loading="lazy" decoding="async"></a>
  <figcaption>图 6 · 三条流水线验证不同产物，但共享版本、算力、存储、评测和可观测性基础设施。<a href="/assets/posts/cicd-model-system-agent-pipelines.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption>
</figure>

| 类型 | 触发输入 | 产物 | 验收重点 |
| --- | --- | --- | --- |
| Model CI/CD / CT | 数据版本、训练源码、配置、基础权重 | Checkpoint、可部署权重 | 质量、回归、服务兼容性 |
| System CI/CD | Runtime、Kernel、通信库、依赖 Diff | Patch、二进制、镜像 | 数值与分布式正确性、性能、稳定性 |
| Agent Harness | 优化目标、硬件状态、历史实验 | 候选 Patch、配置或执行策略 | 正确性、收益、搜索预算、覆盖范围 |

CT（Continuous Training）是模型生命周期中的持续训练机制，并非每次代码提交都必须重训。应按变更语义判断是否重新训练、重新评测或仅重新部署。

### 12.1 · 技术栈的职责边界

| 组件 | 职责 | 不负责什么 |
| --- | --- | --- |
| GitHub Actions / iPipe | 事件触发、轻量校验、提交工作流 | 不直接决定 GPU Pod 的实际放置 |
| Argo Workflows | DAG、任务依赖、条件执行、重试、状态 | 不实现模型训练算法 |
| DVC / Object Storage | 数据版本指针、缓存、数据本体 | 不负责模型质量评测 |
| Kubernetes / Slurm | 节点与设备资源调度 | 不负责 ZeRO 或梯度计算 |
| Kubeflow Trainer | 分布式训练作业生命周期 | 不代替 PyTorch/DeepSpeed 执行 |
| PyTorch / DeepSpeed | Forward、Backward、Optimizer、并行训练 | 不负责模型发布审批 |
| MLflow | Run、指标、Artifact、Model Registry | Alias 本身不会自动修改线上服务 |
| KServe | InferenceService、模型加载及服务部署 | 不负责判断训练质量 |

Kubeflow 传统 Training Operator V1 使用 PyTorchJob 等 CRD；Trainer V2 使用 TrainJob 及 TrainingRuntime 等资源。应按实际安装的控制器版本选择 API，不应混用示例。KServe 也需根据模型、Runtime 与部署模式确定是否支持所选存储 URI、GPU 和灰度机制。

官方入口：[Argo Workflows](https://argo-workflows.readthedocs.io/en/latest/) · [Kubeflow Trainer](https://github.com/kubeflow/trainer) · [DVC](https://doc.dvc.org/) · [MLflow](https://mlflow.org/docs/latest/) · [KServe](https://kserve.github.io/website/)。

### 12.2 · 什么变化应该触发重训？

例如 Llama-3-8B SFT 的训练代码不变，但标注数据从 v2.1 更新到 v3.0，或学习率变化。模型最终权重不仅依赖源码，也依赖基础权重、数据、Tokenizer、训练超参、随机种子与环境。随机种子不能保证所有 GPU 算子或分布式操作完全确定性，因此还需记录环境与确定性设置。

~~~yaml
# 触发条件示例，不是完整的训练部署 Workflow
on:
  push:
    branches: [main]
    paths:
      - 'train/**'
      - 'configs/**'
      - 'data/**'
      - 'dvc.yaml'
      - 'dvc.lock'
      - '**/*.dvc'
      - 'Dockerfile'
      - 'requirements*.txt'
      - '.github/workflows/model-train.yml'
  workflow_dispatch:
~~~

训练配置及数据指针应映射到不可变内容版本或 Hash，而不只是人为命名的 v3.0 字符串。DVC 的 dvc pull 从远程取得所需缓存并恢复工作区；dvc checkout 主要利用本地缓存恢复文件。具体参考 [DVC pull](https://doc.dvc.org/command-reference/pull) 与 [DVC checkout](https://doc.dvc.org/command-reference/checkout)。

GitHub Actions 做配置 schema、数据版本存在性、模型兼容性与资源预算检查，然后提交 Argo Workflow。GPU 训练应由下游作业控制器执行，而不是让 CI Runner 长期直接占用训练卡。

### 12.3 · Argo DAG 编排的是引用与状态，而不是大对象

~~~text
validate config
    ├─ prepare dataset ─────┐
    └─ resolve environment ─┤
                            ▼
                    distributed training
                            ▼
                     independent evaluation
                       ┌────┴────┐
                     PASS       REJECT / INCONCLUSIVE
                       ▼              ▼
                  register candidate  retain run and artifacts
                       ▼
                 stage / smoke / canary
                       ▼
                   promote or rollback
~~~

每一步交换 dataset_uri、checkpoint_uri、run_id、gate_verdict、model_version 等元数据；数据本体位于共享存储或对象存储，不应塞进 DAG 参数。

| 阶段 | 输入 | 输出 |
| --- | --- | --- |
| Prepare | Dataset revision、处理配置 | 不可变 dataset URI / manifest |
| Train | Dataset URI、base model revision、config | Checkpoint URI、training run ID |
| Evaluate | Checkpoint URI、独立评测集与协议版本 | 指标、PASS / REJECT / INCONCLUSIVE |
| Register | 已验收候选、完整 provenance | Model version |
| Deploy / Promote | 确切版本及部署配置 | Deployment revision、健康状态、流量状态 |

Argo 的 DAG 示例（仅展示编排契约，省略 templates、RBAC、镜像和实际训练实现）：

~~~yaml
dag:
  tasks:
    - name: train
      template: train-job
    - name: evaluate
      dependencies: [train]
      template: evaluate-model
      arguments:
        parameters:
          - name: checkpoint-uri
            value: "{{tasks.train.outputs.parameters.checkpoint-uri}}"
    - name: register
      dependencies: [evaluate]
      when: "{{tasks.evaluate.outputs.parameters.passed}} == true"
      template: register-model
      arguments:
        parameters:
          - name: checkpoint-uri
            value: "{{tasks.train.outputs.parameters.checkpoint-uri}}"
    - name: stage
      dependencies: [register]
      when: "{{tasks.evaluate.outputs.parameters.passed}} == true"
      template: deploy-candidate
      arguments:
        parameters:
          - name: model-version
            value: "{{tasks.register.outputs.parameters.model-version}}"
~~~

真实 Workflow 需要定义上述输入输出；部署任务还应在 register 成功且输出有效时运行。生产场景宜使用明确的增强 depends 条件（例如 register.Succeeded）和失败处理，避免跳过任务后引用不存在的输出。评测脚本必须写出有效 verdict，缺失输出属于未验收或工作流错误，不应视作通过。

Argo dependencies 是执行依赖，不等于 DVC 的依赖缓存。若想复用备数产物或已有实验，需要显式缓存键、有效期和不可变产物；参考 [Argo DAG](https://argo-workflows.readthedocs.io/en/latest/walk-through/dag/)、[Memoization](https://argo-workflows.readthedocs.io/en/latest/memoization/)。

**Control Plane 与 Data Plane 的分离并不意味着零数据搬运。** 控制面只传 URI，但训练仍需要读取数据并保存 Checkpoint，评测和部署仍需读取模型；跨节点训练还产生真实通信流量。对象存储、缓存、文件系统、带宽及加载延迟依然属于 TCO 和性能分析的一部分。

### 12.4 · Checkpoint、权重与 Registry

8B 参数的 BF16 权重理论体积约 16 GB（十进制，不含额外元数据）。全参数训练的完整 Checkpoint 还可能包含 FP32 master weights、Adam 一阶二阶矩、随机状态及其他信息。例如 BF16 权重 16 GB，加 FP32 master weights 32 GB 和两个 FP32 动量状态 64 GB，合计约 112 GB；这只是特定存储布局估算，并非所有训练框架的实际 checkpoint 大小。LoRA、ZeRO 分片、优化器类型及是否保存 master weights 都会改变体积。

MLflow Tracking 记录 Run、指标和 Artifact；Model Registry 维护已注册模型版本及别名。若评测失败时直接跳过注册，则仍可保存 Run 和 Artifact，但不存在此次 Model Registry 新版本。若希望 Registry 保存所有候选，则先注册并标记 Pending / Rejected，再单独控制 Promotion。

MLflow 2.9 起弃用传统模型 stage 接口，建议采用 aliases 与 tags。Champion 是可变指针，不是发布事务，也不会自动修改 KServe InferenceService。

一个稳妥的发布流程是先部署不可变候选版本，执行加载、健康检查和真实请求验证，再按审批逐步切换流量，最后协调更新 Champion 与部署记录。若失败，保留旧版本并回滚流量；使用版本锁或条件更新防止并发训练任务覆盖更新的线上版本。参考 [MLflow Registry](https://mlflow.org/docs/latest/ml/model-registry/)。

### 12.5 · 评测门禁：质量、稳定性、服务性能

客服模型应以独立且版本化的领域评测集为主；MMLU、MT-Bench 等通用 benchmark 可作为补充，不是所有模型都适用同一阈值。还应覆盖安全、事实性、业务任务成功率及线上推理的延迟、显存和兼容性。

示例规则：分数中位数达到阈值，且重复评测的离散程度不超过预设上限，才允许进入发布环节。若离散度过大，可标记 INCONCLUSIVE，按预先制定的复测策略处理。极差受样本数和离群值影响，正式统计判定宜考虑配对比较、置信区间、评测样本量及 LLM judge 偏差。

例如五次分数为 0.712、0.694、0.703、0.688、0.701，中位数 0.701，极差 0.024。若示例阈值为 0.70、极差上限为 0.02，则虽然中位数过线，测量稳定性门禁仍不通过。这不是证明模型质量低于阈值，而是当前证据不足以发布。

| 状态 | 语义 |
| --- | --- |
| Workflow Succeeded | 工作流按约定执行完成，可能包含条件跳过 |
| Evaluation PASS | 满足质量及证据完整性门禁 |
| Evaluation REJECT | 明确违反已定义门禁 |
| INCONCLUSIVE | 测量不稳定、覆盖不足或证据未齐 |
| Deployed / Healthy | 对应的确切版本已部署并通过健康验证 |
| Champion | 按发布策略确定的当前推荐版本，须与实际流量状态核对 |

工作流绿灯不等于新模型上线。不要将任意布尔值或单个 Alias 当作完整的发布状态。

### 12.6 · 训练成本与尽早失败

假设 8 卡 SFT 运行 2 小时，训练消耗 16 GPU-hours；若配置校验提前发现错误，可避免这一笔 GPU 占用。若独立评测在 1 卡上每次 6 分钟，从 1 次增加到 5 次，额外消耗 0.4 GPU-hours（不含其他成本）。

CPU-hours 与 GPU-hours 是不同资源单位，不能直接相除得出经济成本倍率。可按实际费率分别计算：

~~~text
total_cost = sum(device_hours × device_hourly_price)
           + storage + network + agent_api + other_cost
~~~

并非所有评测都很便宜；分布式 Serving 回归、长上下文测试和大规模质量评测可能成为瓶颈。应依据风险与实际资源成本安排门禁。

## 13 · 从 MLOps 到 Agent Harness：候选也需要生命周期管理

模型流水线提供了一个重要抽象：将候选实现、实验记录、验收与实际部署解耦。对 AI Infra 的 Agent 优化，同样可以建立 Workload Registry 与 Candidate Registry，而不必将所有逻辑塞进 Agent Prompt。

| MLOps | Agent-driven AI Infra |
| --- | --- |
| Dataset revision | Workload / trace revision |
| Training config | Optimization constraints / search config |
| Training run | Agent search run |
| Checkpoint | Candidate Patch / Runtime policy |
| Model registry | Candidate registry |
| Model evaluation | Correctness / performance / regression |
| Champion | Best validated implementation for a specified scope |
| Model rollback | Runtime fallback / version rollback |

候选记录至少包含 baseline SHA、candidate SHA、模型与硬件版本、测试协议、日志和 Profile URI、性能分布、适用范围、搜索预算及门禁状态。最佳候选应按 workload 与硬件范围确定，不应假设全局只有一个 Champion。

### 13.1 · 多 Agent 与确定性工作流的边界

Agent Harness 管理外层迭代：观察、提出优化假设、选择工具、记录历史、决定下一轮实验。Argo 或其他工作流引擎可负责编排每一轮有明确依赖关系的实验任务。一个 DAG 无须包含 Agent 的完整递归反馈循环；外层控制器可以提交新的 Workflow，管理停止条件及预算。

建议复用 [Atrex Kernel Agent](https://github.com/alibaba/atrex-kernel-agent)、[GEAK](https://github.com/AMD-AGI/GEAK)、[KernelAgent](https://github.com/meta-pytorch/KernelAgent) 和 [TIRx Harness](https://github.com/mlc-ai/TIRx-harness) 的公开思路，先验证兼容性，再决定是否集成。本文不声称已部署这些框架或建立完整多 Agent 系统。

### 13.2 · 面向分布式推理的双时间尺度架构

慢速控制环由 Agent 分析 Runtime State、提出调度/显存/通信/算子优化策略，提交独立实验；快速运行环由 SGLang 等 Runtime 根据经过验证的轻量策略处理实时请求。不要让大型语言模型逐 Token 参与关键路径上的调度决策。

在长上下文 MoE Serving 中，候选策略可能涉及专家负载、KV Residency、循环状态、投机解码与通信压力。局部改善可能增加其他资源开销，因此必须在同一 workload 下验证 TTFT、TPOT、Goodput、显存和成本。

这也是本文与[融合边界、GPU 调度与 Agent 驱动优化](/blog/2026/12/09/megakernel-agent-driven-optimization/)的连接点：Agent 生成候选，Harness 管理实验，独立 Evaluator 提供证据，CI/CD 控制交付。多 Agent 是否优于单 Agent，以及预算感知实验选择是否优于人工规则、随机搜索或其他优化方法，需要在同等资源预算下通过对照实验验证。

**Model Lifecycle、Runtime Engineering、Agent Harness 是三条不同但可共享基础设施的研发链。它们的共同目标不是让所有流程无限自动化，而是让每一个被交付的模型、代码和策略都有可复现、可审计的证据。**


---

## 参考资料

- Bo Peng, 2026-12-15：[Lachesis: Proving GPU kernels in Lean (Part 1)](https://p-b-p-b.github.io/blog/2026/lachesis-part-1/)；[Lachesis 源码](https://github.com/builtin-pb/lachesis)；[Lean 官方文档](https://lean-lang.org/doc/reference/latest/)；[NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)。

- 清留，得物技术，2026-12-02：[AI时代的CI/CD：准入准出Agent的工程实现与演进（微信公众号原文）](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA%3D%3D&idx=1&mid=2247547918&sn=cbb481f8553bb3f76fea9853971c0648) · [可读转载](https://shuwu5.cn/article/8192.html)
- [GitHub Actions 官方文档](https://docs.github.com/en/actions)；[SGLang PR Test Workflow](https://github.com/sgl-project/sglang/blob/main/.github/workflows/pr-test.yml)
- SGLang 公开案例：[DP Health #35721](https://github.com/sgl-project/sglang/pull/35721)、[PP Stream #47614](https://github.com/sgl-project/sglang/pull/47614)、[EPLB #48404](https://github.com/sgl-project/sglang/pull/48404)、[DCP A2A #49455](https://github.com/sgl-project/sglang/pull/49455)
- PyTorch：[Tensor.record_stream](https://docs.pytorch.org/docs/stable/generated/torch.Tensor.record_stream.html)
- 《AI Infra 学习记录 Day35：CI/CD for ML》，阅读材料（原文链接未提供）；第 12 章重新整理其示例与工程边界。
- 模型流水线官方文档：[Argo Workflows](https://argo-workflows.readthedocs.io/en/latest/)、[Kubeflow Trainer](https://github.com/kubeflow/trainer)、[DVC](https://doc.dvc.org/)、[MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/)、[KServe](https://kserve.github.io/website/)。

*说明：PR 案例使用此前文章整理的公开证据，不代表最新合并状态；测试数据仅对应当时配置。本文未披露内部流水线配置、内部日志或生产数据。*
