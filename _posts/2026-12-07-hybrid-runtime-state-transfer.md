---
layout: post
longform: true
editorial_focus: true
title: "从 KV Cache 到 Hybrid Runtime State：混合 Attention 的 P/D 分离、状态迁移与一致性"
date: 2026-12-07 12:00:00 +0800
lang: zh-CN
summary: "以 Kimi K3/K3.1、SGLang 与 vLLM Ascend Mooncake 为背景，从分页 KV、滑窗、压缩 MLA 与 KDA/Mamba 递推状态出发，设计支持非对称并行的组件级状态迁移协议，并附 AI Infra 面试自测。"
tags: [Attention, Kimi-K3, KDA, MLA, PD-Disaggregation, SGLang, vLLM-Ascend, Runtime, Distributed-Systems]
permalink: /blog/2026/12/07/hybrid-runtime-state-transfer/
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 5 个问题（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">先尝试口述再展开参考回答；每组、每题均默认收起。详细推导与实验边界见原正文。</p>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>昨天面试 · State 与容量</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · KV Cache 和 Recurrent State 有什么区别？</strong></summary>
<p><strong>参考回答：</strong>Full/MLA KV 按 token 或 block 保存历史，SWA 只保留有效窗口，KDA/Mamba 以请求和 head/state component 为逻辑单位原地更新。混合模型的资源容量由不同池和请求槽位共同约束。</p>
<figure style="margin:12px 0"><a href="/assets/posts/hybrid-state-capacity-admission.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/hybrid-state-capacity-admission.svg" width="100%" alt="复习示意图：hybrid-state-capacity-admission" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · P/D 并行拓扑不对称，混合状态如何迁移？</strong></summary>
<p><strong>参考回答：</strong>先定义组件逻辑坐标和模型/布局契约，按目标所有权做重新分片；预分配、规划传输、校验版本、完成可见性后才提交 Decode Ready。不能直接按 rank 或物理 block id 复制。</p>
<figure style="margin:12px 0"><a href="/assets/posts/hybrid-runtime-state-transfer.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/hybrid-runtime-state-transfer.svg" width="100%" alt="复习示意图：hybrid-runtime-state-transfer" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · Chunked Prefill 与 Speculation 的可变状态如何处理？</strong></summary>
<p><strong>参考回答：</strong>已完成的不可变 KV 可提前迁移；SWA ring 和 recurrent state 必须在一致边界快照或版本化。verify 拒绝时只截断 KV 不够，递推状态需 checkpoint/replay；失败时确保远程写入 drain 后才回收 buffer。</p>

</details>

<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · 如何验证非对称 P/D 迁移？</strong></summary>
<p><strong>参考回答：</strong>固定模型、精度和确定性条件，用 colocated 参考对比；覆盖页边界、窗口回绕、多 chunk、非对称拓扑、失败重试，比较 logits/组件状态及端到端 TTFT、吞吐。网络成功不等于模型状态正确。</p>

</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>分布式执行</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · DCP 与 DP Attention 的区别？</strong></summary>
<p><strong>参考回答：</strong>DCP 切同一请求 Context，局部 attention 后按 LSE 加权归并；DP Attention 切请求，每 rank 管自己的状态。DCP 的逻辑页与物理布局可能需要 relayout，不能直接把 rank 编号作为跨机器所有权。</p>
<figure style="margin:12px 0"><a href="/assets/posts/hybrid-runtime-state-transfer.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/hybrid-runtime-state-transfer.svg" width="100%" alt="复习示意图：hybrid-runtime-state-transfer" loading="lazy" decoding="async"></a><figcaption style="font-size:.85em">点击查看高清 SVG</figcaption></figure>
</details>
</div>
</details>
</div>
</details>
<!-- infra-review-end -->


<div class="focus-lead"><p>当一个模型同时包含 Full Attention、Sliding Window 与 Linear Attention，P/D 分离就不再是简单的 KV block copy。<strong>传输必须保持模型状态的逻辑语义、分片所有权、生命周期和提交边界。</strong> 网络返回成功并不等于 Decode 已经获得合法状态。</p></div>

<nav class="focus-jumps" aria-label="快速跳转"><a href="#model">K3 与混合状态</a><a href="#coordinates">四类寻址</a><a href="#ownership">非对称并行</a><a href="#protocol">迁移协议</a><a href="#chunk">快照一致性</a><a href="#performance">性能与容量</a><a href="#verification">验证</a><a href="#sglang">SGLang 上游</a><a href="#interview">面试自测</a></nav>

上一篇 [Attention 机制综述](/blog/2026/11/19/attention-from-gqa-to-kimi-k31/) 讨论了 MHA、GQA、MLA、DSA 和 KDA 如何改变历史的存储、读取和更新方式；[异构计算综述](/blog/2026/12/06/heterogeneous-inference-efficiency/) 讨论了计算任务如何映射到不同资源。本篇连接两者：任务迁移以后，**怎样把模型的状态交给新的执行者**？

公开案例参考 vLLM Ascend [PR #20152](https://github.com/vllm-project/vllm-ascend/pull/20152) 与 [PR #20625](https://github.com/vllm-project/vllm-ascend/pull/20625)。前者的公开说明明确涉及 GLM-5.3-Flash 混合缓存组件、不同 cache group 的独立传输、压缩行、环形/tail state、DCP token 分片、MLA 副本以及 Mamba/KDA head 所有权。本文将这些机制抽象为通用系统设计题，**不是对 PR 的逐行复刻，也不是本人在 K3 或昇腾上完成的新迁移实现或实测**。K3/K3.1 与 GLM 的模型状态及支持矩阵需要分开理解。

<figure class="technical-figure overview-figure"><a class="figure-image" href="/assets/posts/hybrid-runtime-state-transfer.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/hybrid-runtime-state-transfer.svg" alt="四类状态组件通过逻辑坐标与源目标所有权映射后传输，最终在统一边界完成提交" decoding="async"></a><figcaption><span class="figure-number">架构总览</span><span>组件语义 → 所有权映射 → 数据迁移 → 完整快照提交。示意为本文提出的通用设计。</span><a class="figure-expand" href="/assets/posts/hybrid-runtime-state-transfer.svg" target="_blank" rel="noopener noreferrer">查看高清图 ↗</a></figcaption></figure>

<div class="focus-kicker">01 / MODEL STATE</div>
<h2 id="model" class="focus-chapter">从 Kimi K3/K3.1 理解为什么需要多种 State</h2>

### 1. 模型机制决定迁移对象，而不是连接器决定

标准 Attention 在前缀处理后需要 K/V；MLA 采用 latent 表示与位置相关的 key；KDA 维护递推状态及必要的短卷积历史。K3 混合 MLA 与 KDA，K3.1 的 sparse MLA 还引入索引相关状态。两者都需要保持混合状态一致，而不是只发送一种 KV。

~~~text
K3:   MLA latent / position-related cache + KDA recurrent / conv state
K3.1: sparse MLA cache + index-related cache + KDA recurrent / conv state
~~~

这些为逻辑组件描述，并不意味着所有版本都采用独立物理 pool，也不意味着 K3 同时含有本文举例的所有 Full/SWA/压缩行组件。状态的具体布局以模型和框架版本为准。

对于某个已经处理 n 个输入 Token 的请求，定义逻辑边界 n（已经消费 [0,n)）。一个能够继续生成的状态可抽象为：

~~~text
State(request, n) = { required components of every relevant layer at n }
~~~

除缓存外，还需要对齐请求长度、位置/序列元数据，以及首个生成 Token、logits 或采样交接约定。Prefill 端是否负责生成首 Token 因系统而异，不能重复消费或遗漏同一个 Token。本文聚焦缓存和状态交接，不规定所有 Serving engine 的采样协议。

<div class="focus-kicker">02 / ADDRESSING</div>
<h2 id="coordinates" class="focus-chapter">四种逻辑坐标：不要把 State 当成同一种 Block</h2>

| 组件 | 逻辑标识 | 物理映射 | 更新语义 |
| --- | --- | --- | --- |
| Paged KV | layer, token range, KV head | 双端各自 block table | 追加为主 |
| Sliding Window | layer, valid logical window | ring slot 或 tail block | 滚动覆盖 |
| MLA / compressed cache | latent/rope/index component, logical row | layout-specific physical row | 按布局追加或压缩 |
| KDA/Mamba | layer, head/state component | head shard, state slot | 递推、可变 |

### 2. 分页 KV：逻辑 token 与物理 block 解耦

假设 block size=4，源端前 8 个 Token 对应 block [7, 12]，目标端分配 [31, 4]。逻辑序列相同，物理块编号不同。迁移计划是 src7→dst31、src12→dst4，而不是复制块号。若最后一页未填满，还应尊重有效范围，不能让 padding 成为有效历史。

### 3. Sliding Window：相同槽号不代表同一个 Token

采用教学用 W=4、slot(p)=p mod 4：

~~~text
boundary n=7 : valid positions [3,7)
slot 0  1  2  3
     4  5  6  3

boundary n=9 : valid positions [5,9)
slot 0  1  2  3
     8  5  6  7
~~~

接收端要知道窗口边界以及逻辑位置与目标槽位的映射。不是所有 SWA 实现都直接使用 token mod W 的环；有些使用分页尾块、其他对齐与窗口规则。必须读取对应 backend 的布局定义。

### 4. MLA：特征维压缩与缓存行压缩是不同概念

MLA latent compression 改变每个 Token 需要保存的特征表示；某些缓存组件的 compress_ratio 则决定逻辑位置和实际物理行之间的关系。二者不能混为一谈。源端还可能存在复制，目标端可能按 context 重新分片。连接器需保留 dtype、shape、stride、storage offset、有效行范围等元数据。**Stride 是相邻块地址间距，不等于实际 payload 大小。**

Sparse MLA 的 Index Key 是另一个逻辑组件；即使 latent KV 正确，缺失或错位的 index state 也可能让 Decode 选择错误历史位置。

### 5. KDA/Mamba：状态归属于 head 与请求

将某类线性递推机制抽象为 S(n)=f(S(n-1),x(n-1))。历史已经被融合到当前状态，通常不再需要每个历史 Token 的 KV 页；但需要递推矩阵、卷积历史等完整必要组件。具体 KDA、Mamba 公式和状态 shape 不同，这里不把二者视为同一个模型。

固定形状的当前 state 不意味着没有其他内存开销：并发请求、检查点、speculation 和短卷积状态仍需分配空间。逻辑 head 范围与目标本地 state slot 是两个不同的坐标。

<div class="focus-kicker">03 / OWNERSHIP &amp; PARALLELISM</div>
<h2 id="ownership" class="focus-chapter">非对称并行：谁计算、谁存储、谁消费？</h2>

### 6. TP、PCP、DCP 不应被简化为 Rank 编号

TP 常沿张量或 head 切分；PCP 沿 Prefill context 进行并行计算；DCP 沿 Decode context 分布历史状态和计算。Attention DP 副本则决定请求落在哪个组。不同实现可能对 MLA latent 复制或分片，也可能对递推状态使用不同于 KV 的分布方式。

抽象每个组件 c 的源、目标逻辑所有权：

~~~text
O_P(c, logical region) -> valid source owner(s)
O_D(c, logical region) -> required destination owner(s)
~~~

Transfer Planner 对目标需求和源可用范围求交集，选择合法来源并生成 pack/scatter/convert 操作。若需要分片转换，目标可能从多个来源接收；若存在复制，可能只需从一个有效源读取后 fan-out。复制状态也必须属于同一 epoch 和边界。

### 7. 一个具体的 head 重分布例子

假设有 8 个逻辑 state heads，源端 TP=4，每 rank 两个 head；目标 TP=2，每 rank 四个 head。仅为连续 head 分片的教学示例，不代表任意 TP/PCP/DCP 组合受实际框架支持。

| 源 rank | 逻辑 heads | 目标 rank | 目标本地范围 |
| --- | --- | --- | --- |
| P0 | 0–1 | D0 | 0–1 |
| P1 | 2–3 | D0 | 2–3 |
| P2 | 4–5 | D1 | 0–1 |
| P3 | 6–7 | D1 | 2–3 |

~~~text
P0 [H0,H1] ─┐
P1 [H2,H3] ─┴─> D0 [H0,H1,H2,H3]

P2 [H4,H5] ─┐
P3 [H6,H7] ─┴─> D1 [H4,H5,H6,H7]
~~~

对递推状态，如果每个 head 有一个固定 shape 的矩阵和 conv history，就分别映射每个组件。对 Paged KV，需进一步处理 token range × head range；对 MLA latent 则不能简单照抄 GQA head 规则，因为 latent 可能跨 TP 复制或采用不同分片策略。

这也是 [DCP 与 Attention 机制](/blog/2026/11/19/attention-from-gqa-to-kimi-k31/) 中的通信问题与状态迁移的区别：DCP LSE Merge 合并当前 attention 输出，而 P/D transfer 重新建立后续计算所需的历史状态。

<div class="focus-kicker">04 / DESIGN PROPOSAL</div>
<h2 id="protocol" class="focus-chapter">系统设计题：实现一个 Component-aware State Transfer Protocol</h2>
<p class="focus-chapter-deck">以下是面试与研究用的通用设计，抽象借鉴公开 PR；不是该 PR 的实际接口定义。</p>

### 8. Control plane：先定义组件契约

每个请求导出一个 manifest，列出预期组件及其逻辑边界。组件元数据应足以描述：

~~~text
SnapshotManifest:
    request_id, attempt_id, model_revision, boundary_n
    expected_components, source_parallel_layout
    ComponentDescriptor:
        layer_id, kind, component_id
        logical_extent, dtype, shape, layout_version
        block_stride, payload_size, storage_offset
        ownership_map, update_semantics
~~~

实际实现可把不随请求变化的 schema 缓存在连接器初始化阶段，避免重复传输大块元数据。控制面首先检查模型权重版本、位置编码、精度及布局兼容。若不兼容，只有已验证的转换才能使用，否则拒绝迁移或重新 Prefill。不能假设不同硬件的缓存 bytes 天然兼容。

### 9. Data plane：计划、预分配、传输

接收端先为所有必要组件预留目标内存；发送端按逻辑范围和所有权查找源 buffer。Transfer Planner 将目标范围拆成可传输的连续片段，必要时执行 gather/pack、RDMA 或其他 transport、scatter/unpack 与布局转换。

~~~text
prepare(request, epoch, target):
    validate_semantics_and_layout()
    reserve_all_required_target_components()
    plan = intersect(source_ownership, target_ownership)
    assert complete_logical_coverage(plan)

transfer(plan):
    retain_or_snapshot_source_buffers()
    execute_transfers_with_dependencies()
    wait_for_transport_completion_and_target_visibility()
    verify_expected_component_coverage()
~~~

对于源端重复副本，可选择拓扑更近、压力更低的合法副本；对于多个目标 TP peers，按目标真正需要的数据 fan-out。不要因优化消息数而跨越不同请求或 epoch 的有效边界。

### 10. State machine：什么时候才算 Decode Ready？

~~~text
PREFILLING -> PREPARED -> TRANSFERRING -> VERIFIED -> COMMITTED -> DECODE
                   |            |            |
                   +------------+------------+----> ABORT / RETRY
~~~

COMMITTED 是逻辑可见性门槛，不要求所有网络传输一次性原子完成。必须满足：

- manifest 中所有必需组件的逻辑覆盖完整。
- request / attempt / model semantics / boundary 一致。
- 目标数据可见，相关执行依赖已建立。
- 目标 reservation 有效，源和目标 buffer 生命周期受到保护。
- 只有当前 attempt 可以进入 Decode；旧 attempt 不能覆盖复用地址。

重试应具有幂等或去重机制。超时后释放 buffer 前，要处理仍在飞行的传输、注册内存和旧写入；仅在 metadata 中增加 epoch 不足以阻止 stale RDMA write。失败时回退至重新 Prefill 或其他经过验证的恢复路径。

<div class="focus-kicker">05 / SNAPSHOT CONSISTENCY</div>
<h2 id="chunk" class="focus-chapter">Chunked Prefill：从过程态到最终快照</h2>

### 11. 不可变历史与可变状态的生命周期不同

假设前缀 12 Token、chunk size=4、window=4：

| Prefill 进度 | Full KV | Sliding Window | Recurrent State |
| --- | --- | --- | --- |
| n=4 | [0,4) | [0,4) | S4 |
| n=8 | [0,8) | [4,8) | S8 |
| n=12 | [0,12) | [8,12) | S12 |

Full KV 中已经完成且不会再修改的历史区域，可以在满足依赖和源生命周期约束时提前发送。窗口槽和递推状态则可能被下一 chunk 覆盖，必须使用最终快照或隔离的版本化 buffer。

~~~text
P compute:    chunk 1 -------- chunk 2 -------- chunk 3
KV transfer:       pages 1          pages 2          pages 3
mutable state:   S4 / W4          S8 / W8          S12 / W12
                                                       |
                                          final snapshot + ACK
                                                       |
D scheduler:  NOT READY ---------------------------- READY
~~~

错误案例：D 的 Full KV 已经到 n=12，但 window 或 recurrent state 仍是 n=8；所有字节都可能无损到达，模型语义仍是错误的。**传输完成与提交完成是两个事件。**

这里与 CUDA Stream 的异步生命周期问题很相似：执行完成、buffer 可复用和消费者可读取需要分别满足正确依赖。公开 [SGLang #47614](https://github.com/sgl-project/sglang/pull/47614) 讨论跨 stream Tensor 生命周期；它是理解这种问题的工程类比，不是本文迁移协议的实现证据。

### 12. Speculative Decoding 与 Prefix Cache 的进一步要求

Speculative Decoding 的 verify 阶段可能执行多个候选 Token。只接受部分候选时，递推状态必须回到被接受边界，通常需要 checkpoint、独立 buffer 或 replay；不能只改变有效 token count。Prefix Cache 同样必须找到对应前缀的完整状态，Full KV 命中并不自动意味着混合状态全部命中。缓存复用与 P/D 迁移是不同的路径，布局支持和一致性条件应分别验证。

<div class="focus-kicker">06 / PERFORMANCE &amp; CAPACITY</div>
<h2 id="performance" class="focus-chapter">从字节数到关键路径：如何提高算力效能？</h2>

### 13. 先计算需要迁移多少数据

对于标准未压缩 GQA，单请求逻辑 KV 大小近似为 2 × layers × tokens × Hkv × head_dim × bytes。SWA 只保留有效窗口（实际还可能有 block 对齐）；MLA 按实际 latent/rope/index 与压缩行布局计算；递推状态按 head 数、矩阵/conv shape 和 dtype 计算。

~~~text
Logical bytes = sum(required logical payloads)
Wire bytes    = sum(actual planned transfer segments)
~~~

两者不一定相等：目标复制可能增加 wire bytes；缓存命中、合法副本复用或分片可能改变实际网络流量，padding 和协议开销也需要明确统计口径。

假设一个教学模型的目标逻辑 payload 为 Full KV 256 MiB、window 8 MiB、compressed cache 32 MiB、recurrent state 24 MiB，共 320 MiB。若一次无复制的传输有效聚合带宽为 40 GB/s，纯 payload 时间下限约 8.39 ms。若一部分 KV 提前与 Prefill 重叠，暴露在关键路径上的时间可能更短，但 pack、排队、最后状态到达、同步和提交会增加实际延迟。

~~~text
T_handoff ≈ critical_path(
    planning, reserve, pack, transfer, unpack, fence, commit
)
~~~

测量 TTFT 不能把各设备平均带宽或总字节数直接当关键路径。优化优先考虑小消息聚合、合适的分片粒度、layerwise overlap、目标预分配、拓扑感知与热点控制；先保证正确性再比较性能。

### 14. 多种资源预算决定 Admission

假设某个 Decode engine 有 100 个可用递推槽，KV 资源能容纳 160 条当前长度的请求，其他限制支持 120 条，则有效并发至多 100。即使 KV usage 不高，仍可能因 state pool 耗尽无法准入。这里的 100/160/120 为教学数字，不是 K3 实测。

#### 为什么 Recurrent State 与并发线性相关，而与上下文长度无关？

在固定模型配置下，设 B 为当前活动请求数，L_i 为第 i 个请求的有效上下文长度，N_r 为递推层数，H_s 为每层本地状态 Head 数，d_k、d_v 为状态矩阵维度，s 为状态元素字节数。暂不考虑卷积、对齐、快照、前缀共享和副本：

~~~text
KV bytes        ≈ c_kv × Σ_i L_i
Recurrent bytes = B × N_r × H_s × d_k × d_v × s
                = B × c_state

等长请求下：
M_state ≈ B (c_kv L + c_state)
~~~

c_kv 必须按实际 GQA/MLA/DSA 缓存格式计算，c_state 必须按实际并行切分和 dtype 计算。SWA 应使用有效窗口长度而非完整 L。Mamba-1 的状态形状也与 KDA/GDN 不同。

| 改变压测变量 | Full KV 逻辑容量需求 | 最新 Recurrent State 需求 |
| --- | --- | --- |
| B 翻倍，L 不变 | ×2 | ×2 |
| L 翻倍，B 不变 | ×2 | 不变 |
| B、L 同时翻倍 | ×4 | ×2 |


<p align="center">
  <a href="/assets/posts/hybrid-state-capacity-admission.svg" target="_blank" rel="noopener noreferrer" title="打开 SVG 原图">
    <img src="/assets/posts/hybrid-state-capacity-admission.svg" width="100%" loading="lazy" alt="固定并发扫描上下文长度时 KV 线性增长而 State 不变，固定长度扫描并发时两者线性增长，以及双内存池准入约束">
  </a>
</p>

*补充图 · 两条容量曲线与双资源预算：固定上下文不等于固定请求数。*

原因是 KV 是按 Token 追加的历史记录，而 Recurrent State 是不断更新的固定维度矩阵 S_t。SSM 描述状态如何更新，转移矩阵不是这里需要为每个请求长期缓存的历史状态。具体数学形式见[注意力机制综述](/blog/2026/11/19/attention-from-gqa-to-kimi-k31/)。

若采用独立的 KV 与 State Pool，忽略其他限制，对等长请求可写出简化容量上限：

~~~text
B_max ≤ min(
    floor(C_kv / (c_kv × L)),
    floor(C_state / c_state),
    scheduler_limit
)
~~~

若在同一内存预算 C 下理想地联合分配，则近似有 B_max ≤ floor(C / (c_kv L + c_state))，实际仍受对齐、碎片、保留额度与并行布局约束。统一物理池不等于取消两种状态的语义差异。

**长上下文主要挤压 KV Token Budget；短上下文高并发可能先耗尽 State Slot Budget。** P/D handoff 中，当前递推状态的逻辑传输量也不随 L 增长，但跨设备重分布、副本、排队及快照会改变实际 Wire Bytes 与关键路径。

这里的 O(B) 说的是每请求最新持久化状态的逻辑容量，而不是 GPU 上所有已预分配的物理显存。Prefix Cache 检查点、Speculative Decoding 的临时状态、Short Conv、Chunk Prefill workspace 都需要单独统计。Prefill 处理更多 Token 仍然需要更多计算；不能从固定状态容量推导出 Prefill 耗时与上下文无关。

Runtime 的状态向量需要包含：

~~~text
memory = { KV residency, window capacity, recurrent slots }
layout = { component ownership, replicas, compatibility }
readiness = { boundary, epoch, transfer progress, commit }
pressure = { queue, link occupancy, expert load, hardware state }
~~~

调度可先过滤不兼容或无法预留完整状态的目标，再在可行集合中比较 TTFT、TPOT、迁移成本和预期 goodput。这样，状态正确性、容量与 SLO 是约束，而非为了更高吞吐可以随意牺牲的目标。

<div class="focus-kicker">07 / VALIDATION</div>
<h2 id="verification" class="focus-chapter">如何验证正确性与定位问题</h2>

### 15. 最小实验矩阵

| 场景 | 对照或观测 | 优先排除 |
| --- | --- | --- |
| 短输入、同构 P/D | Colocated vs P/D | 组件缺失、基本映射 |
| 跨 block / SWA 边界 | W-1、W、W+1 与多次回绕 | 尾页、槽位、有效范围 |
| 多 chunk | 单 chunk vs 多 chunk | 最终快照、源覆盖 |
| 非对称 TP/PCP/DCP | 同构 vs 公开支持组合 | 所有权、复制、peer 路由 |
| Speculation 接受/拒绝 | 关闭 vs 开启，检查接受边界 | 状态回退、重复消费 |
| 超时/重试/取消 | fault injection | stale write、重复提交、资源泄漏 |

固定模型、精度、输入与采样，先比较首批 logits 或逐 token 输出；异构硬件、归约顺序可能引入合理数值差异，需根据任务和精度设置容差。必要时观察每组件 checksum、shape、逻辑区间、head map、epoch、最后写入及接收确认，而不是只盯总字节数。

验收指标包括组件正确性、失败率、传输字节、pack/unpack 时间、接收等待、TTFT/TPOT P99、SLO goodput。公开 PR #20152 明确其 component CP 实现限制为 PP=1、Prefill DCP 关闭或等于 PCP、Mamba TP 与 PCP 不能同时大于 1。具体版本需阅读相应部署指南；这些限制不是所有模型、连接器或未来实现的普遍规律。

<div class="focus-kicker">07B / SGLANG UPSTREAM</div>
<h2 id="sglang" class="focus-chapter">SGLang 的实际演进：从 Kimi Linear DCP 到统一 P/D 协议</h2>
<p class="focus-chapter-deck">截至 2026-12-07，根据公开 PR、RFC 与 Roadmap 核对。已合入功能、开放 PR、路线图目标分开标记；下列性能数据为上游作者报告，并非本文独立实测。</p>

### 16. Kimi Linear / K3：逐步打通混合状态与非对称并行

| 上游工作 | 核心内容 | 核对状态 |
| --- | --- | --- |
| [#32612](https://github.com/sgl-project/sglang/pull/32612) | Kimi Linear DCP 支持，涉及 PD/DSpark/HiCache 兼容性 | 2026-07-29 merged |
| [#32837](https://github.com/sgl-project/sglang/pull/32837) | P/D dense MLA rows → Decode DCP token relayout，支持 Mooncake/NIXL | 2026-07-31 merged |
| [#37709](https://github.com/sgl-project/sglang/pull/37709) | DSpark DCP1→DCP-N，区分 target 与 replicated draft KV | 2026-09-12 merged |
| [#40045](https://github.com/sgl-project/sglang/pull/40045) | Kimi K3 PP Prefill + DCP Decode + DSpark | 2026-09-20 merged |
| [#40909](https://github.com/sgl-project/sglang/pull/40909) | Hybrid SWA 异构 attention TP，按 token 与 KV head slice | 2026-10-13 merged |
| [#41992](https://github.com/sgl-project/sglang/pull/41992) | 非 DCP 路径 hybrid MLA + appended MHA draft KV 的异构 TP 切片 | Open，尚未合入 |

这些 PR 是不同能力的增量，不能将其合并理解为任意拓扑已经全部支持。例如 #32837 明确支持 P-D attention TP 不等、DCP1→DCP-N，以及相同 DCP 布局之间的传输；不支持 DCP-N→DCP1 或不同 DCP size 的任意重分布。PP 支持 P-PP=N→D-PP=N 与 P-PP=N→D-PP1，而非任意 PP 组合。该 PR 还要求相同 page size 和 KV dtype、attention CP=1，并限制 DCP Decode 的缓存与 backend 选择。后续版本可能扩展这些条件，部署前应检查目标 revision。

#40045 的 PR 说明报告 K3 在 8K 输入、C16 时 TP8 PP1 的 Prefill 9,667 input tok/s 对比 TP4 PP2 的 11,654 input tok/s（+20.6%）；C64 报告 +19.6%。这说明 **P/D 两阶段独立选择并行形态具有实际工程价值**，但结果不是 P/D 总体 goodput 或迁移带宽的直接提升倍数。

### 17. DCP token relayout：同一个 virtual page，两种物理布局

#37709 给出了很好的例子：target MLA KV 按 DCP rank 分片，而 DSpark draft KV 在 DCP 维度复制。假设 physical page size P=4、Decode DCP size N=2，一个 virtual page 对应 P×N=8 个逻辑 token。

~~~text
logical positions    0 1 2 3 4 5 6 7
target rank 0        0   2   4   6
target rank 1          1   3   5   7
draft rank 0         0 1 2 3 4 5 6 7
draft rank 1         0 1 2 3 4 5 6 7
~~~

对位置 pos，令 virtual page 编号为 v，页内偏移 off：

~~~text
v        = pos // (P*N)
off      = pos %  (P*N)
page     = dst_pages[v]
owner    = off % N
target   = page * P + off // N
draft    = page * (P*N) + off
~~~

这是 #37709 所描述的布局关系，示例取连续的 0-based 序列。Target 需要按 stride 选择与 pack；draft 在该 DCP 布局中保存完整 virtual page。不能把 target 的 token-sharding 直接应用给 draft。这里的 DCP 复制也不等于 TP 复制：#41992 针对非 DCP 的另一条路径，指出附加的 MHA draft K/V 在 attention TP 维度可能是 head-sharded，而 target hybrid MLA 条目可能是 replicated。若仍按统一的完整页发送，就可能写越目标注册范围。

因此，**layout 属于组件，而不属于整条请求的单一全局标签**。Transfer Planner 需要按 component × parallel dimension 分别决定 replicated、sharded 或 repacked。

#37709 的公开测试使用 Kimi-Linear-48B-A3B-Instruct、dummy DSpark 与模拟接受长度 4；不能把其测试条件直接当成真实 Kimi K3 的端到端性能。

### 18. 为什么 Shared Protocol 和 TransferPlan 要分离？

SGLang [RFC #33861](https://github.com/sgl-project/sglang/issues/33861) 与 [Tracker #34510](https://github.com/sgl-project/sglang/issues/34510) 指出 Mooncake、NIXL、Mori 曾分别维护 bootstrap、room lifecycle、chunk orchestration、timeout、heartbeat、abort 等相似逻辑，造成语义漂移与重复维护。

~~~text
PD Scheduler / queues
        |
Shared protocol
  request role / room / chunk / timeout / abort / completion
        |
Component-aware TransferPlan
  logical range / layout / ownership / index mapping
        |
Transport
  Mooncake | NIXL | Mori
  memory registration / peer / submit / progress
~~~

图为目标职责划分，不是当前 main 中已经完全统一的调用链。Tracker #34510 显示各后端 Transport 抽取、CommonKVSender/Receiver 及多个完成/失败处理步骤已推进，但完整 Common KVManager、公共 peer 注册、wire version 兼容与 Fake→NullTransport 等仍有未完成项。[Q4 Roadmap #43699](https://github.com/sgl-project/sglang/issues/43699) 将显式 request role 与 canonical per-component TransferPlan 标为完成项，仍不等于所有状态类型、后端和并行组合都已统一覆盖。

[Issue #37765](https://github.com/sgl-project/sglang/issues/37765)（已关闭）进一步解释了为什么协议不能从 payload 猜测语义：

- 空 KV payload 既可能是 Full Prefix Cache Hit，也可能是 CP dummy rank，不能仅用字节数判断请求角色。
- Chunked Prefill 的 materialized range 不一定等于完整请求 logical range。
- HiSparse host page、device KV page 与 allocator page 属于不同的物理域。

取 Issue 中的例子：logical input length=49164，Prefill extend end=49152，page size=64。前者需 769 页、后者需 768 页。两侧的本地推导都可能合理，却不能同时充当同一个传输契约。对于 request-scoped 状态，应显式约定其完整逻辑范围；不同 page size 则需要明确的映射或 repack，而非简单截断不等长的索引列表。

### 19. 状态生命周期：ABORT_ACK 必须意味着远程写入已排空

这与前文提出的快照提交、epoch 和 stale write 问题直接对应。[Q4 Roadmap #43699](https://github.com/sgl-project/sglang/issues/43699) 与 [ADR #44186](https://github.com/sgl-project/sglang/issues/44186) 记录了 Decode KV slot 提前释放可能造成的跨请求静默污染。

~~~text
Request A transfer in flight
        |
A aborts -> allocator releases destination slot too early
        |
Request B reuses the slot
        |
Late remote write from A corrupts B
~~~

SGLang 的相关工作包括：

- [#35049](https://github.com/sgl-project/sglang/pull/35049)、[#41023](https://github.com/sgl-project/sglang/pull/41023)：延迟释放 Decode KV。
- [#40645](https://github.com/sgl-project/sglang/pull/40645)：ABORT_ACK 需等待 in-flight transfer drain。
- [#37077](https://github.com/sgl-project/sglang/pull/37077)：带 room generation 的 abort/ack。
- [#39500](https://github.com/sgl-project/sglang/pull/39500)、[#41128](https://github.com/sgl-project/sglang/pull/41128)：传输校验和与延迟释放观测。

具体异常、超时及未完成 ADR 项以对应版本为准。**逻辑层取消请求不代表数据面已经停止写入。** 安全释放必须建立在真实传输完成、排空或经过验证的隔离/失效机制之上。不能用简单 timeout 证明远程写入已经停止。

这与 [SGLang #47614](https://github.com/sgl-project/sglang/pull/47614) 的 PP Stream Tensor 生命周期有共同的系统原则：allocator 的复用时机必须受异步消费者或写入者的实际生命周期约束。但一个属于 CUDA stream 上的本地 tensor 生命周期，另一个属于跨机器 transport 的远程写入生命周期，具体机制不能混用。

### 20. 从 HBM 预留到 Host Receive：状态迁移也影响算力效能

P/D bootstrap 若过早占用目标 Decode 的 HBM，长 Prefill 可能长时间占住尚不能消费的 KV slots。[Q4 Roadmap](https://github.com/sgl-project/sglang/issues/43699) 记录了 [#40238](https://github.com/sgl-project/sglang/pull/40238) 的 host receive（在设备使用阈值下先接收到 pinned host pool，再在 admission 时恢复）及 [#40703](https://github.com/sgl-project/sglang/pull/40703) 的 prefill_complete allocation policy。

这不是免费扩容：需要测量 host 内存占用、恢复带宽、排队、TTFT 和 device reservation 时机。但它展示了异构计算中的一个实际优化方向：**任务的计算设备与等待期间的状态存储位置不必相同。**

### 21. FlashStates：从跨阶段迁移扩展到跨轮次状态复用

[Roadmap #50700](https://github.com/sgl-project/sglang/issues/50700) 关注 Agentic Workloads 下的混合 KV/Recurrent State 缓存管理，参考 [FlashStates](https://github.com/FutureMLS-Lab/FlashStates)。

Agent 会持续追加、分叉或压缩上下文；缓存策略需要区分 KV 页与 recurrent checkpoint 的依赖关系，以及恢复、重算、容量和复用概率。Roadmap 记录以下已进入 main 的工作：

| 已有能力 | 含义 |
| --- | --- |
| [#50122](https://github.com/sgl-project/sglang/pull/50122) | opt-in state_cost：递推 checkpoint 的成本感知驱逐；Full KV 仍按 recency |
| [#49886](https://github.com/sgl-project/sglang/pull/49886) | hybrid-cache-checkpoints-level，减少不必要 checkpoint |
| [#50018](https://github.com/sgl-project/sglang/pull/50018) | GLM-5.3-Flash 的状态池比例及 lazy buffer 默认设置 |

Unit-level eviction、unit-level GDS、会话级策略、cache-miss attribution，以及与部分 P/D、speculative decoding 路径的验证仍属于路线图中的进一步工作。不要将 state-only cost eviction 与完整 KV/state 联合驱逐混同。

可以将两条技术路线放到一个 Runtime 中：

~~~text
TransferPlan  : where and how to move state
FlashStates   : what to retain, checkpoint or evict
Scheduler     : which requests and resources to admit / select
~~~

对于长上下文 MoE 调度，三者相互影响：缓存驻留决定可迁移字节和恢复成本；迁移与恢复决定目标设备的就绪时间；调度决策又改变 cache pressure 和未来复用机会。研究问题是如何在正确性硬约束下优化 SLO goodput，而不只是分别优化某个局部模块。

### 22. 横向比较：vLLM Ascend 与 SGLang

| 维度 | vLLM Ascend Mooncake #20152 | SGLang 上游路线 |
| --- | --- | --- |
| 直接动机 | GLM-5.3-Flash 组件级 layerwise transfer | Kimi Linear/K3、SWA、draft 等多种布局与协议维护 |
| Layout | compress_ratio、ring/tail state、stride/offset | DCP virtual/physical page、KV head slice、draft/target 区分 |
| Ownership | DCP/MLA replica、Mamba/KDA head ownership | 按具体 PR 支持的 TP/DCP/PP 与组件范围映射 |
| 生命周期 | final Prefill chunk 发布完整组件快照 | room generation、abort/drain、延迟释放及 shared protocol |
| Backend | Ascend Mooncake 路径 | Mooncake / NIXL / Mori 的协议统一规划 |
| 进一步问题 | 其他模型和布局支持范围 | Host receive、Unified Memory、FlashStates |

二者处理同类系统难题，但不是同一个实现，也不能假定支持矩阵相同。#20152 描述的 Ascend component CP 限制不能套到 SGLang K3；SGLang Shared Protocol RFC 的主要范围也不包含其独立 Ascend backend。本文前面提出的通用 manifest/commit 设计是跨实现的概念模型，不声称 SGLang 已完全按该状态机实现。

<div class="focus-kicker">08 / INTERVIEW</div>
<h2 id="interview" class="focus-chapter">AI Infra 面试自测：K3 与混合状态迁移</h2>
<p class="focus-chapter-deck">先自己回答，再展开核对。题库针对混合 Attention、分布式 Runtime 与异构调度，非任何公司官方题库。</p>

<div class="focus-lead"><p><strong>系统设计题（约 2 分钟）：</strong>如果 Prefill 和 Decode 采用不同并行策略，模型又包含 Full Attention、Sliding Window 和 Linear Attention，你会怎样设计状态传输？</p></div>
<details class="hybrid-question"><summary>展开系统设计题参考回答</summary><div><p>我会先区分不同状态组件，Full KV 用 token/block 寻址，滑窗用有效逻辑窗口与槽位，Linear Attention 用 head 和递推状态组件。然后建立源端与目标端的逻辑所有权映射，按目标需要做重新分片，而不是 rank 对 rank 复制。</p><p>协议上先校验模型和布局，预分配目标资源，再按组件规划数据传输。Chunked Prefill 中，已完成的不可变 KV 可以提前传，可变窗口与递推状态需要最终快照或版本化保护。只有所有必要组件对应同一请求和有效边界、传输完成并对 Decode 可见，才提交 Ready。失败时通过 epoch、buffer 生命周期和回退机制保证不会消费旧状态。</p><p>最后用 colocated 对照、滑窗回绕、多 chunk、非对称并行及故障重试验证正确性，再优化 pack、通信重叠和拓扑路径，评价 TTFT、P99 与 Goodput。K3 本身是 MLA 与 KDA 的混合模型，这个设计是从真实模型需求抽象出的通用方案。</p></div></details>

<style>
.hybrid-question{border:1px solid #d8dfe1;border-radius:8px;margin:10px 0;background:var(--paper,#fff);overflow:hidden}
.hybrid-question>summary{cursor:pointer;list-style:none;padding:12px 15px;font-weight:650;display:flex;gap:8px;align-items:baseline;line-height:1.6}
.hybrid-question>summary::-webkit-details-marker{display:none}
.hybrid-question>summary::after{content:"+";margin-left:auto;color:#197f79;font-size:18px;flex-shrink:0}
.hybrid-question[open]>summary::after{content:"−"}
.hybrid-question[open]>summary{border-bottom:1px solid #d8dfe1;background:rgba(25,127,121,.045)}
.hybrid-question>summary:focus-visible{outline:2px solid #197f79;outline-offset:-2px}
.hybrid-question>div{padding:6px 15px 12px}
.hybrid-question p{font-size:.96em;line-height:1.8;margin:9px 0!important}
.hybrid-controls{display:flex;gap:9px;flex-wrap:wrap;margin:15px 0}
.hybrid-controls button{font:inherit;font-size:13px;color:inherit;background:var(--paper,#fff);border:1px solid #d8dfe1;border-radius:5px;padding:7px 12px;cursor:pointer}
</style>
<div class="hybrid-controls"><button type="button" id="hybrid-open">展开全部</button><button type="button" id="hybrid-close">折叠全部</button></div>
<script>
(function(){function toggle(v){document.querySelectorAll(".hybrid-question").forEach(function(d){d.open=v;});}document.getElementById("hybrid-open").addEventListener("click",function(){toggle(true);});document.getElementById("hybrid-close").addEventListener("click",function(){toggle(false);});})();
</script>

<details class="hybrid-question"><summary>01 · Kimi K3 的 P/D 为什么不能只传 KV Cache？</summary><div><p><strong>参考回答：</strong>K3 的混合架构包括 MLA 和 KDA。MLA 保留 latent KV 与位置相关缓存；KDA 需要对应逻辑边界的递推状态及必要的短卷积状态。只有所有必需状态都恢复，Decode 才能继续。K3.1 的 sparse MLA 还涉及 Index Key，不能把 K3.1 的缓存组件直接套到 K3。</p><p><strong>继续追问：</strong>KDA state 固定大小是否代表任意上下文都只需要固定显存？不是，混合模型中的 MLA KV 仍随历史增长，此外还有并发槽位、临时空间和检查点。</p></div></details>
<details class="hybrid-question"><summary>02 · Full Attention、Sliding Window、MLA、Linear Attention 分别如何传？</summary><div><p><strong>参考回答：</strong>先按组件的逻辑寻址规则导出：Full KV 按 token/block，SWA 按有效窗口和槽位，MLA 按实际 latent/压缩行与必要索引，递推状态按 head/state component。然后按目标分片布局重新映射。物理地址、block id 和 rank id 都不能当跨机器逻辑标识。</p><p><strong>继续追问：</strong>MLA 的 latent 压缩是否等同 compress_ratio？不是；前者是特征维度表示，后者在特定组件中描述逻辑位置到物理行的映射。</p></div></details>
<details class="hybrid-question"><summary>03 · P 和 D 使用不同 TP、PCP、DCP 怎么找发送方？</summary><div><p><strong>参考回答：</strong>建立每个组件的逻辑所有权映射，计算源片段与目标片段的交集，选择有效源副本，将相应范围发送到目标 peer。对 KV 关注 token 和 head/latent 布局，对递推状态关注实际 head 与组件归属。不能按 rank 编号硬连。</p><p><strong>继续追问：</strong>若源端有复制，先确认版本一致，再按拓扑和负载选一个合法来源；目标有复制时向所需 peers 分发。</p></div></details>
<details class="hybrid-question"><summary>04 · Chunked Prefill 如何保证状态一致？</summary><div><p><strong>参考回答：</strong>区别可提前搬运的不可变历史页与会被覆盖的窗口和递推状态。以最终 Prefill 边界建立组件清单和 epoch，等待所有必须组件传输、目标可见并校验完成才允许 Decode 消费。源 buffer 在传输完成前不能被覆盖或复用。</p><p><strong>继续追问：</strong>为什么 RDMA completion 不等于 Ready？它只能证明对应操作在其语义下完成，还需要跨组件完成、目标可见性、版本和调度依赖等检查。</p></div></details>
<details class="hybrid-question"><summary>05 · 如何解释 Mamba Usage=1 而 KV Usage 还不高？</summary><div><p><strong>参考回答：</strong>在存在独立或分别受限的状态资源时，请求同时消耗 Token 级 KV 与请求级递推状态槽。递推池耗尽时，KV 尚有空余也不能准入新的请求。实际是否独立物理池取决于框架布局。</p><p><strong>继续追问：</strong>增加并发一定要提高 mem fraction 吗？不一定，应检查各池预算、draft 状态、graph 和峰值工作空间，避免把资源从另一个必要池挤走。</p></div></details>
<details class="hybrid-question"><summary>06 · Speculative Decoding 遇到 KDA 有什么额外问题？</summary><div><p><strong>参考回答：</strong>Draft/Verify 可能执行多个候选位置；最终只提交被接受前缀对应的状态。递推状态原地演化，需要 checkpoint、暂存或 replay 等机制恢复到正确边界。传统 KV 可按有效长度截断，但物理写入仍需同步和所有权约束。</p><p><strong>继续追问：</strong>为什么只回退 token 数不够？递推矩阵或短卷积状态可能已经吸收了被拒绝 token，需要恢复其内容。</p></div></details>
<details class="hybrid-question"><summary>07 · 如果传输失败或重试，如何避免读到旧状态？</summary><div><p><strong>参考回答：</strong>使用 request id、attempt/epoch、snapshot boundary 和组件版本作为标识；接收侧仅允许当前 epoch 写入或使用隔离的 staging buffer；重试去重，超时撤销旧 reservation，确保旧传输不会写入复用内存。必要时重新 Prefill。</p><p><strong>继续追问：</strong>如何处理 stale RDMA write？仅逻辑版本检查不够，还需传输完成/取消与内存注册权限、buffer 生命周期控制。</p></div></details>
<details class="hybrid-question"><summary>08 · 怎么验证 P/D 迁移正确性？</summary><div><p><strong>参考回答：</strong>先用相同模型、精度、确定性条件比较 colocated 与 P/D；测试短请求、分页边界、滑窗回绕、多 chunk、非对称并行和故障重试。必要时比较首批 logits、逐 token 状态或组件校验和，而不是只看最终文本。</p><p><strong>继续追问：</strong>输出不完全一致就是 bug 吗？不同归约顺序和精度可能引入数值差异，应设合理容差并定位偏差最早出现的层和边界。</p></div></details>
<details class="hybrid-question"><summary>09 · 怎么优化迁移的 TTFT？</summary><div><p><strong>参考回答：</strong>先确认正确性，然后分解 planner、排队、pack、传输、unpack、fence 和提交时间。合并小消息、利用 layerwise overlap、按拓扑路由、预分配目标资源，避免不必要的副本和重传。优化后检查端到端 TTFT/TPOT P99 与 goodput。</p><p><strong>继续追问：</strong>为什么带宽打满却 TTFT 不降？瓶颈可能是最后一个可变状态、排队、同步或其他关键路径，平均带宽不是关键路径延迟。</p></div></details>
<details class="hybrid-question"><summary>10 · DCP 的 LSE Merge 与 P/D 状态迁移有什么区别？</summary><div><p><strong>参考回答：</strong>DCP LSE Merge 是当前 attention 输出的跨 rank 数值归约；P/D transfer 是不同阶段之间历史状态的持久化交接和布局转换。前者处理本轮计算结果，后者保证后续计算有正确输入。</p><p><strong>继续追问：</strong>DCP Pack A2A 的粒度优化属于哪类？属于数据布局与通信执行优化；能帮助解释迁移数据面，但不直接实现快照协议。</p></div></details>
<details class="hybrid-question"><summary>11 · 如何把这道题联系自己的 K3 工程经历？</summary><div><p><strong>参考回答：</strong>先讲模型结构与 KV/SSM 两类资源，再用自己真正做过的容量分析、并行通信或 PP 异步生命周期问题解释为什么正确性和资源感知重要。将 Ascend Mooncake 作为公开参考，把本文通用协议描述成设计方案，不宣称本人实现过该 PR。</p><p><strong>继续追问：</strong>如果问到具体 K3 配置，使用简历与公开可核对证据中的版本、硬件、指标，不将 GLM 的实现限制套到 K3。</p></div></details>
<details class="hybrid-question"><summary>12 · 如何将 Hybrid State 加入 Runtime-State-Aware Scheduler？</summary><div><p><strong>参考回答：</strong>将状态容量、所有权、驻留、准备状态和预计迁移成本纳入 admission/routing/placement。先过滤不兼容或状态未就绪的目标，再比较延迟、资源压力与成本。正确性为硬约束，优化 SLO goodput 或单位有效 Token 成本。</p><p><strong>继续追问：</strong>如何验证新策略？固定模型与 workload，对照静态、简单启发式及新策略，报告尾延迟、有效吞吐、额外开销、失败率和消融。</p></div></details>

<details class="hybrid-question"><summary>13 · SGLang #32837 的非对称 DCP 到底支持哪些组合？</summary><div><p><strong>参考回答：</strong>该 PR 支持 DCP1→DCP-N 的 MLA token relayout，以及匹配的 DCP-N→DCP-N；不支持 DCP-N→DCP1 或任意 N→M。P/D attention TP 可以不同，但还受 PP、CP、缓存配置、backend、page size 与 dtype 约束。</p><p><strong>继续追问：</strong>为什么不能简单改变 TP/DCP 参数？因为物理页、token ownership、目标 buffer 和协议需要支持对应转换。</p></div></details>
<details class="hybrid-question"><summary>14 · K3 + DSpark 为什么不能把 target 和 draft KV 当成同一个布局？</summary><div><p><strong>参考回答：</strong>#37709 的 target MLA KV 在 DCP 维度分片，draft 在该维度复制；#41992 又指出某些附加 MHA draft 在 TP 维度按 head 切分。必须针对 component 和并行维度建立 layout，而非把整个请求都视为 replicated MLA。</p><p><strong>继续追问：</strong>virtual page size=P×N 时，target row 与 draft row 怎么计算？参考正文公式。</p></div></details>
<details class="hybrid-question"><summary>15 · Shared Protocol、TransferPlan 与 Transport 有何区别？</summary><div><p><strong>参考回答：</strong>Protocol 管理请求角色、room、chunk、完成、取消与错误；TransferPlan 定义组件逻辑范围、布局与源目标映射；Transport 完成注册、peer、提交与数据移动。共同协议应避免每个 backend 重复推导模型语义。</p><p><strong>继续追问：</strong>路线图中有哪些已完成？Transport 抽取及多个生命周期步骤已推进，完整 common manager 与 wire 迁移仍有未完成工作。</p></div></details>
<details class="hybrid-question"><summary>16 · 为什么 ABORT_ACK 不能只表示收到取消消息？</summary><div><p><strong>参考回答：</strong>因为远程写可能仍在飞行，目标 KV slot 若提前复用，会污染其他请求。ACK 应与实际排空语义关联，并结合 room generation、延迟释放、内存注册与故障恢复。</p><p><strong>继续追问：</strong>这和 record_stream 有什么共同点？都需要保护异步数据使用期间的内存生命周期；但本地 CUDA stream 与远程 RDMA 的机制不同。</p></div></details>
<details class="hybrid-question"><summary>17 · FlashStates 与 PD TransferPlan 是什么关系？</summary><div><p><strong>参考回答：</strong>前者主要处理混合状态缓存的保留、checkpoint、驱逐与复用；后者处理跨阶段状态传输的契约和映射。两者通过 KV residency、恢复代价与 readiness 影响 Scheduler 的决策。</p><p><strong>继续追问：</strong>state_cost 已等同完整 KV/state 联合驱逐了吗？没有，#50122 是 state-only 的 opt-in 策略，unit-level 政策仍在路线图。</p></div></details>
<details class="hybrid-question"><summary>18 · 如何将 host receive 与异构资源调度结合？</summary><div><p><strong>参考回答：</strong>把等待中的状态先落在 host pool，避免过早锁定稀缺 HBM；在满足恢复带宽、admission 与 SLO 约束后迁入设备。应比较接收等待、恢复时间、HBM 占用、失败率与 goodput，不能只看容量增加。</p><p><strong>继续追问：</strong>长 Prefill 与慢网络怎样影响目标容量？目标 slot 的预留时间可能拉长，形成尚未可消费但占用设备内存的请求。</p></div></details>

## 结语

从 Attention 机制、Kernel 执行到 P/D 分离，模型状态贯穿整个 Serving Runtime。混合架构要求系统同时理解逻辑寻址、物理布局、数据所有权与有效快照。异构计算不是把数据搬过去就结束，而是保证新的执行者能够正确地继续计算，并将传输与调度代价纳入端到端效能评价。

## 参考资料

- [vLLM Ascend #20152 — Component-aware Mooncake layerwise cache transfer](https://github.com/vllm-project/vllm-ascend/pull/20152)
- [vLLM Ascend #20625 — v0.32 RC backport](https://github.com/vllm-project/vllm-ascend/pull/20625)
- [vLLM Ascend — Qwen3.8-Flash-Next 部署指南](https://docs.vllm.ai/projects/ascend/en/main/tutorials/models/Qwen3.8-Flash-Next.html)
- [SGLang Q4 PD Roadmap #43699](https://github.com/sgl-project/sglang/issues/43699)
- [SGLang Shared Protocol Tracker #34510](https://github.com/sgl-project/sglang/issues/34510)
- [SGLang RFC #33861](https://github.com/sgl-project/sglang/issues/33861)
- [SGLang explicit request role and transfer shape #37765](https://github.com/sgl-project/sglang/issues/37765)
- [SGLang Hybrid State Cache Management #50700](https://github.com/sgl-project/sglang/issues/50700)
- [SGLang Kimi K3 Cookbook](https://github.com/sgl-project/sglang/blob/main/docs/cookbook/autoregressive/Moonshotai/Kimi-K3.mdx)
- [Kimi Linear / KDA](https://arxiv.org/abs/2510.26692)
- [vLLM · K3.1 Pro Day-0](https://vllm.ai/blog/2026-11-04-kimi-k31-pro)
- [本站：Attention 机制与 Kernel](/blog/2026/11/19/attention-from-gqa-to-kimi-k31/)
- [本站：AI 异构计算全景](/blog/2026/12/06/heterogeneous-inference-efficiency/)
