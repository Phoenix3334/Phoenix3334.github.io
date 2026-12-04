---
layout: post
title: "AI Infra 的 CI/CD：从 Issue、PR 到 Agent 质量门禁"
date: 2026-11-20 09:00:00 +0800
last_modified_at: 2026-12-04 20:12:00 +0800
lang: zh-CN
summary: "从 SGLang 开源协作与 GPU 回归出发，理解 CI/CD、风险驱动测试、准入准出 Agent，以及多 Agent 算子优化背后的 Evaluation Infrastructure。"
tags: [AI-Infra, CI-CD, SGLang, Testing, Code-Review, Agent, GPU]
---

AI Coding 让代码生成越来越快，但在训练与推理系统中，一段代码能够编译、通过单测，并不意味着它在真实 GPU 上正确，更不意味着它能提高端到端吞吐。

参与 SGLang 的开源贡献后，我逐渐意识到：从 Issue、PR、CI、Review 到版本发布，真正贯穿始终的是一条**可复现、可追踪、可验收的证据链**。当多个 Agent 同时生成算子优化方案时，这条链路的重要性进一步上升。

> **AI Coding 扩大候选实现的生产能力；CI/CD 保障交付过程；Evaluation Infrastructure 决定我们能否可靠地判断候选实现的质量。**

本文于 2026 年 12 月 4 日更新，参考得物技术关于准入准出 Agent 的公开实践，并结合 SGLang 公开 Issue/PR 讨论训推系统的工程挑战。文中的 Agent 架构是个人设想，不代表实习所在公司的内部实现。

<p align="center"><a href="/assets/posts/cicd-issue-pr-review-overview.svg"><img src="/assets/posts/cicd-issue-pr-review-overview.svg" width="100%" alt="Issue、PR、CI、Review、Merge 与部署的工程协作链路"></a></p>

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

<p align="center"><a href="/assets/posts/cicd-test-evidence-layers.svg"><img src="/assets/posts/cicd-test-evidence-layers.svg" width="100%" alt="静态检查、单测、GPU 集成测试、端到端及性能验证的证据分层"></a></p>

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

~~~text
             Objective + Reference + Constraints
                           |
                Parallel Coding Agents
                           |
                   Admission Gate
                  (risk / test plan)
                           |
            CI Orchestrator + GPU Scheduler
                           |
          Correctness / Microbench / E2E / Stress
                           |
               Evidence Store + Evaluator
                           |
                Release Gate + Review
                  /                 \
          feedback / retry      accepted candidate
                  |                 |
            Coding Agents     Merge / Artifact
                                    |
                              CD / Observability
                                    |
                             New regression case
~~~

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

---

## 参考资料

- 清留，得物技术，2026-12-02：[AI时代的CI/CD：准入准出Agent的工程实现与演进（微信公众号原文）](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA%3D%3D&idx=1&mid=2247547918&sn=cbb481f8553bb3f76fea9853971c0648) · [可读转载](https://shuwu5.cn/article/8192.html)
- [GitHub Actions 官方文档](https://docs.github.com/en/actions)；[SGLang PR Test Workflow](https://github.com/sgl-project/sglang/blob/main/.github/workflows/pr-test.yml)
- SGLang 公开案例：[DP Health #35721](https://github.com/sgl-project/sglang/pull/35721)、[PP Stream #47614](https://github.com/sgl-project/sglang/pull/47614)、[EPLB #48404](https://github.com/sgl-project/sglang/pull/48404)、[DCP A2A #49455](https://github.com/sgl-project/sglang/pull/49455)
- PyTorch：[Tensor.record_stream](https://docs.pytorch.org/docs/stable/generated/torch.Tensor.record_stream.html)

*说明：PR 案例使用此前文章整理的公开证据，不代表最新合并状态；测试数据仅对应当时配置。本文未披露内部流水线配置、内部日志或生产数据。*
