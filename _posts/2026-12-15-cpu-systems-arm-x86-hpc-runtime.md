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

<!-- infra-review-start -->
<details id="infra-review" style="border:1px solid var(--line,#d5dce0);border-radius:8px;padding:12px 16px;margin:18px 0 26px"><summary style="cursor:pointer;font-weight:700">CPU Systems 面试速查 · 19 个问题（点击展开）</summary><p>先口述，再展开参考答案。各题默认收起。</p>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>01 · Arm 与 x86 是性能分类吗？</strong></summary><p><strong>参考回答：</strong>不是，首先是 ISA；比较具体微架构、SIMD、频率、内存、编译器和库。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>02 · CPU 跑算子慢在哪里？</strong></summary><p><strong>参考回答：</strong>区分 frontend/branch、执行端口/依赖、cache/TLB/DRAM、线程同步、NUMA 与通信。使用 roofline 和计数器定位。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>03 · HPL、HPCG、FFT 的区别？</strong></summary><p><strong>参考回答：</strong>HPL 是稠密线性求解 benchmark；HPCG 是稀疏迭代求解 benchmark；FFT 是算法，FFTW 是库。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>04 · Cholesky 和 GEMM 的关系？</strong></summary><p><strong>参考回答：</strong>分块 POTRF、TRSM、SYRK/GEMM；尾部更新有较高复用，面板依赖影响并行度。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>05 · Tokenizer Worker 32 的意义？</strong></summary><p><strong>参考回答：</strong>增加服务端 CPU 请求编码的并行度；注意内层线程池、NUMA、IPC、尾延迟；32 是待核实的调参值，不是固定最优。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>06 · Rust 客户端和 Rust Tokenizer 有什么不同？</strong></summary><p><strong>参考回答：</strong>前者提高压测端发送/收流能力；后者是服务端文本编码实现。Python 也可能调用 Rust Fast Tokenizer；换语言不能自动消除算法或调度瓶颈。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>07 · CUDA Graph 与 CPU-GPU Overlap？</strong></summary><p><strong>参考回答：</strong>Graph 减少 Host 提交开销；Overlap 尝试隐藏 CPU 调度时间，前提是依赖允许。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>08 · 怎么判断 CPU bound？</strong></summary><p><strong>参考回答：</strong>固定 workload，联合 per-thread CPU、perf、nsys、送达率及队列观测，做单变量 A/B；低 GPU 利用率本身不足以证明 CPU bound。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>09 · 什么时候值得 GPU 卸载？</strong></summary><p><strong>参考回答：</strong>比较端到端传输、转换、kernel、同步和排队成本；批量大、并行度高、驻留设备时可能获益。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>10 · NUMA 绑核就够了吗？</strong></summary><p><strong>参考回答：</strong>不够；同时检查内存页分布、PCIe/NIC 亲和性、IRQ、线程与容器配额。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>11 · CPU 的 L1/L2/L3 与 HiCache 是一回事吗？</strong></summary><p><strong>参考回答：</strong>不是。前者是片上硬件 Cache，按 cache line 管理；HiCache 是软件管理的 HBM、Host DRAM 和存储层，按 KV page/block 管理。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>12 · 为什么大页能减少 TLB Miss？</strong></summary><p><strong>参考回答：</strong>一个映射覆盖更大的虚拟地址范围；但 TLB entry 数目、页尺寸与访问模式均影响实际收益。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>13 · FFT 为什么可能关闭 THP？</strong></summary><p><strong>参考回答：</strong>为了隔离自动大页分配、内存整理及后台合并引入的抖动；FFT 并非普遍需要禁用 THP，需区分 plan、first touch 和稳态执行。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>14 · Pinned Memory、HugeTLB、KV Page 有什么区别？</strong></summary><p><strong>参考回答：</strong>Pinned 约束主机物理页迁移/换出以支持 DMA；HugeTLB 是显式大页机制；KV Page 是模型运行时的 token 块管理单位。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>15 · Page Cache、Swap、KV Offload 有什么区别？</strong></summary><p><strong>参考回答：</strong>Page Cache 缓存文件内容；Swap 是内核回收匿名页的一种机制；KV Offload 是运行时主动迁移或复用 KV 数据。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>16 · CPU 频率、C-state 和 IRQ 为什么影响 p99？</strong></summary><p><strong>参考回答：</strong>频率变化、深度空闲态唤醒及关键线程被中断或抢占可能延长调度路径；结合功耗和真实负载 A/B，不能盲目全关。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>17 · Pinned Memory 加 non_blocking 就一定能 overlap 吗？</strong></summary><p><strong>参考回答：</strong>不一定；需要独立工作、stream 与正确依赖、buffer 生命周期、硬件支持。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>18 · 绑核与 CPU quota 有什么区别？</strong></summary><p><strong>参考回答：</strong>affinity 限定核，quota 限定时间预算；还要看 cpuset、NUMA 和 throttling。</p></details>
<details class="hybrid-question"><summary style="cursor:pointer"><strong>19 · 为什么替换 malloc 可能影响推理性能？</strong></summary><p><strong>参考回答：</strong>高频小对象分配会受缓存命中、锁争用及碎片影响，需比较 p99、RSS 和吞吐，而非默认某个 allocator 更优。</p></details>
</details>
<!-- infra-review-end -->

<div class="focus-lead"><p>CPU 不只是 GPU 的控制端。它也是独立的数值计算后端、数据处理引擎和分布式运行时。<strong>CPU 性能优化的核心是判断关键路径究竟卡在指令执行、访存、线程调度、同步，还是设备与网络的数据供给。</strong></p></div>

<nav class="focus-jumps" aria-label="快速跳转"><a href="#architecture">体系结构</a><a href="#memory-hierarchy">存储与 Offload</a><a href="#isa">Arm / x86</a><a href="#kernels">CPU 算子</a><a href="#hpc">HPC</a><a href="#inference">CPU 推理</a><a href="#host">LLM Host</a><a href="#offload">异构卸载</a><a href="#profiling">定位瓶颈</a><a href="#linux-tuning">Linux 调优</a><a href="#practice">复习实验</a></nav>

本文是 [从 H200、B300 到昇腾 910B、鲲鹏 920：计算与数据搬运如何协同？](/blog/2026/11/20/gpu-npu-cpu-inference-systems/) 与 [AI 异构计算全景](/blog/2026/12/06/heterogeneous-inference-efficiency/) 的 CPU 专题补充。Copy Engine、TMA、MTE、异构互连与设备协同的详细原理见原文；这里主要讨论 CPU 自身及其形成的端到端瓶颈。架构图是逻辑示意，公式和示例数值不是生产实测，具体配置以硬件和框架版本为准。

## 1. CPU 体系结构：从指令到瓶颈
{: #architecture}

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-microarchitecture.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-microarchitecture.svg" width="100%" alt="CPU 核心、Cache、DRAM 与 NUMA 的逻辑层次" loading="lazy" decoding="async"></a><figcaption>图 1 · CPU 微架构与访存路径，非特定芯片布线 · <a href="/assets/posts/cpu-systems-microarchitecture.svg">查看高清 SVG</a></figcaption></figure>

### 1.1 ISA、微架构、SoC 与软件栈

| 层次 | 含义 | 示例 |
| --- | --- | --- |
| ISA | 软件可见指令、寄存器、内存模型 | AArch64、x86-64 |
| 微架构 | 实现 ISA 的流水线、执行端口、缓存 | 不同代 CPU Core |
| SoC / Processor | CPU Core、内存控制器、I/O 与互连 | Kunpeng、Grace、Xeon、EPYC |
| OS / Runtime | 进程、线程、页表、调度与同步 | Linux、OpenMP、MPI |
| Compiler / Library | 映射代码至机器指令和优化算子 | GCC、LLVM、OpenBLAS、FFTW |

高性能 CPU 常通过取指、预测、译码、重命名、乱序执行和提交组织指令。ALU、FMA、Load/Store 等执行单元各有吞吐与延迟。x86 指令可被译成内部微操作；Arm 也可具有复杂的乱序执行。RISC/CISC 不是性能等级。

CPU time = Instruction count × CPI / Clock frequency。降低指令数、提高 IPC、提高频率都可能改善时间，但 IPC 高不代表 FLOP/s 高：SIMD FMA 和普通整数指令的工作量不同。

### 1.2 五类 CPU 瓶颈

| 瓶颈 | 表现 | 优化思路 |
| --- | --- | --- |
| Frontend | 指令 cache miss、分支预测错误 | 改善布局，减少不规则分支 |
| Core execution | 数据依赖链、执行端口饱和 | SIMD、ILP、循环展开、减少依赖 |
| Memory latency | 随机访问、TLB/cache miss | 数据布局、局部性、预取 |
| Memory bandwidth | 多核扩展饱和 | 降低 bytes、blocking、融合、NUMA |
| Synchronization / OS | 锁争用、迁移、抢占、上下文切换 | 分片、批处理、线程亲和性、减少共享写 |

寄存器、L1/L2/LLC、DRAM 的容量与延迟各异。CPU 通常以 cache line 获取内存，连续访问有利于硬件预取；随机指针追踪即使带宽未满也可能受访存延迟限制。TLB 缓存地址翻译；Huge Pages 可降低部分 TLB 压力，但不一定适合所有负载。

False sharing 指不同线程写同一 cache line 的不同变量仍会触发 coherence 争用。NUMA 表示不同核心访问不同物理内存区域的成本不同；线程绑核不能保证内存页也在本地。SMT 共享物理核心资源，不等于新增完整核心。

### 1.3 存储层次：从 SRAM、DRAM 到 SSD
{: #memory-hierarchy}

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-memory-tiers.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-memory-tiers.svg" width="100%" alt="CPU 与 GPU 硬件 Cache 和 SGLang HiCache 层级对比" loading="lazy" decoding="async"></a><figcaption>图 · 三套存储层次，不能将 HiCache L1/L2/L3 当作 CPU 片上 Cache · <a href="/assets/posts/cpu-systems-memory-tiers.svg">查看高清 SVG</a></figcaption></figure>

| 层级 | 介质与典型作用 | 管理方式 |
| --- | --- | --- |
| Register | 指令直接访问的操作数 | ISA / 编译器 |
| CPU L1/L2/LLC | 通常为 SRAM；缓存指令与数据 | 硬件 cache line、替换、coherence |
| Host DRAM | DDR/LPDDR 等；程序主存 | Linux 虚拟内存、NUMA、allocator |
| GPU HBM | 高带宽 DRAM；设备内存 | GPU runtime、device allocator |
| SSD / 远端存储 | 大容量、持久化能力依后端 | 文件系统、I/O、应用缓存 |

SRAM 不需要像 DRAM 那样周期刷新，常用于小容量高速缓存；DRAM 密度高，DDR 与 HBM 都属于 DRAM 体系。CPU L3 是否存在、是否共享、Cache 是否 inclusive，以及延迟和容量都依微架构。CPU 的 Load/Store 通常由硬件缓存供数；NVMe SSD 则不是 CPU Cache miss 自动逐级读取的下一层，涉及 OS/I/O 路径。

GEMM 的 blocking、packing 与寄存器 microkernel 是在已有硬件层次上组织数据，提高复用；FFT 的 stride、transpose 和稀疏 SpMV 的间接访存也会影响 cache line 利用率。典型服务器 cache line 常为 64 B，但以具体平台为准。

### 1.4 HiCache L1/L2/L3 是软件存储层

[SGLang HiCache 官方设计](https://docs.sglang.io/docs/advanced_features/hicache_design) 将实例内 HBM 作为 L1、主机 DRAM 作为 L2，配置的存储后端作为 L3。L3 是否跨实例共享由 backend 配置决定，并非必然是本地 SSD。HiRadixTree 管理前缀匹配与数据位置；命中数据需按实际执行路径装载供 GPU 计算。L3 预取、L2 回载与重新 prefill 可在时间和资源上形成权衡。

| 机制 | 对象与管理者 | 是否意味着迁移计算 |
| --- | --- | --- |
| CPU Cache | cache line / 硬件 | 否 |
| Linux Page | 虚拟地址映射 / MMU、内核 | 否 |
| KV Cache Page | token block / 推理 runtime | 否 |
| KV Offload | KV 数据 / runtime | 通常否 |
| Compute Offload | 算子 / 异构执行引擎 | 是 |

读取 KV 的简化成本可写作 T_load = T_lookup + T_queue + bytes / effective_BW + T_sync；与重新 prefill 的增量成本比较，而非只看 SSD 或 PCIe 理论带宽。预取可能隐藏部分开销，缓存容量收益也可能独立于单次延迟收益。Weight offload 则需区分权重存放位置和实际计算设备。

传统存储读取到 GPU 往往经过 Host staging；兼容平台可用 [GPUDirect Storage](https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html) 减少中间 host buffer 数据复制，但仍可能需要 CPU 发起 I/O、管理元数据或采用 fallback，不能据此假定 SGLang 任意 L3 backend 都会绕过 DRAM。

## 2. Arm 与 x86：鲲鹏和服务器 CPU 如何对比
{: #isa}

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

源代码可移植不等于二进制兼容。移植 CPU 算子需关注 ABI、编译目标、库、原子操作与内存序。Arm 的内存序与 x86 TSO 不同；并发队列应使用语言级 atomics 和明确同步。生产部署可采用 baseline + runtime feature dispatch，避免把本机 -march=native 产物无条件发到其他机器。

~~~bash
uname -m
lscpu
grep -m1 -E 'flags|Features' /proc/cpuinfo
numactl --hardware
~~~

## 3. CPU 算子：SIMD、Cache Blocking、线程并行
{: #kernels}

### 3.1 AXPY：为什么向量更宽不一定更快？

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

Roofline: P ≤ min(P_peak, BW × I)。假设峰值 2 TFLOP/s、DRAM 带宽 200 GB/s，平衡点为 10 FLOP/byte。该 AXPY 的理论 DRAM 带宽上限仅约 33.3 GFLOP/s；即使扩大 SIMD 宽度，带宽饱和后收益也会缩小。示例不是实测，bytes 与 BW 必须对应同一存储层。

### 3.2 GEMM：CPU 的 Tiling 与 GPU 的 Tiling

C = A × B + C，M×K 与 K×N 的矩阵乘法约 2MNK FLOPs。高性能 BLAS 将矩阵分块、packing 为连续布局，使用寄存器 microkernel 复用数据。小矩阵的 packing 成本可能超过收益。

| 优化 | CPU GEMM | GPU GEMM |
| --- | --- | --- |
| 外层分块 | L1/L2/LLC blocking | CTA / cluster tiling |
| 内层复用 | Register microkernel | Warp / MMA tile |
| 搬运 | Load/store、prefetch、packing | Shared memory、TMA 等 |
| 并行 | OpenMP/线程池 | Grid / block / warp |
| 库 | BLAS / KML / oneMKL | cuBLAS / CUTLASS |

Cache 通常由硬件管理，GPU shared memory 常由软件显式组织；两者不能逐项等同。CPU 算子同样有融合机会，例如 bias + activation 避免中间数组落内存，但需权衡向量化和代码复杂度。

### 3.3 四层并行：ILP、SIMD、多核与 MPI

单核 ILP → SIMD 数据并行 → OpenMP/pthread 多线程 → MPI 多进程/多节点。MPI + OpenMP 混合方式可以按 NUMA 域放置 rank，再让线程处理本地数据。警惕 MPI ranks × OpenMP threads × BLAS threads 的嵌套并行过度订阅。

Amdahl：S(N) = 1 / (f + (1−f)/N)。若串行部分 5%，32 worker 的理想加速也只有约 12.55×；现实还受访存、同步和 IPC 限制。

## 4. HPC：CPU 是实际计算设备，而不只是调度端
{: #hpc}

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-hpc-workloads.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-hpc-workloads.svg" width="100%" alt="HPL/GEMM、FFT 和 HPCG 的工作负载与优化路径" loading="lazy" decoding="async"></a><figcaption>图 2 · 稠密、频域、稀疏计算有不同的主要瓶颈 · <a href="/assets/posts/cpu-systems-hpc-workloads.svg">查看高清 SVG</a></figcaption></figure>

HPC 是高性能科学与工程计算领域，不是一种固定算法，也不局限于 CPU。求解线性方程、偏微分方程、流体仿真和频域分析都可以是 HPC 工作负载。

| 名称 | 本质 | 核心工作负载 |
| --- | --- | --- |
| BLAS | 基础线性代数例程接口 | Level 1 向量；Level 2 矩阵向量；Level 3 矩阵矩阵 |
| LAPACK | 数值线性代数库 | 分解、求解、特征值 |
| HPL | benchmark | 稠密线性方程组、LU、GEMM |
| HPCG | benchmark | 稀疏线性代数、预条件共轭梯度 |
| FFT | 算法 | 快速傅里叶变换 |
| FFTW | 库 | FFT plan、SIMD、线程、MPI |

### 4.1 Cholesky：分解不是单独一个矩阵乘

实对称正定矩阵 A = LLᵀ。分块形式：

1. L11 = chol(A11)，POTRF。
2. L21 = A21 × L11⁻ᵀ，TRSM。
3. A22 ← A22 − L21 L21ᵀ，SYRK/GEMM 类更新。
4. 对剩余子矩阵递归。

稠密实数 Cholesky 主运算量约 n³/3 FLOPs。对角块和面板有依赖，尾部更新通常更适合 BLAS-3 并行。Double buffering / lookahead 可以在依赖允许时重叠下一块准备与当前更新，但不能提前覆盖仍在使用的 buffer。

鲲鹏可通过 LAPACK/KML 等实现，GPU 可使用 cuSOLVER/cuBLAS；NPU 可基于支持的矩阵算子组织分块实现，不能假设每个平台都有等价 POTRF 接口。应同时检查时间、分解残差、精度及非正定输入处理。见 [Netlib DPOTRF](https://www.netlib.org/lapack/explore-html/d2/d09/group__potrf_ga84e90859b02139934b166e579dd211d4.html)。

### 4.2 FFT / FFTW：访存和转置

FFT 将 DFT 的典型复杂度由 O(N²) 降至 O(N log N)。Butterfly 运算涉及跨 stride 数据访问、复数乘加、布局变换；FFTW 通过 plan 选择执行策略。Benchmark 必须说明是否包含 planning。多维分布式 FFT 的转置可能引入 all-to-all，与模型 DCP 通信在数据布局、packing、同步成本上有共同问题，但语义不同。

### 4.3 HPCG：为什么它不像 HPL 那样接近峰值？

HPCG 包含 SpMV、向量操作、对称 Gauss-Seidel 类预条件、归约等。CSR SpMV 需要读取非零值、列索引以及间接访问 x，计算/访存比例常较低；跨节点 halo exchange 和全局归约也会影响扩展。

HPL 的高密度 GEMM 能复用矩阵块；HPCG 更容易暴露 DRAM、NUMA、稀疏访存与 MPI 瓶颈。HPCG 不是 GPU 不擅长的同义词，而是不同的性能约束。衡量时分别报告单核/单 socket/整机、强扩展和弱扩展，并保持问题尺寸、精度、资源口径清楚。

## 5. CPU 作为 LLM 计算后端
{: #inference}

LLM 可完全运行于 CPU，也可将部分权重/算子放到 CPU、其余放到 GPU。常见 CPU 推理栈包括 llama.cpp/ggml、ONNX Runtime、oneDNN 等；支持范围需核对实际版本。

| 算子 | CPU 主要优化点 |
| --- | --- |
| Linear / GEMM / GEMV | BLAS、SIMD、INT8/INT4 解量化融合、packing |
| Attention | 分块、向量化、KV cache 局部性 |
| RMSNorm / RoPE / activation | SIMD、融合、减少中间内存流量 |
| MoE | expert 调度、稀疏访问、权重驻留、NUMA |
| Sampling | top-k/top-p、归约与随机数、避免不必要同步 |

低 batch 的 Decode 常需反复读取权重。粗略假设 7B 参数、4 bit 权重、每轮生成 1 token，裸权重约 3.5 GB；若有效内存带宽 100 GB/s，仅权重读取的理想时间约 35 ms，对应约 28.6 token/s 的乐观带宽上限。未计入量化元数据、KV、计算、缓存、运行时和其他开销；也不能直接套到高 batch 或 MoE。量化减少权重 bytes，但解量化、精度与 kernel 支持同样重要。

CPU offload 可增加容量，也可能受 DDR、PCIe 和同步约束。必须区分 CPU **执行**专家/层与 CPU DRAM **保存**权重、KV；后者可能仍由 GPU 计算。

## 6. LLM GPU Serving：CPU Host Runtime 到底卡在哪里？
{: #host}

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-host-offload.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-host-offload.svg" width="100%" alt="在线 Serving Host 与离线 ETL 异构卸载" loading="lazy" decoding="async"></a><figcaption>图 3 · CPU 组织请求、数据与调度，GPU 执行适合卸载的计算 · <a href="/assets/posts/cpu-systems-host-offload.svg">查看高清 SVG</a></figcaption></figure>

### 6.1 Client、Frontend、Scheduler、Driver、Output

| 路径 | CPU 工作 | 可能的瓶颈 |
| --- | --- | --- |
| Benchmark Client | 请求生成、HTTP 连接、流式解析 | 单 event loop、序列化、socket |
| Tokenizer | chat template、文本切分、BPE/词表 | 字符串、变长数据、线程池 |
| Scheduler | admission、batch、Radix/请求及 KV 元数据 | Python 对象、队列、IPC、锁 |
| Host Runtime | launch、graph replay、事件与同步 | dispatch gap、同步阻塞 |
| Memory / I/O | pinned RAM、KV offload、NIC/PCIe | NUMA、DDR、传输 |
| Detokenizer | token ID 转文本、SSE | CPU 解析、输出队列、网络 |

GPU 上主要执行模型 forward、KV 读写及部分 sampling；具体边界因实现而异。CPU 的 Prefix Cache 元数据管理与 GPU 的实际 KV 数据并不是同一个对象。

### 6.2 Tokenizer Worker、Rust 与 Python

BPE 需要处理 pre-tokenization、词表查询、依赖顺序的 merge 及变长输出。批量、多 worker 可提高 CPU 供给，但并非每个输入都适合单请求内部并行。

以 SGLang 为例，曾关注 `--tokenizer-worker-num 32` 这样的配置：这里 32 是待核对实际启动脚本的候选值，不是实测最优。应先检查 `python -m sglang.launch_server --help` 或对应 commit 的参数。单独扫描 1/8/16/32 worker，核对内层 tokenizer 线程池、CPU affinity、IPC 和内存占用；多进程与内部线程同时扩张可能反而降低吞吐。

Rust Benchmark Client 改变的是**压测端**请求发送、连接及 SSE 解析路径；Rust Server 改变的是**服务端** frontend/runtime；Hugging Face Fast Tokenizer 本身通常已有 Rust 实现，即使 Python 调用它，也不等于所有编码都由 Python 解释器执行。不能把 Python GIL 概括为所有热点的唯一根因。

60K prompt 的 32 个请求对应约 192 万输入 token 的规模（假定均为 60K token）。在长上下文前端，按 requests/s、input tokens/s、文本 bytes/s、p95 encode 时间分别观察；不能只用 GPU output tokens/s 判断 tokenizer 性能。预编码 token IDs 可以隔离部分前端成本，但可能绕过 chat template 或其他路径，需保证同一实际输入。

### 6.3 CUDA Graph 与 Overlap Scheduler

Eager 模式下 CPU 逐算子提交 kernel；GPU kernel 很短时，Host dispatch 延迟可能在关键路径上。CUDA Graph 捕获可重放任务，降低重复 launch 管理开销，而不是提高硬件峰值 FLOPS。动态 shape、内存地址、batch bucket、显存额外占用都影响适用性。

Overlap Scheduler 试图让 CPU 调度与 GPU forward 重叠。在理想稳态且依赖允许时，step time 从 T_cpu + T_gpu 接近 max(T_cpu, T_gpu)。示例 CPU 2 ms、GPU 5 ms：7→5 ms，理论 1.4×；若 GPU 优化为 1 ms，CPU 2 ms 成为瓶颈。真实结果还受事件、依赖和排队影响。

Prefill 大计算往往更易摊销 launch 开销，Decode 高频短 step 更可能受 Host 开销，但高并发或长上下文 Decode 也可能 GPU/通信 bound。PD 分离需要分别评估两侧 frontend、scheduler、KV transfer 与 NIC，而不是只比较 GPU 算力。

## 7. GPU 卸载：从 CPU 算子到异构数据引擎
{: #offload}

这里将 Serving 的 CPU 瓶颈延伸到数据生产侧：CPU 原先承担清洗、字符串处理、hash、filter、tokenization 等任务；GPU 擅长高并行度的批量运算，但不是所有算子都适合迁移。Embedding 模型本身通常可用 GPU forward，不能把所有向量化都称为 CPU 任务。

串行近似：T_gpu_path = T_H2D + T_kernel + T_D2H + T_conversion + T_sync。只有低于 T_cpu_path 才有端到端收益；pipeline 重叠后，应分析关键路径与稳态吞吐。

| 工作负载 | 主要约束 | 优化思路 |
| --- | --- | --- |
| 字符串/BPE | 变长布局、顺序依赖、分支 | 批量、offsets、并行 merge、CPU fallback |
| Hash/Filter/Sort | 内存、hash 冲突、数据倾斜 | columnar layout、分块、GPU 算子 |
| Embedding | GEMM、batch 与显存 | 模型并行、批推理、驻留 |
| PB 级数据 | HBM 容量、I/O、Shuffle | streaming、spilling、backpressure、容错 |

RAPIDS libcudf、Spark RAPIDS Accelerator 和 Ray Data 是可研究的公开参考实现，不代表任何公司的内部架构。ETL 更关心 GB/s、samples/s、成本/TB、数据一致性及任务重试；Serving 更关注 TTFT、TPOT、SLO Goodput。共同点是资源调度和数据供给不能阻塞计算。更深入的 H2D、TMA、MTE 和异构流水线见本文开头两篇关联文章。

## 8. CPU 性能定位：从现象到证据
{: #profiling}

| 现象 | 先验证什么 | 优化后如何证明 |
| --- | --- | --- |
| 一个核 100%，整机利用率低 | 单线程热点、event loop、锁 | 同 workload 的 worker/client A/B |
| 核心数增加，HPC 吞吐不增长 | DDR 带宽、NUMA、线程过度订阅 | STREAM 或平台带宽计数器、线程扫描 |
| IPC 低 | cache miss、依赖、frontend stalls | PMU 事件与热点函数 |
| CPU 利用率高但 GPU timeline 有 gap | Host dispatch、调度、同步、数据供给 | nsys 时间线、graph/overlap A/B |
| GPU 很忙但 Goodput 低 | 排队、通信、低效 kernel、输出瓶颈 | SLO、端到端 trace |
| p99 延迟升高 | NUMA、page fault、抢占、网络、队列 | p50/p95/p99 与受控实验 |

### 8.1 工具和常用命令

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

perf 需要相应权限，PMU 事件因 CPU、内核和虚拟化而变化，cache-misses 不直接等于 DRAM bytes。对 scheduler worker 可用线程级统计；用 nsys 对齐 Host API、GPU kernel、memcpy 和同步时间线。昇腾可结合 msprof。容器中还要确认 cgroup CPU quota/cpuset，避免误把宿主机总核数当作进程可用核数。

### 8.2 NUMA 调优不是只运行一条绑核命令

先查 CPU、内存、GPU/NIC 拓扑；再比较本地与远端分配，检查线程迁移和页分布。对于纯 CPU HPC，可比较不同 rank/thread 布置；对于异构推理，可比较设备邻近 CPU + 本地 pinned memory 的组合。以下只是示意，node 编号须按机器拓扑修改：

~~~bash
numactl --cpunodebind=0 --membind=0 ./benchmark
~~~

绑核会减少调度灵活性，严格 membind 可能导致本地内存不足；用结果决定是否采用，而不是默认所有进程绑在同一个 NUMA node。

## 8A. Linux Memory Management 与 HPC 系统调优
{: #linux-tuning}

本节用于串联鲲鹏 HPC 与 GPU Host 性能分析。延伸阅读：[AI Systems Performance Engineering 第三章：GPU 环境下的 OS、Docker 与 Kubernetes 调优](https://se7en.mintlify.app/books/ai-systems-performance-engineering/chapters/ch03)，尤其是 CPU 与操作系统调优部分。以下以 Linux 官方机制和可复现实验为主，并非照抄该读书笔记。

### 8A.1 TLB、Page Table 与 Huge Page

<figure class="technical-figure"><a href="/assets/posts/cpu-systems-thp-tlb.svg" target="_blank" rel="noopener noreferrer"><img src="/assets/posts/cpu-systems-thp-tlb.svg" width="100%" alt="TLB 地址转换、普通页与大页，以及 THP 的内存整理开销" loading="lazy" decoding="async"></a><figcaption>图 · 大页扩大地址翻译覆盖范围，但自动分配可能引入抖动 · <a href="/assets/posts/cpu-systems-thp-tlb.svg">查看高清 SVG</a></figcaption></figure>

CPU 使用虚拟地址，MMU 负责地址转换，TLB 缓存页表映射。TLB miss 可能触发硬件页表遍历；若映射不存在或权限不匹配，才可能发生 page fault。TLB miss、cache miss 与 page fault 是不同事件。

例如 1 GiB 数据使用 4 KiB 页，需要 262,144 页；若以 2 MiB 页映射，需要 512 页。覆盖相同容量的页数减少 512 倍，但 TLB 的大页和小页项数量可能不同，不能推断 miss 率同比减少。Arm64 Linux 基础页可依内核配置为 4/16/64 KiB 等，实际大页粒度也随平台变化，鲲鹏上先查系统而不是照搬 x86 数值。

| 机制 | 作用 | 注意点 |
| --- | --- | --- |
| 普通页 | 常规虚拟内存映射 | 大工作集可能增加 TLB 压力 |
| THP | 自动或按建议使用大页 | 分配、合并、整理可能影响延迟 |
| HugeTLB | 显式大页池及映射 | 容量需规划，使用方式不同于 THP |
| Pinned Memory | 锁页或注册主机 buffer 供设备 DMA | 不等于大页；过多会挤压可回收内存 |

### 8A.2 为什么 FFT/HPC 压测可能关闭 THP？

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

现代 Linux 还可能支持 per-size THP controls 与 mTHP；顶层 never 不一定覆盖单独启用的所有尺寸或显式 MADV_COLLAPSE，已有映射也不必立刻消失。应核查当前内核、启动新进程并检查实际映射。always、madvise、never 是策略；defrag 是另一个控制维度。详见 [Linux Transparent Hugepage Support](https://docs.kernel.org/admin-guide/mm/transhuge.html) 与 [HugeTLB Pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)。

推荐 FFT A/B：固定矩阵大小、FFT plan/wisdom、MPI/线程布局、NUMA、库版本；独立记录初始化/first touch、planning、稳态执行。比较 THP 策略与显式大页（应用支持时），同时记录实际大页使用量、page fault、TLB 事件、compaction 增量、p50/p95 和最慢 rank；验证结果误差。没有实测前不承诺某种策略更快。

### 8A.3 NUMA、Pinned Memory、Swap 与 Page Cache

NUMA first-touch：很多匿名内存页在首次写入时才分配物理内存，通常倾向执行该访问的 NUMA 节点（实际受内存策略、迁移及可用容量影响）。主线程串行初始化全量数组，可能破坏后续并行线程的局部性；可测试并行初始化和 rank/thread/memory affinity。

Pinned host buffer 常用于异步 H2D/D2H，减少 pageable buffer staging 的需要；锁页与大页是不同机制。不要无上限地 pin DRAM，注册、释放与 NUMA 放置都可能成为成本。

Swap 是 OS 内存回收路径，不等于应用主动 KV Offload。File Page Cache 用 DRAM 缓存文件内容；冷读和热读的 benchmark 应分别报告，不能把热文件缓存当 SSD 吞吐。不要在共享节点随意关闭 swap 或 drop_caches：这会影响其他进程且可能造成内存压力、OOM 或 I/O 抖动。透明大页、文件缓存、GPU allocator 碎片与 KV block 碎片也应分别诊断。

### 8A.4 CPU Governor、C-states、IRQ 与分配器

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

性能 governor、IRQ 布置、C-state 限制和 allocator 替换都依工作负载与部署环境。CPU/GPU/NIC 的局部性、线程可用核心、延迟和整机功耗应综合评估。HPC 关注最慢 rank 与通信同步；Serving 则还需看 TTFT/TPOT、队列与端到端 Goodput。

### 8A.5 第三章逐节对照：从 OS 机制到工程调优

参考：[AI Infra 学习社区 · AI Systems Performance Engineering 第三章](https://se7en.mintlify.app/books/ai-systems-performance-engineering/chapters/ch03)。下表为阅读索引，后续实验与诊断是本文针对 HPC/Serving 的延伸设计，不是社区原文的实测数据。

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

如果要研究真实重叠，增加独立 copy stream 与 compute stream，用 CUDA Event 建立生产者/消费者依赖；在 DMA 完成之前不得修改或复用对应 host buffer。参见 [PyTorch CUDA semantics](https://docs.pytorch.org/docs/stable/notes/cuda)。

**线程、IRQ 与容器资源。** 原文 §1.4 关注调度抖动。普通公平调度与实时 FIFO/RR 属于不同策略；Linux 6.6 起公平调度逐步转向 EEVDF，不能将历史 CFS 的红黑树选择规则直接当成所有新内核的实现。实时优先级可能饿死系统线程，不能在共享服务器随意设置。参见 [Linux EEVDF](https://docs.kernel.org/scheduler/sched-eevdf.html)。区分 affinity（在哪里运行）、quota（一定周期内可运行多久）、weight（竞争时相对份额）：

~~~bash
ps -L -p PID -o pid,tid,psr,policy,rtprio,ni,comm
grep -Ei 'nvidia|mlx|eth|nvme' /proc/interrupts
cat /proc/self/cgroup
# cgroup v2：在目标进程对应的 cgroup 目录内观察
cat cpu.max cpu.stat cpuset.cpus.effective cpuset.mems.effective
~~~

对 SGLang 来说，即使宿主机有 128 核，容器可运行的 CPU 集合及时间预算也可能远小于该值；nr_throttled 和 throttled_usec 的变化有助于发现 quota 抖动。IRQ、通信辅助线程与 tokenizer/scheduler 应根据设备局部性和实测热点分配，而非统一绑到同一组核。参见 [Linux cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)。Kubernetes 层进一步涉及 Guaranteed QoS、CPU Manager static 策略（符合条件的整数 CPU 请求）和 Topology Manager 的 NUMA 对齐；资源配额、绑核与拓扑约束不是同一个功能。参见 [Kubernetes CPU Manager](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/) 与 [Topology Manager](https://kubernetes.io/docs/tasks/administer-cluster/topology-manager/)。

**Swap、文件缓存与 checkpoint。** 区分匿名内存压力、文件读取缓存和脏页写回。训练 checkpoint 的后台 staging 可能增加 Host DRAM 需求；异步保存并不消除数据复制、写入或一致性成本，需限制同时进行的 checkpoint。对于分布式 ETL，可把读取、解码、写入分别测量，避免把 page cache 命中的结果作为磁盘带宽。诊断时关注 vmstat 的 si/so、/proc/meminfo 的 Dirty/Writeback、iostat 的延迟及内存压力；系统级 dirty 阈值必须在授权环境内单独测试。参考原文 §1.5–1.6。

**CPU 频率与 C-states。** P-state 主要涉及活动时的性能/频率，C-state 是空闲状态；performance governor 不等于锁死最高频率，实际还受功耗、温度和驱动控制。使用 cpupower frequency-info / idle-info 检查平台能力，联合 p99 与功耗做 A/B。对 ARM 鲲鹏不要照搬 Intel 专属的 idle driver 参数。参考原文 §1.7。

**Host allocator。** 参考原文 §1.8，结合实现文档补充版本边界：

| allocator | 主要结构 | 诊断重点 |
| --- | --- | --- |
| glibc ptmalloc | arena、bins、线程 tcache | 跨线程分配释放、锁、RSS |
| jemalloc | size class、tcache、arena、slab/extent | 分配热点、碎片、retained memory |
| TCMalloc | 本地缓存、共享缓存、页级后端 | 现代版本可用 per-CPU cache；勿与 gperftools 旧实现混同 |

jemalloc 和 TCMalloc 不保证更快；arena、缓存和回收策略存在吞吐与常驻内存的取舍。RSS 高不必然是泄漏，也可能是 allocator 保留、文件映射或 pinned pool。对短生命周期的 tokenizer buffer、JSON 对象、ETL batch，先采样分配频次和生命周期，再比较默认 allocator、替代 allocator、对象复用三个实验。LD_PRELOAD 仅影响可被动态替换的相关分配路径，不代表替换 GPU allocator 或所有 Python 对象分配。参考 [jemalloc 手册](https://jemalloc.net/jemalloc.3.html) 与 [TCMalloc 设计](https://google.github.io/tcmalloc/design.html)。

上述代码和实验方案是学习用途，尚未在鲲鹏或 GPU 实机运行；本文没有把来源中的平台结果或经验参数当成自己的实测。

## 9. 复习与可复现实验路线
{: #practice}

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
