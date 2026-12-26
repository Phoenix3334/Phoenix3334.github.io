---
layout: post
longform: true
editorial_focus: true
title: "从零理解大模型量化：从低精度数值表示到 GPU 推理性能优化"
date: 2026-12-26 00:00:00 +0800
lang: zh-CN
summary: "FP8 换成 FP4，即使 GEMM 快了一倍，端到端为什么只快了 1.54 倍？从一条推理时间线出发，拆解 Scale、W4A16、NVFP4、KV Cache 和 MoE 的实际执行成本。"
tags: [Quantization, FP8, NVFP4, GPU, Inference, SGLang]
permalink: /blog/2026/12/26/llm-quantization-inference/
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 量化 16 问（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">第 1 题来自实际面试，其余为延伸练习。先用 30 秒讲清原理，再展开看追问。文中的时间、容量和性能数字均为算例。</p>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>从一道实题看端到端性能</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · FP8 换成 FP4，理论峰值翻倍，为什么端到端只快了一点几倍？</strong></summary>
<p><strong>口述参考</strong>　我会先问测的是固定负载下的延迟，还是最大吞吐。对固定形状的稠密 GEMM，乘加次数没变。即使这张卡在相同稀疏性口径下的 FP4 峰值是 FP8 的两倍，实际还要看是否走了原生指令、能否喂满计算单元，以及量化和读 Scale 花了多久。再看整条请求里，哪些时间真的能省掉。</p>
<p><strong>追问　能现场估一个上限吗？</strong></p>
<p>假设 100 ms 中有 70 ms 是串行 GEMM，这部分实测快了两倍，整步就要 35 + 30 = 65 ms，加速 1.54 倍。即使把它完全消掉，上限也只有 100 / 30 ≈ 3.33 倍。这是阿姆达尔定律的串行模型。</p>
<p><strong>工程验证</strong>　对同一批输入依次计时纯 GEMM、含在线量化的线性层和完整推理。三次测量之间的差距能定位收益消失在哪一层。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · Profiler 里 GEMM 占 70%，能直接套阿姆达尔定律吗？</strong></summary>
<p><strong>口述参考</strong>　我会先看分母。按 Kernel 累计时长统计的占比，会把不同流上同时执行的工作都算进去。请求延迟要沿依赖关系看谁最后完成。</p>
<p><strong>追问　假如计算和通信同时开始呢？</strong></p>
<p>计算 70 ms，通信 50 ms，下游等两者完成后再跑 30 ms。计算降到 35 ms 后，通信决定下游起点，整步从 100 降到 80 ms，只快 1.25 倍。</p>
<p><strong>工程验证</strong>　在 Nsight Systems 里从下游 Kernel 往前追 event 和跨卡同步，检查最慢 rank。再把 GEMM 压到 20 ms，在这个例子里也省不下更多时间。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · 为什么小 Batch 下 W4A16 可能赢，大 Batch 下 W8A8 又反超？</strong></summary>
<p><strong>口述参考</strong>　小 Batch 时一份权重只服务少量 Token，读权重很贵。W4A16 能少搬数据。M 增大后权重复用提高，计算吞吐逐渐重要，原生 W8A8 有机会超过需要解包后做 16 位乘法的实现。</p>
<p><strong>追问　怎么用 Roofline 解释？</strong></p>
<p>只算读取一次权重的流量，算术强度约为 2M/b，b 是每个权重的字节数。实际还要补上激活、输出、Scale 和重复读取。</p>
<p><strong>工程验证</strong>　固定 N、K 扫 M，分别看 HBM 吞吐和 Tensor Core 利用率。MoE 要按每个专家收到的 Token 数选 M。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · 吞吐涨了，单请求 TPOT 没变，量化有效吗？</strong></summary>
<p><strong>口述参考</strong>　可能有效。权重变小后，运行时可以把空出的显存分给缓存池，单步容纳更多请求。每条请求的速度接近原来，整个服务每秒仍能交付更多 Token。</p>
<p><strong>追问　怎么证明收益来自容量？</strong></p>
<p>固定并发测一次，再固定显存预算和延迟目标逐渐提高到达率。两组都保持输入输出分布一致。</p>
<p><strong>工程验证</strong>　记录 KV 可用块数、实际运行批大小、排队时间和达标吞吐。若批大小没有变化，就要重新检查原因。</p>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>数值表示与量化算法</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · Scale 和 Zero Point 分别解决什么问题？</strong></summary>
<p><strong>口述参考</strong>　均匀整数量化用 Scale 定义相邻刻度的间隔，用 Zero Point 指定实数零落在哪个编码。重建时计算 s × (q − z)。两个原值落到同一个编码后，反量化只能恢复那一个刻度。</p>
<p><strong>追问　Scale 越小越好吗？</strong></p>
<p>步长变小会降低舍入误差，也会缩小可表示范围，导致更多大值被截断。</p>
<p><strong>工程验证</strong>　对称 INT4 用 −7 到 7 时，若最大绝对值是 100，步长约 14.29，0.5 会变成 0。检查重建误差时也要统计截断比例。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>06 · Per-token 和 Per-block 对 GEMM 有什么影响？</strong></summary>
<p><strong>口述参考</strong>　激活每行一个 Scale、权重每个输出通道一个 Scale 时，一个输出元素的整条点积共享缩放系数，可以在末尾缩放。沿 K 分块以后，每段局部和可能有不同系数。</p>
<p><strong>追问　能把所有块加完再乘一个 Scale 吗？</strong></p>
<p>两个局部和都是 100，系数为 0.01 和 0.04，正确结果为 5。若统一用第一块的系数就得到 2。</p>
<p><strong>工程验证</strong>　做 TP 分片或权重重排时，给相邻块设置明显不同的 Scale，对照逐块重建的结果。所有 Scale 都设为 1 会掩盖索引错误。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>07 · FP8 也是浮点数，为什么还要缩放？NVFP4 和 MXFP4 又差在哪？</strong></summary>
<p><strong>口述参考</strong>　指数位提供动态范围，但编码仍然有限。缩放让当前这组数据用上更合适的刻度。两种 FP4 都使用 E2M1，NVFP4 通常每 16 个值共享 E4M3 Scale，另有全局缩放，MXFP4 每 32 个值共享 E8M0 Scale。</p>
<p><strong>追问　FP8 换 NVFP4，权重显存能减半吗？</strong></p>
<p>16 个 FP4 值占 8 字节，加上 1 字节块级 Scale，共 9 字节。相对 16 字节的纯 FP8 载荷，压缩比约 1.78。</p>
<p><strong>工程验证</strong>　实际比较要把两边的 Scale、对齐、保留高精度的层和运行时额外副本分别计入。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>08 · PTQ 和 QAT 怎么选？动态量化一定要训练吗？</strong></summary>
<p><strong>口述参考</strong>　PTQ 直接处理训练好的模型。QAT 在训练或微调时让模型适应量化误差。动态量化描述推理时根据输入算 Scale，和是否训练是两个维度。</p>
<p><strong>追问　一个模型能同时用 PTQ 和动态量化吗？</strong></p>
<p>可以。部署前量化权重，运行时再按 Token 计算激活 Scale。</p>
<p><strong>工程验证</strong>　先用代表性样本校准，另留独立评估集。如果质量下降，逐层恢复高精度定位敏感模块，再判断是否值得做 QAT。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>09 · SmoothQuant、GPTQ、AWQ 的区别怎么讲？</strong></summary>
<p><strong>口述参考</strong>　SmoothQuant 把激活离群通道缩小，并对权重对应通道做逆向补偿。GPTQ 用近似二阶信息让剩余权重补偿已量化部分的误差。AWQ 根据激活分布找重要通道，搜索能保护它们的缩放。</p>
<p><strong>追问　AWQ 是否必须把重要权重保留成 FP16？</strong></p>
<p>不必。等价缩放能改变权重落在量化刻度上的位置，仍可统一存成低位宽。</p>
<p><strong>工程验证</strong>　比较 GPTQ 和 AWQ 时，先统一位宽、分组大小、基础模型和测试集。若两者走了不同 Kernel，速度差还包含后端实现的影响。</p>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>推理引擎、缓存与多卡通信</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>10 · SGLang 加载了 FP8 Checkpoint，怎么确认实际跑了 FP8 GEMM？</strong></summary>
<p><strong>口述参考</strong>　我会从某个具体的线性层查起。先读量化配置、权重和 Scale 的形状，再看加载后是否重排、前向激活是什么精度、最终分派到哪个后端。Checkpoint 只能说明磁盘上的表示。</p>
<p><strong>追问　看到权重是 FP8 还可能走什么路径？</strong></p>
<p>可能只压缩权重，执行时先转换再用 16 位乘法。模型里不同层也可能选择不同实现。</p>
<p><strong>工程验证</strong>　在固定版本上对照 <a href="https://github.com/sgl-project/sglang/tree/main/python/sglang/srt/layers/quantization">SGLang 量化实现</a> 和实际 trace，分别检查 Prefill、Decode 的代表形状。必要时用 Nsight Compute 核实指令和操作数类型。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>11 · 权重量化和 KV Cache 量化，哪个更能提高并发？</strong></summary>
<p><strong>口述参考</strong>　先看常驻权重和每个请求新增的缓存各占多少。前者决定还能划多少显存给缓存池，后者决定一个请求要消耗多少池空间。</p>
<p><strong>追问　现场怎么算一条 32K 请求的 KV？</strong></p>
<p>全注意力 GQA 取 32 层、8 个 KV 头、头维 128、BF16。每 Token 是 2 × 32 × 8 × 128 × 2 字节，即 128 KiB。32,768 个 Token 合计 4 GiB，FP8 理想载荷为 2 GiB。</p>
<p><strong>工程验证</strong>　按每卡实际切分核算，并扣掉分配粒度和元数据。再用相同请求长度做并发扫描，检查先触及的是显存还是时延上限。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>12 · 混合线性注意力模型把 KV 改成 FP8，为什么并发没翻倍？</strong></summary>
<p><strong>口述参考</strong>　全注意力层的历史缓存和线性注意力层的递归状态要分开算。前者通常随上下文增长，后者可能按序列或状态槽分配，还可能有卷积状态与投机验证临时空间。</p>
<p><strong>追问　如果还有 KV 空闲，请求为什么进不来？</strong></p>
<p>若独立状态池已经没有可用槽，调度器仍无法给新请求分配完整状态。</p>
<p><strong>工程验证</strong>　固定请求数改变上下文长度，再固定长度改变请求数。分别记录 KV 块、状态槽和调度上限，观察哪个资源先耗尽。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>13 · MoE 专家换成 FP4，EP All-to-All 会一起变快吗？</strong></summary>
<p><strong>口述参考</strong>　专家权重通常驻留在本地，跨卡交换的是路由后的 Token 激活及相关元数据。权重变小，发送缓冲区的 dtype 和元素数量可能都没变。</p>
<p><strong>追问　通信占比上升能说明网络变慢吗？</strong></p>
<p>不能。GEMM 缩短会改变总耗时，也可能让原来被计算覆盖的通信暴露出来。</p>
<p><strong>工程验证</strong>　对比各 rank 的实际消息字节数、通信绝对时长、专家负载和未隐藏的等待。发送激活也量化时，还要算 Scale、打包和接收端恢复成本。</p>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>项目追问与实验设计</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>14 · RoPE 和 FP8 量化融合，具体省掉了什么？</strong></summary>
<p><strong>口述参考</strong>　如果原路径先把 RoPE 结果写成 BF16，再由量化 Kernel 读回，融合就有机会让中间结果留在片上，同时少启动一次 Kernel。收益来自省掉这次往返。</p>
<p><strong>追问　一百万个 BF16 元素能少搬多少？</strong></p>
<p>一次写加一次读是 4 MB 逻辑流量。缓存命中会改变实际 HBM 流量。若要动态求组内最大值，还需要归约和暂存。</p>
<p><strong>工程验证</strong>　用同一输入和缩放规则对照未融合路径，分别检查旋转结果、Scale、量化编码与重建误差。再看寄存器、溢出访存和完整路径延迟。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>15 · 量化 Microbenchmark 怎么设计，才能解释线上表现？</strong></summary>
<p><strong>口述参考</strong>　我会对同一组形状测两轮。第一轮提前准备低精度输入，单测 GEMM。第二轮从相同的 BF16 输入开始，把动态量化、重排和输出转换都计进去。最后回到服务测相同的工作负载。</p>
<p><strong>追问　M、N、K 怎么选？</strong></p>
<p>N、K 取实际分片后的层形状。M 取线上 Prefill 块、Decode 活跃 Token 或各专家收到的 Token 数，额外覆盖对齐边界两侧。</p>
<p><strong>工程验证</strong>　预热后重复计时，保证结束事件覆盖所有相关流。报告中位数和波动，并注明后端、图捕获与计时范围。单独计时的 Kernel 之和不能替代多流墙钟时间。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>16 · 量化后输出变了，如何区分实现错误和正常精度损失？</strong></summary>
<p><strong>口述参考</strong>　我会建立两条参考。先用同一份低精度编码和 Scale 在高精度下重建并计算，验证 Kernel。再用原始 BF16 模型评估量化本身造成的质量变化。</p>
<p><strong>追问　为什么不能只看生成文本是否一致？</strong></p>
<p>自回归生成中，前面一次选词不同会改变后续输入。长文本分叉很难直接定位第一处数值偏差。</p>
<p><strong>工程验证</strong>　先固定 Token 序列，逐层比较输出和 logits。若只有跨分片或分块边界异常，优先查布局和 Scale 索引。实现对齐后，再报告独立任务集和长上下文检索表现。</p>
</details>
</div>
</details>
</div>
</details>
<!-- infra-review-end -->

一次推理花了 100 ms，其中 70 ms 用于能切换到 FP4 的矩阵乘法。假设换完以后，这些矩阵乘法真的只要 35 ms，剩下的 30 ms 原封不动。最终耗时是多少？

答案是 65 ms。局部加速了 2 倍，端到端加速了 **100 / 65 ≈ 1.54 倍**。

这个例子里最值得追问的是，最初的 70 ms 从哪里来？如果它来自 profiler 里所有 GEMM 的累计耗时，直接拿来算可能会高估收益。

## 一、先把耗时画出来

<figure style="margin:1.5em 0">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 272" role="img" aria-label="串行示例中，GEMM 从 70 缩短到 35 毫秒，其他部分均为 30 毫秒" style="display:block;width:100%;height:auto;background:#f5f7fa;border-radius:12px;font:18px sans-serif">
<g fill="#192e44" text-anchor="middle">
<g transform="translate(150 115)"><circle r="80" fill="none" stroke="#c4d1df" stroke-width="26"/><circle r="80" fill="none" stroke="#116b78" stroke-width="26" pathLength="100" stroke-dasharray="70 100" transform="rotate(-90)"/><text y="-6" font-weight="bold" font-size="28">100 ms</text><text y="23">FP8</text><text y="130" fill="#115f6c">GEMM 70 · 其他 30 ms</text></g><g transform="translate(450 115)"><circle r="80" fill="none" stroke="#c4d1df" stroke-width="26"/><circle r="80" fill="none" stroke="#116b78" stroke-width="26" pathLength="100" stroke-dasharray="53.84615384615385 100" transform="rotate(-90)"/><text y="-6" font-weight="bold" font-size="28">65 ms</text><text y="23">FP4</text><text y="130" fill="#115f6c">GEMM 35 · 其他 30 ms</text></g>
</g></svg>
<figcaption>图 1　每个圆环表示该配置的总耗时。灰色部分占比从 30% 升到约 46%，绝对耗时没变。全文的时间和容量算例均为教学示例。</figcaption>
</figure>

这就是阿姆达尔定律。设基线耗时中能被加速的比例为 p，这一部分的实际加速比为 s，新增且未被隐藏的开销占基线的比例为 δ。在各部分串行、其余耗时不变的假设下，有

```text
端到端加速比 = 1 / ((1 − p) + p / s + δ)
```

再加 5 ms 在线量化开销，延迟就变成 70 ms，加速比降到 1.43 倍。

### 通信和计算重叠时怎么办？

换一条时间线。一个阶段中，70 ms 的 GEMM 与 50 ms 的通信同时开始，下游要等两者都完成，然后再执行 30 ms 的其他工作。

<figure style="margin:1.5em 0">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 290" role="img" aria-label="并行阶段由计算主导变成通信主导，端到端从 100 毫秒降至 80 毫秒" style="display:block;width:100%;height:auto;background:#f5f7fa;border-radius:12px;font:18px sans-serif">
<g transform="translate(0 0)"><text x="18" y="28" fill="#192e44" font-weight="bold">FP8 · 100 ms</text><g fill="#192e44"><text x="18" y="67">计算</text><text x="18" y="109">通信</text></g><rect x="78" y="42" width="350" height="35" rx="4" fill="#116b78"/><rect x="78" y="84" width="250" height="35" rx="4" fill="#465f9a"/><text x="95" y="66" fill="white">70 ms</text><text x="95" y="108" fill="white">50 ms</text><g transform="translate(428 0)"><path d="M0 34V126" stroke="#25364d" stroke-dasharray="4 3"/><rect x="2" y="62" width="148" height="35" rx="4" fill="#dbe2eb"/><text x="76" y="86" text-anchor="middle" fill="#192e44">后续 30 ms</text></g></g><g transform="translate(0 139)"><text x="18" y="28" fill="#192e44" font-weight="bold">FP4 · 80 ms</text><g fill="#192e44"><text x="18" y="67">计算</text><text x="18" y="109">通信</text></g><rect x="78" y="42" width="175" height="35" rx="4" fill="#116b78"/><rect x="78" y="84" width="250" height="35" rx="4" fill="#465f9a"/><text x="95" y="66" fill="white">35 ms</text><text x="95" y="108" fill="white">50 ms</text><g transform="translate(328 0)"><path d="M0 34V126" stroke="#25364d" stroke-dasharray="4 3"/><rect x="2" y="62" width="148" height="35" rx="4" fill="#dbe2eb"/><text x="76" y="86" text-anchor="middle" fill="#192e44">后续 30 ms</text></g></g>
</svg>
<figcaption>图 2　同样省下 35 ms GEMM，墙钟时间只缩短 20 ms。虚线代表依赖汇合点。</figcaption>
</figure>

优化前耗时为 `max(70, 50) + 30 = 100 ms`，优化后为 `max(35, 50) + 30 = 80 ms`，实际加速只有 **1.25 倍**。继续压缩这段 GEMM，后续工作也只能在第 50 ms 开始。

所以分析多流、多卡推理时，我会先在 Nsight Systems 里找到下游等待的事件，沿依赖关系回看每个 rank。饼图适合解释串行占比，真正决定延迟的还得看关键路径。

## 二、从一个数开始理解量化

将一组数据存成 INT4，可以先选一把等距的尺子。用对称量化的 −7 到 7 共 15 个刻度举例，取最大绝对值 1.5，格距就是 1.5 / 7 ≈ 0.2143。这个格距叫 Scale。

```text
s = max(abs(x)) / 7
q = clamp(round(x / s), -7, 7)
x_hat = q × s
```

| 原值 | INT4 编码 | 重建值 |
|---:|---:|---:|
| −1.20 | −6 | −1.286 |
| −0.32 | −1 | −0.214 |
| 0.15 | 1 | 0.214 |
| 0.82 | 4 | 0.857 |
| 1.50 | 7 | 1.500 |

0.82 和 0.85 会落到同一个刻度。反量化能还原这个刻度代表的数值，没法知道输入究竟是哪一个。实际实现还要处理全零分组，避免 Scale 为零。

如果数据主要集中在正半轴，可以把实数零映射到整数编码 z，重建公式变成 `s × (q − z)`。这个 z 就是非对称量化中的 Zero Point。

误差主要来自舍入和截断。量程过宽时，大量小值挤在少数刻度上。量程过窄时，大值超过上限，只能被截断。校准要在这两种误差之间做取舍。

### 离群值为何会影响其他元素？

把 `[0.1, 0.2, 0.3, 0.4, 0.5, 100]` 放进同一个 INT4 分组，Scale 约为 14.29，前五个数全部变成零。若每三个元素一组，第一组的 Scale 变成 0.3 / 7，前三个数就能区分开。第二组中的 0.4 和 0.5 仍然受影响。

可以在 CPU 上用几十行以内的代码复现这个现象。

```python
import torch

x = torch.tensor([0.1, 0.2, 0.3, 0.4, 0.5, 100.0])
for group_size in (6, 3):
    blocks = x.reshape(-1, group_size)
    amax = blocks.abs().amax(dim=1, keepdim=True)
    scale = torch.where(amax > 0, amax / 7, torch.ones_like(amax))
    q = (blocks / scale).round().clamp(-7, 7)
    y = (q * scale).flatten()
    print(group_size, q.flatten().tolist(), y.tolist())
```

这里用浮点张量模拟舍入和重建，没有把两个 INT4 编码打包进一个字节。用这段程序可以研究量化误差，无法测量真正的 INT4 显存和吞吐收益。

## 三、FP8 和 FP4 怎样表示同一批数？

整数格式共享一个固定格距。浮点格式通过指数和尾数分配刻度，靠近零的地方更密，大数附近更疏。指数位主要决定动态范围，尾数位主要决定有效精度。

| 格式 | 符号 / 指数 / 尾数 | 最大有限绝对值 |
|---|---|---:|
| FP16 | 1 / 5 / 10 | 65,504 |
| BF16 | 1 / 8 / 7 | 约 3.39 × 10³⁸ |
| FP8 E4M3FN | 1 / 4 / 3 | 448 |
| FP8 E5M2 | 1 / 5 / 2 | 57,344 |
| FP4 E2M1 | 1 / 2 / 1 | 6 |

浮点格式也需要考虑 Scale。例如用 E4M3FN 量化最大绝对值为 1.5 的非零张量，一种简单做法是取 `s = 1.5 / 448`，把 `x / s` 转成 FP8，重建时再乘 s。查看代码时要留意，有的实现保存的是这个 s，有的保存其倒数。

FP4 E2M1 能直接表示的非负数只有 0、0.5、1、1.5、2、3、4、6。为了让这些刻度适应不同位置的数据，NVFP4 和 MXFP4 都采用微块缩放。

| 格式 | 每块元素 | 块级 Scale | 平均每元素位数 |
|---|---:|---|---:|
| NVFP4 | 16 | E4M3，可表示非 2 的幂 | 4.5 |
| MXFP4 | 32 | E8M0，按 2 的幂缩放 | 4.25 |

典型 NVFP4 方案还使用张量级 FP32 Scale。表中只计元素和块级 Scale。16 个 NVFP4 编码占 8 字节，再加 1 字节 Scale，共 9 字节。相对于只计算载荷的 16 字节 FP8，压缩比是 **16 / 9 ≈ 1.78**。实际比较还需把 FP8 自身的 Scale、两边的对齐和未量化层一起算进去。

格式细节可对照 [NVIDIA 的 NVFP4 工程博客](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/)和 [cuDNN Block Scaling 文档](https://docs.nvidia.com/cudnn/operations/BlockScaling/batch_invariant_mx_quantize)。

## 四、沿着一个线性层看 W4A16 与 W8A8

以 PyTorch 常用布局为例，输入激活 X 的形状为 [M, K]，权重 W 为 [N, K]，输出为 [M, N]。前向计算是 `Y = X @ W.T`，忽略偏置时约需 2MNK 次浮点运算。相同形状的稠密矩阵乘法换成低精度，乘加次数保持不变。硬件规格表里的 FLOP/s 描述每秒能执行多少运算。

W 表示权重，A 表示输入激活。读一个模型的量化配置时，还要继续确认乘法、累加和输出分别采用什么精度。

| 路径 | 权重如何读入 | 激活与乘法 |
|---|---|---|
| W16A16 | 直接读取 16 位权重 | 16 位输入 |
| INT4 W4A16 | 读入打包权重和 Scale | 常见实现片上解包后用 16 位乘法 |
| FP8 W8A8 | 读入 FP8 权重和 Scale | 激活也转为 FP8，支持时走原生 FP8 乘法 |
| NVFP4 W4A4 | 读入 FP4 编码和分层 Scale | 匹配的硬件和内核可直接执行块缩放乘法 |

### 为什么 INT4 有时比 INT8 慢？

考虑一层 4096 × 4096 的权重。以 BF16 存储需要 32 MiB，INT8 载荷为 16 MiB，INT4 载荷为 8 MiB。生成一个 Token 时，如果要从显存读一遍权重，少搬十几 MiB 就很有价值。[Marlin](https://github.com/IST-DASLab/marlin) 展示了如何把 INT4 权重解包和反量化穿插到 FP16 矩阵乘法中。

当 M 增大，同一份权重能服务更多 Token。只计权重读取，并假设每个权重从 HBM 加载一次，每元素占 b 字节，算术强度可粗估为

```text
AI ≈ 2MNK / (bNK) = 2M / b   FLOP/Byte
```

M 从 1 增加到 128，按这个简化模型，权重复用带来的算术强度提高了 128 倍。此时还要计入激活、输出、Scale 和临时数据的流量。接近计算上限后，原生 W8A8 乘法可能超过需要解包并执行 16 位乘法的 W4A16。

这对应 Roofline 的两个约束。性能上界取峰值算力和带宽乘以算术强度中的较小者。判断 Decode 和 Prefill 谁更受益，可以先看实际 M。对 MoE 还要看路由后每个专家各自分到了多少 Token，整个服务的并发数无法直接代替这个值。

### Scale 为什么会改变 GEMM 实现？

整张张量共享 Scale 叫 Per-tensor。激活的每行独立缩放叫 Per-token，权重每个输出通道独立缩放叫 Per-channel。沿 K 维再切组，就会出现同一个点积跨多个 Scale 的情形。

以常见的 [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) 细粒度 FP8 路径为例，激活可按 1×128 分组，权重按 128×128 分块。当 K 为 256，一个输出元素对应两个长度为 128 的局部点积。

假设两个局部点积都是 100，第一块两侧 Scale 的乘积为 0.01，第二块为 0.04。正确结果是

```text
100 × 0.01 + 100 × 0.04 = 5
```

先把两个点积相加，再统一乘第一块的 Scale，只能得到 2。因此内核必须保留各块与各自 Scale 的对应关系。具体由软件处理还是由硬件块缩放指令完成，取决于架构和执行路径。做 TP 切分、权重重排或转置时，Scale 也得按同一逻辑重新索引。

## 五、模型量化时怎样控制精度损失？

模型训练完成后再执行量化通常称为 PTQ。QAT 则在训练或微调时模拟量化误差，使模型有机会调整权重。另一个独立问题是何时确定 Scale。静态方案用校准数据提前估计，动态方案根据当前输入在线计算。一个 PTQ 模型完全可以配合动态激活量化使用。

三种常见算法都可以从线性层输出理解。

- [SmoothQuant](https://arxiv.org/abs/2211.10438) 处理激活离群通道。例如把某个输入通道除以 8，同时把权重对应列乘以 8，量化前的乘积保持不变。激活范围缩小了，权重范围相应变大。校准决定这种迁移做到什么程度，常用于 INT8 W8A8。
- [GPTQ](https://arxiv.org/abs/2210.17323) 用校准输入估计层输出对权重误差的敏感程度。部分权重取整后，利用近似二阶信息调整尚未量化的权重，减小整层输出的重建误差。
- [AWQ](https://arxiv.org/abs/2306.00978) 利用激活分布寻找重要通道。相同的权重误差乘上更大的输入，会对输出产生更大的扰动。通过搜索通道缩放，可以在统一低位宽表示下保护重要权重。

校准集要覆盖预期业务，例如代码生成、中文对话或长文检索。评估时另留独立数据，否则容易把校准样本上的改善当成泛化收益。

## 六、KV Cache 量化会多容纳多少请求？

权重在加载后通常长期驻留显存。历史 K 和 V 则随请求和上下文增长。对常规全注意力 MHA/GQA，忽略分片、共享和分配器开销，可按下面的式子估算。

```text
KV 字节数 = 2 × 层数 × 缓存 Token 总数 × KV 头数 × 每头维度 × 每元素字节数
```

取 32 层、8 个 KV 头、每头 128 维。BF16 下每 Token 需要 128 KiB，单条 32,768 Token 的请求需要 4 GiB。换成 FP8 后，理想载荷为 2 GiB。如果专供 KV 的预算是 32 GiB，理论上能从 8 条满长序列增加到 16 条。

这能说明容量上限，却不能直接预测吞吐。若服务已经受计算或排队时延约束，调度器未必能把多出的空间用满。另一方面，即使并发不变，Decode 每步读取的历史 KV 减少，也可能缩短 Attention 延迟。

[KIVI](https://arxiv.org/abs/2402.02750) 分析了 K 和 V 的不同分布，分别采用按通道和按 Token 的量化策略。部署 FP8 KV 时也要确认 Attention 后端如何读取 Scale、是否先反量化，以及敏感层是否保留高精度。

MLA 要按实际缓存的压缩表示核算。混合线性注意力模型还要单列递归状态、卷积状态和投机验证临时空间。只修改 KV dtype 时，这些状态池可能完全不变。

## 七、从 Checkpoint 到 SGLang 的执行路径

以预量化权重和动态激活为例。加载阶段读取权重、Scale 和量化配置，按 TP 或 EP 进行分片，再根据后端要求打包或重排。一次前向中，运行时根据具体层、硬件和输入形状选择内核，计算激活 Scale，执行低精度乘法并输出后续算子所需的数据类型。

### 把量化融合到上游算子

以需要将 RoPE 输出转为 FP8 的路径为例。若先独立执行 RoPE，再启动量化 Kernel，中间的 BF16 结果会经历一次写回和一次读取。设中间结果有一百万个元素，写入和读出合计约 4 MB 的逻辑流量。实际落到 HBM 的流量还取决于缓存命中。

融合后可以让线程先计算旋转结果，再在组内归约最大绝对值、计算 Scale 并转换为 FP8。若同一个缩放组跨越多个线程块，或临时结果占用太多寄存器，融合也会引入新的同步或资源压力。验证时需要同时检查数值、Scale 排列和实际耗时。

### 多卡场景要单独看通信

专家权重改成 FP4 后，All-to-All 搬运的仍可能是 BF16 激活。要减少通信量，需要检查实际发送的缓冲区精度，还要计入 Scale 传输和收发端转换。路由不均衡时，最慢 rank 也可能继续主导整步延迟。可以结合站内的 [DeepEP 与 EPLB](/blog/2026/12/03/deepep-eplb-moe-serving/) 阅读。

## 八、怎么做一次能解释结果的对照实验？

先固定模型版本、硬件、并行布局、引擎版本和请求集。先后切换权重与激活方案、KV 精度，并记录实际选中的后端。若更换格式时必须更换 Kernel，把两者作为同一组变更报告。

| 对照 | 改动 | 要回答的问题 |
|---|---|---|
| A | BF16 权重、激活和 KV | 高精度基线表现如何？ |
| B | FP8 W8A8，KV 仍为 BF16 | 线性层路径能省多少时间？ |
| C | 在 B 上切换 FP8 KV | 长上下文延迟和可用容量怎样变化？ |
| D | 在 C 上切换支持的 NVFP4 线性层 | KV 保持一致后，进一步降位宽是否值得？ |

### 先检查正确性

先用相同的量化权重和 Scale 构造高精度反量化参考，对齐单层输出，排除打包、转置或分片索引错误。随后与原始 BF16 模型比较固定输入下的 logits、困惑度和业务任务得分。长上下文服务还应覆盖不同长度和检索位置。前者检查实现，后者评估量化本身的质量代价。

### 再把性能拆成三次测量

1. **纯 GEMM**。提前准备好量化输入，固定 N、K，扫描 M。预热后用 GPU 事件计时，记录延迟分布。MoE 额外保留各专家 Token 数的分布。
2. **完整算子路径**。从相同的高精度输入开始，把在线量化、布局转换和输出处理一起计入。用 Nsight Compute 检查热点内核的计算吞吐、访存和寄存器压力。
3. **端到端服务**。先固定输入输出长度和并发，测 TTFT、TPOT 与尾延迟，再固定显存预算和延迟目标，逐步增加到达率，比较满足目标的吞吐。用 Nsight Systems 回看关键路径和通信重叠。

若纯 GEMM 快了 2 倍，完整算子只快了 1.5 倍，先查在线量化和布局转换。若算子收益保住了，整步却只快 1.1 倍，就回到开头那张时间线，找出下游究竟在等谁。若单请求延迟几乎没变，满足时延要求的吞吐却明显增加，再看是否有更多 KV 空间转化成了有效并发。

这三个结果可以同时成立。把数值质量、固定负载延迟和固定预算下的服务容量分别报出来，才能判断这次量化到底值在哪里。

## 延伸阅读

- [AIInfraGuide · 第 4 章 量化](https://caomaolufei.github.io/AIInfraGuide/inference/模块四-推理优化/第4章-量化/第4章-量化/) 提供量化基础、算法和部署选型的系统介绍。
- [NVIDIA Transformer Engine · NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/features/low_precision_training/nvfp4/nvfp4.html) 介绍分层 Scale 和格式定义。
- 站内相关文章包括[异构推理与算力效能](/blog/2026/12/06/heterogeneous-inference-efficiency/)、[投机解码与验证开销](/blog/2026/12/15/speculative-decoding-from-mtp-to-dspark/)和[从压测到服务容量与成本](/blog/2026/11/19/benchmark-capacity-token-cost/)。
