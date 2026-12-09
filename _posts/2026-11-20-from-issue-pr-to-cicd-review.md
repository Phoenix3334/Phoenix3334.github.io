---
layout: post
title: "AI Infra 的 CI/CD：从 Issue、PR 到 Agent 质量门禁"
date: 2026-11-20 09:00:00 +0800
last_modified_at: 2026-12-09 10:40:00 +0800
lang: zh-CN
summary: "从 SGLang 开源协作与 GPU 回归出发，理解 CI/CD、风险驱动测试和 Agent 质量门禁；进一步参考 vLLM、KernelAgent 等公开实践，拆解 GPU Runner、性能门禁与 Evaluation Infrastructure 的搭建。"
tags: [AI-Infra, CI-CD, SGLang, Testing, Code-Review, Agent, GPU]
---

AI Coding 让代码生成越来越快，但在训练与推理系统中，一段代码能够编译、通过单测，并不意味着它在真实 GPU 上正确，更不意味着它能提高端到端吞吐。

参与 SGLang 的开源贡献后，我逐渐意识到：从 Issue、PR、CI、Review 到版本发布，真正贯穿始终的是一条**可复现、可追踪、可验收的证据链**。当多个 Agent 同时生成算子优化方案时，这条链路的重要性进一步上升。

> **AI Coding 扩大候选实现的生产能力；CI/CD 保障交付过程；Evaluation Infrastructure 决定我们能否可靠地判断候选实现的质量。**

本文于 2026 年 12 月 4 日、12 月 9 日更新，参考得物技术关于准入准出 Agent 的公开实践，并结合 SGLang 公开 Issue/PR 讨论训推系统的工程挑战。文中的 Agent 架构是个人设想，不代表实习所在公司的内部实现。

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


---

## 参考资料

- 清留，得物技术，2026-12-02：[AI时代的CI/CD：准入准出Agent的工程实现与演进（微信公众号原文）](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA%3D%3D&idx=1&mid=2247547918&sn=cbb481f8553bb3f76fea9853971c0648) · [可读转载](https://shuwu5.cn/article/8192.html)
- [GitHub Actions 官方文档](https://docs.github.com/en/actions)；[SGLang PR Test Workflow](https://github.com/sgl-project/sglang/blob/main/.github/workflows/pr-test.yml)
- SGLang 公开案例：[DP Health #35721](https://github.com/sgl-project/sglang/pull/35721)、[PP Stream #47614](https://github.com/sgl-project/sglang/pull/47614)、[EPLB #48404](https://github.com/sgl-project/sglang/pull/48404)、[DCP A2A #49455](https://github.com/sgl-project/sglang/pull/49455)
- PyTorch：[Tensor.record_stream](https://docs.pytorch.org/docs/stable/generated/torch.Tensor.record_stream.html)

*说明：PR 案例使用此前文章整理的公开证据，不代表最新合并状态；测试数据仅对应当时配置。本文未披露内部流水线配置、内部日志或生产数据。*
