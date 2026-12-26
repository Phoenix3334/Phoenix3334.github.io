---
layout: post
longform: true
editorial_focus: true
title: "从零理解大模型量化：从低精度数值表示到 GPU 推理性能优化"
date: 2026-12-26 00:00:00 +0800
lang: zh-CN
summary: "从一组 INT4 权重出发，手算量化误差，用实验理解 GPTQ、AWQ 与 SmoothQuant，再沿着训练、导出、加载和推理追踪精度、显存与速度的变化。附 28 道面试题。"
tags: [Quantization, FP8, NVFP4, GPU, Inference, SGLang, GGUF, llama.cpp]
permalink: /blog/2026/12/26/llm-quantization-inference/
---

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px">
<summary style="cursor:pointer;font-weight:700">AI Infra 面试速查 · 量化 28 问（点击展开）</summary>
<div style="padding-top:8px">
<p style="font-size:.9em">第 1 题来自实际面试，其余为延伸练习。先用 30 秒讲清原理，再展开看追问。文中单独标明了 CPU 数值实验、理论估算和外部测评。</p>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>从一道实题看端到端性能</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · FP8 换成 FP4，理论峰值翻倍，为什么端到端只快了一点几倍？</strong></summary>
<p><strong>口述参考</strong>　我会分硬件、算子和系统三个层面回答。首先确认硬件和内核真正支持原生 FP4 Tensor Core 计算，而非仅把权重存成 FP4 后解包成高精度计算。相同矩阵形状下的数学乘加次数不变，峰值 FLOP/s 翻倍只是硬件上限。其次根据 Roofline，小并发 Decode 权重复用少，通常偏访存受限，量化收益主要来自搬运量下降；大并发的有效 M 增大，权重复用提高，进入计算受限区间后，原生低精度算力的优势更容易发挥。Scale、动态激活量化、布局和硬件利用率会影响实际 GEMM 加速比。最后根据阿姆达尔定律，即使 GEMM 快两倍，Attention、通信、调度等其余开销也不一定同比缩短；有重叠时要分析关键路径。因此端到端只提升一点几倍很正常。</p>
<p><strong>追问　能现场估一个上限吗？</strong></p>
<p>假设 100 ms 中有 70 ms 是串行 GEMM，这部分实测快了两倍，整步就要 35 + 30 = 65 ms，加速 1.54 倍。即使把它完全消掉，上限也只有 100 / 30 ≈ 3.33 倍。这是阿姆达尔定律的串行模型。</p>
<p><strong>工程验证</strong>　固定 N、K，从小到大扫描 M（MoE 取每专家实际 Token 数），分别测纯 GEMM、包含在线量化和布局转换的完整算子、端到端推理。用 Nsight Compute 确认原生指令、带宽与计算利用率，再用 Nsight Systems 检查通信重叠和关键路径。固定工作负载与固定显存预算分别比较 TTFT、TPOT、达标吞吐。</p>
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
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>GGUF、端侧部署与量化精度</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>17 · GGUF、Q4_K_M、AWQ 和 FP4 分别属于哪一层？</strong></summary>
<p><strong>口述参考</strong>　GGUF 是文件容器，Q4_K_M 是混合量化预设，AWQ 是激活感知的权重量化方法，FP4 是低位宽浮点表示的统称。</p>
<p><strong>追问　一个 GGUF 文件可以是 FP16 吗？</strong></p>
<p>可以，看文件中每个张量的实际类型。</p>
<p><strong>工程验证</strong>　读取 GGUF 张量元数据与运行时分派日志，分别确认存储与计算精度。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>18 · Q4_K 每个权重为什么实际占 4.5 bit？</strong></summary>
<p><strong>口述参考</strong>　256 个编码占 128 字节，8 组局部 Scale/Min 参数占 12 字节，两个全局 FP16 参数占 4 字节，总共 144 字节。</p>
<p><strong>追问　Q4_K_M 是否固定为 4.85 bit？</strong></p>
<p>不是固定规格。具体平均值取决于张量选型和模型结构。</p>
<p><strong>工程验证</strong>　按各张量的元素数和对应块大小核算，再区分文件大小和运行时峰值内存。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>19 · 量化误差为什么会让生成路径发生变化？</strong></summary>
<p><strong>口述参考</strong>　权重与激活误差会扰动层输出和最终 logits。当原始候选分差较小时，扰动可能改变贪心选择。一旦生成 Token 不同，后续输入也会变化。</p>
<p><strong>追问　如何控制实验变量？</strong></p>
<p>固定输入及历史 Token，先测 logits 偏差和 Top-k 排序，再单独测下游任务表现。</p>
<p><strong>工程验证</strong>　区分内核正确性和模型质量。以同一量化权重的高精度重建做执行参考，以原始模型做质量参考。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>20 · 端侧使用 Q4_K_M 就一定比 FP16 快吗？</strong></summary>
<p><strong>口述参考</strong>　权重变小可以缓解带宽压力，但解码、动态量化、设备间复制与 fallback 都可能增加开销。是否提速取决于执行内核和真实负载。</p>
<p><strong>追问　如何结合端侧 VLM 验证？</strong></p>
<p>独立测视觉编码、投影、LLM Prefill 和 Decode，并检查哪一部分成为关键路径。</p>
<p><strong>工程验证</strong>　控制图像分辨率、上下文、输出长度和 offload 策略，记录质量、每阶段耗时、峰值显存。</p>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>硬件原生加速与工程选型</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>21 · 工程上为什么要优先选择硬件原生低精度 Tensor Core？</strong></summary>
<p><strong>口述参考</strong>　我会先看硬件和推理引擎是否支持相应乘法精度。Hopper 优先评估 FP8 W8A8，Blackwell 优先评估 NVFP4/MXFP4 原生低精度路径。只压缩权重的方案通常主要节省显存和访存，不必然提高矩阵乘法峰值。</p>
<p><strong>追问　FP4 Checkpoint 在 Hopper 上就是 FP4 原生计算吗？</strong></p>
<p>不是。可能走 W4A16 解包后执行 BF16 乘法，具体看实际 Kernel。</p>
<p><strong>工程验证</strong>　固定 M/N/K 对比纯 GEMM 和完整量化路径，并用 profiler 核实计算精度、内核选择与 Tensor Core 利用率。</p>
</details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>22 · 为什么硬件支持原生 FP8，实际服务仍可能选择 W4A16？</strong></summary>
<p><strong>口述参考</strong>　原生 FP8 算力更高，但权重占用较大可能挤压缓存和有效并发。若工作负载无法进入计算受限区间，W4A16 的容量与带宽收益可能更重要。</p>
<p><strong>追问　如何判断小并发和大并发时谁更快？</strong></p>
<p>用 Roofline 估计访存与计算约束，扫描实际 M；再按阿姆达尔定律与关键路径核算服务收益。</p>
<p><strong>工程验证</strong>　固定负载测 TTFT、TPOT，再固定显存与 SLO 测达标吞吐，并记录 KV、状态池与实际运行批大小。</p>
</details>
</div>
</details>
<details class="hybrid-question" style="margin:10px 0"><summary style="cursor:pointer"><strong>量化算法、训练与部署推导</strong></summary>
<div style="padding:8px 0 0">
<details class="hybrid-question"><summary style="cursor:pointer"><strong>23 · 两个量化版本里，权重 MSE 更小的那个一定更好吗？</strong></summary>
<p><strong>口述参考</strong>　固定输入时，层输出误差是 XΔWᵀ。输入通道能量差异越大，误差落在哪个通道就越重要。</p>
<p><strong>追问　GPTQ 为什么还关心非对角项？</strong></p><p>如果两个输入通道高度相关，一列取整造成的误差可能由另一列补偿。只保留对角项会丢掉这种关系。</p><p><strong>工程验证</strong>　固定 Token，比较权重误差、层输出误差和任务表现，三者分别排序。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>24 · 通道放大四倍，量化后再缩回去，为什么可能有用？</strong></summary>
<p><strong>口述参考</strong>　共享 Scale 时，放大某一列会改变它相对其他列占用的刻度数。若组最大值不变，该列折回原空间的步长缩到四分之一。</p>
<p><strong>追问　什么情况下这个操作几乎白做？</strong></p><p>若整组同比放大，AbsMax 的 Scale 也同比放大，理想情况下整数编码不变。若新最大值推高了步长，其他列还可能受损。</p><p><strong>工程验证</strong>　对照单列缩放与整组缩放，检查每组 Scale 和编码。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>25 · QAT 里 round 几乎处处梯度为零，参数怎么更新？</strong></summary>
<p><strong>口述参考</strong>　前向模拟舍入与裁剪，反向可以用 STE 近似，将范围内的梯度传给浮点参数。</p>
<p><strong>追问　这样能直接拿到低比特推理速度吗？</strong></p><p>训练中的伪量化可以仍用浮点矩阵乘法，导出后还要完成打包和算子替换。</p><p><strong>工程验证</strong>　在相同输入下逐层对齐伪量化、导出模型和部署内核。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>26 · TP 切权重时为什么有时不能直接切 Scale？</strong></summary>
<p><strong>口述参考</strong>　Scale 对应逻辑分组。沿 K 切分时，分片边界可能穿过一个组，局部索引就无法从权重长度简单推算。</p>
<p><strong>追问　每卡重新求最大值可以吗？</strong></p><p>有原始权重时可以重新量化，但分组变了。只有编码时直接替换尺度会改写数值。</p><p><strong>工程验证</strong>　用分片边界两侧的非零输入做定向测试，对比单卡与分片归并输出。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>27 · KV 量化为什么有的实现会保留高精度尾部？</strong></summary>
<p><strong>口述参考</strong>　KIVI 的 Key 沿时间分组，新 Token 到达时一组还没收齐，保留尾部可以延后定标和打包。</p>
<p><strong>追问　新旧两段各自算完 Attention 后能直接相加吗？</strong></p><p>每段 softmax 使用了各自的分母。要用各段 logsumexp 恢复它们在全局的权重。</p><p><strong>工程验证</strong>　对比整段参考实现，重点测组长减一、组长、组长加一。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>28 · 全局 Decode 有 256 行，为何专家 GEMM 仍像小 Batch？</strong></summary>
<p><strong>口述参考</strong>　64 个专家、Top-4 时平均每个专家只有 16 行。不同专家使用不同权重，权重复用取决于各自收到多少行。</p>
<p><strong>追问　Grouped GEMM 能解决多少？</strong></p><p>它能一起调度多个小矩阵，提高并行度。路由偏斜、对齐浪费和最慢 rank 仍会影响整步。</p><p><strong>工程验证</strong>　回放每专家行数分布，保留原始路由，比较有效行、填充行和跨卡完成时间。</p></details>
</div></details>
</div>
</details>
<!-- infra-review-end -->

<div class="focus-lead"><p>把模型下载下来，文件名写着 4 bit。加载后看显存，平均每个权重多于 4 bit。再打开 profiler，矩阵乘法却在用 BF16。三件事完全可以同时发生。</p></div>

<nav class="focus-jumps" aria-label="快速跳转"><a href="#representation">数字与误差</a><a href="#calibration">校准与 PTQ</a><a href="#training">训练与微调</a><a href="#formats">权重文件</a><a href="#kernels">算子与引擎</a><a href="#state">缓存与通信</a><a href="#performance">性能模型</a><a href="#evaluation">实验与选型</a></nav>

一份权重从训练完成到生成第一个 Token，至少经历三次选择。离线转换时，决定**哪些数共享刻度、哪些误差值得花代价消除**。加载时，决定**编码和缩放参数如何分片、重排、驻留**。执行时，决定**激活怎样生成、乘法和累加分别采用什么精度**。再往外看，历史 KV 和跨卡传输可以采用完全独立的精度。

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 265" role="img" aria-label="一份权重，从校准到上线。读图顺序对应全文八章。权重、激活、缓存和通信可以分别选择精度。" style="display:block;width:100%;min-width:360px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif"><text x="18" y="31" font-size="19" font-weight="700" text-anchor="start" fill="#192e44">一份权重，从校准到上线</text><rect x="16" y="49" width="145" height="42" rx="7" fill="#116b78"/><text x="88" y="76" font-size="16" font-weight="700" text-anchor="middle" fill="white">01–02  数值</text><rect x="166" y="49" width="298" height="42" rx="7" fill="#dcefee"/><text x="315" y="76" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">选择刻度 → 对比层输出误差</text><rect x="16" y="99" width="145" height="42" rx="7" fill="#465f9a"/><text x="88" y="126" font-size="16" font-weight="700" text-anchor="middle" fill="white">03–04  模型</text><rect x="166" y="99" width="298" height="42" rx="7" fill="#e3e9f8"/><text x="315" y="126" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">训练或直接转换 → 导出权重</text><rect x="16" y="149" width="145" height="42" rx="7" fill="#116b78"/><text x="88" y="176" font-size="16" font-weight="700" text-anchor="middle" fill="white">05–06  执行</text><rect x="166" y="149" width="298" height="42" rx="7" fill="#dcefee"/><text x="315" y="176" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">矩阵乘法 → 缓存与跨卡传输</text><rect x="16" y="199" width="145" height="42" rx="7" fill="#465f9a"/><text x="88" y="226" font-size="16" font-weight="700" text-anchor="middle" fill="white">07–08  验收</text><rect x="166" y="199" width="298" height="42" rx="7" fill="#e3e9f8"/><text x="315" y="226" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">定位瓶颈 → 验证质量和服务指标</text></svg></div><figcaption>图 1　读图顺序对应全文八章。权重、激活、缓存和通信可以分别选择精度。</figcaption></figure>

全文跟踪一个线性层。沿用 PyTorch 的权重布局，X 为 [M,K]，W 为 [N,K]，输出 Y = XWᵀ，暂时忽略偏置。M 是这次调用处理的 Token 行数，K 是输入维度，N 是输出维度。对 MoE 专家，M 要在路由之后数。

| 观察位置 | 要看什么 | 能回答的问题 |
|---|---|---|
| 校准程序 | 激活分布、重建误差、敏感层 | 压低位宽会损失什么 |
| Checkpoint | 编码、分组轴、Scale、零点 | 如何把权重读回来 |
| Kernel | 实际输入、乘法、累加、输出类型 | 哪一步获得硬件加速 |
| Serving | 每步有效 M、状态池、跨卡等待 | 省下的资源能换来多少服务能力 |

下文的手算、图和代码示例用于解释机制。引用外部实验时单独给出平台与来源。

<div class="focus-kicker">01 / Representation</div>
<h2 id="representation" class="focus-chapter">从一个数到一层网络，量化丢掉了什么？</h2>

### 对称与非对称整数编码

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


### 量化误差为什么会改变生成结果？

矩阵乘法对权重误差有直接响应。设重建权重为 W + ΔW，固定输入 X 时，输出误差就是 XΔWᵀ。若输入也被量化，还会引入 ΔXWᵀ 和 ΔXΔWᵀ。经过多层残差、非线性和注意力后，最终 logits 的扰动取决于网络结构与输入，误差并不必然逐层单调增长。

假设某一步原始 logits 的前两个候选分别为 6.00 和 5.96，间隔仅 0.04。若量化使它们变为 5.97 和 5.98，贪心解码就会选中另一个 Token。若原本间隔为 5，类似扰动通常不会改变这一步的最大值。更一般地，若每项 logit 的扰动绝对值上界为 ε，原始第一名和第二名的间隔大于 2ε，则贪心选择保持不变。

| 示例 | 候选 A | 候选 B | 贪心结果 |
|---|---:|---:|---|
| 原始分布，间隔较大 | 6.00 | 1.00 | A |
| 量化后 | 5.97 | 1.02 | A |
| 原始分布，间隔较小 | 6.00 | 5.96 | A |
| 量化后 | 5.97 | 5.98 | B |

上述是人为构造的 logits 算例。采样解码还会受到概率分布、温度和随机数的影响。自回归中，一次选词变化会改变后续模型输入，可能让代码、数学推理或普通对话走向不同路径。实验时应固定 Token 序列比较 logits，再独立评估生成质量；不能由这个例子断定任何特定任务一定比其他任务更敏感。

### 从 FP16、BF16 到微块浮点

整数格式共享一个固定格距。浮点格式通过指数和尾数分配刻度，靠近零的地方更密，大数附近更疏。指数位主要决定动态范围，尾数位主要决定有效精度。

| 格式 | 符号 / 指数 / 尾数 | 最大有限绝对值 |
|---|---|---:|
| FP16 | 1 / 5 / 10 | 65,504 |
| BF16 | 1 / 8 / 7 | 约 3.39 × 10³⁸ |
| FP8 E4M3FN | 1 / 4 / 3 | 448 |
| FP8 E5M2 | 1 / 5 / 2 | 57,344 |
| FP4 E2M1 | 1 / 2 / 1 | 6 |

<figure style="margin:1.5em 0">
<div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 310" role="img" aria-label="FP16、BF16、FP8、FP4与INT8的位分配，每格一个bit" style="display:block;width:100%;min-width:510px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif">
<g transform="translate(0 12)"><text x="12" y="24" fill="#192e44" font-weight="bold">FP16</text><rect x="140" y="2" rx="3" width="26" height="30" fill="#64748b"/><text x="153" y="23" text-anchor="middle" fill="white" font-size="14">S</text><rect x="169" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="182" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="198" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="211" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="227" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="240" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="256" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="269" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="285" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="298" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="314" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="327" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="343" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="356" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="372" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="385" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="401" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="414" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="430" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="443" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="459" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="472" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="488" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="501" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="517" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="530" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="546" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="559" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="575" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="588" y="23" text-anchor="middle" fill="white" font-size="14">M</text></g><g transform="translate(0 55)"><text x="12" y="24" fill="#192e44" font-weight="bold">BF16</text><rect x="140" y="2" rx="3" width="26" height="30" fill="#64748b"/><text x="153" y="23" text-anchor="middle" fill="white" font-size="14">S</text><rect x="169" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="182" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="198" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="211" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="227" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="240" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="256" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="269" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="285" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="298" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="314" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="327" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="343" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="356" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="372" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="385" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="401" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="414" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="430" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="443" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="459" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="472" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="488" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="501" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="517" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="530" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="546" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="559" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="575" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="588" y="23" text-anchor="middle" fill="white" font-size="14">M</text></g><g transform="translate(0 98)"><text x="12" y="24" fill="#192e44" font-weight="bold">FP8 E4M3</text><rect x="140" y="2" rx="3" width="26" height="30" fill="#64748b"/><text x="153" y="23" text-anchor="middle" fill="white" font-size="14">S</text><rect x="169" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="182" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="198" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="211" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="227" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="240" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="256" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="269" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="285" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="298" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="314" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="327" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="343" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="356" y="23" text-anchor="middle" fill="white" font-size="14">M</text></g><g transform="translate(0 141)"><text x="12" y="24" fill="#192e44" font-weight="bold">FP8 E5M2</text><rect x="140" y="2" rx="3" width="26" height="30" fill="#64748b"/><text x="153" y="23" text-anchor="middle" fill="white" font-size="14">S</text><rect x="169" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="182" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="198" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="211" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="227" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="240" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="256" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="269" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="285" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="298" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="314" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="327" y="23" text-anchor="middle" fill="white" font-size="14">M</text><rect x="343" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="356" y="23" text-anchor="middle" fill="white" font-size="14">M</text></g><g transform="translate(0 184)"><text x="12" y="24" fill="#192e44" font-weight="bold">FP4 E2M1</text><rect x="140" y="2" rx="3" width="26" height="30" fill="#64748b"/><text x="153" y="23" text-anchor="middle" fill="white" font-size="14">S</text><rect x="169" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="182" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="198" y="2" rx="3" width="26" height="30" fill="#116b78"/><text x="211" y="23" text-anchor="middle" fill="white" font-size="14">E</text><rect x="227" y="2" rx="3" width="26" height="30" fill="#465f9a"/><text x="240" y="23" text-anchor="middle" fill="white" font-size="14">M</text></g><g transform="translate(0 227)"><text x="12" y="24" fill="#192e44" font-weight="bold">INT8</text><rect x="140" y="2" rx="3" width="26" height="30" fill="#b77924"/><text x="153" y="23" text-anchor="middle" fill="white" font-size="14">I</text><rect x="169" y="2" rx="3" width="26" height="30" fill="#b77924"/><text x="182" y="23" text-anchor="middle" fill="white" font-size="14">I</text><rect x="198" y="2" rx="3" width="26" height="30" fill="#b77924"/><text x="211" y="23" text-anchor="middle" fill="white" font-size="14">I</text><rect x="227" y="2" rx="3" width="26" height="30" fill="#b77924"/><text x="240" y="23" text-anchor="middle" fill="white" font-size="14">I</text><rect x="256" y="2" rx="3" width="26" height="30" fill="#b77924"/><text x="269" y="23" text-anchor="middle" fill="white" font-size="14">I</text><rect x="285" y="2" rx="3" width="26" height="30" fill="#b77924"/><text x="298" y="23" text-anchor="middle" fill="white" font-size="14">I</text><rect x="314" y="2" rx="3" width="26" height="30" fill="#b77924"/><text x="327" y="23" text-anchor="middle" fill="white" font-size="14">I</text><rect x="343" y="2" rx="3" width="26" height="30" fill="#b77924"/><text x="356" y="23" text-anchor="middle" fill="white" font-size="14">I</text></g>
<text x="12" y="291" fill="#192e44" font-size="14">S 符号　 E 指数　 M 尾数　 I 整数编码（有符号补码）</text>
</svg></div>
<figcaption>图 2　每格一个 bit。BF16 保留更多指数位，FP16 保留更多尾数位；INT8 用整串 bit 编码整数。</figcaption>
</figure>

<figure style="margin:1.5em 0">
<div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 210" role="img" aria-label="在0到6范围中，均匀整数刻度等间距，E2M1浮点刻度非均匀" style="display:block;width:100%;min-width:510px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif">
<g fill="#192e44"><text x="18" y="25" font-weight="bold">均匀量化示例（将七个间隔铺在 0–6）</text><text x="18" y="123" font-weight="bold">FP4 E2M1（原始非负数值）</text></g>
<g transform="translate(0 0)"><path d="M30 56 H590" stroke="#64748b" stroke-width="2"/><circle cx="30" cy="56" r="4.8" fill="#465f9a"/><text x="30" y="80" fill="#192e44" text-anchor="middle" font-size="13">0</text><circle cx="110" cy="56" r="4.8" fill="#465f9a"/><text x="110" y="80" fill="#192e44" text-anchor="middle" font-size="13">0.86</text><circle cx="190" cy="56" r="4.8" fill="#465f9a"/><text x="190" y="80" fill="#192e44" text-anchor="middle" font-size="13">1.71</text><circle cx="270" cy="56" r="4.8" fill="#465f9a"/><text x="270" y="80" fill="#192e44" text-anchor="middle" font-size="13">2.57</text><circle cx="350" cy="56" r="4.8" fill="#465f9a"/><text x="350" y="80" fill="#192e44" text-anchor="middle" font-size="13">3.43</text><circle cx="430" cy="56" r="4.8" fill="#465f9a"/><text x="430" y="80" fill="#192e44" text-anchor="middle" font-size="13">4.29</text><circle cx="510" cy="56" r="4.8" fill="#465f9a"/><text x="510" y="80" fill="#192e44" text-anchor="middle" font-size="13">5.14</text><circle cx="590" cy="56" r="4.8" fill="#465f9a"/><text x="590" y="80" fill="#192e44" text-anchor="middle" font-size="13">6</text></g><g transform="translate(0 98)"><path d="M30 56 H590" stroke="#64748b" stroke-width="2"/><circle cx="30" cy="56" r="4.8" fill="#116b78"/><text x="30" y="80" fill="#192e44" text-anchor="middle" font-size="13">0</text><circle cx="76.66666666666666" cy="56" r="4.8" fill="#116b78"/><text x="76.66666666666666" y="80" fill="#192e44" text-anchor="middle" font-size="13">0.5</text><circle cx="123.33333333333333" cy="56" r="4.8" fill="#116b78"/><text x="123.33333333333333" y="80" fill="#192e44" text-anchor="middle" font-size="13">1</text><circle cx="170" cy="56" r="4.8" fill="#116b78"/><text x="170" y="80" fill="#192e44" text-anchor="middle" font-size="13">1.5</text><circle cx="216.66666666666666" cy="56" r="4.8" fill="#116b78"/><text x="216.66666666666666" y="80" fill="#192e44" text-anchor="middle" font-size="13">2</text><circle cx="310" cy="56" r="4.8" fill="#116b78"/><text x="310" y="80" fill="#192e44" text-anchor="middle" font-size="13">3</text><circle cx="403.3333333333333" cy="56" r="4.8" fill="#116b78"/><text x="403.3333333333333" y="80" fill="#192e44" text-anchor="middle" font-size="13">4</text><circle cx="590" cy="56" r="4.8" fill="#116b78"/><text x="590" y="80" fill="#192e44" text-anchor="middle" font-size="13">6</text></g>
</svg></div>
<figcaption>图 3　将八个非负均匀刻度与 FP4 的八个非负数值放到相同区间。真实 INT8 的刻度更多，此处专门展示间距差别。</figcaption>
</figure>

浮点格式也需要考虑 Scale。例如用 E4M3FN 量化最大绝对值为 1.5 的非零张量，一种简单做法是取 `s = 1.5 / 448`，把 `x / s` 转成 FP8，重建时再乘 s。查看代码时要留意，有的实现保存的是这个 s，有的保存其倒数。

FP4 E2M1 能直接表示的非负数只有 0、0.5、1、1.5、2、3、4、6。为了让这些刻度适应不同位置的数据，NVFP4 和 MXFP4 都采用微块缩放。

| 格式 | 每块元素 | 块级 Scale | 平均每元素位数 |
|---|---:|---|---:|
| NVFP4 | 16 | E4M3，可表示非 2 的幂 | 4.5 |
| MXFP4 | 32 | E8M0，按 2 的幂缩放 | 4.25 |

典型 NVFP4 方案还使用张量级 FP32 Scale。表中只计元素和块级 Scale。16 个 NVFP4 编码占 8 字节，再加 1 字节 Scale，共 9 字节。相对于只计算载荷的 16 字节 FP8，压缩比是 **16 / 9 ≈ 1.78**。实际比较还需把 FP8 自身的 Scale、两边的对齐和未量化层一起算进去。

格式细节可对照 [NVIDIA 的 NVFP4 工程博客](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/)和 [cuDNN Block Scaling 文档](https://docs.nvidia.com/cudnn/operations/BlockScaling/batch_invariant_mx_quantize)。

<div class="focus-kicker">02 / Calibration</div>
<h2 id="calibration" class="focus-chapter">用什么数据校准，又该保护哪些权重？</h2>

模型训练完成后再执行量化通常称为 PTQ。QAT 则在训练或微调时模拟量化误差，使模型有机会调整权重。另一个独立问题是何时确定 Scale。静态方案用校准数据提前估计，动态方案根据当前输入在线计算。一个 PTQ 模型完全可以配合动态激活量化使用。

### 第一次做 PTQ，先留下一份可复查的基线

1. **确定目标后端。** 先列出它能直接加载的格式、分组大小和允许的矩阵形状。若准备部署 W4A16，先确认 4 位指的是哪种编码，权重按哪一维打包，哪些层保留 BF16。
2. **分开校准与验收数据。** 用线上相同的聊天模板、分词器和截断策略处理样本，覆盖短问答、长文、代码等目标输入。另留一组完全独立的任务。MoE 还要统计每个专家实际看到多少行，未命中的专家缺乏重建依据。
3. **记录浮点参考。** 固定 Token，按层收集激活峰值、分位数和参考输出。需要二阶信息时，逐批累加 XᵀX 即可，不必长期保存全部 Token 的激活。K = 4096 时，一份 FP32 的 K × K 矩阵占 64 MiB。
4. **先比较最简单的舍入，再逐项改动。** 固定位宽和分组，只换校准方法。对异常层分别喂入浮点上游与量化上游的输出，区分本层新引入的误差与前层传来的偏差。
5. **导出再重载。** 保存量化配置、Scale、必要的零点和跳过的层。用目标引擎重新加载，先验证同一批 Token 的 logits，再跑独立任务和性能测试。这样才能把算法误差与文件打包、分片或内核实现问题分开。

### 从一个反例看校准数据的作用

设某个输出通道只有两个权重，两个候选量化方案的误差分别是 Δw₁ = [0.02, 0] 和 Δw₂ = [0, 0.1]。只看权重，第一种的平方误差小了 25 倍。但如果这个 Token 的输入是 [100, 1]，两种方案的输出偏差分别是 2 和 0.1。第一种方案在这条输入上反而差了 20 倍。

把一个 Token 换成一批校准样本，设 ΔW = Ŵ − W，目标就从逐个权重的距离变成整层的输出重建误差。

```text
L = ||X ΔWᵀ||²_F
  = Σₙ Δwₙᵀ (XᵀX) Δwₙ
```

这里把 W 的第 n 行写成列向量 wₙ。XᵀX 的对角线记录各输入通道的能量，非对角线记录通道之间如何共同变化。这个式子解释了为什么一些算法关心激活大小，另一些还愿意为通道相关性付出额外的内存和计算。

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 304" role="img" aria-label="同一层输出有偏差，能改哪里？。四种方法的干预位置。底部是可共用的评估指标，各算法的优化目标可以不同。" style="display:block;width:100%;min-width:360px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif"><text x="18" y="31" font-size="19" font-weight="700" text-anchor="start" fill="#192e44">同一层输出有偏差，能改哪里？</text><rect x="16" y="49" width="145" height="42" rx="7" fill="#116b78"/><text x="88" y="76" font-size="16" font-weight="700" text-anchor="middle" fill="white">RTN + 裁剪</text><rect x="166" y="49" width="298" height="42" rx="7" fill="#dcefee"/><text x="315" y="76" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">改量程，平衡舍入与饱和</text><rect x="16" y="99" width="145" height="42" rx="7" fill="#465f9a"/><text x="88" y="126" font-size="16" font-weight="700" text-anchor="middle" fill="white">GPTQ</text><rect x="166" y="99" width="298" height="42" rx="7" fill="#e3e9f8"/><text x="315" y="126" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">改未量化的列，补偿已知误差</text><rect x="16" y="149" width="145" height="42" rx="7" fill="#116b78"/><text x="88" y="176" font-size="16" font-weight="700" text-anchor="middle" fill="white">AWQ</text><rect x="166" y="149" width="298" height="42" rx="7" fill="#dcefee"/><text x="315" y="176" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">改通道比例，保护重要权重</text><rect x="16" y="199" width="145" height="42" rx="7" fill="#465f9a"/><text x="88" y="226" font-size="16" font-weight="700" text-anchor="middle" fill="white">SmoothQuant</text><rect x="166" y="199" width="298" height="42" rx="7" fill="#e3e9f8"/><text x="315" y="226" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">把激活的部分动态范围移给权重</text><rect x="16" y="253" width="448" height="36" rx="7" fill="#192e44"/><text x="240" y="277" font-size="16" font-weight="500" text-anchor="middle" fill="white">统一比较   ‖Y 浮点 − Y 量化‖  /  ‖Y 浮点‖</text></svg></div><figcaption>图 4　四种方法的干预位置。底部是可共用的评估指标，各算法的优化目标可以不同。</figcaption></figure>

### 先做 RTN 基线，再决定要不要裁剪

固定 Scale 和零点以后，Round-to-Nearest 直接选择最近的刻度。在均匀量化且没有饱和时，单值绝对误差至多为半个步长。若把量程从最大绝对值收窄到阈值 t，区间内误差可能下降，区间外的数值会饱和。少量大值究竟该保留多少，可以用下面的小实验回答。

```python
import torch

# 每个候选都使用同一组 15 个对称 INT4 刻度
x = torch.tensor([0.4] * 100 + [3.0])
for t in (1.4, 2.1, 2.8, 3.0):
    s = t / 7
    y = (x / s).round().clamp(-7, 7) * s
    print(t, (x - y).square().mean().item(),
          (x.abs() > t).sum().item())
```

阈值为 3 时，100 个 0.4 都重建为约 0.4286，总平方误差约 0.0816。阈值为 2.8 时，它们都能精确重建，最大的 3 被截到 2.8，总平方误差降至 0.04。如果这个大值恰好对应影响输出最大的通道，张量 MSE 的选择就未必合适。实际校准可进一步比较层输出误差。

静态激活量化要在部署前定下范围，动态量化在当前输入上计算尺度。即使运行时会动态算 Scale，离线阶段仍然可以用校准数据搜索权重缩放或裁剪参数。两者解决不同问题。

### GPTQ 如何把误差交给其他权重？

以一行权重为例。假设校准集中两列满足 x₂ = 2x₁，第一个权重取整后增加 0.1。若第二个待处理权重减少 0.05，这一步的输出误差就是 0.1x₁ − 0.05x₂ = 0。第二个权重之后还要取整，新的输入也未必满足相同关系，因此补偿并不保证最终无损。

[GPTQ 论文算法 1](https://arxiv.org/pdf/2210.17323) 将这个想法推广到相关但不完全线性依赖的通道。对上面的二次目标，Hessian 是 2XᵀX。实际会加阻尼稳定求解。若 F 是尚可调整的坐标集合，G 是对应阻尼 Hessian 子矩阵的逆，固定第 i 个权重到 qᵢ 时，连续补偿步可以写为

```text
δw_F = (qᵢ − wᵢ) × G[:, i] / G[i, i]
```

第 i 项正好走到量化值，其余坐标按相关性调整。论文用 Cholesky 分解和分块更新组织计算，避免每固定一列都重新求逆。这里的二阶信息来自层输入的重建目标，无需计算整个语言模型训练损失的 Hessian。

### SmoothQuant 与 AWQ 为什么都在缩放通道？

取正对角矩阵 D，沿 K 维做等价变换。

```text
X′ = X D⁻¹      W′ = W D
X′ W′ᵀ = X D⁻¹ D Wᵀ = X Wᵀ
```

[SmoothQuant](https://arxiv.org/pdf/2211.10438) 面向 W8A8。设 aⱼ 和 wⱼ 分别为激活第 j 列与权重第 j 列的最大绝对值，非零通道可取 dⱼ = aⱼ^α / wⱼ^(1−α)。若 aⱼ = 100、wⱼ = 0.04、α = 0.5，则 dⱼ = 50。变换后两侧的峰值都变为 2。α 越大，越多动态范围转移给权重。可以将逆缩放折进前一层归一化参数，但多个投影共用输入时必须一起处理。

[AWQ](https://arxiv.org/abs/2306.00978) 常用于 W4A16。它根据激活统计搜索通道缩放，使重要通道的权重在共享刻度下得到更好的分辨率。假设一个分组的最大绝对值是 1，另一个重要权重是 0.03。直接用步长 1/7 会把 0.03 舍入为 0。先放大 8 倍，0.24 落到 2/7，配套缩小输入后等效权重约 0.0357。这里假设组内最大值没变。若放大后它自己成为最大值，其他权重也要承受更粗的步长，这正是需要搜索的原因。

一个有用的反例是每个被缩放通道恰好独占一份按最大值计算的 Scale。若整个组同时放大 8 倍，Scale 也放大 8 倍，舍入编码完全不变。**通道变换的效果取决于量化分组轴。**

### 离群值还有哪些处理方式？

[LLM.int8()](https://arxiv.org/abs/2208.07339) 将异常特征维度拆到高精度矩阵乘法，其余部分走 INT8，最终合并两路结果。代价是筛选、拆分和额外计算。[QuaRot](https://arxiv.org/abs/2404.00456) 利用正交变换重新分布能量。以二维向量 [8,0] 为例，归一化 Hadamard 旋转后得到约 [5.66,5.66]，二范数保持不变，峰值下降。若 X 和 W 右乘同一正交矩阵 R，乘积中 RRᵀ 相消。跨过非线性或注意力边界时，变换的位置必须重新推导，不能随意在任意一层插入旋转。

| 方法 | 主要调整对象 | 部署前应确认 |
|---|---|---|
| RTN / Clip | 量程和离散刻度 | 饱和率、重建误差 |
| GPTQ | 尚未量化的权重 | 校准输入、阻尼和列顺序 |
| SmoothQuant | 激活与权重的动态范围 | 缩放是否能折叠、W8A8 内核 |
| AWQ | 共享刻度下的通道重要性 | 分组轴、缩放和裁剪搜索 |
| 混合精度 / 旋转 | 特征分流或基底 | 额外算子是否抵消收益 |

### 一个可复现的反例：权重误差变大，输出却更准

下面用 NumPy 做一次 CPU 数值实验。权重第 0 列人为放大 12 倍，输入第 1 列放大 20 倍。这样设计是为了分离两个容易混淆的概念，权重绝对值最大的维度与输入最敏感的维度可以不同。每个分组都沿 K 维切分，不跨输出行。

```python
import numpy as np

rng = np.random.default_rng(42)
W = rng.normal(size=(64, 256))
X = rng.normal(size=(128, 256))
W[:, 0] *= 12
X[:, 1] *= 20
Y = X @ W.T

def quant(w, g):
    blocks = w.reshape(-1, g)
    s = np.maximum(abs(blocks).max(1, keepdims=True), 1e-12) / 7
    return (np.rint(blocks / s).clip(-7, 7) * s).reshape(w.shape)

def err(a, b):
    return 100 * np.linalg.norm(a-b) / np.linalg.norm(a)

for g in (256, 128, 32):
    for gain in (1, 4):
        d = np.ones(256)
        d[1] = gain
        Wq = quant(W * d, g) / d
        print(g, gain, round(err(W, Wq), 2), round(err(Y, X @ Wq.T), 2))
```

这里将输入侧的逆缩放等价地折回重建权重，方便在原始坐标系比较。两列误差均为误差矩阵的 Frobenius 范数除以参考矩阵的范数。以下为上述脚本的实际输出。

| 组大小 | 第 1 列放大倍数 | 权重相对误差 | 输出相对误差 |
|---:|---:|---:|---:|
| 256 | 1 | 35.20% | 38.87% |
| 256 | 4 | 35.83% | 26.31% |
| 128 | 1 | 25.73% | 33.96% |
| 128 | 4 | 26.15% | 19.61% |
| 32 | 1 | 14.38% | 30.30% |
| 32 | 4 | 14.48% | 12.21% |

看最后两行。通道放大后，权重误差从 14.38% 升到 14.48%，输出误差却从 30.30% 降到 12.21%。再沿着放大倍数为 1 的三行看，缩小分组大幅降低了权重误差，输出改善相对有限。因为第 0、1 列始终在同一组里，缩小分组只能让其他更多列摆脱离群值影响。

这是人为构造的单层反例，只模拟了 AWQ 所利用的一种缩放机制。没有搜索最佳尺度，没有执行真实 INT4 指令，也没有测量任何模型的下游准确率或 GPU 速度。

<div class="focus-kicker">03 / Training</div>
<h2 id="training" class="focus-chapter">训练时，量化误差如何参与参数更新？</h2>

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 262" role="img" aria-label="训练阶段，哪些参数会变？。三条常见路径。QLoRA 产物可以独立加载，合并后再量化需要重新验收。" style="display:block;width:100%;min-width:360px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif"><text x="18" y="31" font-size="19" font-weight="700" text-anchor="start" fill="#192e44">训练阶段，哪些参数会变？</text><rect x="16" y="52" width="144" height="39" rx="7" fill="#116b78"/><text x="88" y="78" font-size="18" font-weight="700" text-anchor="middle" fill="white">PTQ</text><rect x="16" y="95" width="144" height="140" rx="7" fill="#dcefee"/><text x="88" y="121" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">已训练权重</text><text x="88" y="145" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">↓</text><text x="88" y="169" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">校准或重建</text><text x="88" y="193" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">↓</text><text x="88" y="217" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">导出低位权重</text><rect x="168" y="52" width="144" height="39" rx="7" fill="#465f9a"/><text x="240" y="78" font-size="18" font-weight="700" text-anchor="middle" fill="white">QAT</text><rect x="168" y="95" width="144" height="140" rx="7" fill="#e3e9f8"/><text x="240" y="121" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">浮点参数</text><text x="240" y="145" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">↓</text><text x="240" y="169" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">前向伪量化</text><text x="240" y="193" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">↓</text><text x="240" y="217" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">反向更新参数</text><rect x="320" y="52" width="144" height="39" rx="7" fill="#96481c"/><text x="392" y="78" font-size="18" font-weight="700" text-anchor="middle" fill="white">QLoRA</text><rect x="320" y="95" width="144" height="140" rx="7" fill="#fae9da"/><text x="392" y="121" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">冻结量化基座</text><text x="392" y="145" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">↓</text><text x="392" y="169" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">训练低秩增量</text><text x="392" y="193" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">↓</text><text x="392" y="217" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">保存适配器</text></svg></div><figcaption>图 5　三条常见路径。QLoRA 产物可以独立加载，合并后再量化需要重新验收。</figcaption></figure>

### PTQ、QAT 和低精度训练各自改变什么？

PTQ 从训练好的模型出发，先选定目标部署格式，用代表性数据校准或重建，再导出。若某一层误差异常，可以先回退该层的精度，检查质量是否恢复。若大量层都敏感、部署端又必须保留目标位宽，才值得评估额外训练成本。

[PyTorch 的 QAT 实现](https://pytorch.org/blog/quantization-aware-training/)分成准备和转换两步。训练时前向插入 Fake Quantize，模拟取整、截断和还原，优化器仍可更新高精度参数。取整函数几乎处处导数为零，反向通常使用直通估计器 STE。下面的简化写法展示了前向与梯度的区别，实际实现还可能对超出截断区间的梯度加掩码。

```python
# s 已确定且非零。这个例子只展示对 w 的直通梯度。
w_hat = (w / s).round().clamp(-7, 7) * s
w_fake = w + (w_hat - w).detach()
```

前向数值等于 w_hat，反向对 w 的局部导数为 1。转换阶段才将权重打包为实际低位宽格式。若训练模拟每 128 个值共享 Scale，而部署内核实际每 32 个值一组，模型适应的误差与上线误差就可能不同。

### FP8 训练为什么要记录 amax？

假设输出张量要先求全局最大绝对值，再缩放并写回 FP8。若一个线程块看不到其他块的局部最大值，就需要跨块归约，可能还要再读一次数据。[Transformer Engine 的 delayed scaling](https://docs.nvidia.com/deeplearning/transformer-engine-releases/release-2.16/user-guide/examples/fp8_primer.html) 使用历史 amax 来选择当前缩放因子，同时记录本轮峰值供后续使用。它减少了当前转换对完整归约的依赖，也引入了对突然出现的尖峰响应滞后的风险。

真实低精度训练还要区分前向、输入梯度和权重梯度三次矩阵乘法。以线性层为例，若 G 为输出梯度，则 dX = GW，dW = GᵀX。转置会改变连续方向，沿 K 分组得到的量化块未必能直接复用到另一种乘法。训练系统要同时考虑重排甚至重新量化的开销。对优化器状态、梯度归约和参数更新也要分别指定精度。

### QLoRA 的 4 bit 和推理 W4A4 有什么关系？

[QLoRA](https://arxiv.org/abs/2305.14314) 冻结量化基座，通过反向传播训练低秩增量。NF4 使用针对近似正态权重分布设计的非均匀码本，Double Quantization 进一步压缩量化常数。NF4 的 4-bit 编码和 E2M1 的符号、指数、尾数具有不同解释。

部署时可以保留独立 Adapter，也可以在足够高精度下合并增量后重新量化。后者又引入一次舍入，需把合并前后的任务质量单独验收。一个 NF4 微调产物能节省训练显存，并不能证明线上运行的是原生 FP4 矩阵乘法。

<div class="focus-kicker">04 / Checkpoint</div>
<h2 id="formats" class="focus-chapter">一个 4-bit 模型文件究竟存了什么？</h2>

在 llama.cpp 生态中，经常看到模型文件名形如 Q4_K_M.gguf；在数据中心部署中，更常讨论 FP8、NVFP4、AWQ 与 GPTQ。理解这些名词需要明确文件容器、张量编码、量化策略和实际内核之间的关系。

| 层级 | 例子 | 作用 |
|---|---|---|
| 文件容器 | GGUF、Safetensors | 保存张量及约定的元数据 |
| 数值表示 | BF16、INT8、E4M3、E2M1 | 定义数值编码 |
| 张量级量化类型 | Q4_0、Q4_K、Q6_K、Q8_0 | 定义块内编码、缩放和布局 |
| 整模型量化预设 | Q4_K_M、Q5_K_M | 按张量类型选择量化精度 |
| 量化方法 | AWQ、GPTQ、SmoothQuant | 控制某种低位宽表示的精度损失 |
| 执行后端 | llama.cpp/ggml、Marlin、DeepGEMM | 将特定布局映射到计算内核 |

[GGUF 规范](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md) 定义头部、键值元数据、张量信息及张量数据。文件中的各张量可以拥有不同 ggml 类型；全精度或混合精度权重也可以装进 GGUF。模型文件的格式不能保证某一种计算精度或设备加速。

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 306" role="img" aria-label="从 Hugging Face 到一次推理。同一个 GGUF 容器可以装浮点或量化权重。转换和降低位宽可以分两步验证。" style="display:block;width:100%;min-width:360px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif"><text x="18" y="31" font-size="19" font-weight="700" text-anchor="start" fill="#192e44">从 Hugging Face 到一次推理</text><rect x="16" y="49" width="145" height="42" rx="7" fill="#116b78"/><text x="88" y="76" font-size="16" font-weight="700" text-anchor="middle" fill="white">原始模型</text><rect x="166" y="49" width="298" height="42" rx="7" fill="#dcefee"/><text x="315" y="76" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">权重分片 + 配置 + 分词器</text><rect x="16" y="99" width="145" height="42" rx="7" fill="#465f9a"/><text x="88" y="126" font-size="16" font-weight="700" text-anchor="middle" fill="white">转换脚本</text><rect x="166" y="99" width="298" height="42" rx="7" fill="#e3e9f8"/><text x="315" y="126" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">映射张量名称，导出浮点 GGUF</text><rect x="16" y="149" width="145" height="42" rx="7" fill="#116b78"/><text x="88" y="176" font-size="16" font-weight="700" text-anchor="middle" fill="white">llama-quantize</text><rect x="166" y="149" width="298" height="42" rx="7" fill="#dcefee"/><text x="315" y="176" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">按 Q4_K_M 预设逐张量编码</text><rect x="16" y="199" width="145" height="42" rx="7" fill="#465f9a"/><text x="88" y="226" font-size="16" font-weight="700" text-anchor="middle" fill="white">llama.cpp</text><rect x="166" y="199" width="298" height="42" rx="7" fill="#e3e9f8"/><text x="315" y="226" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">读取目录，分配设备，执行计算</text><text x="240" y="280" font-size="16" font-weight="700" text-anchor="middle" fill="#116b78">GGUF 内部   文件头 → 元数据 → 张量目录 → 数据</text></svg></div><figcaption>图 6　同一个 GGUF 容器可以装浮点或量化权重。转换和降低位宽可以分两步验证。</figcaption></figure>

### 从 Hugging Face 权重生成 Q4_K_M

以 llama.cpp 支持的纯文本模型为例。假设本地已有完整模型目录，已安装转换脚本的依赖并编译工具。以下命令在 llama.cpp 仓库根目录运行，参考[官方量化说明](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)。

```bash
python convert_hf_to_gguf.py ./model-hf --outtype bf16 --outfile base-bf16.gguf
./build/bin/llama-quantize base-bf16.gguf model-q4.gguf Q4_K_M
```

第一步把模型配置、分词信息和权重映射到 GGUF。第二步才按预设选择各张量的编码。若原始模型是 FP16，可把中间格式改成 f16，减少无关的精度转换。尽量从原始浮点权重生成各个候选版本，避免在已经舍入的结果上反复量化。

做一次三方对照。先将原模型和浮点 GGUF 对齐，检查同一段文字经过聊天模板、特殊符号和分词之后的 Token ID。再喂入同样的 ID，对比浮点 GGUF 与 Q4_K_M 的 logits。若第一步已经对不上，就先查转换和输入处理。

### 读一个张量，需要哪些信息？

在单个 GGUF 文件内，头部给出版本、张量数和元数据条目数。元数据可描述架构、层数、分词器等。张量目录逐项记录名称、维度、类型与偏移。偏移以对齐后的张量数据区起点为基准。知道起点和相对偏移，才能定位数据。知道张量类型，才能按正确的块结构解码。

例如某权重矩阵有 4096 行，每行 4096 个 Q4_K 权重。每行包含 16 个超块，每块 144 字节，整张矩阵载荷为 4096 × 16 × 144 = 9 MiB。这样逐张量累加，比用文件名里的 4 乘参数量更接近实际占用。

### Q4_K 的 4.5 bit 是怎么来的？

以 [ggml-common.h](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-common.h) 中的常见块定义为例。Q4_K 每 256 个权重组成一个 Super-block，内部有 8 组，每组 32 个元素。每组使用局部线性映射进行重建。设 d、dmin 为两个 FP16 全局尺度，s_j、m_j 是该组的 6-bit 局部参数，q 是 4-bit 无符号编码，重建可写为

```text
w_hat = d × s_j × q − dmin × m_j
```

这里的 dmin 是 Min 参数的缩放尺度；具体参数编码依 ggml 实现解包。它不是前文对称 INT4 中每组只有单一 Scale 的方案。

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 246" role="img" aria-label="Q4_K的256个元素分成八个32元素小块，存储128字节编码12字节局部参数4字节全局尺度" style="display:block;width:100%;min-width:510px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif">
<g fill="#192e44"><text x="20" y="27" font-weight="bold">Q4_K · 256 weights = 8 × 32</text><text x="20" y="116">Super-block 序列化组成（按字节比例）</text></g>
<rect x="20" y="42" width="68" height="42" rx="4" fill="#116b78"/><text x="54" y="69" text-anchor="middle" fill="white">32</text><rect x="93" y="42" width="68" height="42" rx="4" fill="#465f9a"/><text x="127" y="69" text-anchor="middle" fill="white">32</text><rect x="166" y="42" width="68" height="42" rx="4" fill="#116b78"/><text x="200" y="69" text-anchor="middle" fill="white">32</text><rect x="239" y="42" width="68" height="42" rx="4" fill="#465f9a"/><text x="273" y="69" text-anchor="middle" fill="white">32</text><rect x="312" y="42" width="68" height="42" rx="4" fill="#116b78"/><text x="346" y="69" text-anchor="middle" fill="white">32</text><rect x="385" y="42" width="68" height="42" rx="4" fill="#465f9a"/><text x="419" y="69" text-anchor="middle" fill="white">32</text><rect x="458" y="42" width="68" height="42" rx="4" fill="#116b78"/><text x="492" y="69" text-anchor="middle" fill="white">32</text><rect x="531" y="42" width="68" height="42" rx="4" fill="#465f9a"/><text x="565" y="69" text-anchor="middle" fill="white">32</text>
<rect x="20" y="132" width="16" height="32" fill="#b77924"/><rect x="36" y="132" width="48" height="32" fill="#64748b"/><rect x="84" y="132" width="512" height="32" fill="#116b78"/>
<g fill="#192e44" font-size="14"><text x="20" y="191">■ 4 B 全局尺度</text><text x="212" y="191">■ 12 B 局部分组参数</text><text x="440" y="191">■ 128 B 量化编码</text></g>
<text x="310" y="227" fill="#192e44" text-anchor="middle" font-weight="bold">144 B × 8 / 256 = 4.5 bit/weight</text>
</svg></div><figcaption>图 7　根据 ggml 的块结构绘制。8 组分别拥有 6-bit Scale 和 Min 参数，另外由两个 FP16 参数统一缩放。图示不代表具体 nibble 的交错顺序。</figcaption></figure>

| 类型 | 每块权重 | 编码字节 | 块参数字节 | 有效位宽 |
|---|---:|---:|---:|---:|
| Q4_0 | 32 | 16 | 2 | 4.5 |
| Q4_K | 256 | 128 | 16 | 4.5 |
| Q6_K | 256 | 192 | 18 | 6.5625 |
| Q8_0 | 32 | 32 | 2 | 8.5 |

Q4_0 采用每 32 元素一份 FP16 Scale，Q4_K 则在相同平均位宽下采用更复杂的分组参数表达。Q8_0 额外存一个 FP16 Scale，实际不是严格 8 bit/weight。表格按张量块计算，不含文件头、对齐、非量化张量与其他运行时成本。

### Q4_K_M 和 AWQ 是一回事吗？

Q4_K 是张量级格式，Q4_K_M 则是以 Q4_K 为主的混合量化预设。[llama-quant.cpp](https://github.com/ggml-org/llama.cpp/blob/master/src/llama-quant.cpp) 中可以看到部分 Attention V、FFN Down 张量会采用 Q6_K；具体规则随模型架构、层号和量化选项变化。不能认为 embedding、lm_head 或所有注意力层都固定用 6 bit。AWQ 利用校准激活确定权重量化的缩放策略，两者处在不同层级。llama.cpp 的 importance matrix 也可以利用校准数据辅助量化，但不能因为都利用激活信息就将它等同于 AWQ。

假设一个 27B 模型全量 FP16 权重占 54 GB（十进制），纯 Q4_K 理想块载荷约为 15.19 GB；若实际混合格式平均 4.85 bit/weight，则约为 16.37 GB（15.25 GiB）。4.85 只是便于算账的假设，需要用具体 GGUF 文件的张量类型和大小重新核算。还要预留 KV Cache、激活、计算缓冲区、GPU/CPU 间可能存在的副本，以及 VLM 的视觉编码器和投影层。模型文件能装进显存，并不必然意味着目标上下文和并发都能正常运行。

### IQ 系列和 K-Quant 的差异

读 [ggml-quants.c](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-quants.c) 时，可以追踪一个编码如何还原。Q4_K 用组内的线性关系重建。IQ4_NL 则把 4 位编码当作索引，查一张非均匀的 16 项数值表，再乘块尺度。IQ2_XXS 还会用索引选择一组数值，并结合符号和缩放信息恢复多个元素。不同 IQ 类型的查表、分组和校准要求各异。决定是否采用某种 IQ 格式时，要同时看任务质量和目标设备上对应的解码、点积效率。

### mmap、分层卸载和量化点积解决三个不同的问题

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" role="img" aria-label="同一份 GGUF，权重在哪里执行？。以独立显存 GPU 为例。两侧表示层的放置选择，实际计算按模型依赖顺序执行。" style="display:block;width:100%;min-width:360px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif"><text x="18" y="31" font-size="19" font-weight="700" text-anchor="start" fill="#192e44">同一份 GGUF，权重在哪里执行？</text><rect x="16" y="48" width="448" height="42" rx="7" fill="#192e44"/><text x="240" y="75" font-size="16" font-weight="500" text-anchor="middle" fill="white">读取张量目录，按后端能力分配各层</text><path d="M127 90 L127 119" fill="none" stroke="#a7b5c4" stroke-width="2"/><path d="M353 90 L353 119" fill="none" stroke="#a7b5c4" stroke-width="2"/><rect x="16" y="119" width="221" height="94" rx="7" fill="#dcefee"/><text x="126" y="145" font-size="17" font-weight="700" text-anchor="middle" fill="#116b78">CPU 保留层</text><text x="126" y="172" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">主机内存 / 文件映射</text><text x="126" y="197" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">例如 Q4_K × Q8_K</text><rect x="243" y="119" width="221" height="94" rx="7" fill="#e3e9f8"/><text x="353" y="145" font-size="17" font-weight="700" text-anchor="middle" fill="#465f9a">GPU 卸载层</text><text x="353" y="172" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">设备缓冲区</text><text x="353" y="197" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">量化内核或解码后乘法</text><text x="240" y="244" font-size="17" font-weight="700" text-anchor="middle" fill="#96481c">跨设备的层边界还要传递激活</text></svg></div><figcaption>图 8　以独立显存 GPU 为例。两侧表示层的放置选择，实际计算按模型依赖顺序执行。</figcaption></figure>

[加载器](https://github.com/ggml-org/llama.cpp/blob/master/src/llama-model-loader.cpp) 使用 mmap 时，在进程虚拟地址空间建立文件映射。页面可以按需调入，也可能被预读。文件映射成功只说明地址可访问，首次读取仍可能触发缺页和磁盘 I/O。比较冷启动与热启动时，需要区分操作系统页缓存是否已经命中。

[命令行参数](https://github.com/ggml-org/llama.cpp/blob/master/tools/cli/README.md) `-ngl` 控制最多把多少层放到 GPU。可以从 0 开始，逐步加到 8、16 或模型允许的层数。保持上下文、提示词、线程数和生成长度不变。每次从日志核对实际卸载层数、各设备缓冲区和 KV 占用，再分开记录加载时间、提示词处理速度和生成速度。独立显存 GPU 通常还要把选中的权重搬到设备，mmap 无法自动省掉这一步。

[ggml 的 CPU 类型表](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-cpu/ggml-cpu.c) 给出了一个具体例子。搜索 `ggml_vec_dot_q4_K_q8_K`，可以看到 Q4_K 权重与 Q8_K 输入块配对的点积路径。输入激活可以临时转成 Q8_K，权重保持压缩，内核按块计算并结合缩放参数恢复结果。这里的 Q8_K 是参与计算的输入类型，文件中依然可以保存 Q4_K 权重。换到其他设备或矩阵形状，实际内核要重新确认。

### 为什么端侧 Q4_K_M 和原生 NVFP4 性能路线不同？

| 维度 | GGUF Q4_K_M | NVFP4 |
|---|---|---|
| 编码 | 以 K-quants 分组整数量化为主 | E2M1 浮点加分层 Scale |
| 精度粒度 | 每张量选择不同类型，块内再缩放 | 典型每 16 个元素共享块级 Scale |
| 执行 | 由 ggml 的 CPU/GPU/NPU 后端决定 | 匹配硬件与内核可执行原生块缩放 FP4 GEMM |
| 主要收益来源 | 更少的权重存储与读取，适配后端计算路径 | 更少的数据搬运、原生低精度算力 |

CPU 后端可能动态把激活转成匹配的整数块再做点积，GPU 后端可能在片上解码后做高精度乘法，也可能选择专门的量化矩阵乘法。具体以实际 backend 为准；不能把所有 GGUF 模型都归结为反量化到 FP16，也不能从文件体积推断理论 FLOP/s。

在端侧 VLM 的部署中，建议分别测视觉编码、跨模态投影、LLM Prefill、Decode 的耗时和峰值显存。量化 LLM 的线性层后，如果图像特征抽取仍占主要延迟，整条视觉请求的收益依旧受关键路径约束。若使用异构 NPU 或 CPU fallback，还需检查 Host/Device 数据交换与算子支持。做对照时固定图像分辨率、输入输出 Token 数、模型版本和 offload 策略，分别评估分拣任务质量、首响应时间、生成速度和内存预算。

<div class="focus-kicker">05 / Execution</div>
<h2 id="kernels" class="focus-chapter">从 Checkpoint 到 Tensor Core，沿着一次矩阵乘法看执行路径</h2>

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

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 275" role="img" aria-label="沿 K 分两组，为什么不能最后统一缩放？。对称量化示例。每组的系数是激活与权重尺度的乘积，缩放必须保留各组的贡献。" style="display:block;width:100%;min-width:360px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif"><text x="18" y="31" font-size="19" font-weight="700" text-anchor="start" fill="#192e44">沿 K 分两组，为什么不能最后统一缩放？</text><rect x="16" y="53" width="220" height="105" rx="7" fill="#dcefee"/><text x="126" y="80" font-size="17" font-weight="700" text-anchor="middle" fill="#192e44">第 1 组 · 整数点积</text><text x="126" y="109" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">部分和  12</text><text x="126" y="140" font-size="18" font-weight="700" text-anchor="middle" fill="#116b78">12 × 0.25 = 3</text><path d="M126 158 L240 188" fill="none" stroke="#a7b5c4" stroke-width="2"/><rect x="244" y="53" width="220" height="105" rx="7" fill="#e3e9f8"/><text x="354" y="80" font-size="17" font-weight="700" text-anchor="middle" fill="#192e44">第 2 组 · 整数点积</text><text x="354" y="109" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">部分和  −8</text><text x="354" y="140" font-size="18" font-weight="700" text-anchor="middle" fill="#465f9a">−8 × 0.50 = −4</text><path d="M354 158 L240 188" fill="none" stroke="#a7b5c4" stroke-width="2"/><rect x="98" y="188" width="284" height="40" rx="7" fill="#192e44"/><text x="240" y="214" font-size="17" font-weight="700" text-anchor="middle" fill="white">正确输出   3 + (−4) = −1</text><text x="240" y="255" font-size="16" font-weight="500" text-anchor="middle" fill="#96481c">先加得到 4，再乘任一正尺度，符号都会错</text></svg></div><figcaption>图 9　对称量化示例。每组的系数是激活与权重尺度的乘积，缩放必须保留各组的贡献。</figcaption></figure>

### 从 K 维分块一直追到 Scale 的内存布局

考虑 M = 32、N = K = 4096。沿 K 每 128 个激活共用一份 Scale，权重按 128 × 128 分块。忽略对齐，假设 Scale 都以 FP32 存储。

| 数据 | 逻辑形状 | 字节数 |
|---|---|---:|
| FP8 激活 | [32,4096] | 131,072 |
| 激活 Scale | [32,32] | 4,096 |
| FP8 权重 | [4096,4096] | 16,777,216 |
| 权重 Scale | [32,32] | 4,096 |
| BF16 输出 | [32,4096] | 262,144 |

两份 Scale 的形状恰好相同，索引意义却完全不同。输出 Y[7,260] 的第 3 个 K 块（从 0 计数）覆盖 k = 384…511，激活尺度取 Sx[7,3]，权重尺度取 Sw[2,3]。把两份尺度弄反，形状检查仍能通过。一个简单的单测是把指定块的 Scale 加倍，比较受影响的输出行、列是否与预期一致。

[DeepSeek-V3 技术报告 §3.3](https://arxiv.org/html/2412.19437v1) 描述了其训练中如何结合细粒度缩放和高精度部分和累加。沿 K 的缩放和累加精度是两个独立问题。前者决定每段乘积用什么单位，后者决定小量加到大数时保留多少有效信息。即使输入和输出类型相同，不同的累加顺序也可能改变误差分布。

实际接口还要满足硬件读取方式。[DeepGEMM 的接口说明](https://github.com/deepseek-ai/DeepGEMM#interfaces)要求左侧 Scale 采用适配 TMA 的转置布局，所列 SM90 路径使用 FP32 尺度，SM100 路径把四个 UE8M0 打包进一个 32 位整数。这是相应接口的约定，不能套到所有 Blackwell 内核，尤其不能把它当作 NVFP4 的 E4M3 块级 Scale。读 [PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html) 时要一起看指令族、输入类型、块缩放类型和目标架构。

### 非对称零点为什么也会影响内核？

把整数点积按定义展开。为简洁起见，假设一个点积内两侧各共享一份尺度和零点。

```text
Σ (qx − zx)(qw − zw)
= Σ qx·qw − zw Σ qx − zx Σ qw + K·zx·zw
```

乘回 sx·sw 就得到重建的点积。权重固定时，Σ qw 可以离线预计算，Σ qx 随输入变化。权重零点为零时，对动态激活求和的那项消失。若沿 K 切组，修正也要逐组处理。内核可以把修正折进数据转换或累加流程，具体代价依赖布局和硬件。

### SGLang 如何把格式送进算子？

在 [SGLang 的 fp8.py](https://github.com/sgl-project/sglang/blob/main/python/sglang/srt/layers/quantization/fp8.py) 中，可以沿量化配置选择 Linear 方法、创建权重、加载后处理和前向调用四个位置读代码。以块量化为例，先看 <code>Fp8LinearMethod</code> 对分片形状的校验，再看 <code>process_weights_after_loading_block_quant</code> 对权重及尺度的处理，最后跟踪对应后端。MoE 层有独立分派，不能从一个普通 Linear 的 trace 推断全部专家走了相同路径。源码链接指向开发分支，复现实验应记录实际 commit。

假设沿 K 把 4096 切给 8 个 rank，每卡 512 列，正好覆盖四个 128 元素组。若切片边界穿过分组，简单按比例切 Scale 会丢掉共享关系。可选实现包括保留原分组并携带必要尺度、重新分组量化、补齐或拒绝不兼容形状。不同方案可能改变数值和实际计算量，不能只检查权重分片的 shape。

### 从加载到第一批 Token

以预量化权重和动态激活为例。加载阶段读取权重、Scale 和量化配置，按 TP 或 EP 进行分片，再根据后端要求打包或重排。一次前向中，运行时根据具体层、硬件和输入形状选择内核，计算激活 Scale，执行低精度乘法并输出后续算子所需的数据类型。

### 把量化融合到上游算子

以需要将 RoPE 输出转为 FP8 的路径为例。若先独立执行 RoPE，再启动量化 Kernel，中间的 BF16 结果会经历一次写回和一次读取。设中间结果有一百万个元素，写入和读出合计约 4 MB 的逻辑流量。实际落到 HBM 的流量还取决于缓存命中。

融合后可以让线程先计算旋转结果，再在组内归约最大绝对值、计算 Scale 并转换为 FP8。若同一个缩放组跨越多个线程块，或临时结果占用太多寄存器，融合也会引入新的同步或资源压力。验证时需要同时检查数值、Scale 排列和实际耗时。

<div class="focus-kicker">06 / State & communication</div>
<h2 id="state" class="focus-chapter">权重之外，KV Cache 和通信各能省多少？</h2>

权重在加载后通常长期驻留显存。历史 K 和 V 则随请求和上下文增长。对常规全注意力 MHA/GQA，忽略分片、共享和分配器开销，可按下面的式子估算。

```text
KV 字节数 = 2 × 层数 × 缓存 Token 总数 × KV 头数 × 每头维度 × 每元素字节数
```

取 32 层、8 个 KV 头、每头 128 维。BF16 下每 Token 需要 128 KiB，单条 32,768 Token 的请求需要 4 GiB。换成 FP8 后，理想载荷为 2 GiB。如果专供 KV 的预算是 32 GiB，理论上能从 8 条满长序列增加到 16 条。

这能说明容量上限，却不能直接预测吞吐。若服务已经受计算或排队时延约束，调度器未必能把多出的空间用满。另一方面，即使并发不变，Decode 每步读取的历史 KV 减少，也可能缩短 Attention 延迟。

[KIVI](https://arxiv.org/abs/2402.02750) 分析了 K 和 V 的不同分布，分别采用按通道和按 Token 的量化策略。部署 FP8 KV 时也要确认 Attention 后端如何读取 Scale、是否先反量化，以及敏感层是否保留高精度。

MLA 要按实际缓存的压缩表示核算。混合线性注意力模型还要单列递归状态、卷积状态和投机验证临时空间。只修改 KV dtype 时，这些状态池可能完全不变。

### 为什么 K 和 V 可以采用不同的分组轴？

在一个注意力头内，设 Q 为当前查询，K、V 为历史数据，P = softmax(QKᵀ/√d)，输出为 PV。固定 Q 时，Key 的误差先扰动每个历史位置的分数，然后通过 softmax 改变所有位置的权重。Value 的误差即使在 P 完全不变时，也会直接进入加权和。

```text
Δscores = Q ΔKᵀ / √d
Δoutput = ΔP V + P ΔV + ΔP ΔV
```

[KIVI](https://arxiv.org/pdf/2402.02750) 在所测模型中观察到 Key 存在跨多个 Token 持续偏大的通道。若逐 Token 共享刻度，这些通道会影响整行。沿时间轴给固定通道分组能把影响限制在该列。对 Value，少数位置的注意力权重可能很高，逐 Token 缩放可以避免别的位置改变这些高权重位置的刻度。

<figure style="margin:1.5em 0">
<div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 250" style="width:100%;min-width:510px;max-width:none;background:#f5f7fa;border-radius:12px;font:16px sans-serif" role="img" aria-label="历史 Token 按行排列。K 按列分组，V 按行分组，末尾保留两行高精度缓存。">
<g transform="translate(16 0)"><text x="135" y="26" fill="#17324d" text-anchor="middle">K · 每个通道跨 Token 分组</text><text x="8" y="57" fill="#435365">t0</text><rect x="37" y="39" width="35" height="24" rx="3" fill="#166c73"/><rect x="75" y="39" width="35" height="24" rx="3" fill="#45689b"/><rect x="113" y="39" width="35" height="24" rx="3" fill="#ae651e"/><rect x="151" y="39" width="35" height="24" rx="3" fill="#735e9a"/><rect x="189" y="39" width="35" height="24" rx="3" fill="#2f7955"/><rect x="227" y="39" width="35" height="24" rx="3" fill="#9e4e63"/><text x="8" y="84" fill="#435365">t1</text><rect x="37" y="66" width="35" height="24" rx="3" fill="#166c73"/><rect x="75" y="66" width="35" height="24" rx="3" fill="#45689b"/><rect x="113" y="66" width="35" height="24" rx="3" fill="#ae651e"/><rect x="151" y="66" width="35" height="24" rx="3" fill="#735e9a"/><rect x="189" y="66" width="35" height="24" rx="3" fill="#2f7955"/><rect x="227" y="66" width="35" height="24" rx="3" fill="#9e4e63"/><text x="8" y="111" fill="#435365">t2</text><rect x="37" y="93" width="35" height="24" rx="3" fill="#166c73"/><rect x="75" y="93" width="35" height="24" rx="3" fill="#45689b"/><rect x="113" y="93" width="35" height="24" rx="3" fill="#ae651e"/><rect x="151" y="93" width="35" height="24" rx="3" fill="#735e9a"/><rect x="189" y="93" width="35" height="24" rx="3" fill="#2f7955"/><rect x="227" y="93" width="35" height="24" rx="3" fill="#9e4e63"/><text x="8" y="138" fill="#435365">t3</text><rect x="37" y="120" width="35" height="24" rx="3" fill="#166c73"/><rect x="75" y="120" width="35" height="24" rx="3" fill="#45689b"/><rect x="113" y="120" width="35" height="24" rx="3" fill="#ae651e"/><rect x="151" y="120" width="35" height="24" rx="3" fill="#735e9a"/><rect x="189" y="120" width="35" height="24" rx="3" fill="#2f7955"/><rect x="227" y="120" width="35" height="24" rx="3" fill="#9e4e63"/><text x="8" y="165" fill="#435365">t4</text><rect x="37" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="75" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="113" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="151" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="189" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="227" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><text x="8" y="192" fill="#435365">t5</text><rect x="37" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="75" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="113" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="151" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="189" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="227" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><text x="147" y="228" text-anchor="middle" fill="#35495c">灰色 · 近期高精度数据</text></g><g transform="translate(306 0)"><text x="135" y="26" fill="#17324d" text-anchor="middle">V · 每个 Token 分组</text><text x="8" y="57" fill="#435365">t0</text><rect x="37" y="39" width="35" height="24" rx="3" fill="#166c73"/><rect x="75" y="39" width="35" height="24" rx="3" fill="#166c73"/><rect x="113" y="39" width="35" height="24" rx="3" fill="#166c73"/><rect x="151" y="39" width="35" height="24" rx="3" fill="#166c73"/><rect x="189" y="39" width="35" height="24" rx="3" fill="#166c73"/><rect x="227" y="39" width="35" height="24" rx="3" fill="#166c73"/><text x="8" y="84" fill="#435365">t1</text><rect x="37" y="66" width="35" height="24" rx="3" fill="#45689b"/><rect x="75" y="66" width="35" height="24" rx="3" fill="#45689b"/><rect x="113" y="66" width="35" height="24" rx="3" fill="#45689b"/><rect x="151" y="66" width="35" height="24" rx="3" fill="#45689b"/><rect x="189" y="66" width="35" height="24" rx="3" fill="#45689b"/><rect x="227" y="66" width="35" height="24" rx="3" fill="#45689b"/><text x="8" y="111" fill="#435365">t2</text><rect x="37" y="93" width="35" height="24" rx="3" fill="#ae651e"/><rect x="75" y="93" width="35" height="24" rx="3" fill="#ae651e"/><rect x="113" y="93" width="35" height="24" rx="3" fill="#ae651e"/><rect x="151" y="93" width="35" height="24" rx="3" fill="#ae651e"/><rect x="189" y="93" width="35" height="24" rx="3" fill="#ae651e"/><rect x="227" y="93" width="35" height="24" rx="3" fill="#ae651e"/><text x="8" y="138" fill="#435365">t3</text><rect x="37" y="120" width="35" height="24" rx="3" fill="#735e9a"/><rect x="75" y="120" width="35" height="24" rx="3" fill="#735e9a"/><rect x="113" y="120" width="35" height="24" rx="3" fill="#735e9a"/><rect x="151" y="120" width="35" height="24" rx="3" fill="#735e9a"/><rect x="189" y="120" width="35" height="24" rx="3" fill="#735e9a"/><rect x="227" y="120" width="35" height="24" rx="3" fill="#735e9a"/><text x="8" y="165" fill="#435365">t4</text><rect x="37" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="75" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="113" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="151" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="189" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="227" y="147" width="35" height="24" rx="3" fill="#c1cbd6"/><text x="8" y="192" fill="#435365">t5</text><rect x="37" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="75" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="113" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="151" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="189" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><rect x="227" y="174" width="35" height="24" rx="3" fill="#c1cbd6"/><text x="147" y="228" text-anchor="middle" fill="#35495c">灰色 · 近期高精度数据</text></g>
</svg></div>
<figcaption>图 10　示意图中每列代表一个特征维度，每行代表一个历史 Token。同色为共享尺度的分组，实际组长和保留窗口可独立配置。</figcaption>
</figure>

由此会遇到一个在线问题。新 Token 到来时，未来同组的 K 还不存在。KIVI 保留近期高精度数据，再把适合成组的旧数据量化。运行时需要同时读取两种表示。如果将历史区与近期区分别计算 Attention，两个局部 softmax 输出不能直接相加。设每段归一化后的输出为 oᵢ，分数的 logsumexp 为 lᵢ，则两段合并应按 exp(lᵢ − logsumexp(l₁,l₂)) 加权。这个归一化关系也适用于分段 Attention。

对短请求，高精度尾部可能占据大部分缓存。对长请求，量化旧块的带宽收益才更明显。Paged KV 的物理页、前缀共享边界和量化分组是三个不同概念。共享页还未满时，如果新数据改变了旧值共用的 Scale，直接原地重编码会影响其他请求。实现可以在完整块上冻结尺度，或对仍在写入的尾部使用私有副本。

### 多卡场景要单独看通信

专家权重改成 FP4 后，All-to-All 搬运的仍可能是 BF16 激活。要减少通信量，需要检查实际发送的缓冲区精度，还要计入 Scale 传输和收发端转换。路由不均衡时，最慢 rank 也可能继续主导整步延迟。可以结合站内的 [DeepEP 与 EPLB](/blog/2026/12/03/deepep-eplb-moe-serving/) 阅读。

以 [DeepEP](https://github.com/deepseek-ai/DeepEP) 中支持 FP8 Dispatch 和 BF16 Combine 的路径为例。假设某个 rank 要跨卡发出 128 行，每行 7168 个元素。BF16 数据占 1792 KiB。若改用 FP8，每 128 个元素附一个 FP32 Scale，数据和尺度合计 896 + 28 = 924 KiB。假设返回行数相同且仍用 BF16，两个方向合计从 3584 降至 2716 KiB，只减少了约 24%。这里忽略了路由元数据、对齐和拓扑，行数按实际跨卡发送的副本计算。要判断墙钟收益，还得看这部分传输有多少暴露在计算之外。

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 248" role="img" aria-label="一次 MoE 往返，省下多少传输量？。条长按字节数绘制。发送端包含 FP8 数据和 Scale，省下的比例不能直接换算为延迟收益。" style="display:block;width:100%;min-width:360px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif"><text x="18" y="31" font-size="19" font-weight="700" text-anchor="start" fill="#192e44">一次 MoE 往返，省下多少传输量？</text><text x="16" y="69" font-size="16" font-weight="600" text-anchor="start" fill="#192e44">双向 BF16 · 3584 KiB</text><rect x="16" y="78" width="224" height="36" rx="2" fill="#116b78"/><text x="128" y="102" font-size="16" font-weight="500" text-anchor="middle" fill="white">发送 1792</text><rect x="240" y="78" width="224" height="36" rx="2" fill="#465f9a"/><text x="352" y="102" font-size="16" font-weight="500" text-anchor="middle" fill="white">返回 1792</text><text x="16" y="143" font-size="16" font-weight="600" text-anchor="start" fill="#192e44">仅发送改 FP8 · 2716 KiB</text><rect x="16" y="152" width="116" height="36" rx="2" fill="#116b78"/><text x="74" y="176" font-size="16" font-weight="500" text-anchor="middle" fill="white">发送 924</text><rect x="132" y="152" width="224" height="36" rx="2" fill="#465f9a"/><text x="244" y="176" font-size="16" font-weight="500" text-anchor="middle" fill="white">返回 1792</text><text x="240" y="225" font-size="17" font-weight="700" text-anchor="middle" fill="#96481c">总载荷下降约 24%   ·   返回方向不变</text></svg></div><figcaption>图 11　条长按字节数绘制。发送端包含 FP8 数据和 Scale，省下的比例不能直接换算为延迟收益。</figcaption></figure>

<div class="focus-kicker">07 / Performance</div>
<h2 id="performance" class="focus-chapter">从小并发到大并发，量化收益如何变化？</h2>

### 为什么并发增大不保证 FP4 相对 FP8 的收益更大？

用同一个 4096 × 4096 线性层做一次可证伪的估算。设示例设备带宽为 4 TB/s，稠密 FP8 和 FP4 峰值分别为 1 和 2 PFLOP/s。这里有意使用整数化的假设规格。假定输入已经量化，输出 BF16，每个输入和权重只读一次。FP8 略去尺度开销，NVFP4 对输入与权重均计入每 16 个值一个 8-bit 局部 Scale。

```text
F = 2MNK
B = bW·NK + bX·MK + 2MN
T_bound = max(F / P_peak, B / BW)
```

| M | FP8 计算 / 搬运下界 (μs) | FP4 计算 / 搬运下界 (μs) | 两个理想耗时之比 |
|---:|---:|---:|---:|
| 1 | 0.034 / 4.197 | 0.017 / 2.362 | 1.78× |
| 64 | 2.147 / 4.391 | 1.074 / 2.527 | 1.74× |
| 128 | 4.295 / 4.588 | 2.147 / 2.695 | 1.70× |
| 256 | 8.590 / 4.981 | 4.295 / 3.031 | 2.00× |
| 1024 | 34.360 / 7.340 | 17.180 / 5.046 | 2.00× |

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 309" role="img" aria-label="同一层的理想吞吐上限  ·  PFLOP/s。按上表假设计算的两条 Roofline 上限曲线。横轴为参与矩阵乘法的行数，圆点标出计算与搬运耗时相等的位置。" style="display:block;width:100%;min-width:360px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif"><text x="18" y="31" font-size="19" font-weight="700" text-anchor="start" fill="#192e44">同一层的理想吞吐上限  ·  PFLOP/s</text><path d="M56 55 L56 235" fill="none" stroke="#a7b5c4" stroke-width="2"/><path d="M56 235 L454 235" fill="none" stroke="#a7b5c4" stroke-width="2"/><path d="M56 235 L454 235" fill="none" stroke="#d3dce5" stroke-width="2"/><text x="34" y="240" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">0</text><path d="M56 151 L454 151" fill="none" stroke="#d3dce5" stroke-width="2"/><text x="34" y="156" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">1</text><path d="M56 67 L454 67" fill="none" stroke="#d3dce5" stroke-width="2"/><text x="34" y="72" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">2</text><text x="57" y="257" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">1</text><text x="154" y="257" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">64</text><text x="253" y="257" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">128</text><text x="351" y="257" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">192</text><text x="450" y="257" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">256</text><polyline fill="none" stroke="#465f9a" stroke-width="3.5" points="56.0,235.0 62.2,232.3 68.3,229.7 74.5,227.0 80.6,224.4 86.8,221.8 92.9,219.2 99.1,216.6 105.3,214.0 111.4,211.4 117.6,208.9 123.7,206.4 129.9,203.8 136.0,201.3 142.2,198.9 148.3,196.4 154.5,193.9 160.7,191.5 166.8,189.0 173.0,186.6 179.1,184.2 185.3,181.8 191.4,179.4 197.6,177.1 203.8,174.7 209.9,172.4 216.1,170.1 222.2,167.7 228.4,165.4 234.5,163.2 240.7,160.9 246.8,158.6 253.0,156.4 259.2,154.1 265.3,151.9 271.5,151.0 277.6,151.0 283.8,151.0 289.9,151.0 296.1,151.0 302.3,151.0 308.4,151.0 314.6,151.0 320.7,151.0 326.9,151.0 333.0,151.0 339.2,151.0 345.3,151.0 351.5,151.0 357.7,151.0 363.8,151.0 370.0,151.0 376.1,151.0 382.3,151.0 388.4,151.0 394.6,151.0 400.8,151.0 406.9,151.0 413.1,151.0 419.2,151.0 425.4,151.0 431.5,151.0 437.7,151.0 443.8,151.0 450.0,151.0"/><circle cx="267.77102929320074" cy="151" r="5" fill="#465f9a"/><text x="306.77102929320074" y="140" font-size="16" font-weight="700" text-anchor="middle" fill="#465f9a">M≈138</text><polyline fill="none" stroke="#116b78" stroke-width="3.5" points="56.0,235.0 62.2,230.2 68.3,225.5 74.5,220.9 80.6,216.2 86.8,211.6 92.9,207.1 99.1,202.6 105.3,198.1 111.4,193.6 117.6,189.2 123.7,184.9 129.9,180.6 136.0,176.3 142.2,172.0 148.3,167.8 154.5,163.6 160.7,159.5 166.8,155.4 173.0,151.3 179.1,147.2 185.3,143.2 191.4,139.2 197.6,135.3 203.8,131.4 209.9,127.5 216.1,123.6 222.2,119.8 228.4,116.0 234.5,112.3 240.7,108.5 246.8,104.8 253.0,101.1 259.2,97.5 265.3,93.9 271.5,90.3 277.6,86.7 283.8,83.2 289.9,79.7 296.1,76.2 302.3,72.7 308.4,69.3 314.6,67.0 320.7,67.0 326.9,67.0 333.0,67.0 339.2,67.0 345.3,67.0 351.5,67.0 357.7,67.0 363.8,67.0 370.0,67.0 376.1,67.0 382.3,67.0 388.4,67.0 394.6,67.0 400.8,67.0 406.9,67.0 413.1,67.0 419.2,67.0 425.4,67.0 431.5,67.0 437.7,67.0 443.8,67.0 450.0,67.0"/><circle cx="312.5568136598777" cy="67" r="5" fill="#116b78"/><text x="351.5568136598777" y="56" font-size="16" font-weight="700" text-anchor="middle" fill="#116b78">M≈167</text><text x="144" y="289" font-size="17" font-weight="700" text-anchor="middle" fill="#465f9a">━ FP8</text><text x="246" y="289" font-size="17" font-weight="700" text-anchor="middle" fill="#116b78">━ NVFP4</text><text x="396" y="289" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">横轴为 M</text></svg></div><figcaption>图 12　按上表假设计算的两条 Roofline 上限曲线。横轴为参与矩阵乘法的行数，圆点标出计算与搬运耗时相等的位置。</figcaption></figure>

M = 1 时，两个格式都受搬运约束。M = 128 时，FP8 的计算时间已接近读写时间，FP4 仍受搬运约束。继续增大 M，两个格式才先后接近各自的计算上限。这个模型还解释了一个看似矛盾的现象。只看权重时，FP4 的算术强度提高约 1.78 倍，但算力与带宽之比提高了 2 倍，**FP4 达到自身算力上限所需的 M 反而可能更大**。

两个理想下界的比值并非实测加速比，也不能当作加速比的严格上限。小矩阵可能连带宽都打不满。若 FP4 的激活量化需要独立读取 BF16 并写回压缩结果，还要另计转换与同步耗时。比较 W4A16 与 W8A8 时，连计算上限都要改用实际乘法精度，不能照搬这张表。

### MoE 的并发数怎样换成 GEMM 的 M？

假设一次 Decode 有 256 个有效 Token，路由到 64 个专家，每个 Token 选择 4 个不同专家。忽略共享专家，平均每个专家只有 256 × 4 / 64 = 16 行。若分到 8 个 EP rank，每个 rank 平均收到 128 行专家输入，但这 128 行使用 8 份不同权重。Grouped GEMM 能把多个小任务放到一起调度，却不会让不同专家共用同一份权重。

如果某个执行路径把每位专家的 M 向上对齐到 32，恰好每专家 16 行时，填充后有一半位置无有效输入。是否实际执行这些位置，取决于掩码和内核调度。分析时同时记录每专家有效行数、实际处理行数和最慢 rank 的完成时间。这样才知道调并发改变了权重复用、填充浪费还是负载偏斜。

### FP8 换成 FP4 为什么只有一点几倍？

一次推理花了 100 ms，其中 70 ms 用于能切换到 FP4 的矩阵乘法。假设换完以后，这些矩阵乘法真的只要 35 ms，剩下的 30 ms 原封不动。最终耗时是多少？

答案是 65 ms。局部加速了 2 倍，端到端加速了 **100 / 65 ≈ 1.54 倍**。

这个例子里最值得追问的是，最初的 70 ms 从哪里来？如果它来自 profiler 里所有 GEMM 的累计耗时，直接拿来算可能会高估收益。

<figure style="margin:1.5em 0">
<div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 272" role="img" aria-label="串行示例中，GEMM 从 70 缩短到 35 毫秒，其他部分均为 30 毫秒" style="display:block;width:100%;min-width:510px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:18px sans-serif">
<g fill="#192e44" text-anchor="middle">
<g transform="translate(150 115)"><circle r="80" fill="none" stroke="#c4d1df" stroke-width="26"/><circle r="80" fill="none" stroke="#116b78" stroke-width="26" pathLength="100" stroke-dasharray="70 100" transform="rotate(-90)"/><text y="-6" font-weight="bold" font-size="28">100 ms</text><text y="23">FP8</text><text y="130" fill="#115f6c">GEMM 70 · 其他 30 ms</text></g><g transform="translate(450 115)"><circle r="80" fill="none" stroke="#c4d1df" stroke-width="26"/><circle r="80" fill="none" stroke="#116b78" stroke-width="26" pathLength="100" stroke-dasharray="53.84615384615385 100" transform="rotate(-90)"/><text y="-6" font-weight="bold" font-size="28">65 ms</text><text y="23">FP4</text><text y="130" fill="#115f6c">GEMM 35 · 其他 30 ms</text></g>
</g></svg></div>
<figcaption>图 13　每个圆环表示该配置的总耗时。灰色部分占比从 30% 升到约 46%，绝对耗时没变。</figcaption>
</figure>

这就是阿姆达尔定律。设基线耗时中能被加速的比例为 p，这一部分的实际加速比为 s，新增且未被隐藏的开销占基线的比例为 δ。在各部分串行、其余耗时不变的假设下，有

```text
端到端加速比 = 1 / ((1 − p) + p / s + δ)
```

再加 5 ms 在线量化开销，延迟就变成 70 ms，加速比降到 1.43 倍。

### 通信和计算重叠时怎么办？

换一条时间线。一个阶段中，70 ms 的 GEMM 与 50 ms 的通信同时开始，下游要等两者都完成，然后再执行 30 ms 的其他工作。

<figure style="margin:1.5em 0">
<div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 290" role="img" aria-label="并行阶段由计算主导变成通信主导，端到端从 100 毫秒降至 80 毫秒" style="display:block;width:100%;min-width:510px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:18px sans-serif">
<g transform="translate(0 0)"><text x="18" y="28" fill="#192e44" font-weight="bold">FP8 · 100 ms</text><g fill="#192e44"><text x="18" y="67">计算</text><text x="18" y="109">通信</text></g><rect x="78" y="42" width="350" height="35" rx="4" fill="#116b78"/><rect x="78" y="84" width="250" height="35" rx="4" fill="#465f9a"/><text x="95" y="66" fill="white">70 ms</text><text x="95" y="108" fill="white">50 ms</text><g transform="translate(428 0)"><path d="M0 34V126" stroke="#25364d" stroke-dasharray="4 3"/><rect x="2" y="62" width="148" height="35" rx="4" fill="#dbe2eb"/><text x="76" y="86" text-anchor="middle" fill="#192e44">后续 30 ms</text></g></g><g transform="translate(0 139)"><text x="18" y="28" fill="#192e44" font-weight="bold">FP4 · 80 ms</text><g fill="#192e44"><text x="18" y="67">计算</text><text x="18" y="109">通信</text></g><rect x="78" y="42" width="175" height="35" rx="4" fill="#116b78"/><rect x="78" y="84" width="250" height="35" rx="4" fill="#465f9a"/><text x="95" y="66" fill="white">35 ms</text><text x="95" y="108" fill="white">50 ms</text><g transform="translate(328 0)"><path d="M0 34V126" stroke="#25364d" stroke-dasharray="4 3"/><rect x="2" y="62" width="148" height="35" rx="4" fill="#dbe2eb"/><text x="76" y="86" text-anchor="middle" fill="#192e44">后续 30 ms</text></g></g>
</svg></div>
<figcaption>图 14　同样省下 35 ms GEMM，墙钟时间只缩短 20 ms。虚线代表依赖汇合点。</figcaption>
</figure>

优化前耗时为 `max(70, 50) + 30 = 100 ms`，优化后为 `max(35, 50) + 30 = 80 ms`，实际加速只有 **1.25 倍**。继续压缩这段 GEMM，后续工作也只能在第 50 ms 开始。

所以分析多流、多卡推理时，我会先在 Nsight Systems 里找到下游等待的事件，沿依赖关系回看每个 rank。饼图适合解释串行占比，真正决定延迟的还得看关键路径。

<div class="focus-kicker">08 / Evaluation</div>
<h2 id="evaluation" class="focus-chapter">怎样验收一个量化模型？</h2>

先固定模型版本、硬件、并行布局、引擎版本和请求集。先后切换权重与激活方案、KV 精度，并记录实际选中的后端。若更换格式时必须更换 Kernel，把两者作为同一组变更报告。

| 对照 | 改动 | 要回答的问题 |
|---|---|---|
| A | BF16 权重、激活和 KV | 高精度基线表现如何？ |
| B | FP8 W8A8，KV 仍为 BF16 | 线性层路径能省多少时间？ |
| C | 在 B 上切换 FP8 KV | 长上下文延迟和可用容量怎样变化？ |
| D | 在 C 上切换支持的 NVFP4 线性层 | KV 保持一致后，进一步降位宽是否值得？ |

<figure style="margin:1.5em 0"><div style="overflow-x:auto;border-radius:12px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 263" role="img" aria-label="量化上线前，做三组对照。逐层对齐与自由生成分开测试。测容量时保留相同的输入输出长度分布与服务目标。" style="display:block;width:100%;min-width:360px;max-width:none;height:auto;background:#f5f7fa;border-radius:12px;font:16px sans-serif"><text x="18" y="31" font-size="19" font-weight="700" text-anchor="start" fill="#192e44">量化上线前，做三组对照</text><rect x="16" y="49" width="145" height="42" rx="7" fill="#116b78"/><text x="88" y="76" font-size="16" font-weight="700" text-anchor="middle" fill="white">固定 Token</text><rect x="166" y="49" width="298" height="42" rx="7" fill="#dcefee"/><text x="315" y="76" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">逐层输出、logits、独立任务质量</text><rect x="16" y="99" width="145" height="42" rx="7" fill="#465f9a"/><text x="88" y="126" font-size="16" font-weight="700" text-anchor="middle" fill="white">固定请求集</text><rect x="166" y="99" width="298" height="42" rx="7" fill="#e3e9f8"/><text x="315" y="126" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">首 Token 时延、逐 Token 时延</text><rect x="16" y="149" width="145" height="42" rx="7" fill="#116b78"/><text x="88" y="176" font-size="16" font-weight="700" text-anchor="middle" fill="white">固定显存与 SLO</text><rect x="166" y="149" width="298" height="42" rx="7" fill="#dcefee"/><text x="315" y="176" font-size="16" font-weight="500" text-anchor="middle" fill="#192e44">最大达标吞吐、有效并发</text><rect x="16" y="209" width="448" height="38" rx="7" fill="#192e44"/><text x="240" y="234" font-size="17" font-weight="700" text-anchor="middle" fill="white">分别报告质量、延迟和容量</text></svg></div><figcaption>图 15　逐层对齐与自由生成分开测试。测容量时保留相同的输入输出长度分布与服务目标。</figcaption></figure>

### 先检查正确性

先用相同的量化权重和 Scale 构造高精度反量化参考，对齐单层输出，排除打包、转置或分片索引错误。随后与原始 BF16 模型比较固定输入下的 logits、困惑度和业务任务得分。长上下文服务还应覆盖不同长度和检索位置。前者检查实现，后者评估量化本身的质量代价。

### 再把性能拆成三次测量

1. **纯 GEMM**。提前准备好量化输入，固定 N、K，扫描 M。预热后用 GPU 事件计时，记录延迟分布。MoE 额外保留各专家 Token 数的分布。
2. **完整算子路径**。从相同的高精度输入开始，把在线量化、布局转换和输出处理一起计入。用 Nsight Compute 检查热点内核的计算吞吐、访存和寄存器压力。
3. **端到端服务**。先固定输入输出长度和并发，测 TTFT、TPOT 与尾延迟，再固定显存预算和延迟目标，逐步增加到达率，比较满足目标的吞吐。用 Nsight Systems 回看关键路径和通信重叠。

若纯 GEMM 快了 2 倍，完整算子只快了 1.5 倍，先查在线量化和布局转换。若算子收益保住了，整步却只快 1.1 倍，就回到开头那张时间线，找出下游究竟在等谁。若单请求延迟几乎没变，满足时延要求的吞吐却明显增加，再看是否有更多 KV 空间转化成了有效并发。

这三个结果可以同时成立。把数值质量、固定负载延迟和固定预算下的服务容量分别报出来，才能判断这次量化到底值在哪里。

### 硬件原生 Tensor Core 选型

数据中心推理的目标通常是在质量和 SLO 约束下最大化有效吞吐。实际选型首先检查硬件支持的计算精度，以及推理框架是否具有匹配模型结构和量化布局的原生内核。例如 Hopper 的 H100/H200、H20 可以执行 FP8 Tensor Core 运算，Blackwell 的 B200/B300、GB300 进一步支持原生 FP4。具体型号的峰值吞吐、带宽、可用内核并不相同。Ascend 等异构平台则应检查其矩阵计算单元和 CANN/推理框架的具体低精度执行支持，不能直接套用 NVIDIA 的类型名称。

| 方案 | 27B 权重占用（理论 GB） | 主要执行路径 | 选型建议 |
|---|---:|---|---|
| BF16 / FP16 | 54.0 | 原生 16-bit 矩阵乘法 | 高精度基线、敏感模块 |
| FP8 W8A8 | 27.0 + Scale | 原生 FP8 Tensor Core（如 Hopper） | 数据中心常用候选，先验证模型质量与内核 |
| NVFP4 W4A4 | 约 15.19 + 全局 Scale | Blackwell 原生块缩放 FP4 | Blackwell 优先评估，尤其是计算受限负载 |
| INT8 W8A8 | 27.0 + Scale/Zero Point（如有） | 支持时原生 INT8 矩阵乘法 | 适合具有成熟 INT8 后端的平台 |
| AWQ / GPTQ W4A16 | 13.5 + Scale/Zero Point（如有） | 常见路径为片上解包并执行 16-bit 乘法 | 显存不足或权重带宽受限时评估 |
| GGUF Q8_0 | 约 28.69 | 由 ggml 后端选择 | 本地及异构端侧部署候选 |
| GGUF Q4_K_M | 若平均 4.85 bit，则约 16.37 | 混合张量编码，由后端执行 | 容量受限的端侧部署候选 |
| GGUF Q2_K / Q3_K | 依块结构和混合预设计算 | 低比特压缩与相应内核 | 仅在容量有强约束时评估，并单独检查质量 |

表中以全部 27B 参数采用指定编码为算例，使用十进制 GB；不含 KV Cache、工作区、非量化层、设备副本和其他元数据。NVFP4 计入每 16 个元素的 8-bit 局部 Scale；Q8_0 按 8.5 bit/weight 算；Q4_K_M 使用假定的平均位宽。模型质量不能统一写成“保留 98% 智商”或“99.8% 无损”，需要在明确的模型、校准集、任务、精度基线和评估口径下实测。

### 从 Roofline 出发选择原生计算还是 Weight-only

小并发 Decode 时，权重读取的流量较大，降低存储位宽即使不改变乘法精度也可能很有效。大并发或大块 Prefill 时，权重能被更多 Token 复用；当 GEMM 接近计算受限区间，原生低精度 Tensor Core 的优势通常更容易转化为实际性能。同时要检查量化、Scale、布局转换、累加与 epilogue 的成本。

以同一组 M、N、K 为例，优先比较原生低精度 GEMM，并沿 M 轴从小 Batch 扫描至服务中的实际批大小。对于 MoE，M 应按专家接收的 Token 数量取值。随后再用 Nsight Systems 观察可加速区域对关键路径的贡献，根据阿姆达尔定律及计算通信重叠分析端到端收益。

**原生低精度加速是优先验证的路径，而非不受条件限制的最优解。** 一个直接反例来自 [NVIDIA Nemotron 3 Ultra 技术报告 §4.6](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3-Ultra-Technical-Report.pdf#page=46)。同一个 NVFP4 Checkpoint 在 Blackwell 上使用原生 W4A4，在 Hopper 上使用 W4A16。报告中 8 卡 H100 的 W4A16 配置为 KV、Mamba 状态和激活留出了更多显存，相关工作点的吞吐—用户延迟前沿不弱于 W8A8。这是特定大模型和容量条件下的实测案例，不能推广成所有 Hopper 上 W4A16 都优于 FP8。它同时说明了为何还需比较固定工作负载与固定显存预算下的结果。

选型时可查阅 [NVIDIA Blackwell 架构说明](https://resources.nvidia.com/en-us-blackwell-architecture/blackwell-architecture-technical-brief)、[vLLM LLM Compressor 量化方案](https://docs.vllm.ai/projects/llm-compressor/en/stable/steps/choosing-scheme/) 和目标版本的 [vLLM 硬件支持列表](https://docs.vllm.ai/en/latest/features/quantization/)。最终以实际内核分派和 profiler 证据确认是否真的使用了相应原生低精度乘法。模型标注 FP4 并不足以证明运行时使用 FP4 Tensor Core。

## 延伸阅读

- 补充内容的阅读线索来自叩叮帽CodingMore《FP16、FP8、INT8、INT4、GGUF 啥区别？一张比特图看懂量化丢了啥！》视频笔记（2026-12-21）；块布局与量化预设以本文链接的 ggml/llama.cpp 源码为准。示意图和算例为本文独立绘制。

- [AIInfraGuide · 第 4 章 量化](https://caomaolufei.github.io/AIInfraGuide/inference/模块四-推理优化/第4章-量化/第4章-量化/) 提供量化基础、算法和部署选型的系统介绍。
- [NVIDIA Transformer Engine · NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/features/low_precision_training/nvfp4/nvfp4.html) 介绍分层 Scale 和格式定义。
- 站内相关文章包括[异构推理与算力效能](/blog/2026/12/06/heterogeneous-inference-efficiency/)、[投机解码与验证开销](/blog/2026/12/15/speculative-decoding-from-mtp-to-dspark/)和[从压测到服务容量与成本](/blog/2026/11/19/benchmark-capacity-token-cost/)。
