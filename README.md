# 鸿蒙玲珑核 · Hongmeng Linglong Core

<p align="center">
  <img src="鸿蒙玲珑核金红书法标志.png" alt="鸿蒙玲珑核 · 国风金红书法标志" width="560">
</p>

<p align="center">
  <strong>面向内存受限边缘设备的高性能离线大语言模型推理系统</strong>
</p>

<p align="center">
  <strong>High-Performance Offline LLM Inference for Memory-Constrained Edge Devices</strong>
</p>

<p align="center">
  <em>让大模型挣脱云端束缚，让智能真正扎根鸿蒙终端。</em>
</p>

<p align="center">
  <code>HarmonyOS NEXT</code> ·
  <code>ARM64 NEON</code> ·
  <code>T-MAC / LUT</code> ·
  <code>Virtual Memory</code> ·
  <code>KV Cache</code> ·
  <code>Offline Inference</code>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#why-linglongcore">Motivation</a> ·
  <a href="#system-architecture">Architecture</a> ·
  <a href="#key-innovations">Innovations</a> ·
  <a href="#live-demonstration">Live Demo</a> ·
  <a href="#performance-evaluation">Benchmarks</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

## Download · HarmonyOS HAP

**Hongmeng LinglongCore v0.1.0-preview.1**

[📦 Download HAP](https://github.com/imperson123/Hongmeng-LinglongCore/releases/download/v0.1.0-preview.1/HAP.hap) · [Release Notes](https://github.com/imperson123/Hongmeng-LinglongCore/releases/tag/v0.1.0-preview.1)

> Preview build for compatible HarmonyOS devices. Installation may depend on signing credentials and device authorization. GGUF model weights are not included.

## Overview

**鸿蒙玲珑核（Hongmeng Linglong Core）** 是面向内存受限边缘设备的原生大语言模型离线推理系统，以 HarmonyOS NEXT 智能手机为实际部署载体，针对模型权重体积大、移动 CPU 计算资源有限、KV Cache 重复计算及模型长期占用内存等问题，构建兼顾内存开销、推理效率与交互体验的端侧推理运行时。

与依赖远程 API 的云端 AI 应用不同，玲珑核将模型权重、推理计算和运行状态直接部署在设备本地。模型导入完成后，核心文本推理过程无需网络连接，也无需调用云端 GPU 或大模型服务。

系统以 T-HarmonyOS 为低比特推理适配方案，结合 T-MAC 查表计算、ARM64 NEON 原生执行、可配置的内存映射加载、Token 级 KV Cache 前缀复用及生命周期感知的内存管理，形成从本地模型导入、资源调度到流式文本生成的完整技术链路。

项目已在 HUAWEI Pura 70 Pro 真机上完成验证，并以 HarmonyOS 用户态 HAP 应用的形式交付。智能手机不仅是应用展示平台，也是本项目实际面对的边缘计算环境：计算、内存、存储及其他应用的资源需求均需要在同一移动设备内协调。

### Representative Results

| Model Loading | Text Generation | Peak VmHWM | Background PSS Reduction |
| :---: | :---: | :---: | :---: |
| **1.69 s** | **22.00 tokens/s** | **1395.1 MB** | **≈ 1299 MiB** |
| Pura 70 Pro | 真机首轮生成 | 真机进程峰值记录 | 官方模拟器 A/B |

| Additional Results | Observed Value |
|---|---:|
| 真机二轮生成吞吐 | **22.38 tokens/s** |
| 完全前缀命中请求 TTFT | **1.32 ms** |
| 历史低比特 / FP16 模型权重体积比 | **约 1 : 6.6** |
| 官方模拟器后台 Total PSS 降幅 | **约 94.8%** |

---

## Why LinglongCore?

### Four Challenges of On-device AI

大语言模型在资源充足的服务器上可以依赖大容量显存和高带宽计算设备，而智能手机等边缘设备需要在有限内存、移动处理器和本地存储的约束下完成推理，同时为操作系统和其他应用保留资源。

| Challenge | Problem | LinglongCore Solution |
|---|---|---|
| 权重存储与内存压力 | 高精度模型权重体积大，加载及访问开销高 | 低比特权重表示、T-MAC LUT 计算、可配置 mmap 加载 |
| 边缘计算能力受限 | 移动 CPU 的计算吞吐和内存带宽有限 | ARM64 NEON 原生计算与低比特推理后端 |
| 推理状态重复计算 | 连续请求的公共前缀可能被反复执行 Prefill | Token 级 KV Cache 前缀匹配、保留和增量解码 |
| 模型资源长期驻留 | 应用进入后台后，模型与上下文仍可能占用大量内存 | 生命周期感知的延迟释放和按需恢复 |
| 云端与网络依赖 | 网络延迟和连接状态影响远程推理体验 | 模型、计算和生成全程本地化 |

### From Cloud AI to Personal On-device AI

玲珑核关注的是可在真实边缘设备上持续使用的 AI 能力，而不仅是实验环境中的单项算子性能。其适用场景包括弱网或无网环境中的学习辅助、本地文本生成、希望减少数据外传的文本处理，以及鸿蒙原生 AI 应用开发。

系统采用低比特表示降低模型部署成本，利用内存映射和生命周期策略管理资源，再通过原生计算与状态复用降低实际交互延迟，从而在模型大小、运行内存、计算速度和用户体验之间取得平衡。

---

## System Architecture

<p align="center">
  <a href="1.png">
    <img src="1.png" alt="鸿蒙玲珑核系统架构图" width="1080">
  </a>
</p>

<p align="center">
  <em>Figure 1. Hongmeng LinglongCore System Architecture</em>
</p>

### End-to-End Inference Pipeline

```text
                    Local GGUF Model
                          |
                   File Loading / mmap
                          |
                          v
               HarmonyOS Native Application
                   ArkTS / Index.ets
                          |
                          v
                    N-API Bridge
                    libtmac_hap.so
                          |
                          v
                 T-HarmonyOS Runtime
                    llama.cpp / GGML
              Tokenizer / Prefill / Decode
                          |
                          v
                 Low-bit LUT Computing
                    T-MAC / ARM64 NEON
                          |
                          v
                    Streaming Tokens
                          |
                          v
                     HarmonyOS UI

             Runtime State and Resource Management
             +----------------------------------+
             | KV Cache Prefix Reuse            |
             | Lifecycle-aware Resource Release |
             | Optional Model Reload            |
             +----------------------------------+
```

### System Components

| Layer | Components | Responsibility |
|---|---|---|
| Application | ArkTS / HarmonyOS HAP | 用户交互、模型导入、应用状态管理 |
| Native Bridge | N-API / C++ | 原生接口、异步任务与 Token 回调 |
| Model Loading | GGUF / llama.cpp / mmap | 模型读取、可选文件映射、上下文初始化 |
| Inference Runtime | llama.cpp / GGML | Tokenization、Prefill、Decode 与采样 |
| Compute Backend | T-MAC / ARM64 NEON | 低比特查表计算及原生 CPU 执行 |
| Cache Management | KV Cache | 公共前缀匹配、状态保留与失效尾部裁剪 |
| Lifecycle Management | ArkTS + Native | 前后台资源保留、延迟释放与可选重新加载 |

**Core source files:**

- [HarmonyOS ArkTS Application](ohos/hap/entry/src/main/ets/pages/Index.ets)
- [Native N-API Bridge](ohos/hap/entry/src/main/cpp/napi_init.cpp)
- [HarmonyOS HAP Project](ohos/hap/)
- [llama.cpp / GGML Integration](3rdparty/llama.cpp/)

---

## Key Innovations

### 01 · Native Offline Inference on Memory-Constrained Edge Devices

**Full inference on real mobile hardware, without cloud dependency.**

玲珑核将 ArkTS、N-API 与 C++ 原生推理运行时集成于同一个 HAP 工程，支持用户通过系统文件选择器导入兼容 GGUF 模型，并在本地应用沙箱中完成模型加载及文本生成。

系统在 Native 层执行模型初始化、Tokenization、Prefill、Decode、采样及低比特计算，并通过异步回调将生成结果逐 Token 返回前端。高开销的计算任务留在底层推理运行时，应用层主要负责文件访问、用户交互和生命周期管理。

项目的核心推理链路在设备本地闭环运行，模型准备完成后的推理不依赖网络。这使系统能够直接服务真实手机端的边缘计算需求，而无需将移动设备仅作为远程模型的交互入口。

### 02 · T-HarmonyOS: Low-bit LUT Computing

**Reducing weight footprint and improving computation efficiency together.**

模型权重是端侧大语言模型最主要的资源开销之一。高精度权重不仅增加模型存储需求，也提高加载与推理过程中的内存访问成本。

玲珑核通过低比特模型表示缩小权重规模，并基于 T-MAC 的 Lookup Table（LUT）方法，将部分低比特混合精度运算转换为查表和累加操作，适配 ARM64 NEON 原生执行路径。

| Technical Layer | Implementation |
|---|---|
| Low-bit representation | 历史实验采用 i2 / 2.44 BPW 配置 |
| Lookup-table computing | T-MAC LUT |
| CPU execution | ARM64 NEON |
| Runtime integration | llama.cpp / GGML |
| Native application | ArkTS + N-API + C++ |

历史部署实验中，低比特模型文件约 965.21 MiB，对照 FP16 模型文件约 6.19 GiB，权重文件缩小至约六分之一。配合端侧计算路径，系统在历史 HarmonyOS 端到端配置对比中取得了显著的加载和生成性能改善。

**References:** [T-MAC — EuroSys 2025](https://doi.org/10.1145/3689031.3696099) · [Microsoft T-MAC](https://github.com/microsoft/T-MAC)

### 03 · Virtual Memory-assisted Model Loading

**Leveraging file-backed virtual memory for model weight access.**

针对大模型权重的加载与物理内存占用问题，系统在 Native 模型加载路径中提供可配置的 mmap 模式，并将应用层选项传递至 llama.cpp 模型加载器。

```cpp
llama_model_params mparams = llama_model_default_params();
mparams.use_mmap = use_mmap;
```

在后端与模型格式支持文件映射的条件下，mmap 将模型文件映射至进程虚拟地址空间，允许操作系统根据访问需求建立页面驻留，并按照其内存管理策略回收可回收的文件映射页面。只读权重可通过原始文件重新取得，减少不必要的独立权重复制需求。

```text
Local GGUF file
      |
      v
File-backed virtual address mapping
      |
      v
OS demand paging / page cache / reclamation
      |
      v
Native inference runtime
```

低比特权重与文件映射分别作用于权重规模和加载方式，为资源受限设备提供不同层次的内存优化能力。

当前实现为可配置的文件映射加载，实际页面驻留及回收由操作系统管理。其效果取决于后端、模型格式和系统环境；尚未将独立的推理感知主动预取、逐层换出或硬性内存预算控制作为已验证功能。

### 04 · Token-level KV Cache Prefix Reuse

**Reuse computed context instead of repeating identical work.**

除了模型权重，KV Cache 也是自回归推理的重要运行时状态。对于具有相同前缀的连续请求，重复处理整个 Prompt 会产生冗余计算和数据访问。

系统通过 Token ID 逐项匹配新请求与缓存序列，识别最长公共前缀，保留可复用的 KV 状态，裁剪不再匹配的尾部，并仅处理需要补充计算的部分。

```text
Cached:       [A] [B] [C] [D] [E] [F]
New prompt:   [A] [B] [C] [D] [E] [F] [G] [H]
              |----- Reused prefix -----| New
```

Pura 70 Pro 真机测试记录如下：

```text
kv chain: reused 6 of 6 prompt tokens
prefix chain kept, delta decoded

prompt eval time = 0.00 ms / 6 tokens

ttft = 1.32 ms
```

该结果验证了指定请求中的 KV Cache 完全前缀复用能力。1.32 ms 并非任意请求的通用首 Token 延迟，也不代表冷启动性能。前缀复用主要减少重复 Prefill，不等于 KV Cache 分配容量降低或物理内存换出。

### 05 · Lifecycle-aware Memory Management

**Keep the model when needed. Release it when idle.**

移动设备中的本地模型并非始终处于推理状态。长期保留已加载的权重和上下文会增加后台资源占用，而每次切换应用都立即销毁模型又会造成额外加载延迟。

玲珑核依据应用生命周期设计了延迟释放策略：前台维持推理能力，短时间后台保留模型和缓存；启用调度且后台持续约 60 秒、满足模型已加载和空闲等条件后释放相关资源；返回前台时根据配置决定是否重新加载。

```text
Foreground / Loaded
         |
         v
Enter Background
         |
         v
Delay Release
         |
  +------+-------+
  |              |
Return Early   Background >= 60s
  |              |
Keep Model     Check Conditions
Keep KV          |
                 v
           Release Runtime
                 |
                 v
           Optional Reload
```

该机制将资源管理与用户实际使用行为结合，在短时交互连续性和长期后台内存占用之间进行协调，并通过空闲条件检查避免不适当的资源销毁。

官方模拟器 A/B 实验中，启用策略后的进程 Total PSS 从前台 1370 MiB 降至后台约 70 秒时的 71 MiB，下降约 1299 MiB（94.8%）；关闭策略的对照组同期仍占用约 1356 MiB。

### Runtime Memory and Access Characteristics

玲珑核从模型权重、推理状态及应用生命周期三个维度分析端侧资源需求。系统对不同类型数据采用不同的管理方式，而非仅针对单项速度指标优化。

| Resource | Access characteristics | Current mechanism |
|---|---|---|
| Model weights | 在模型执行过程中反复读取，主要为只读数据 | 低比特表示、可配置 mmap 加载 |
| KV Cache | 随序列推进更新，注意力计算读取历史状态 | Token 级公共前缀复用、失效尾部裁剪 |
| Temporary tensors | Prefill / Decode 中的中间计算数据 | llama.cpp / GGML 原生运行时管理 |
| Model and context | 使用期间需要保留，长时间空闲时可释放 | 生命周期感知的延迟释放与可选重新加载 |

对于 I/O 开销，现有系统通过缩小权重文件、可选文件映射和短时后台保留降低部分模型加载及重复初始化成本。当前未提供独立异步预取与计算-I/O 重叠的消融实验，后续可在既有文件映射机制上进一步探索推理顺序感知的预读策略。

---

## Live Demonstration

### HarmonyOS 6.1 · HUAWEI Pura 70 Pro

<p align="center">
  <img src="assets/pura70-on-device-inference.gif"
       alt="鸿蒙玲珑核 Pura 70 Pro 真机端侧推理动态演示"
       width="340">
</p>

<p align="center">
  <em>Figure 2. HarmonyOS Native On-device Inference Demo — HUAWEI Pura 70 Pro</em>
</p>

系统已完成真实鸿蒙手机上的原生推理部署。用户能够在设备本地导入模型、完成加载、输入 Prompt 并实时查看生成文本。该演示所展示的核心推理过程由手机 Native 后端执行，不依赖远程推理 API。

### Real-device Verification Evidence

<p align="center">
  <a href="assets/6.png">
    <img src="assets/6.png"
         alt="鸿蒙玲珑核 Pura 70 Pro 最终 HAP 真机复测四宫格"
         width="1050">
  </a>
</p>

<p align="center">
  <em>Figure 3. Final HAP Verification — Loading, Generation, KV Reuse and Kernel Test</em>
</p>

| Verification Item | Observed Result |
|---|---|
| Local GGUF model | 约 966 MB |
| Model loading | **1.69 s** |
| First-round generation | **22.00 tokens/s** |
| Second-round generation | **22.38 tokens/s** |
| KV Cache reuse | **6 / 6 Prompt Tokens** |
| Specific full-prefix TTFT | **1.32 ms** |
| ARM64 kernel smoke test | **PASS** |

[Read the original real-device verification record](docs/verification/2026-09-30-device.md)

### Ubuntu · Native Inference Runtime

<p align="center">
  <img src="assets/ubuntu-native-inference.gif"
       alt="鸿蒙玲珑核 Ubuntu 原生推理运行动态演示"
       width="850">
</p>

<p align="center">
  <em>Figure 4. Ubuntu Native Inference Runtime Demonstration</em>
</p>

除鸿蒙真机外，项目保留 Ubuntu 环境下的 Native 推理演示，用于开发调试与底层运行时验证。

---

## Performance Evaluation

系统性能从真机推理效率、低比特部署成本、生命周期内存回收效果和实际设备内存观测四个方面评估，以体现边缘设备上的整体运行效果。

### A · Current Real-device Inference Performance

**Test Environment**

| Item | Configuration |
|---|---|
| Device | HUAWEI Pura 70 Pro |
| Model | HBN-AL00 |
| Operating System | HarmonyOS 6.1 |
| Test Date | 2026-09-30 |
| Model File | 约 966 MB T-MAC 兼容 GGUF |
| Execution | ARM64 CPU |
| Threads | 4 |
| Context Length | 1024 |
| Batch Size | 512 |
| Generation Length | 32 Tokens |
| Temperature | 0.8 |
| Top-k / Top-p | 40 / 0.95 |

**Measured Results**

| Metric | First Round | Second Round |
|---|---:|---:|
| Generation throughput | **22.00 tok/s** | **22.38 tok/s** |
| Average token latency | **45.46 ms/token** | **44.68 ms/token** |
| KV prefix reuse | — | **6/6 Tokens** |
| TTFT | — | **1.32 ms（特定完全命中）** |

模型加载耗时 **1.69 s**，进程峰值 VmHWM 记录为 **1395.1 MB**，ARM64 NEON 指定计算内核自测结果为 **PASS**。

<p align="center">
  <a href="assets/4.png">
    <img src="assets/4.png"
         alt="Pura 70 Pro 真机首轮与二轮生成吞吐和平均 Token 延迟"
         width="1050">
  </a>
</p>

<p align="center">
  <em>Figure 5. Real-device Generation Throughput and Per-token Latency</em>
</p>

该结果表明，在上述真机和模型配置下，系统能够依靠移动 CPU 实现约 22 tokens/s 的本地生成速度。前缀复用主要针对重复 Prefill，不将其单独归因为 Decode 吞吐提升。

### B · Historical Cross-platform Baseline

历史实验比较了 Android 与 HarmonyOS 环境中的低比特部署方案与 FP16 基线。低比特方案采用 i2 / 2.44 BPW，native llama.cpp 对照配置采用 FP16 / 16 BPW，因此属于完整部署配置之间的端到端比较。

<p align="center">
  <a href="2.png">
    <img src="2.png"
         alt="T-HarmonyOS 与 native llama.cpp 历史跨平台性能对比"
         width="1100">
  </a>
</p>

<p align="center">
  <em>Figure 6. Historical Android and HarmonyOS End-to-end Baselines</em>
</p>

#### Historical Benchmark Results

| Metric | Android Low-bit | Android FP16 | HarmonyOS Low-bit | HarmonyOS FP16 |
|---|---:|---:|---:|---:|
| Model Loading (s) | 2.03 | 15.91 | 0.53 | 117.41 |
| Prompt Throughput (tok/s) | 4.17 | 1.64 | 8.87 | 0.07 |
| Token Generation (tok/s) | 3.92 | 1.57 | 6.90 | 0.04 |
| Fixed-length Generation (s) | 32.88 | 82.36 | 18.64 | 1812.26 |

#### Historical HarmonyOS Configuration Comparison

| Metric | Reported Ratio |
|---|---:|
| Model loading time ratio | **≈ 222×** |
| Prompt throughput ratio | **≈ 127×** |
| Token generation throughput ratio | **≈ 173×** |
| Fixed-length generation time ratio | **≈ 97×** |
| Model weight size ratio | **≈ 6.6×** |

低比特模型文件约 965.21 MiB，FP16 模型文件约 6.19 GiB。历史实验展示了模型表示、计算路径和端侧部署配置协同优化的潜力。

### C · Lifecycle-aware Memory Management

在官方 Pura X View 模拟器上，使用相同模型及约 70 秒的后台时长，比较开启与关闭生命周期调度策略的进程 Total PSS。

<p align="center">
  <a href="assets/3.png">
    <img src="assets/3.png"
         alt="鸿蒙玲珑核官方模拟器生命周期调度 A/B 内存对比"
         width="1080">
  </a>
</p>

<p align="center">
  <em>Figure 7. Lifecycle Scheduling A/B — Official Pura X View Emulator</em>
</p>

#### Emulator Memory Results

| Lifecycle Stage | Scheduling Enabled | Scheduling Disabled |
|---|---:|---:|
| Foreground loaded | 1370 MiB | 1360 MiB |
| Background ≈ 70 s | **71 MiB** | **1356 MiB** |
| Resumed foreground | 1364 MiB | 1356 MiB |

开启策略后，前台至后台测量差值达到 **1299 MiB**，降幅约 **94.8%**。重新进入前台后，资源占用可随模型重新加载恢复。该实验说明在指定模拟器条件下，生命周期管理能有效减少长期空闲状态的进程内存占用。

[Read the emulator A/B verification record](docs/verification/2026-09-30-comparison.md)

### D · Real-device Background Memory Observations

<p align="center">
  <a href="assets/5.png">
    <img src="assets/5.png"
         alt="Pura 70 Pro 真机前后台 Native Heap PSS 观测"
         width="1050">
  </a>
</p>

<p align="center">
  <em>Figure 8. Real-device Native Heap PSS across Lifecycle Stages</em>
</p>

| Observation | Native Heap PSS |
|---|---:|
| Foreground loaded | 1328 MB |
| Background 9 s | 1327 MB |
| Background 30 s | **649 MB** |
| Resumed foreground | 652 MB |

---

## Quick Start

### 1. Prerequisites

| Requirement | Description |
|---|---|
| Development IDE | DevEco Studio |
| Target Platform | HarmonyOS NEXT / compatible HarmonyOS environment |
| Native Toolchain | 匹配项目的 HarmonyOS SDK / NDK |
| Target ABI | `arm64-v8a`；部分模拟器使用 `x86_64` |
| Runtime Dependencies | 仓库配套的 llama.cpp / GGML 及 T-MAC 依赖 |
| Model | 当前计算后端兼容的 GGUF 模型 |
| Signing | 目标设备所需的 HAP 签名配置 |

### 2. Obtain the Source

```bash
git clone -b openatom-2026-linglong https://github.com/imperson123/Hongmeng-LinglongCore.git
cd Hongmeng-LinglongCore
```

### 3. Open the HarmonyOS Project

使用 DevEco Studio 打开 `ohos/hap/`，完成工程同步，并检查 SDK / NDK 版本、原生静态库、头文件、目标 ABI 与应用签名配置。随后构建并运行 `entry` 模块。

不要仅复制 `ohos/hap/` 子目录：构建可能依赖仓库其他位置的头文件、静态库及低比特计算后端。

[HarmonyOS HAP README](ohos/hap/README.md)

### 4. Import a Compatible GGUF Model

进入应用的模型页面，使用系统文件选择器导入模型。应用将模型复制至本地沙箱并通过原生接口加载。可依据当前构建提供的配置选择 mmap 加载模式。

并非任意 GGUF 模型都兼容当前计算路径。请检查模型量化格式、文件完整性、ABI 和可用存储空间，并保留模型原文件备份。预览版 HAP 不包含模型权重。

### 5. Run Local Inference

进入对话页面输入 Prompt 并启动生成。模型准备完成后，可以在断网环境中验证本地文本生成。

```text
Prompt → Tokenizer → KV Prefix Matching → Prefill / Decode
       → T-HarmonyOS Compute Backend → Streaming Token Output
```

### 6. Inspect Runtime Logs

可使用 HarmonyOS 日志工具观察模型加载、Prefill / Decode、生成吞吐、KV 前缀命中、原生计算内核测试以及应用前后台状态变化。

---

## Repository Guide

```text
Hongmeng-LinglongCore/
├── README.md
├── CMakeLists.txt
├── ohos/
│   ├── hap/                # HarmonyOS 原生应用
│   └── sa/                 # 实验性 SystemAbility 原型
├── 3rdparty/
│   └── llama.cpp/          # 推理运行时
├── include/
│   └── t-mac/              # T-MAC 头文件
├── python/
│   └── t_mac/              # 计算及模型处理代码
├── assets/                 # 演示与实验图表
├── docs/                   # 工程与实验文档
│   └── verification/       # 真机及模拟器验证记录
├── tests/                  # 测试代码
└── LICENSE
```

## Documentation

| Document | Description |
|---|---|
| [HarmonyOS HAP Guide](ohos/hap/README.md) | 原生应用工程与构建说明 |
| [Real-device Verification](docs/verification/2026-09-30-device.md) | Pura 70 Pro 真机复测 |
| [Emulator A/B Verification](docs/verification/2026-09-30-comparison.md) | 生命周期调度对照实验 |
| [Known Issues](docs/KNOWN_ISSUES.md) | 工程与兼容性限制 |
| [Third-party Provenance](docs/THIRD_PARTY.md) | 第三方依赖来源及许可 |
| [Migration Notes](docs/MIGRATION.md) | 仓库迁移与历史记录 |

---

## Reproducibility and Current Limitations

| Capability | Evidence / Status |
|---|---|
| 鸿蒙原生离线文本推理 | 已落地，拥有真机 HAP 运行验证记录 |
| 低比特模型部署及 CPU 推理 | 已完成真机适配，积累多组性能对比实验数据 |
| mmap 文件映射选项 | 已实现应用层与 Native 侧加载接口，具备文件映射加载能力 |
| KV Cache 完全前缀复用 | 逻辑完备，Native 日志可查，支持真机稳定复现验证 |
| ARM64 NEON 内核 | 完成指定张量形状下的单元自测，算子功能可用 |
| 生命周期感知内存管理 | 依托官方模拟器完成 A/B 对照实验 |
| 真机后台内存变化 | 已搭建真机观测链路，采集得到完整内存时序数据 |

当前版本以真实边缘设备上的可运行性、低比特推理效率和资源管理为主要目标。对于硬性内存预算下的持续推理、模型权重的精细驻留控制及 I/O 与计算重叠，仍可在现有系统基础上进一步开展研究。

---

## Open Source and Achievements

鸿蒙玲珑核团队持续关注边缘智能、开源鸿蒙、低比特大模型推理与系统资源管理。团队曾在第三届开放原子大赛基于开源鸿蒙的 AI 应用赛道获得**全国总冠军**，并持续推进原生端侧推理系统的开发与开源实践。

团队也以独立项目 CachePilot 参与 CCF 开源创新大赛，开展大语言模型 KV Cache 相关系统研究。

**GitHub:** https://github.com/imperson123/Hongmeng-LinglongCore

**Gitee Mirror:** https://gitee.com/zheng-lihui-jie/Hongmeng-LinglongCore

---

## Contributing

Contributions are welcome!

欢迎通过 Issue、Pull Request 和技术讨论参与项目维护，尤其欢迎鸿蒙原生适配、低比特计算、GGUF 模型加载、内存映射与访问行为分析、KV Cache 管理、生命周期策略及性能实验复现方面的贡献。

建议从默认分支创建独立工作分支，明确修改范围、实现内容及验证方式，并在 PR 中记录实际执行的测试和仍未解决的限制。涉及第三方代码时，请明确上游来源与许可证边界。

---

## Research Foundations and Acknowledgments

### T-MAC

*T-MAC: CPU Renaissance via Table Lookup for Low-Bit LLM Deployment on Edge.* EuroSys 2025.

- DOI: https://doi.org/10.1145/3689031.3696099
- Repository: https://github.com/microsoft/T-MAC

### llama.cpp / GGML

- https://github.com/ggml-org/llama.cpp
- https://github.com/ggml-org/ggml

### Related Research

*FlexInfer: Breaking Memory Constraint via Flexible and Efficient Offloading for On-Device LLM Inference.* EuroMLSys 2025.

感谢相关开源社区与研究团队提供的计算后端和推理运行时基础，感谢指导老师对项目研究与工程实践的支持。

第三方源码、预编译组件及许可边界参见 [Third-party Provenance](docs/THIRD_PARTY.md)。

---

## License

本项目自主研发的源代码采用 Apache License 2.0 开源协议。

本项目此前依据 MIT License 发布的版本继续保留其原有授权，详见 LICENSE-MIT。

项目自主创作的技术文档及参赛展示材料采用 CC BY-SA 4.0 协议。

第三方开源组件、模型权重及相关资源继续遵循各自的原始许可证和版权声明。

---

<p align="center">
  <strong>鸿蒙玲珑核 · Hongmeng Linglong Core</strong>
</p>

<p align="center">
  <em>Edge Intelligence · Low-bit Computing · Virtual Memory · KV Cache · Offline Inference</em>
</p>

<p align="center">
  <strong>让大模型挣脱云端，让智能扎根终端。</strong>
</p>
