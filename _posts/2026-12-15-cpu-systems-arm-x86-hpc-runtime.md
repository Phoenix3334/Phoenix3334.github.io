---
layout: post
longform: true
editorial_focus: true
title: "CPU Systems 全景：Arm / x86、HPC 算子与 AI Infra 的 CPU 瓶颈"
date: 2026-12-15 17:00:00 +0800
lang: zh-CN
summary: "从指令流水线、SIMD、Cache、NUMA 和多核并行出发，理解鲲鹏与 x86、BLAS/Cholesky/FFT/HPCG、CPU 推理后端、SGLang Host Runtime 及 GPU 数据卸载的性能瓶颈与定位方法。"
tags: [CPU, Arm, x86, Kunpeng, HPC, SIMD, NUMA, SGLang, AI-Infra]
permalink: /blog/2026/12/15/cpu-systems-arm-x86-hpc-runtime/
---

<style>
/* CPU article only; no global blog theme changes. */
.post-layout:has(.cpu-reading-marker) { --cpu-accent:#176d69; }
.post-layout:has(.cpu-reading-marker) .toc-count{display:none}
@media(min-width:1051px){
.post-layout:has(.cpu-reading-marker){grid-template-columns:minmax(0,780px) minmax(220px,255px);column-gap:clamp(28px,4vw,52px);justify-content:center}
}
#post-body:has(.cpu-reading-marker){font-size:16px;line-height:1.85;overflow-wrap:break-word}
#post-body:has(.cpu-reading-marker) p{margin:0 0 13px}
#post-body:has(.cpu-reading-marker) .focus-lead{margin:0 0 22px;padding:0 0 0 16px;border-left:3px solid var(--cpu-accent)}
#post-body:has(.cpu-reading-marker) .focus-lead p{font-size:17px;line-height:1.85;margin:0}
#post-body:has(.cpu-reading-marker) .focus-jumps{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 18px;padding:6px 0;margin:20px 0 25px;border-block:1px solid var(--line)}
#post-body:has(.cpu-reading-marker) .focus-jumps a{display:block;padding:8px 0;font-size:13px;font-weight:650;line-height:1.5}
#post-body:has(.cpu-reading-marker) h2.focus-chapter{font-size:27px;line-height:1.45;margin:48px 0 19px;padding-top:23px;border-top:1px solid var(--line);letter-spacing:-.025em}
#post-body:has(.cpu-reading-marker) h3{font-size:20px;line-height:1.5;margin:32px 0 13px;color:var(--cpu-accent)}
#post-body:has(.cpu-reading-marker) .cpu-key{border-left:3px solid var(--cpu-accent);padding:10px 14px;margin:17px 0 21px;background:var(--paper2);font-weight:500;line-height:1.8}
#post-body:has(.cpu-reading-marker) .cpu-key strong{color:var(--cpu-accent)}
#post-body:has(.cpu-reading-marker) .cpu-result{border-top:1px solid var(--line);border-bottom:1px solid var(--line);padding:12px 0;margin:20px 0;line-height:1.75}
#post-body:has(.cpu-reading-marker) .cpu-result strong{font-size:clamp(18px,2.5vw,23px);font-variant-numeric:tabular-nums;color:var(--cpu-accent)}
#post-body:has(.cpu-reading-marker) .cpu-formula{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:14px;padding:10px 13px;border:1px solid var(--line);border-radius:5px;background:var(--paper2);overflow-x:auto;margin:16px 0}
#post-body:has(.cpu-reading-marker) .technical-figure{margin:22px 0 27px;border:1px solid var(--line);border-radius:7px;overflow:hidden;background:#fff}
#post-body:has(.cpu-reading-marker) .technical-figure>a{display:block;border:0}
#post-body:has(.cpu-reading-marker) .technical-figure img{display:block;width:100%;height:auto}
#post-body:has(.cpu-reading-marker) .technical-figure figcaption{padding:9px 13px;border-top:1px solid var(--line);font-size:12px;line-height:1.6;background:var(--paper)}
#post-body:has(.cpu-reading-marker) .longform-table{margin:17px 0 22px;border:1px solid var(--line);border-radius:6px}
#post-body:has(.cpu-reading-marker) .longform-table:not(.wide-table) table{display:table;table-layout:auto;width:100%;margin:0;font-size:14px}
#post-body:has(.cpu-reading-marker) .longform-table:not(.wide-table) :is(th,td){white-space:normal;overflow-wrap:break-word;vertical-align:top;line-height:1.6}
#post-body:has(.cpu-reading-marker) .longform-table:not(.wide-table) th:first-child{min-width:76px}
#post-body:has(.cpu-reading-marker) .longform-table :is(th,td){padding:10px 12px}
#post-body:has(.cpu-reading-marker) details.hybrid-question,#post-body:has(.cpu-reading-marker) #infra-review{border:1px solid var(--line)!important;border-radius:7px!important;padding:0!important;margin:14px 0!important;background:var(--paper)}
#post-body:has(.cpu-reading-marker) details.hybrid-question>summary,#post-body:has(.cpu-reading-marker) #infra-review>summary{display:flex;gap:12px;align-items:center;justify-content:space-between;list-style:none;padding:12px 15px;font-size:14px;line-height:1.55;color:var(--cpu-accent);cursor:pointer;font-weight:650}
#post-body:has(.cpu-reading-marker) details>summary::-webkit-details-marker{display:none}
#post-body:has(.cpu-reading-marker) details.hybrid-question>summary::after,#post-body:has(.cpu-reading-marker) #infra-review>summary::after{content:"+";font-size:20px;line-height:1;color:var(--cpu-accent);flex:none}
#post-body:has(.cpu-reading-marker) details.hybrid-question[open]>summary::after,#post-body:has(.cpu-reading-marker) #infra-review[open]>summary::after{content:"−"}
#post-body:has(.cpu-reading-marker) details[open]>summary{border-bottom:1px solid var(--line);background:var(--paper2)}
#post-body:has(.cpu-reading-marker) details.hybrid-question[open]>:not(summary),#post-body:has(.cpu-reading-marker) #infra-review[open]>:not(summary){margin-left:15px;margin-right:15px}
#post-body:has(.cpu-reading-marker) details.hybrid-question[open]>summary+*,#post-body:has(.cpu-reading-marker) #infra-review[open]>summary+*{margin-top:15px}
#post-body:has(.cpu-reading-marker) details.hybrid-question[open]>:last-child,#post-body:has(.cpu-reading-marker) #infra-review[open]>:last-child{margin-bottom:15px}
#post-body:has(.cpu-reading-marker) details.hybrid-question p{font-size:15px;line-height:1.75;margin-bottom:12px}
#post-body:has(.cpu-reading-marker) details.hybrid-question .cpu-fold-label{margin-top:22px;padding-top:12px;border-top:1px solid var(--line);font-size:16px;color:var(--cpu-accent)}
#post-body:has(.cpu-reading-marker) details.hybrid-question pre{margin-top:14px;margin-bottom:18px}
#post-body:has(.cpu-reading-marker) details.hybrid-question ul{font-size:15px;line-height:1.75}
#post-body:has(.cpu-reading-marker) :is(summary,a):focus-visible{outline:2px solid var(--cpu-accent);outline-offset:2px}
@media(max-width:720px){
#post-body:has(.cpu-reading-marker){font-size:15.5px;line-height:1.85}
#post-body:has(.cpu-reading-marker) h2.focus-chapter{font-size:23px;margin-top:36px;padding-top:20px}
#post-body:has(.cpu-reading-marker) h3{font-size:18px;margin-top:26px}
#post-body:has(.cpu-reading-marker) .longform-table:not(.wide-table) table{font-size:12.5px}
#post-body:has(.cpu-reading-marker) .longform-table :is(th,td){padding:8px}
#post-body:has(.cpu-reading-marker) details.hybrid-question>summary,#post-body:has(.cpu-reading-marker) #infra-review>summary{padding:11px 12px;font-size:13px}
#post-body:has(.cpu-reading-marker) details.hybrid-question[open]>:not(summary),#post-body:has(.cpu-reading-marker) #infra-review[open]>:not(summary){margin-left:11px;margin-right:11px}
}
</style>
<div class="cpu-reading-marker" aria-hidden="true"></div>

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px"><summary style="cursor:pointer;font-weight:700">面试复盘 · 5 道综合题（点击展开）</summary>
<p>先讲现象与原因，再结合自己的项目、参数和验证方法。各题默认收起。</p>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · CPU 跑得慢，你会怎么定位？</strong></summary><p>先问是取指/分支、执行单元、数据等待，还是调度/同步。CPU time 与指令数、IPC、频率有关；结合 Roofline、线程级 CPU 使用率、perf 和实际数据流定位。Arm 与 x86 是 ISA，不是性能标签。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · 为什么 Cache、NUMA、大页对 HPC 有影响？FFT 为什么可能关闭 THP？</strong></summary><p>Cache 保存数据，TLB 保存地址映射。NUMA 决定 DRAM 访问局部性；大页扩大 TLB reach，THP 自动分配却可能引入缺页及 compaction 抖动。用固定 FFT plan、线程、NUMA 做初始化/执行分离 A/B。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · 讲讲你做过的 FFTW 和 HPCG 调优。</strong></summary><p>FFTW 用 SIMD、编译与 planner/Wisdom 改善执行，256³ 的 500 次记录从 80.965 到 555.001 GFLOP/s；HPCG 通过稀疏计算和 rank/thread/NUMA 配比，32×6、128³ local、4×4×2 网格，长测 38.2896 GFLOP/s。明确历史记录和原始日志缺失项。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · GPU 利用率不高，你如何证明是 Host 瓶颈？</strong></summary><p>Client、Tokenizer、Scheduler、Launch、输出都有可能阻塞。固定 workload，比较发送与完成速率、每核利用率、队列和 nsys timeline；分别验证 Rust/Python、Worker 数、CUDA Graph、Overlap，不凭一项指标下结论。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · 如何决定数据和计算放 CPU 还是 GPU？</strong></summary><p>区分 CPU 计算、GPU 计算、DRAM 暂存、KV/Weight offload；比较实际传输、同步、计算、容量和复用成本。CPU 硬件 cache 与 HiCache 软件分层不是同一对象；用 SLO goodput 或 ETL throughput/成本验证。</p></details>
</details>
<!-- infra-review-end -->

<div class="focus-lead"><p>第一次接触 CPU 性能调优是在鲲鹏上跑 FFTW 和 HPCG。后来在 SGLang 做压测，又遇到了 Tokenizer Worker、Python/Rust 客户端和 Host 调度的问题。一个是 CPU 自己算，一个是 CPU 给 GPU 供数，看似不同，其实都绕不开计算、访存和等待。</p></div>

本文最想弄清楚的是：**CPU 的时间到底花在哪里？为什么有时要提高并行度，有时却要减少线程、改变内存布局，甚至把计算交给另一块设备？**

<nav class="focus-jumps" aria-label="快速跳转"><a href="#architecture">01 CPU 怎么计算</a><a href="#memory-hierarchy">02 数据为什么慢</a><a href="#hpc">03 鲲鹏 HPC 实践</a><a href="#linux-tuning">04 Linux 调优</a><a href="#host">05 LLM 与 CPU</a><a href="#profiling">06 怎么定位</a></nav>

本文与 [GPU/NPU/CPU 数据搬运协同](/blog/2026/11/20/gpu-npu-cpu-inference-systems/) 和 [AI 异构计算全景](/blog/2026/12/06/heterogeneous-inference-efficiency/) 互补。

旧文讲跨设备执行与互连，这里以 CPU 自身为主。先读正文，项目命令、详细推导和系统配置放在对应章节的折叠区。历史成绩、理论示例和待验证假设均单独标明。

## 01 · CPU 怎么计算：从 Arm / x86 到算子
{: #architecture .focus-chapter}

先看最普通的循环：`y[i] += a * x[i]`。这行代码看起来只做乘加，但机器还要计算地址、读取两个数组元素，再把结果写回去。

CPU 并不是取一条指令、执行一条指令，再取下一条。现代高性能核心会预测分支、译码、重命名寄存器，并在依赖允许时乱序发射指令。整数 ALU 处理索引、控制和地址，浮点/FMA 单元处理数值计算，Load/Store 单元为它们供数。

乱序执行能让互不依赖的指令先做，最后仍按架构要求提交结果。但如果整个依赖链都在等数据，核心就无法靠增加算术单元解决问题。

| CPU 内部发生的事 | 哪些任务容易遇到 |
| --- | --- |
| 取指、译码、预测分支 | 不规则控制流、复杂解析 |
| ALU、SIMD/FMA 执行 | 数学算子、向量化循环 |
| Load/Store 等待数据 | 大数组、稀疏矩阵、随机查表 |
| 流水线恢复、资源等待 | 分支错误预测、长依赖链 |

这四项不是互斥的计时桶；现代乱序核心可以重叠它们。想知道是哪一项限制吞吐，需要看计数器和热点，而不是只看 CPU 利用率。

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-microarchitecture.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-microarchitecture.svg" width="100%" alt="CPU 指令执行与缓存、NUMA、DRAM" loading="lazy" decoding="async"></a><figcaption>图 1 · 从程序到计算单元，再到内存 · <a href="/assets/posts/cpu-systems-microarchitecture.svg">查看高清图 ↗</a></figcaption></figure>

<span id="isa"></span>

### Arm 与 x86：不是谁的指令集更快

| | Arm / AArch64 | x86-64 |
| --- | --- | --- |
| 平台 | 鲲鹏、Grace | Xeon、EPYC |
| 常见向量扩展 | NEON；支持的型号另有 SVE/SVE2 | AVX2、AVX-512（视型号） |
| 矩阵扩展 | SME（视型号） | AMX（视型号） |
| 数学库 | KML、ArmPL、OpenBLAS | oneMKL、AOCL、OpenBLAS |

ISA 定义软件看见什么指令；微架构决定每周期能发射多少、Cache 怎样组织、延迟是多少。比如 128-bit NEON 一次可处理 4 个 FP32，256-bit AVX 可处理 8 个 FP32；一条 FMA 每元素计 2 FLOPs。

但不能据此说 AVX CPU 一定比 ARM CPU 快两倍。假设两个核心每周期都能完成一条向量 FMA，位宽更大的核心才有对应的理论计算优势；实际还要乘上有效频率、每周期指令吞吐及利用率。

**移植算子时，通常有三个层次。** 首先用同一份 C/C++ 算法验证结果；然后由编译器自动向量化或调用适配 ISA 的 intrinsic；最后针对缓存、线程和平台数学库重新调参。BLAS 的接口可以一样，底层 microkernel 却不一样。

鲲鹏的 KML 与 x86 的 oneMKL 都体现了这一点。不能把在其他 Arm CPU 上看到的 SVE/SME 特性直接写成鲲鹏 920 的硬件能力。

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">深入：ISA、编译器、硬件计数器与 ARM/x86 适配</summary>

| 层次 | 含义 | 示例 |
| --- | --- | --- |
| ISA | 软件可见指令、寄存器、内存模型 | AArch64、x86-64 |
| 微架构 | 实现 ISA 的流水线、执行端口、缓存 | 不同代 CPU Core |
| SoC / Processor | CPU Core、内存控制器、I/O 与互连 | Kunpeng、Grace、Xeon、EPYC |
| OS / Runtime | 进程、线程、页表、调度与同步 | Linux、OpenMP、MPI |
| Compiler / Library | 映射代码至机器指令和优化算子 | GCC、LLVM、OpenBLAS、FFTW |

高性能 CPU 常通过取指、预测、译码、重命名、乱序执行和提交组织指令。ALU、FMA、Load/Store 等执行单元各有吞吐与延迟。x86 指令可被译成内部微操作；Arm 也可具有复杂的乱序执行。RISC/CISC 不是性能等级。

CPU time = Instruction count × CPI / Clock frequency。降低指令数、提高 IPC、提高频率都可能改善时间，但 IPC 高不代表 FLOP/s 高：SIMD FMA 和普通整数指令的工作量不同。
{: .cpu-formula }

| 维度 | AArch64 | x86-64 |
| --- | --- | --- |
| 服务器实例 | 鲲鹏、NVIDIA Grace | Xeon、EPYC |
| 指令编码 | A64 指令通常固定 32-bit | 可变长度 |
| SIMD | NEON/Advanced SIMD，常用 128-bit 向量 | SSE、AVX、AVX2 |
| 进一步扩展 | SVE/SVE2，向量长度可伸缩 | AVX-512（按子集支持） |
| 矩阵扩展 | SME/SME2（具体型号） | AMX（具体型号与 OS 支持） |
| 数学库 | KML、Arm Performance Libraries、OpenBLAS | oneMKL、AOCL、OpenBLAS、oneDNN |

NEON、SVE、SME 是不同的扩展。SVE 使用 predication 并支持向量长度无关编程；SME 进一步提供矩阵相关能力。不能把较新 Arm CPU 的扩展直接套到鲲鹏 920，也不能假设所有 x86 支持 AVX-512/AMX。

FP32 128-bit 向量有 4 个元素、256-bit 有 8 个、512-bit 有 16 个；一次 FMA 每元素计 2 FLOPs，因此分别为 8、16、32 FLOPs/指令。这不是每周期实际吞吐，仍须结合发射宽度、频率、访存与指令依赖。

源代码可移植不等于二进制兼容。移植 CPU 算子需关注 ABI、编译目标、库、原子操作与内存序。Arm 的内存序与 x86 TSO 不同；并发队列应使用语言级 atomics 和明确同步。

生产部署可采用 baseline + runtime feature dispatch，避免把本机 -march=native 产物无条件发到其他机器。

~~~bash
uname -m
lscpu
grep -m1 -E 'flags|Features' /proc/cpuinfo
numactl --hardware
~~~

</details>


<span id="kernels"></span>

### CPU 算子优化到底在优化什么？

拿 AXPY（y = a × x + y）举例。每个 FP32 元素只做两次浮点运算，却要读 x、读 y、写 y，粗略是 12 bytes。

假设工作集在 DRAM，算术强度只有 1/6 FLOP/byte；内存带宽为 200 GB/s 时，理论上限约 33.3 GFLOP/s。换更宽 SIMD 能减少指令数，但 DDR 已经吃满时收益就有限。

GEMM 则不同。读取一个矩阵块后可以反复参与 FMA，复用高，就有机会把算力吃满。高性能 BLAS 一般将大矩阵切块，packing 成连续布局，最后交给寄存器 microkernel。

CPU 的 Cache Blocking 与 GPU 的 Tiling 是类似思想，但 CPU Cache 主要由硬件管理，不等同于显式 GPU Shared Memory。

例如计算一个 64×64 的 FP32 矩阵块，每个块约 16 KiB；A、B、C 三个块合计约 48 KiB。这只是工作集的粗略估算，不代表三个块一定驻留 L1——还要考虑其他数据、cache associativity、packing 与具体循环次序。通常多层 blocking 对应不同缓存层，最小的 microkernel 则尽量把 C 的部分累加值留在寄存器中。

这就是 Roofline 的直觉：**先看每搬运一个字节能做多少计算，再看应该优化 FLOPS 还是带宽。** P ≤ min(峰值 FLOP/s, 带宽 × 算术强度)。延迟、同步和非规则访存还可能进一步压低实际性能。
{: .cpu-key }

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">深入：AXPY 的 NEON / AVX 代码、GEMM 分块及多核并行</summary>

**3.1 AXPY：为什么向量更宽不一定更快？**
{: .cpu-fold-label }

AXPY：y = a × x + y。每元素 2 FLOPs，若 FP32 x/y 都从 DRAM 读、y 写回，近似 12 bytes/element，算术强度 I ≈ 1/6 FLOP/byte。实际流量受缓存和写策略影响。

~~~cpp
#include <cstddef>
void axpy(float a, const float* x, float* y, std::size_t n) {
    for (std::size_t i = 0; i < n; ++i) y[i] = a * x[i] + y[i];
}
~~~

编译器可以自动向量化；显式 intrinsics 允许控制向量操作。下面只示意各自的向量循环主体，实际函数需要尾部处理、头文件及 feature dispatch：

~~~cpp
// AArch64 NEON: 4 FP32 elements
float32x4_t vx = vld1q_f32(x + i);
float32x4_t vy = vld1q_f32(y + i);
vst1q_f32(y + i, vfmaq_n_f32(vy, vx, a));

// x86 AVX + FMA: 8 FP32 elements
__m256 vx8 = _mm256_loadu_ps(x + i);
__m256 vy8 = _mm256_loadu_ps(y + i);
_mm256_storeu_ps(y + i, _mm256_fmadd_ps(_mm256_set1_ps(a), vx8, vy8));
~~~

要求无有害的指针重叠，且 FMA 舍入差异符合数值容忍度。NEON 与 AVX 片段应分别在兼容目标编译，不是一个可直接跨平台运行的程序。

Roofline: P ≤ min(P_peak, BW × I)。假设峰值 2 TFLOP/s、DRAM 带宽 200 GB/s，平衡点为 10 FLOP/byte。

该 AXPY 的理论 DRAM 带宽上限仅约 33.3 GFLOP/s；即使扩大 SIMD 宽度，带宽饱和后收益也会缩小。示例不是实测，bytes 与 BW 必须对应同一存储层。

**3.2 GEMM：CPU 的 Tiling 与 GPU 的 Tiling**
{: .cpu-fold-label }

C = A × B + C，M×K 与 K×N 的矩阵乘法约 2MNK FLOPs。高性能 BLAS 将矩阵分块、packing 为连续布局，使用寄存器 microkernel 复用数据。小矩阵的 packing 成本可能超过收益。

| 优化 | CPU GEMM | GPU GEMM |
| --- | --- | --- |
| 外层分块 | L1/L2/LLC blocking | CTA / cluster tiling |
| 内层复用 | Register microkernel | Warp / MMA tile |
| 搬运 | Load/store、prefetch、packing | Shared memory、TMA 等 |
| 并行 | OpenMP/线程池 | Grid / block / warp |
| 库 | BLAS / KML / oneMKL | cuBLAS / CUTLASS |

Cache 通常由硬件管理，GPU shared memory 常由软件显式组织；两者不能逐项等同。CPU 算子同样有融合机会，例如 bias + activation 避免中间数组落内存，但需权衡向量化和代码复杂度。

**3.3 四层并行：ILP、SIMD、多核与 MPI**
{: .cpu-fold-label }

单核 ILP → SIMD 数据并行 → OpenMP/pthread 多线程 → MPI 多进程/多节点。MPI + OpenMP 混合方式可以按 NUMA 域放置 rank，再让线程处理本地数据。

警惕 MPI ranks × OpenMP threads × BLAS threads 的嵌套并行过度订阅。

Amdahl：S(N) = 1 / (f + (1−f)/N)。若串行部分 5%，32 worker 的理想加速也只有约 12.55×；现实还受访存、同步和 IPC 限制。

</details>


## 02 · 数据为什么慢：Cache、DRAM、NUMA 与地址转换
{: #memory-hierarchy .focus-chapter}

如果 CPU 算术单元已经很快，最常见的下一个问题就是数据送不过来。寄存器直接供指令使用，L1/L2/LLC 一般用 SRAM 实现，容量越往下越大、访问成本通常越高。

主存用 DRAM；DDR 与 GPU HBM 都是 DRAM 技术，但接口、带宽及封装不同。SSD 是外部存储，不是一次 CPU Cache miss 自动访问的下一级硬件 Cache。

| 层次 | 主要存放什么 | 为什么做这一层 |
| --- | --- | --- |
| Register | 当前计算的操作数与累加值 | 直接供指令使用 |
| L1 / L2 | 高频访问数据与指令（依架构组织） | 降低核心等待 |
| L3 / LLC | 较大工作集（共享方式依型号） | 减少 DRAM 流量 |
| DDR / DRAM | 进程实际使用的主存 | 提供容量 |
| SSD | 文件、数据集、持久化缓存 | 提供更大容量与持久性 |

CPU 访问内存时通常以 cache line 为单位填充缓存。假设 cache line 为 64 B，顺序读取 FP32 数组的 16 个元素可以复用这一行；如果每次跳过整行，只访问其中一个元素，就可能搬 64 B 而只用 4 B。实际流量还取决于预取和缓存命中。

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-memory-tiers.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-memory-tiers.svg" width="100%" alt="CPU、GPU 和软件 KV 缓存的存储层次" loading="lazy" decoding="async"></a><figcaption>图 2 · CPU L1/L2/L3 与 HiCache L1/L2/L3 名字相似，对象不同 · <a href="/assets/posts/cpu-systems-memory-tiers.svg">查看高清图 ↗</a></figcaption></figure>

### Cache Miss、TLB Miss、Page Fault 有什么不同？

想象线程访问一个数组元素：程序给出虚拟地址，MMU 需要将它翻译到物理地址。TLB 缓存的是这个**翻译关系**，而 L1/L2/LLC 缓存的是**实际数据或指令**。
{: .cpu-key }

TLB miss 可能需要查页表；Cache miss 需要向更远层级取数据；如果映射未建立或权限有问题，才可能触发 Page Fault。

这三个事件可能同时出现，但解决办法不同。连续遍历数组常能充分使用 cache line 和预取，随机索引可能带来高访存延迟。多个核心分别写同一 cache line 中的变量，也可能因 coherence 造成 False Sharing。

### NUMA：内存够大，为什么访问还是慢？

多路或分片服务器上的 CPU 核心与内存控制器有拓扑关系。本地 DRAM 与远端 DRAM 的访问成本可能不同。将一个线程绑定到设备旁的核心，只解决了线程在哪里执行；如果 buffer 的物理页仍在远端，数据依然要跨互连。

Linux 的匿名页通常在首次写入时分配物理内存。因此一个主线程初始化所有数组、再让各 NUMA 域的 worker 并行计算，可能造成不理想的内存布局。

可以尝试并行 first touch、MPI rank 绑定及显式内存策略，再用 numastat 与实际带宽验证。

这里有个容易忽略的区别：**绑核决定线程在哪里跑，绑内存决定物理页从哪里分配。** 一个 CPU-bound 算子可能主要受执行资源影响；一个持续扫描 DRAM 的 HPCG 子任务则更值得先处理 NUMA 局部性。

### 为什么需要大页？它如何影响 FFT？

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-thp-tlb.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-thp-tlb.svg" width="100%" alt="TLB、大页与 THP 整理" loading="lazy" decoding="async"></a><figcaption>图 3 · 地址翻译覆盖与运行时抖动 · <a href="/assets/posts/cpu-systems-thp-tlb.svg">查看高清图 ↗</a></figcaption></figure>

假设基础页 4 KiB、Huge Page 2 MiB，1 GiB 分别需要 262,144 和 512 页。大页可以用较少映射覆盖更大工作集，有机会减少 TLB 压力。实际 Arm64 基础页及大页尺寸依内核配置，不应照抄 x86 数值。

但 THP（透明大页）是**自动**机制，可能在分配或合并时产生额外开销。比如 FFT 的某个 MPI rank 遇到 compaction 或缺页抖动，其他 rank 即使完成也可能在同步点等待。

关闭 THP 可以作为隔离变量；这不意味着大页没用，也不是 FFT 通用规则。具体命令和实验放在 [Linux 调优](#linux-tuning) 中。

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">深入：缓存层次、HiCache 的软件分层与 GPUDirect Storage</summary>

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-memory-tiers.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-memory-tiers.svg" width="100%" alt="CPU 与 GPU 硬件 Cache 和 SGLang HiCache 层级对比" loading="lazy" decoding="async"></a><figcaption>图 · 三套存储层次，不能将 HiCache L1/L2/L3 当作 CPU 片上 Cache · <a href="/assets/posts/cpu-systems-memory-tiers.svg">查看高清 SVG</a></figcaption></figure>

| 层级 | 介质与典型作用 | 管理方式 |
| --- | --- | --- |
| Register | 指令直接访问的操作数 | ISA / 编译器 |
| CPU L1/L2/LLC | 通常为 SRAM；缓存指令与数据 | 硬件 cache line、替换、coherence |
| Host DRAM | DDR/LPDDR 等；程序主存 | Linux 虚拟内存、NUMA、allocator |
| GPU HBM | 高带宽 DRAM；设备内存 | GPU runtime、device allocator |
| SSD / 远端存储 | 大容量、持久化能力依后端 | 文件系统、I/O、应用缓存 |

SRAM 不需要像 DRAM 那样周期刷新，常用于小容量高速缓存；DRAM 密度高，DDR 与 HBM 都属于 DRAM 体系。CPU L3 是否存在、是否共享、Cache 是否 inclusive，以及延迟和容量都依微架构。

CPU 的 Load/Store 通常由硬件缓存供数；NVMe SSD 则不是 CPU Cache miss 自动逐级读取的下一层，涉及 OS/I/O 路径。

GEMM 的 blocking、packing 与寄存器 microkernel 是在已有硬件层次上组织数据，提高复用；FFT 的 stride、transpose 和稀疏 SpMV 的间接访存也会影响 cache line 利用率。典型服务器 cache line 常为 64 B，但以具体平台为准。

[SGLang HiCache 官方设计](https://docs.sglang.io/docs/advanced_features/hicache_design) 将实例内 HBM 作为 L1、主机 DRAM 作为 L2，配置的存储后端作为 L3。

L3 是否跨实例共享由 backend 配置决定，并非必然是本地 SSD。HiRadixTree 管理前缀匹配与数据位置；命中数据需按实际执行路径装载供 GPU 计算。L3 预取、L2 回载与重新 prefill 可在时间和资源上形成权衡。

| 机制 | 对象与管理者 | 是否意味着迁移计算 |
| --- | --- | --- |
| CPU Cache | cache line / 硬件 | 否 |
| Linux Page | 虚拟地址映射 / MMU、内核 | 否 |
| KV Cache Page | token block / 推理 runtime | 否 |
| KV Offload | KV 数据 / runtime | 通常否 |
| Compute Offload | 算子 / 异构执行引擎 | 是 |

读取 KV 的简化成本可写作 T_load = T_lookup + T_queue + bytes / effective_BW + T_sync；与重新 prefill 的增量成本比较，而非只看 SSD 或 PCIe 理论带宽。

预取可能隐藏部分开销，缓存容量收益也可能独立于单次延迟收益。Weight offload 则需区分权重存放位置和实际计算设备。

传统存储读取到 GPU 往往经过 Host staging；兼容平台可用 [GPUDirect Storage](https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html) 减少中间 host buffer 数据复制，但仍可能需要 CPU 发起 I/O、管理元数据或采用 fallback，不能据此假定 SGLang 任意 L3 backend 都会绕过 DRAM。

</details>


## 03 · 鲲鹏 HPC 实践：为什么 FFT 和 HPCG 的调参方式不同？
{: #hpc .focus-chapter}

HPC 是一类高性能科学计算任务，不是某个算子。FFT 是频域转换算法，FFTW 是实现库；HPL 和 HPCG 是衡量不同系统能力的 benchmark。把它们放在一起，最容易看清计算密度和数据流的差异。

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-hpc-workloads.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-hpc-workloads.svg" width="100%" alt="HPL、FFT、HPCG 三种负载" loading="lazy" decoding="async"></a><figcaption>图 4 · 稠密复用、规则变换与稀疏访问 · <a href="/assets/posts/cpu-systems-hpc-workloads.svg">查看高清图 ↗</a></figcaption></figure>

| 工作负载 | 真正做的事情 | 主要关注 |
| --- | --- | --- |
| HPL | 稠密线性方程求解（LU / GEMM） | 算力与块复用 |
| Cholesky | 正定矩阵分解（POTRF、TRSM、SYRK） | 面板依赖、尾部更新、流水 |
| FFTW | FFT butterfly、布局与分解选择 | SIMD、stride、缓存、planning |
| HPCG | 稀疏系统的预条件共轭梯度迭代 | DRAM、NUMA、MPI 与同步 |

### FFTW：为什么同一个 FFT 能跑出不同成绩？

DFT 是将时域或空间域信号变成频域表示的变换；FFT 是更高效地计算 DFT 的算法。直接计算 DFT 要反复做复数乘加，典型复杂度 O(N²)。FFT 利用变换的数学结构，将计算拆成较小的子问题，典型复杂度 O(N log N)。

以 radix-2 蝶形为例，一对复数输入 u、v 经旋转因子 w 处理后得到 u + wv 和 u − wv。不同 radix、分解顺序及 codelet 都可计算同一个变换，却可能带来不同的访存和 SIMD 效率。FFTW 就是在寻找适合当前机器与形状的执行组织。

三维 FFT 常沿各个维度变换，某些方向连续、另一些方向跨 stride；分布式版本还可能涉及转置和通信。

FFTW 的 Planner 会为给定形状与布局挑选执行方案。要理解我当时的 PATIENT 和 Wisdom 调参，需要先分清两段时间：

| 阶段 | 做什么 |
| --- | --- |
| Planning | 在允许的搜索空间内选择 FFT 分解和执行方案 |
| Execution | 反复使用已经生成的 plan 计算 FFT |

ESTIMATE 主要使用估计，MEASURE 通过计时比较候选，PATIENT 进一步搜索；Wisdom 保存可复用的规划信息。详见 [FFTW Planner Flags](https://www.fftw.org/fftw3_doc/Planner-Flags.html) 与 [Wisdom](https://www.fftw.org/fftw3_doc/Words-of-Wisdom_002dSaving-Plans.html)。

假设更好的 plan 多花 10 s 生成，但每次执行少用 30 ms，那么至少需要约 334 次执行才有净收益。这里是理论示例，不是历史压测数据。CUDA Graph 也有准备和重放，但它优化提交路径，不是 FFTW 那样选择数值算法。

个人历史结果：256³，500 次测量，**80.965 → 555.001 GFLOP/s（6.85×）**。下面收起详细阶段记录、参数和项目链接。
{: .cpu-result }

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开 FFTW 项目：历史参数、阶段成绩、PATIENT/Wisdom 与源码</summary>

**历史调优记录：256³ FFTW**
{: .cpu-fold-label }

最终的项目记录是 500 次测量，555.001 GFLOP/s，对应原始基线 80.965 GFLOP/s（约 6.85×）。早期整理笔记还记录了下列阶段值；它们不是当前重新跑出的对照，也缺少完整原始日志，因此不适合将每段增量全部归因于单个开关。

| 阶段（历史笔记标签） | GFLOP/s |
| --- | ---: |
| NEON 基线 | 80.965 |
| SVE 构建/适配记录 | 120.475 |
| UNMASK 记录 | 130.791 |
| OpenMP 绑核 | 216.503 |
| HPCKit/GCC 与编译优化 | 312.498 |
| PATIENT/Wisdom，-r 50 | 445.585 |
| -r 500 | 555.001 |

SVE、UNMASK 是历史标签，不是已验证的硬件指令或 flag；鲲鹏 920 的常见 Armv8.2-A/NEON 平台不能直接推定支持 SVE，应检查 HWCAP、lscpu 和反汇编。

FFT 原始测试节点型号、每一阶段命令、线程数、编译 flags 和完整 500 次日志尚未恢复；因此以下是已恢复参数结合官方工具语义的**复现实验示意**，而非完整原始运行命令。

~~~bash
# 已构建的 FFTW 源码树，检查 --help 与 tests/README
./tests/bench -opatient -s 256x256x256
./tests/bench -opatient -owisdom -r 50 -s 256x256x256
./tests/bench -opatient -owisdom -r 500 -s 256x256x256

# 多线程实验额外设 -onthreads=N；最终 N 尚未核实
# 仅在相应 OpenMP backend 下测试 OMP_PROC_BIND / OMP_PLACES
~~~

-r 是 bench 的测量重复次数参数，不等于给 FFT 算法修改了 500 次迭代；-s 是测速入口，-opatient 扩大 planner 搜索范围，-owisdom 加载/保存 wis.dat。更高重复次数改变统计口径与运行条件，不应说增加 -r 本身加速了内核。Wisdom 要与尺寸、布局、线程与实现兼容；比较时将 planning 与 execution 分开。

**项目链接与源码阅读**
{: .cpu-fold-label }

- [个人 FFTW fork](https://github.com/Phoenix3334/fftw3)；[tests/README](https://github.com/Phoenix3334/fftw3/blob/master/tests/README)、[README 构建说明](https://github.com/Phoenix3334/fftw3/blob/master/README)。当前可见提交主要为 upstream，不能证明竞赛修改均已公开。
- [官方 FFTW](https://github.com/FFTW/fftw3)、[Planner flags](https://www.fftw.org/fftw3_doc/Planner-Flags.html)、[Wisdom](https://www.fftw.org/fftw3_doc/Words-of-Wisdom_002dSaving-Plans.html)。源码仓库的 genfft 生成器需要额外工具链，发布 tarball 则包含生成代码。查看 codelet、SIMD backend、planner，而不是只背编译命令。
- FFT 记忆中曾关闭 THP；原题和具体开关尚未核实，见本篇 [透明大页实验](#thp)。

</details>


### HPCG：为什么不是线程越多越好？

HPCG 从三维网格离散得到稀疏方程组 Ax=b，反复使用稀疏矩阵向量乘 SpMV、向量更新 WAXPBY、内积 DDOT 以及多重网格预条件 MG/SYMGS。

SpMV 经列索引访问向量，复用和访问规律不像 GEMM；DDOT 还会引入跨 rank reduction，邻域需要 halo exchange。因而增加计算单元未必能减少整体等待。

把 HPCG 的一轮迭代拆开理解：

| 操作 | 数学意义 | 系统代价 |
| --- | --- | --- |
| SpMV | y = Ax | 读取稀疏矩阵及向量，间接访存 |
| DDOT | x 与 y 的内积 | 本地归约、跨 rank AllReduce |
| WAXPBY | w = αx + βy | 顺序数组读写，带宽 |
| MG / SYMGS | 用预条件改善求解收敛 | 多层网格、扫描依赖与通信 |

原项目报告中 MG 占约 78.7% 时间，因此仅优化一个占时很低的 WAXPBY，即使它的局部 GFLOP/s 提高很多，也不会等比例提高整个 HPCG 分数。要先看总耗时，再挑核心优化对象。

MPI rank 可以拥有一个子域，OpenMP 线程负责子域内并行。Rank 太少可能让单进程跨 NUMA、线程同步变重；rank 太多会增加边界通信和元数据开销。

局部尺寸太小还可能只测到 Cache。我的历史配置是 32 MPI × 6 OpenMP = 192，local 128³、processor grid 4×4×2，长测 **38.2896 GFLOP/s**。
{: .cpu-result }

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开 HPCG 项目：实际运行参数、模块性能、Intel oneMKL 教程</summary>

**项目记录：鲲鹏 HPCG 3.1**
{: .cpu-fold-label }

| 项目 | 历史参数 |
| --- | --- |
| CPU | 鲲鹏 920；节点记录 192 核 |
| 软件 | Huawei Cloud EulerOS 2.0 aarch64；毕昇 clang/clang++；Hyper MPI |
| 数学库 | KML 25.1.0.SPC001 |
| MPI × OpenMP | 32 × 6 |
| MPI processor grid | 4 × 4 × 2 |
| Local domain | 128 × 128 × 128 / rank |
| Global domain（推导） | 512 × 512 × 256 |
| 运行时长 | 配置 1900 s；报告实际 1864.72 s |
| 总体评分 | 38.2896 GFLOP/s |

原报告中 NUMA 数写法冲突：硬件描述为 4，作业脚本按 8 个域（4 ranks/域 × 8 域）设计。这里保留历史运行参数，实际拓扑须用 lscpu、numactl 和 rank binding report 复核，不能断言固定 8 NUMA。

~~~bash
export OMP_NUM_THREADS=6
export OMP_PROC_BIND=true
export OMP_PLACES=cores
export KML_NUM_THREADS=6
export KML_AFFINITY=compact
export KML_ACCURACY=HIGH

# hpcg.dat 的两行核心数据（前两行标题按 HPCG 格式保留）
# 128 128 128
# 1900

mpirun --map-by ppr:4:numa:PE=6 --bind-to core -np 32 ./xhpcg
~~~

ppr:4:numa:PE=6 表示每个 NUMA 域布置 4 个 rank、每 rank 分配 6 个 processing elements；具体 PE 绑定语义依 MPI/hwloc。

OMP_PROC_BIND 与 OMP_PLACES 决定 rank 内线程亲和性；KML 线程数与 OpenMP 一致也不保证不存在嵌套并行。

| 模块 | 报告 GFLOP/s | 时间占比 |
| --- | ---: | ---: |
| MG | 42.2493 | 78.70% |
| SpMV | 45.2947 | 13.12% |
| DDOT | 10.3616 | 6.33% |
| WAXPBY | 35.7579 | 1.83% |

MG 是主要耗时部分，不能把 MG 的 42.2493 当总体分。321.031 s 短测为 42.1732 GFLOP/s，不能与长测等同。

历史代码修改记录有 WAXPBY 手动循环/OpenMP、KML ddot、SYMGS 前后向扫描修正、MG 补充 SpMV；SYMGS 有数据依赖，若改并行算法须保持正确性或用合法 coloring/level 方法，不能盲目 parallel for。结果是个人报告记录，未在本次重新运行或认证。

**项目及教程**
{: .cpu-fold-label }

- [HPCG 官方源码](https://github.com/hpcg-benchmark/hpcg)、[HPCG 官网](https://www.hpcg-benchmark.org/)；未找到个人修改版公开链接，不虚构。
- [Intel oneMKL：CPU Optimized HPCG 入门](https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2024-2/getting-started-with-intel-cpu-optimized-hpcg.html)、[Intel oneMKL：选择 MPI、线程与问题规模](https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2024-2/choosing-the-best-configuration-and-problem-sizes.html)、[Intel Xeon HPC 集群调优](https://www.intel.com/content/www/us/en/developer/articles/guide/hpc-cluster-tuning-on-3rd-generation-xeon.html)。

Intel 指南的价值不是把 Xeon 推荐配置原样复制到鲲鹏，而是先根据 NUMA/芯片划分决定 rank 布局，再联合扫描每 rank 线程数和 local domain，并确保工作集大到能反映内存层级而非只测 LLC。

</details>


<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">补充：Cholesky 分块、BLAS/LAPACK 与 CPU/NPU 算子关系</summary>

实对称正定矩阵 A = LLᵀ。分块形式：

1. L11 = chol(A11)，POTRF。
2. L21 = A21 × L11⁻ᵀ，TRSM。
3. A22 ← A22 − L21 L21ᵀ，SYRK/GEMM 类更新。
4. 对剩余子矩阵递归。

稠密实数 Cholesky 主运算量约 n³/3 FLOPs。对角块和面板有依赖，尾部更新通常更适合 BLAS-3 并行。Double buffering / lookahead 可以在依赖允许时重叠下一块准备与当前更新，但不能提前覆盖仍在使用的 buffer。

鲲鹏可通过 LAPACK/KML 等实现，GPU 可使用 cuSOLVER/cuBLAS；NPU 可基于支持的矩阵算子组织分块实现，不能假设每个平台都有等价 POTRF 接口。

应同时检查时间、分解残差、精度及非正定输入处理。见 [Netlib DPOTRF](https://www.netlib.org/lapack/explore-html/d2/d09/group__potrf_ga84e90859b02139934b166e579dd211d4.html)。

</details>


## 04 · Linux 系统调优：不是调了一堆开关，而是减少等待
{: #linux-tuning .focus-chapter}

到这里，CPU 计算路径和访存路径已经分清。Linux 还决定了线程在哪个核心执行、内存页放在哪里、什么时候被抢占，以及设备 I/O 的供给。

推荐对照阅读 [AI Systems Performance Engineering 第三章](https://se7en.mintlify.app/books/ai-systems-performance-engineering/chapters/ch03) 的 §1.1–1.8；本文按瓶颈重新组织，而不是照搬章节目录。

<span id="thp"></span>

### 大页和 THP：先测，再决定开关

| 机制 | 解决什么 | 可能的代价 |
| --- | --- | --- |
| 普通页 | 通用虚拟内存映射 | 大工作集的 TLB 压力 |
| THP | 自动/按建议使用大页 | 分配、合并、整理造成抖动 |
| HugeTLB | 显式大页池 | 容量预留、应用配合 |
| Pinned Memory | 稳定的 Host DMA buffer | 注册成本、不可轻易回收 |

关闭 THP 只是减少自动大页行为，不等于禁止所有显式大页。FFTW 对照应固定 plan、线程、NUMA 和输入尺寸，将 first touch、planning、稳态 execution 分开计时。
{: .cpu-key }

用实际页映射、TLB miss、page fault、compaction 和最慢 rank 验证，而不是看到某次吞吐提高就下结论。

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开 THP：Linux 查询、禁用对照命令、FFT 实验设计</summary>

FFT 的 butterfly 与多维转置存在跨 stride 访问，大数组可能从更高 TLB reach 中受益；但自动大页策略可能改变首次访问成本，内存紧张或碎片化时也可能产生整理、后台合并和清零等开销。多个 MPI rank 在同步点等待较慢的 rank，使偶发抖动放大。

关闭 THP 因而是合理的**对照实验**，不是 FFT 算法的硬性要求。过去竞赛题中可能要求关闭 THP，但没有核实具体 FFT 原题；不能将推测写成通用结论。对于长时间稳定复用的大数组，预先初始化并合理使用大页也可能获得收益。

先记录原配置，只读检查：

~~~bash
getconf PAGE_SIZE
cat /sys/kernel/mm/transparent_hugepage/enabled
cat /sys/kernel/mm/transparent_hugepage/defrag
cat /sys/kernel/mm/transparent_hugepage/hpage_pmd_size
grep -i huge /proc/meminfo
grep -E 'thp_|compact_' /proc/vmstat
grep -E 'AnonHugePages|KernelPageSize|MMUPageSize' /proc/PID/smaps
~~~

在独占、授权测试节点上，传统的 THP 禁用对照命令如下（需要管理员权限，影响系统其他任务；记录原值，实验后恢复）：

~~~bash
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/defrag
~~~

现代 Linux 还可能支持 per-size THP controls 与 mTHP；顶层 never 不一定覆盖单独启用的所有尺寸或显式 MADV_COLLAPSE，已有映射也不必立刻消失。

应核查当前内核、启动新进程并检查实际映射。always、madvise、never 是策略；defrag 是另一个控制维度。详见 [Linux Transparent Hugepage Support](https://docs.kernel.org/admin-guide/mm/transhuge.html) 与 [HugeTLB Pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)。

推荐 FFT A/B：固定矩阵大小、FFT plan/wisdom、MPI/线程布局、NUMA、库版本；独立记录初始化/first touch、planning、稳态执行。

比较 THP 策略与显式大页（应用支持时），同时记录实际大页使用量、page fault、TLB 事件、compaction 增量、p50/p95 和最慢 rank；验证结果误差。没有实测前不承诺某种策略更快。

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-thp-tlb.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-thp-tlb.svg" width="100%" alt="TLB 地址转换、普通页与大页，以及 THP 的内存整理开销" loading="lazy" decoding="async"></a><figcaption>图 · 大页扩大地址翻译覆盖范围，但自动分配可能引入抖动 · <a href="/assets/posts/cpu-systems-thp-tlb.svg">查看高清 SVG</a></figcaption></figure>

CPU 使用虚拟地址，MMU 负责地址转换，TLB 缓存页表映射。TLB miss 可能触发硬件页表遍历；若映射不存在或权限不匹配，才可能发生 page fault。TLB miss、cache miss 与 page fault 是不同事件。

例如 1 GiB 数据使用 4 KiB 页，需要 262,144 页；若以 2 MiB 页映射，需要 512 页。覆盖相同容量的页数减少 512 倍，但 TLB 的大页和小页项数量可能不同，不能推断 miss 率同比减少。

Arm64 Linux 基础页可依内核配置为 4/16/64 KiB 等，实际大页粒度也随平台变化，鲲鹏上先查系统而不是照搬 x86 数值。

| 机制 | 作用 | 注意点 |
| --- | --- | --- |
| 普通页 | 常规虚拟内存映射 | 大工作集可能增加 TLB 压力 |
| THP | 自动或按建议使用大页 | 分配、合并、整理可能影响延迟 |
| HugeTLB | 显式大页池及映射 | 容量需规划，使用方式不同于 THP |
| Pinned Memory | 锁页或注册主机 buffer 供设备 DMA | 不等于大页；过多会挤压可回收内存 |

</details>


### 为什么有时候 CPU 很空闲，GPU 还是在等？

线程可能在等待 I/O、被 cgroup quota 节流、被中断或被其他进程抢占，而不是持续计算。CPU Affinity 是可运行的位置，CPU Quota 是可用时间预算，CPU Weight 是争用时的相对份额。

假如容器能看到 128 个核心却只有很少的 CPU 时间预算，增加 worker 未必有效。

例如 cgroup v2 的 `cpu.max = 400000 100000` 表示每 100 ms 周期的 CPU 时间配额约 400 ms，即平均相当于 4 个核心的执行时间；它不表示只允许使用固定 4 个核。多个线程可以在周期内快速耗尽配额，随后被节流。对照 `cpu.stat` 中的 throttling 增量才能进一步确认。

CPU governor 影响活动时的频率策略，C-state 影响空闲态与唤醒成本；不能为了降低延迟就不加判断地关闭所有省电功能。IRQ 与 GPU/NIC 设备拓扑、通信线程、Tokenizer 线程的布局也应该联合看。

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开 Linux 调度、CPU 频率、IRQ、NUMA 与系统观测命令</summary>

NUMA first-touch：很多匿名内存页在首次写入时才分配物理内存，通常倾向执行该访问的 NUMA 节点（实际受内存策略、迁移及可用容量影响）。

主线程串行初始化全量数组，可能破坏后续并行线程的局部性；可测试并行初始化和 rank/thread/memory affinity。

Pinned host buffer 常用于异步 H2D/D2H，减少 pageable buffer staging 的需要；锁页与大页是不同机制。不要无上限地 pin DRAM，注册、释放与 NUMA 放置都可能成为成本。

Swap 是 OS 内存回收路径，不等于应用主动 KV Offload。File Page Cache 用 DRAM 缓存文件内容；冷读和热读的 benchmark 应分别报告，不能把热文件缓存当 SSD 吞吐。

不要在共享节点随意关闭 swap 或 drop_caches：这会影响其他进程且可能造成内存压力、OOM 或 I/O 抖动。透明大页、文件缓存、GPU allocator 碎片与 KV block 碎片也应分别诊断。

| 优化项 | 可能瓶颈 | 如何验证 |
| --- | --- | --- |
| CPU frequency governor / P-state | 频率波动、持续负载功耗限制 | 检查实际频率、温度、功耗；对照运行时间 |
| C-states | 空闲态退出延迟 | 对照 p99、功耗，不默认禁用所有状态 |
| CPU/IRQ affinity | GPU/NIC 中断或通信线程干扰关键任务 | 检查 /proc/interrupts、CPU 拓扑与线程调度 |
| CPU Isolation / cpuset | 抢占、线程迁移、容器 CPU quota | 观察 context switches、migration、throttling |
| malloc / allocator | 锁争用、arena、碎片、RSS 增长 | 火焰图、分配统计、生命周期 A/B |
| I/O / Page Cache | 输入等待、冷热读差异 | iostat、major fault、实际读写带宽 |

~~~bash
# 只读观察；具体文件取决于驱动与硬件
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /proc/interrupts
vmstat 1
pidstat -r -w -t 1
iostat -xz 1
perf list | grep -i tlb
~~~

性能 governor、IRQ 布置、C-state 限制和 allocator 替换都依工作负载与部署环境。CPU/GPU/NIC 的局部性、线程可用核心、延迟和整机功耗应综合评估。

HPC 关注最慢 rank 与通信同步；Serving 则还需看 TTFT/TPOT、队列与端到端 Goodput。

</details>


### 主机内存不只是 DRAM 容量

GPU 拷贝通常希望使用 Pinned Memory，避免 pageable buffer 额外 staging。PyTorch 的 pin_memory=True 是准备锁页 buffer，non_blocking=True 是减少 Host 等待；真正与计算 overlap 还依赖独立 stream、事件及生命周期。

主机内存还有文件 Page Cache、匿名页、Swap 和 allocator 保留的空间。Checkpoint 写入的脏页、数据集的冷/热缓存以及短生命周期对象分配都可能带来抖动。

高 RSS 不一定是泄漏，替换 malloc 也不一定会变快。ptmalloc、jemalloc、TCMalloc 分别通过不同的 arena、本地缓存和尺寸分类缓解分配竞争，应测吞吐、尾延迟和 RSS 的取舍。

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开第三章逐节笔记与实操：Pinned H2D、DataLoader、cgroup、allocator</summary>

参考：[AI Infra 学习社区 · AI Systems Performance Engineering 第三章](https://se7en.mintlify.app/books/ai-systems-performance-engineering/chapters/ch03)。

下表为阅读索引，后续实验与诊断是本文针对 HPC/Serving 的延伸设计，不是社区原文的实测数据。

| 原文小节 | 本文对应及扩展 |
| --- | --- |
| §1.1 NUMA 感知与 CPU 绑定 | §8.2、§8A.3；设备拓扑、first touch、DataLoader 绑定 |
| §1.2 页锁定内存 | §8A.3、下文 H2D 实验 |
| §1.3 透明大页 | §8A.1–2；额外讨论 FFT 与 MPI rank 抖动 |
| §1.4 调度器与中断亲和性 | §8A.4、下文线程和 cgroup 诊断 |
| §1.5 虚拟内存与 Swap | §8A.3；区分匿名页回收与 KV Offload |
| §1.6 文件系统缓存 | §8A.3、下文 checkpoint 与 writeback |
| §1.7 CPU 频率与 C-states | §8A.4；功耗与延迟对照 |
| §1.8 Host 内存分配器 | 下文 malloc 路径与 RSS 分析 |
| §5.4–5.5 QoS 与拓扑感知调度 | 下文容器 CPU 资源边界 |

**NUMA 与 DataLoader。** 参考原文 §1.1：先查 GPU/NIC 的 PCIe 邻近 CPU，再放置数据准备线程及内存。原文展示的单 socket EPYC 案例中，local 与 remote H2D 结果接近，说明 NUMA 收益不能脱离实际拓扑。本文建议将 CPU affinity 和 memory policy 独立成两个变量：CPU local / memory local、CPU local / memory remote、CPU remote / memory local、CPU remote / memory remote。在 PyTorch 多进程 DataLoader 中，worker_init_fn 可设置每个 worker 的 CPU affinity，内存放置则需要另外设置策略或通过初始化路径保证局部性；DDP rank 和 GPU 对应关系应使用 local rank 与实际可见设备映射，不能假定 PCIe 编号等于进程内 CUDA ordinal。NVML、sysfs 与 nvidia-smi topo 的拓扑信息可交叉验证；无法识别设备 NUMA 时不要把进程 preferred node 当作设备物理位置的证明。

~~~bash
# 先观察，不改变节点配置
numactl -H
nvidia-smi topo -m
numactl --show
grep -E 'Cpus_allowed_list|Mems_allowed_list' /proc/self/status
numastat -p PID
~~~

**Pinned Memory 与异步传输。** 参考原文 §1.2 和 [PyTorch 官方 pin_memory/non_blocking 教程](https://docs.pytorch.org/tutorials/intermediate/pinmem_nonblock.html)。DataLoader 的 pin_memory=True 与 Tensor.to(non_blocking=True) 是两个不同环节；前者准备适于 DMA 的 host buffer，后者尝试减少 host 等待。真正与独立 GPU 计算重叠还需要适当的 stream、硬件能力、事件依赖和 buffer 生命周期。手动在关键线程逐 batch pin 可能反而增加延迟。

下面是本文设计的 H2D 微基准，分开比较 pageable/pinned 和 blocking/non_blocking；它只测预分配后的拷贝，不包含 pinning 成本或 GPU compute overlap。运行时按机器条件设置 NUMA，不能将示例视作实际测量值。

~~~python
import time
import torch

n = 16 * 1024 * 1024
reps = 100
dst = torch.empty(n, device="cuda", dtype=torch.float32)
for pinned in (False, True):
    src = torch.empty(n, dtype=torch.float32, pin_memory=pinned)
    src.fill_(1)
    for non_blocking in (False, True):
        for _ in range(5):
            dst.copy_(src, non_blocking=non_blocking)
        torch.cuda.synchronize()
        start = time.perf_counter()
        for _ in range(reps):
            dst.copy_(src, non_blocking=non_blocking)
        torch.cuda.synchronize()
        elapsed = time.perf_counter() - start
        assert dst[0].item() == 1
        gbps = src.numel() * src.element_size() * reps / elapsed / 1e9
        print(pinned, non_blocking, gbps)
~~~

如果要研究真实重叠，增加独立 copy stream 与 compute stream，用 CUDA Event 建立生产者/消费者依赖；在 DMA 完成之前不得修改或复用对应 host buffer。

参见 [PyTorch CUDA semantics](https://docs.pytorch.org/docs/stable/notes/cuda)。

**线程、IRQ 与容器资源。** 原文 §1.4 关注调度抖动。普通公平调度与实时 FIFO/RR 属于不同策略；Linux 6.6 起公平调度逐步转向 EEVDF，不能将历史 CFS 的红黑树选择规则直接当成所有新内核的实现。实时优先级可能饿死系统线程，不能在共享服务器随意设置。参见 [Linux EEVDF](https://docs.kernel.org/scheduler/sched-eevdf.html)。区分 affinity（在哪里运行）、quota（一定周期内可运行多久）、weight（竞争时相对份额）：

~~~bash
ps -L -p PID -o pid,tid,psr,policy,rtprio,ni,comm
grep -Ei 'nvidia|mlx|eth|nvme' /proc/interrupts
cat /proc/self/cgroup
# cgroup v2：在目标进程对应的 cgroup 目录内观察
cat cpu.max cpu.stat cpuset.cpus.effective cpuset.mems.effective
~~~

对 SGLang 来说，即使宿主机有 128 核，容器可运行的 CPU 集合及时间预算也可能远小于该值；nr_throttled 和 throttled_usec 的变化有助于发现 quota 抖动。

IRQ、通信辅助线程与 tokenizer/scheduler 应根据设备局部性和实测热点分配，而非统一绑到同一组核。参见 [Linux cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)。

Kubernetes 层进一步涉及 Guaranteed QoS、CPU Manager static 策略（符合条件的整数 CPU 请求）和 Topology Manager 的 NUMA 对齐；资源配额、绑核与拓扑约束不是同一个功能。

参见 [Kubernetes CPU Manager](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/) 与 [Topology Manager](https://kubernetes.io/docs/tasks/administer-cluster/topology-manager/)。

**Swap、文件缓存与 checkpoint。** 区分匿名内存压力、文件读取缓存和脏页写回。训练 checkpoint 的后台 staging 可能增加 Host DRAM 需求；异步保存并不消除数据复制、写入或一致性成本，需限制同时进行的 checkpoint。对于分布式 ETL，可把读取、解码、写入分别测量，避免把 page cache 命中的结果作为磁盘带宽。诊断时关注 vmstat 的 si/so、/proc/meminfo 的 Dirty/Writeback、iostat 的延迟及内存压力；系统级 dirty 阈值必须在授权环境内单独测试。参考原文 §1.5–1.6。

**CPU 频率与 C-states。** P-state 主要涉及活动时的性能/频率，C-state 是空闲状态；performance governor 不等于锁死最高频率，实际还受功耗、温度和驱动控制。使用 cpupower frequency-info / idle-info 检查平台能力，联合 p99 与功耗做 A/B。对 ARM 鲲鹏不要照搬 Intel 专属的 idle driver 参数。参考原文 §1.7。

**Host allocator。** 参考原文 §1.8，结合实现文档补充版本边界：

| allocator | 主要结构 | 诊断重点 |
| --- | --- | --- |
| glibc ptmalloc | arena、bins、线程 tcache | 跨线程分配释放、锁、RSS |
| jemalloc | size class、tcache、arena、slab/extent | 分配热点、碎片、retained memory |
| TCMalloc | 本地缓存、共享缓存、页级后端 | 现代版本可用 per-CPU cache；勿与 gperftools 旧实现混同 |

jemalloc 和 TCMalloc 不保证更快；arena、缓存和回收策略存在吞吐与常驻内存的取舍。RSS 高不必然是泄漏，也可能是 allocator 保留、文件映射或 pinned pool。

对短生命周期的 tokenizer buffer、JSON 对象、ETL batch，先采样分配频次和生命周期，再比较默认 allocator、替代 allocator、对象复用三个实验。

LD_PRELOAD 仅影响可被动态替换的相关分配路径，不代表替换 GPU allocator 或所有 Python 对象分配。参考 [jemalloc 手册](https://jemalloc.net/jemalloc.3.html) 与 [TCMalloc 设计](https://google.github.io/tcmalloc/design.html)。

上述代码和实验方案是学习用途，尚未在鲲鹏或 GPU 实机运行；本文没有把来源中的平台结果或经验参数当成自己的实测。

</details>


## 05 · LLM 推理里的 CPU：计算后端、Host 和 Offload
{: #host .focus-chapter}

传统 CPU 算子与现在的 SGLang 并不是两套不相关的知识。如果 CPU 自己跑模型，就需要 SIMD GEMM/GEMV、量化解码和 DDR 带宽；如果 GPU 跑模型，CPU 则负责请求、Tokenization、调度、驱动提交与输出。GPU 计算越快，Host 开销越可能暴露在关键路径中。

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-host-offload.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-host-offload.svg" width="100%" alt="在线推理 Host 与离线异构 ETL" loading="lazy" decoding="async"></a><figcaption>图 5 · 不同任务，同一个 CPU 供给与设备执行问题 · <a href="/assets/posts/cpu-systems-host-offload.svg">查看高清图 ↗</a></figcaption></figure>

<span id="inference"></span>

### CPU 直接推理：为什么 Decode 经常碰到 DDR 带宽？

假设一个 7B 模型的裸权重为 INT4，约 3.5 GB。在 batch=1、每轮基本重读权重的简化条件下，如果有效内存带宽 100 GB/s，单次权重读取就约 35 ms，对应乐观上限约 28.6 token/s。

不含 KV、量化元数据、解量化计算、缓存和调度；实际不同 batch 或 MoE 不能直接套用。CPU 推理优化首先要判断是数据搬不动，还是 SIMD/量化 kernel 不够高效。

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开 CPU 推理算子、llama.cpp 与 Weight Offload</summary>

LLM 可完全运行于 CPU，也可将部分权重/算子放到 CPU、其余放到 GPU。常见 CPU 推理栈包括 llama.cpp/ggml、ONNX Runtime、oneDNN 等；支持范围需核对实际版本。

| 算子 | CPU 主要优化点 |
| --- | --- |
| Linear / GEMM / GEMV | BLAS、SIMD、INT8/INT4 解量化融合、packing |
| Attention | 分块、向量化、KV cache 局部性 |
| RMSNorm / RoPE / activation | SIMD、融合、减少中间内存流量 |
| MoE | expert 调度、稀疏访问、权重驻留、NUMA |
| Sampling | top-k/top-p、归约与随机数、避免不必要同步 |

低 batch 的 Decode 常需反复读取权重。粗略假设 7B 参数、4 bit 权重、每轮生成 1 token，裸权重约 3.5 GB；若有效内存带宽 100 GB/s，仅权重读取的理想时间约 35 ms，对应约 28.6 token/s 的乐观带宽上限。

未计入量化元数据、KV、计算、缓存、运行时和其他开销；也不能直接套到高 batch 或 MoE。量化减少权重 bytes，但解量化、精度与 kernel 支持同样重要。

CPU offload 可增加容量，也可能受 DDR、PCIe 和同步约束。必须区分 CPU **执行**专家/层与 CPU DRAM **保存**权重、KV；后者可能仍由 GPU 计算。

</details>


### SGLang：GPU 没吃满，先查哪一段？

一次请求先经过客户端发送、HTTP/JSON、Tokenizer，再进入 Scheduler 组成 Batch。CPU 提交 GPU kernel/graph，GPU 完成 Forward 后，输出还需 Detokenization 和流式发送。因此要区分：

| 位置 | 常见问题 | 先做的对照 |
| --- | --- | --- |
| Client | Python event loop 或 HTTP 解析 | Python / Rust client、发送率 |
| Tokenizer | 长文本、worker/线程池 | worker 扫描、预编码 token IDs |
| Scheduler | 排队、IPC、batch 元数据 | CPU 热点和 queue 时间 |
| Host dispatch | launch、同步与空泡 | CUDA Graph、Overlap |
| Output | SSE、网络、反分词 | 输出队列及 client 读取速率 |

以前压测关注过 tokenizer worker 设为 32；它增加服务端 CPU 并行度，不是 GPU 并行参数，历史实际启动脚本仍待核对。

**先区分两种 CPU 瓶颈：请求供给跟不上，以及每一步 GPU 执行提交跟不上。**

第一种发生在模型运行之前。BPE Tokenization 包含文本切分、词表查询、合并及变长输出。在 60K 输入的情况下，假设到达率为 10 requests/s，Tokenizer 每秒就需要处理约 60 万 input tokens；这个需求与输出 token/s 不同。32 个 worker 只是扩大服务端并行度，是否有效还取决于核心预算、内部线程池、IPC 和实际文本分布。

Rust Benchmark Client 与 Rust Server 是两处优化。前者改变请求发送及流式响应解析，后者改变服务端控制路径；Python 调用的 Fast Tokenizer 自身也可能由 Rust 实现。换 Rust 不等于自动将所有 CPU 瓶颈消除。

第二种发生在模型执行过程中。CUDA Graph 降低重复 Host launch 开销；Overlap Scheduler 在依赖允许时把下一步 CPU 准备工作与 GPU Forward 重叠。前端吞吐提高不代表 scheduler 一定更快，Graph 加速也不代表 Tokenizer 更快。

例如 CPU 2 ms、GPU 5 ms，理想稳态步长由 7 ms 接近 5 ms，但 GPU 继续优化后 CPU 可能成为新瓶颈。

如果单步 GPU 已缩短到 1 ms，CPU 调度仍需 2 ms，那么即使继续优化 GPU kernel，理想稳态也难突破 2 ms。这个例子只描述可重叠的稳定流水线，真实 Decode 还存在 token 依赖、同步与动态 batch。

**对我之前的 PD 分离压测而言**，Prefill 的 60K 长输入同时考验 Tokenizer 供给、GPU 计算和 KV 传输；Decode 则不断执行调度、采样、输出，可能更敏感于 Host dispatch，但大 batch、长历史 KV 和专家通信仍可能占主导。不能只凭 P/D 名字判断瓶颈。

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开 SGLang Host：长上下文 Tokenizer、Rust、CUDA Graph 与 Overlap 的细节</summary>

| 路径 | CPU 工作 | 可能的瓶颈 |
| --- | --- | --- |
| Benchmark Client | 请求生成、HTTP 连接、流式解析 | 单 event loop、序列化、socket |
| Tokenizer | chat template、文本切分、BPE/词表 | 字符串、变长数据、线程池 |
| Scheduler | admission、batch、Radix/请求及 KV 元数据 | Python 对象、队列、IPC、锁 |
| Host Runtime | launch、graph replay、事件与同步 | dispatch gap、同步阻塞 |
| Memory / I/O | pinned RAM、KV offload、NIC/PCIe | NUMA、DDR、传输 |
| Detokenizer | token ID 转文本、SSE | CPU 解析、输出队列、网络 |

GPU 上主要执行模型 forward、KV 读写及部分 sampling；具体边界因实现而异。CPU 的 Prefix Cache 元数据管理与 GPU 的实际 KV 数据并不是同一个对象。

BPE 需要处理 pre-tokenization、词表查询、依赖顺序的 merge 及变长输出。批量、多 worker 可提高 CPU 供给，但并非每个输入都适合单请求内部并行。

以 SGLang 为例，曾关注 `--tokenizer-worker-num 32` 这样的配置：这里 32 是待核对实际启动脚本的候选值，不是实测最优。

应先检查 `python -m sglang.launch_server --help` 或对应 commit 的参数。单独扫描 1/8/16/32 worker，核对内层 tokenizer 线程池、CPU affinity、IPC 和内存占用；多进程与内部线程同时扩张可能反而降低吞吐。

Rust Benchmark Client 改变的是**压测端**请求发送、连接及 SSE 解析路径；Rust Server 改变的是**服务端** frontend/runtime；Hugging Face Fast Tokenizer 本身通常已有 Rust 实现，即使 Python 调用它，也不等于所有编码都由 Python 解释器执行。不能把 Python GIL 概括为所有热点的唯一根因。

60K prompt 的 32 个请求对应约 192 万输入 token 的规模（假定均为 60K token）。在长上下文前端，按 requests/s、input tokens/s、文本 bytes/s、p95 encode 时间分别观察；不能只用 GPU output tokens/s 判断 tokenizer 性能。

预编码 token IDs 可以隔离部分前端成本，但可能绕过 chat template 或其他路径，需保证同一实际输入。

Eager 模式下 CPU 逐算子提交 kernel；GPU kernel 很短时，Host dispatch 延迟可能在关键路径上。

CUDA Graph 捕获可重放任务，降低重复 launch 管理开销，而不是提高硬件峰值 FLOPS。动态 shape、内存地址、batch bucket、显存额外占用都影响适用性。

Overlap Scheduler 试图让 CPU 调度与 GPU forward 重叠。在理想稳态且依赖允许时，step time 从 T_cpu + T_gpu 接近 max(T_cpu, T_gpu)。

示例 CPU 2 ms、GPU 5 ms：7→5 ms，理论 1.4×；若 GPU 优化为 1 ms，CPU 2 ms 成为瓶颈。真实结果还受事件、依赖和排队影响。

Prefill 大计算往往更易摊销 launch 开销，Decode 高频短 step 更可能受 Host 开销，但高并发或长上下文 Decode 也可能 GPU/通信 bound。

PD 分离需要分别评估两侧 frontend、scheduler、KV transfer 与 NIC，而不是只比较 GPU 算力。

</details>


<span id="offload"></span>

### Offloading 到底卸载什么？

CPU 作为存储层与 CPU 作为计算设备是两回事。HiCache L1 是 GPU HBM、L2 是 Host DRAM、L3 是配置的存储后端；它不是 CPU 片上 L1/L2/L3。

KV Offload 通常只搬数据，模型 Forward 仍在 GPU。GPU Compute Offload 则把原本 CPU 执行的任务移到 GPU，例如批量过滤、hash 或部分 tokenization。Embedding 本身可能就是 GPU 神经网络推理。

比较卸载成本时不能只比较单个 kernel。若 H2D、D2H、布局转换、同步与排队的总成本超过 CPU 原路径的节省，就可能负收益。
{: .cpu-key }

若数据在设备上长期驻留、批量大、流水能重叠，结果可能完全不同。

例如 CPU 原来处理一个 batch 要 10 ms，GPU kernel 只用 1 ms，但 H2D/D2H 与转换一共需要 11 ms，则串行路径约 12 ms，反而慢。若下游算子直接消费设备数据，省去 8 ms 回传及转换，路径才可能降到约 4 ms。数字为示意，实际要测端到端而非假设 PCIe 满带宽。

这也是数据引擎想做 GPU 化时，不能只移植单个 filter 或 tokenizer kernel 的原因：需要看整个算子链是否能保持设备驻留、批量化和流水线，CPU 保留适合的控制逻辑。详见 [异构计算全景](/blog/2026/12/06/heterogeneous-inference-efficiency/) 与 [HiCache 官方设计](https://docs.sglang.io/docs/advanced_features/hicache_design)。

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开离线 ETL：计算卸载、显存容量、Spilling 与分布式数据引擎</summary>

这里将 Serving 的 CPU 瓶颈延伸到数据生产侧：CPU 原先承担清洗、字符串处理、hash、filter、tokenization 等任务；GPU 擅长高并行度的批量运算，但不是所有算子都适合迁移。

Embedding 模型本身通常可用 GPU forward，不能把所有向量化都称为 CPU 任务。

串行近似：T_gpu_path = T_H2D + T_kernel + T_D2H + T_conversion + T_sync。只有低于 T_cpu_path 才有端到端收益；pipeline 重叠后，应分析关键路径与稳态吞吐。

| 工作负载 | 主要约束 | 优化思路 |
| --- | --- | --- |
| 字符串/BPE | 变长布局、顺序依赖、分支 | 批量、offsets、并行 merge、CPU fallback |
| Hash/Filter/Sort | 内存、hash 冲突、数据倾斜 | columnar layout、分块、GPU 算子 |
| Embedding | GEMM、batch 与显存 | 模型并行、批推理、驻留 |
| PB 级数据 | HBM 容量、I/O、Shuffle | streaming、spilling、backpressure、容错 |

RAPIDS libcudf、Spark RAPIDS Accelerator 和 Ray Data 是可研究的公开参考实现，不代表任何公司的内部架构。

ETL 更关心 GB/s、samples/s、成本/TB、数据一致性及任务重试；Serving 更关注 TTFT、TPOT、SLO Goodput。

共同点是资源调度和数据供给不能阻塞计算。更深入的 H2D、TMA、MTE 和异构流水线见本文开头两篇关联文章。

</details>


## 06 · 实际碰到 CPU 瓶颈，怎么从现象走到证据？
{: #profiling .focus-chapter}

不要直接把 CPU 使用率高当成性能问题，也不要因为 GPU 有空泡就直接认定是 CPU。先明确 workload 与目标指标，然后看关键路径到底是算、存、等，还是数据供给。每次只改一个可控变量，先验证正确性，再看真实端到端收益。
{: .cpu-key }

| 看到的现象 | 应该先查 | 可能的工具 |
| --- | --- | --- |
| 单核满载，其他核空闲 | 串行热点、event loop、锁 | pidstat -t、perf record |
| 多核越开越慢 | DDR 饱和、NUMA、嵌套线程 | STREAM、numastat、绑定报告 |
| IPC 低或长时间等待 | 分支、依赖、Cache/TLB | perf stat / PMU |
| GPU Kernel 之间有 gap | launch、同步、队列、H2D | nsys |
| p99 延迟突然升高 | 抢占、IRQ、THP、quota | vmstat、cgroup、线程统计 |

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开 CPU Profiling 命令、NUMA 实验与指标解释</summary>

| 现象 | 先验证什么 | 优化后如何证明 |
| --- | --- | --- |
| 一个核 100%，整机利用率低 | 单线程热点、event loop、锁 | 同 workload 的 worker/client A/B |
| 核心数增加，HPC 吞吐不增长 | DDR 带宽、NUMA、线程过度订阅 | STREAM 或平台带宽计数器、线程扫描 |
| IPC 低 | cache miss、依赖、frontend stalls | PMU 事件与热点函数 |
| CPU 利用率高但 GPU timeline 有 gap | Host dispatch、调度、同步、数据供给 | nsys 时间线、graph/overlap A/B |
| GPU 很忙但 Goodput 低 | 排队、通信、低效 kernel、输出瓶颈 | SLO、端到端 trace |
| p99 延迟升高 | NUMA、page fault、抢占、网络、队列 | p50/p95/p99 与受控实验 |

**8.1 工具和常用命令**
{: .cpu-fold-label }

~~~bash
lscpu
numactl -H
pidstat -t -u 1
mpstat -P ALL 1
numastat -p PID
perf stat -p PID -e cycles,instructions,cache-misses,context-switches,cpu-migrations -- sleep 10
perf record -g -p PID -- sleep 10
perf report
nvidia-smi topo -m
~~~

perf 需要相应权限，PMU 事件因 CPU、内核和虚拟化而变化，cache-misses 不直接等于 DRAM bytes。对 scheduler worker 可用线程级统计；用 nsys 对齐 Host API、GPU kernel、memcpy 和同步时间线。

昇腾可结合 msprof。容器中还要确认 cgroup CPU quota/cpuset，避免误把宿主机总核数当作进程可用核数。

**8.2 NUMA 调优不是只运行一条绑核命令**
{: .cpu-fold-label }

先查 CPU、内存、GPU/NIC 拓扑；再比较本地与远端分配，检查线程迁移和页分布。对于纯 CPU HPC，可比较不同 rank/thread 布置；对于异构推理，可比较设备邻近 CPU + 本地 pinned memory 的组合。以下只是示意，node 编号须按机器拓扑修改：

~~~bash
numactl --cpunodebind=0 --membind=0 ./benchmark
~~~

绑核会减少调度灵活性，严格 membind 可能导致本地内存不足；用结果决定是否采用，而不是默认所有进程绑在同一个 NUMA node。

</details>


### 一个实用的 SGLang 排查顺序

假设吞吐达到平台期，但 GPU Timeline 还存在空隙。先不要一次把 worker、CUDA Graph 和 max-running-requests 都改掉，否则最终不知道哪一个生效。

| 对照 | 固定什么、看什么 | 能支持的判断 |
| --- | --- | --- |
| Python / Rust client | 同输入、输出、到达率；核对实际发送速率与服务端收包 | 压测端是否限制供给 |
| 文本 / 预编码 Token IDs | 相同模型输入 token；记录排队与编码时间 | Tokenization 及相关前处理成本 |
| Worker 1 / 8 / 16 / 32 | 同 client、相同 CPU 配额；观察每核和队列 | 服务端并行度是否有效 |
| CUDA Graph 开 / 关 | 固定 batch、精度、模型后端；观察 launch gap | Host dispatch 是否在关键路径 |
| Overlap 开 / 关 | 固定其他配置；对齐 CPU/GPU 时间线 | 可隐藏的 CPU 调度开销 |

这些实验是诊断方案，不是我当时已经跑过的完整对照。Tokenizer batch encode、dynamic batching 等参数应以所用 SGLang commit 的 server arguments 和 `--help` 为准，不能假定不同版本的默认行为一致。可查阅 [SGLang TokenizerManager 源码](https://github.com/sgl-project/sglang/blob/main/python/sglang/srt/managers/tokenizer_manager.py)。

CPU 侧先用 pidstat 找热线程，再用 perf 看 cycles、instructions、branch/cache/TLB 事件，必要时记录调用栈；GPU 侧用 nsys 看 launch、memcpy、同步和 kernel 时间线。PMU 支持的事件依平台而变，具体见 [perf stat 手册](https://man7.org/linux/man-pages/man1/perf-stat.1.html)。

<span id="practice"></span>

<details class="hybrid-question" markdown="1" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:16px 0">
<summary style="cursor:pointer;font-weight:650">展开可复现实验清单：AXPY / GEMM / FFTW / HPCG / Serving</summary>

| 实验 | 控制变量 | 观测 |
| --- | --- | --- |
| AXPY scalar / SIMD | 数组尺寸、线程、编译目标 | GB/s、GFLOP/s、正确性 |
| GEMM BLAS / naive | shape、精度、线程 | FLOP/s、packing 开销、误差 |
| STREAM / HPCG | NUMA、rank、线程、规模 | 带宽、扩展效率、残差 |
| FFTW | plan、stride、线程 | 执行时间、通信时间 |
| THP / HugeTLB | 页策略、first touch、NUMA、固定 FFT plan | TLB、fault、compaction、p95、最慢 rank |
| Tokenizer | 文本、worker、线程池、输入长度 | tokens/s、p95、CPU core utilization |
| Serving | Python/Rust client、预编码、Graph、Overlap | offered/achieved rate、TTFT、TPOT、Goodput |
| CPU/GPU ETL | batch、驻留、传输、输出一致性 | GB/s、p99、成本/TB |

实验均先验证正确性、warm-up、固定负载，记录硬件型号/频率、NUMA、编译器/库/commit、线程数与统计口径。不要将不同资源配置下的峰值直接当作同条件对比。

回看鲲鹏 HPC 和 SGLang Runtime，其共同主线并不是“用过不同芯片”，而是：**理解硬件执行模型 → 识别计算/访存/调度/通信瓶颈 → 选择合适优化 → 用可复现的端到端证据验证。** CPU 可以是计算主体，也可以是数据供给与控制主体。真正的异构系统研发需要两侧都看得懂。

</details>


回到最开始的问题：FFT、HPCG 和 SGLang 负载不同，但都不能只看峰值算力。CPU 是否真正高效，要同时看计算单元利用、数据局部性、线程/设备协同及正确性。这才是从 CPU 到异构计算可以迁移的性能工程方法。

## 参考资料与关联文章

- [AI Infra 学习社区：第三章 OS、Docker 与 Kubernetes 调优](https://se7en.mintlify.app/books/ai-systems-performance-engineering/chapters/ch03)、[第二章 AI 系统硬件概览](https://se7en.mintlify.app/books/ai-systems-performance-engineering/chapters/ch02)
- [Linux THP](https://docs.kernel.org/admin-guide/mm/transhuge.html)、[HugeTLB](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)、[SGLang HiCache](https://docs.sglang.io/docs/advanced_features/hicache_design)、[GPUDirect Storage](https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html)

- [Arm Neon](https://www.arm.com/technologies/neon)、[Arm SVE 入门](https://support.arm.com/documentation/102476/0101/Introducing-SVE?lang=en)、[Arm SME 学习资料](https://learn.arm.com/insights/sme/)
- [Intel 64 / IA-32 Optimization Reference Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel64-and-ia32-architectures-optimization.html)
- [Linux NUMA Memory Policy](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html)
- [Netlib BLAS](https://www.netlib.org/blas/)、[LAPACK DPOTRF](https://www.netlib.org/lapack/explore-html/d2/d09/group__potrf_ga84e90859b02139934b166e579dd211d4.html)、[HPL](https://www.netlib.org/benchmark/hpl/)、[HPCG](https://www.hpcg-benchmark.org/)、[FFTW Manual](https://www.fftw.org/fftw3_doc/)
- [SGLang](https://github.com/sgl-project/sglang)、[llama.cpp](https://github.com/ggml-org/llama.cpp)、[Hugging Face Tokenizers](https://github.com/huggingface/tokenizers)
- [RAPIDS cuDF](https://github.com/rapidsai/cudf)、[Spark RAPIDS](https://github.com/NVIDIA/spark-rapids)、[Ray Data](https://docs.ray.io/en/latest/data/data.html)
- [GPU/NPU/CPU 数据搬运与协同](/blog/2026/11/20/gpu-npu-cpu-inference-systems/)、[异构推理架构与算力效能](/blog/2026/12/06/heterogeneous-inference-efficiency/)、[Benchmark 容量与 Token 成本](/blog/2026/11/19/benchmark-capacity-token-cost/)

