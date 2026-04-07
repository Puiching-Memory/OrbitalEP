# OrbitalEP 项目计划书

**目标版本：顶级系统论文投稿 + 高含金量求职项目**

---

# 1. 一句话定义

OrbitalEP 的目标不是单独做一个“太空版 NCCL”或“卫星版 vLLM”，而是构建一个**可评审、可复现、可复用的卫星联络仿真与实验平台**，并在其上实现一个**面向间歇链路和时变拓扑的 MoE Expert Parallel 推理运行时**。

更准确地说，这个项目应该有两个同等重要的成果：

1. 一个开源的、可用于论文 artifact 的卫星 contact-aware 通信仿真系统
2. 一个在该系统上验证的 MoE expert-parallel 通信与调度运行时

如果只做后者，论文会显得“系统边界不扎实”；如果只做前者，求职亮点又不够集中。  
**最强的路线是把“仿真系统”做成研究底座，把“OrbitalEP 运行时”做成核心算法与系统贡献。**

---

# 2. 项目总目标

## 2.1 论文目标

以顶级系统会议或网络系统会议为目标，形成一篇完整论文，主张如下：

> 在卫星网络这种高时延、带宽受限、间歇连接、拓扑时变的环境中，传统 MoE expert-parallel 推理依赖的数据中心 all-to-all 假设会明显失效；通过 contact-aware dispatch、window-batched communication、redundant hot experts 和 degraded inference 等机制，可以在尽量保留主流 MoE serving 语义的前提下，显著提升推理完成率、deadline hit rate 和链路利用效率。

## 2.2 求职目标

把这个项目建设成一个足够强的开源系统作品，让它能同时证明你具备以下能力：

- LLM systems / vLLM / MoE serving 理解
- distributed systems 与 runtime 设计能力
- network systems / satellite networking / DTN 场景建模能力
- reproducible research 与 benchmark 设计能力
- 工程落地能力，包括开源代码、文档、实验脚本和可重复运行结果

---

# 3. 论文与求职的统一叙事

这个项目最应该避免的，是把自己写成一个“概念很大但边界模糊”的想法。  
正确叙事应该是：

## 3.1 对论文评审的叙事

- 主流 MoE expert parallel 在数据中心网络环境表现良好
- 但在卫星式间歇网络上缺少可复现实验平台和系统化研究
- 现有工作多关注星座路由、satcom 仿真、DTN 或边缘计算，但缺少面向 LLM MoE expert communication 的系统设计
- 本文提供：
  - 一个开放、可复用的 contact-aware satellite communication/emulation stack
  - 一个基于该平台实现的 OrbitalEP runtime
  - 一套实验和基准，量化在不同链路条件下的性能收益与代价

## 3.2 对招聘方的叙事

- 我没有停留在“做个 demo”
- 我把一个真实主流栈中的困难问题拆成了：
  - 仿真层
  - 调度层
  - 通信层
  - 实验评估层
- 我构建了别人可以重复使用的研究基础设施
- 我在这个基础设施上验证了一个有工程意义的新 runtime

这会让项目既像论文，也像你未来能接手复杂系统工作的证明。

---

# 4. 项目重新定义

建议把项目拆成两个子系统，并在仓库结构、论文结构和里程碑上并列对待。

## 4.1 子系统 A：OrbitalContactSim

这是论文可评审性的根基。

目标：

- 生成可信的卫星 contact plan 与 link availability
- 支持不同拓扑、链路预算和接触窗口设置
- 为 OrbitalEP 和其他未来工作提供复用接口
- 能输出 reviewer 可接受的实验配置、日志和复现实验脚本

定位：

- 不是重复造一个完整 ns-3 / OpenSAND / Orekit
- 而是做一个**统一的 contact-aware 仿真与实验编排层**
- 把轨道/可见性、网络时延/带宽/中断、应用负载接起来

## 4.2 子系统 B：OrbitalEP

这是论文的核心系统创新。

目标：

- 扩展主流 MoE expert-parallel serving 到卫星式网络条件
- 保持尽可能接近 vLLM / DeepEP 类 expert dispatch-combine 工作流
- 在极端网络条件下提供更好的可用性与性能

定位：

- 不是重写完整推理框架
- 不是先做训练
- 是一个 runtime/backend 层的系统创新

---

# 5. 研究问题

论文层面建议聚焦 3 个研究问题，不要更多。

## RQ1

在卫星式时变、间歇、高时延网络下，现有数据中心导向的 MoE expert-parallel dispatch/combine 会退化到什么程度？

## RQ2

哪些最小化的网络感知机制，能够在尽量保留现有 MoE serving 语义的同时，显著改善推理结果？

## RQ3

是否可以构建一个可复用、可审稿、可 artifact 化的卫星联络仿真系统，使得这类 LLM-over-satellite 问题可以被标准化评测？

这 3 个问题对应论文的三段式贡献：

- 现象量化
- 系统设计
- 研究基础设施

---

# 6. 核心假设

## H1

直接沿用 naive all-to-all expert dispatch 在卫星网络上会造成高 tail latency、低完成率和显著链路浪费。

## H2

只要引入少量 contact-aware 机制，而不是完全重写模型语义，就能明显改善系统表现。

## H3

对 reviewer 和后续研究者来说，一个可开源复用的卫星 contact-aware 仿真系统，本身就是有价值的系统贡献，而不是“实验脚手架”。

---

# 7. 论文贡献设计

这份计划书建议把最后的贡献点收敛成下面 4 条。

## C1. 问题定义

首次系统化定义并量化 **MoE expert-parallel inference under intermittent satellite networks** 的问题设定。

## C2. 仿真与实验平台

提出一个开源、可复用的 **OrbitalContactSim**，统一处理：

- contact plan generation
- time-varying link modeling
- network event replay
- workload-level experiment orchestration

## C3. OrbitalEP Runtime

设计并实现一个 contact-aware expert communication runtime，包括：

- contact-aware dispatch
- window-batched all-to-all
- redundant hot experts
- degraded inference fallback
- retry / resume / partial completion

## C4. 系统评测

基于统一平台进行系统化 benchmark，展示：

- naive EP 的退化边界
- OrbitalEP 的性能改善
- 机制之间的 tradeoff

---

# 8. 不做什么

为了保证顶级论文和求职项目都能成立，必须明确边界。

## 第一阶段不做

- 不做训练
- 不做真实卫星部署
- 不做全栈 PHY/MAC 精确仿真
- 不做从零实现完整 DeepEP 级 CUDA 内核
- 不做过度复杂的轨道力学建模

## 原因

- 训练会让问题空间膨胀到难以收敛
- 真卫星部署不是论文成立的必要条件
- PHY/MAC 过细会稀释系统贡献
- CUDA 内核优化不是第一版最关键的 novelty

---

# 9. 顶刊导向的项目形态

如果目标是顶级系统论文，这个项目应更接近“系统论文 + artifact”，而不是“工程文档 + benchmark 图”。

## 9.1 论文更像什么

- 一个网络系统或分布式系统论文
- 带有 LLM serving 工作负载
- 带有卫星 contact-aware 场景建模
- 强调系统设计、实验可重复、评测严谨

## 9.2 不应写成什么

- 不要写成“我们想象了未来太空大模型会怎样”
- 不要写成“做了一个卫星版 LLM demo”
- 不要写成“我们只是把延迟调大后跑一下 MoE”

## 9.3 更好的论文标题方向

- OrbitalEP: Contact-Aware Expert Parallel Inference for MoE Serving over Intermittent Satellite Networks
- OrbitalContactSim: A Reproducible Contact-Aware Benchmarking Platform for LLM Inference over Satellite Networks
- OrbitalEP: Extending MoE Expert Parallelism Beyond Datacenter Networks

---

# 10. 求职导向的项目形态

从招聘角度，这个项目要做到“三层都能讲”。

## 10.1 面向研究型岗位

你可以讲：

- 如何定义问题
- 如何设计实验
- 如何保证 reproducibility
- 如何做 ablation 和 baseline

## 10.2 面向系统工程岗位

你可以讲：

- 如何拆分 runtime / control plane / simulator
- 如何设计接口和模块边界
- 如何处理时变网络下的调度和失败恢复

## 10.3 面向 LLM infrastructure 岗位

你可以讲：

- vLLM expert parallel 的现有路径
- all-to-all 在 MoE 中的瓶颈
- 为什么网络条件改变会破坏现有假设
- 你如何最小侵入地扩展主流 serving 栈

---

# 11. 总体系统架构

## 11.1 分层结构

```text
Workload Layer
  └─ vLLM / mock MoE inference workloads

OrbitalEP Runtime Layer
  ├─ dispatch
  ├─ combine
  ├─ scheduler
  ├─ fallback
  └─ retry/resume

OrbitalContactSim Layer
  ├─ orbit/contact generator
  ├─ link model
  ├─ topology timeline
  ├─ event engine
  └─ experiment harness

External Adapters
  ├─ Orekit / precomputed contact windows
  ├─ Hypatia / OpenSN / ns-3 style traces
  └─ DTN/contact-plan export
```

## 11.2 关键设计原则

- 模块解耦
- 参数可配置
- 日志与结果可追溯
- baseline 易复现
- 可单机运行，也可分布式扩展

---

# 12. OrbitalContactSim 规划

这是新计划中最重要的补充。

## 12.1 设计目标

- 支持卫星-卫星和卫星-地面 contact windows
- 支持带宽、传播时延、中断、可达性变化
- 输出统一格式的 time-indexed contact plan
- 支持 deterministic replay
- 支持 workload-level benchmarking

## 12.2 推荐定位

OrbitalContactSim 不应试图替代 Orekit、OpenSAND 或 Hypatia，而应承担如下角色：

- 统一输入接口
- 统一时间轴
- 统一事件格式
- 统一配置与实验输出

## 12.3 主要输入

- 星座配置
- 地面站配置
- 轨道参数或预计算 trace
- 链路预算配置
- 业务工作负载配置
- 仿真随机种子

## 12.4 主要输出

- contact timeline
- link-state timeline
- per-flow logs
- expert dispatch/combine traces
- metrics summary
- artifact-friendly experiment bundle

## 12.5 最低可发表要求

- 能清楚描述时间推进机制
- 能 deterministic replay
- 能导出机器可读日志
- 能从配置文件一键重现实验
- 能与 OrbitalEP 以稳定接口耦合

---

# 13. OrbitalEP Runtime 规划

## 13.1 基本目标

在尽量保持主流 expert-parallel 推理流程的前提下，为 dispatch/combine 增加卫星网络适应能力。

## 13.2 核心机制

### 1. Contact-Aware Dispatch

在选择远端 expert 时，同时考虑：

- 当前可达性
- 窗口剩余时间
- 预计排队时延
- 数据大小
- 请求 deadline

### 2. Window-Batched Communication

把 expert dispatch/combine 从“立即发”变成“按时间窗口和链路条件聚合后发”。

### 3. Redundant Hot Experts

对高频专家做副本或缓存，以降低远端依赖比例。

### 4. Degraded Inference

远端 expert 不可达时，允许：

- 本地替代 expert
- 次优 expert
- 降级路径

### 5. Retry / Resume / Partial Completion

让系统在链路中断或窗口结束后能继续，而不是整次请求直接失败。

## 13.3 保持主流语义

你的目标不是重新定义 MoE，而是：

- 尽可能保留 router -> dispatch -> expert -> combine 这个主干
- 在通信层和调度层引入网络感知能力

这对论文和求职都重要，因为它说明你的方案与现有主流系统栈是兼容的。

---

# 14. 基线与对照组

论文最容易被挑刺的地方就是 baseline 不够严谨，所以要尽早规划。

## Baseline A

`Naive EP`

- 不感知 contact window
- 不做冗余 expert
- 不做 fallback
- 尽量模仿数据中心 all-to-all 语义

## Baseline B

`Local-Only`

- 完全不依赖远端 expert
- 所有请求本地完成或直接降级

## Baseline C

`Static Replication`

- 固定副本策略
- 无动态调度

## OrbitalEP

- Contact-aware dispatch
- Window batching
- Redundant hot experts
- Fallback
- Resume

如果时间允许，再加一个 ablation 组：

- 只开 dispatch
- 只开 redundancy
- 只开 fallback

---

# 15. 实验设计

## 15.1 实验目标

实验必须能回答下列问题：

- naive EP 在什么网络条件下会失效
- OrbitalEP 的收益来自哪些机制
- 不同链路条件下收益是否稳定
- 代价是什么

## 15.2 场景维度

- 卫星数量
- expert 分布策略
- 地面站数量
- contact window 密度
- 时延水平
- 带宽水平
- 丢包与中断概率
- 请求到达率
- token length / sequence length

## 15.3 工作负载维度

- toy MoE
- 中小型真实 MoE 推理 workload
- 不同 expert 热点分布
- 不同 deadline 类型请求

## 15.4 关键指标

- request completion rate
- deadline hit rate
- TTFT
- end-to-end latency
- tail latency
- tokens/sec
- remote expert success ratio
- transmitted bytes
- bandwidth efficiency
- queue backlog
- fallback rate

## 15.5 Ablation

- 去掉 contact-aware dispatch
- 去掉 redundant experts
- 去掉 degraded inference
- 去掉 batching
- 去掉 retry/resume

---

# 16. 可复现性与 artifact 设计

如果目标是同行可评审，这部分不能事后补。

## 16.1 仓库必须包含

- 完整环境说明
- 一键运行脚本
- 基准配置文件
- 固定随机种子
- 图表生成脚本
- 原始结果格式定义

## 16.2 每个实验必须可追踪

- 使用的配置
- commit id
- 运行时间
- 参数版本
- 生成的日志与图

## 16.3 artifact 目标

至少做到：

- 审稿人能够在单机上运行 toy 配置
- 审稿人能够复现论文中的关键曲线
- 社区可以拿 OrbitalContactSim 去跑别的 workload

这会让项目的“论文价值”明显上升。

---

# 17. 开源发布策略

建议把代码和文档一开始就按“开源系统项目”组织，而不是写完论文再整理。

## 17.1 仓库结构建议

```text
orbital-ep/
├─ README.md
├─ LICENSE
├─ docs/
│  ├─ vision.md
│  ├─ architecture.md
│  ├─ simulator.md
│  ├─ runtime.md
│  ├─ experiments.md
│  └─ artifact.md
├─ configs/
│  ├─ constellations/
│  ├─ contacts/
│  ├─ workloads/
│  └─ experiments/
├─ orbital_contact_sim/
│  ├─ timeline.py
│  ├─ contact_plan.py
│  ├─ topology.py
│  ├─ link_model.py
│  ├─ events.py
│  ├─ replay.py
│  └─ exporters.py
├─ orbital_ep/
│  ├─ backend.py
│  ├─ dispatcher.py
│  ├─ combiner.py
│  ├─ scheduler.py
│  ├─ replication.py
│  ├─ fallback.py
│  └─ retry.py
├─ integration/
│  ├─ mock_moe_runner.py
│  ├─ vllm_adapter.py
│  └─ trace_adapter.py
├─ benchmarks/
│  ├─ run_baselines.py
│  ├─ run_orbital_ep.py
│  ├─ collect_metrics.py
│  └─ plot_results.py
├─ scripts/
│  ├─ setup_env.sh
│  ├─ run_artifact.sh
│  └─ reproduce_main_figures.sh
└─ tests/
```

## 17.2 文档策略

至少要有：

- 项目愿景
- 系统架构
- ContactSim 设计说明
- OrbitalEP 设计说明
- 实验复现手册
- 贡献指南

---

# 18. 里程碑重排

原来的 6 周计划太偏 demo，顶刊导向建议改成 4 个阶段。

## Phase 0: 问题定型与文献映射

目标：

- 固定论文问题表述
- 固定系统边界
- 固定 baseline 列表
- 明确实验变量

产出：

- 1 页 problem statement
- 1 页 related-system map
- 1 页 evaluation plan

## Phase 1: OrbitalContactSim MVP

目标：

- 先把 contact-aware 仿真底座做出来

最低要求：

- contact timeline
- link-state timeline
- deterministic replay
- config-driven experiments

产出：

- 可运行 simulator
- toy traces
- 最小 benchmark harness

## Phase 2: OrbitalEP MVP

目标：

- 在模拟环境里跑通 baseline 和 OrbitalEP

最低要求：

- naive EP
- local-only
- contact-aware dispatch
- basic fallback

产出：

- 第一版结果图
- 第一版 ablation

## Phase 3: 论文化与开源化

目标：

- 补齐 artifact、文档、实验矩阵和图表

产出：

- 论文初稿
- artifact 包
- 可公开 GitHub 仓库
- README 和实验复现脚本

---

# 19. 12 周执行版时间表

## 第 1-2 周

- 固定问题定义
- 梳理现有 MoE EP 路径
- 确定 ContactSim 的最小接口
- 设计实验配置格式

## 第 3-4 周

- 实现 ContactSim MVP
- 支持 contact plan、link model、event replay
- 建立日志和 metrics 管线

## 第 5-6 周

- 实现 `Naive EP` 和 `Local-Only` baseline
- 接通 toy MoE workload
- 跑出第一版退化曲线

## 第 7-8 周

- 实现 contact-aware dispatch
- 实现 batching 和 fallback
- 补齐队列与失败恢复

## 第 9-10 周

- 做 replication / redundancy
- 完成 ablation
- 扩充场景和工作负载

## 第 11 周

- 固定主实验
- 生成图表
- 整理 artifact

## 第 12 周

- 写论文初稿
- 写 README
- 写简历与项目描述

---

# 20. 顶刊论文结构草案

建议你在做项目的同时，就按论文结构组织材料。

## Abstract

- 问题背景
- 挑战
- 核心方法
- 主要结果

## 1. Introduction

- 为什么 MoE EP 很重要
- 为什么卫星网络会破坏现有假设
- 为什么缺少统一评测平台
- 贡献列表

## 2. Background and Motivation

- vLLM / DeepEP 式 expert communication
- 卫星网络约束
- 现有系统空白

## 3. Problem Setting

- 网络模型
- 工作负载模型
- 目标指标

## 4. OrbitalContactSim

- 设计目标
- 架构
- 接口
- replay 与 reproducibility

## 5. OrbitalEP

- 运行时设计
- 关键机制
- 失败处理

## 6. Evaluation

- 实验设置
- baseline
- 主结果
- ablation
- sensitivity study

## 7. Discussion

- 局限性
- 对真实部署的启发

## 8. Related Work

- satellite network emulation
- DTN
- MoE serving
- expert communication

## 9. Conclusion

---

# 21. 风险与降级策略

顶刊导向最怕“做太多，最后每块都不够强”，所以要提前设计降级路线。

## 风险 1

真实 vLLM 集成难度过高

降级策略：

- 先做 mock MoE runtime
- 保留 vLLM adapter 作为第二阶段成果

## 风险 2

卫星仿真系统做得过重

降级策略：

- ContactSim 只保留 contact plan、link-state 和 replay
- 不碰过细 PHY/MAC

## 风险 3

结果不够显著

降级策略：

- 强化 problem characterization
- 把 ContactSim 本身的复用性做成贡献点
- 补足 ablation 和失效边界分析

## 风险 4

工作量过大导致开源质量差

降级策略：

- 优先保证：
  - 核心代码可运行
  - 主实验可复现
  - 文档完整

---

# 22. 最终成果清单

如果项目顺利，最终应该沉淀出下面这些成果。

## 论文成果

- 1 篇完整论文
- 1 套 artifact
- 1 套可复现实验脚本

## 开源成果

- OrbitalContactSim
- OrbitalEP runtime
- benchmark configs
- plotting scripts

## 求职成果

- GitHub 仓库
- README 演示图
- 系统架构图
- 2 到 3 张关键结果图
- 简历 bullet points

---

# 23. 简历描述建议

## 中文版

- 设计并实现了一个面向卫星间歇链路的 MoE Expert Parallel 推理运行时，在统一的卫星联络仿真平台上验证了 contact-aware dispatch、冗余专家与降级推理策略对完成率、时延和带宽效率的提升。
- 构建了可复现、可复用的卫星通信联络仿真系统，支持 contact timeline、link-state replay、统一配置和 benchmark artifact，用于系统化评测 LLM over satellite 的推理行为。

## 英文版

- Built **OrbitalEP**, a contact-aware expert-parallel runtime for MoE LLM inference over intermittent satellite-like networks, introducing dispatch, redundancy, and fallback mechanisms to improve completion rate and latency under disruption.
- Developed **OrbitalContactSim**, a reproducible open-source benchmarking platform for satellite contact-aware communication experiments, enabling deterministic replay, config-driven evaluation, and artifact-ready result generation.

---

# 24. 当前最推荐的执行顺序

如果只选一个最稳的路径，我建议是：

1. 先做 `OrbitalContactSim MVP`
2. 再做 `Naive EP` 与 `Local-Only` baseline
3. 然后做 `OrbitalEP` 的 2 个核心机制：
   - contact-aware dispatch
   - degraded inference fallback
4. 最后再加：
   - redundant hot experts
   - 更真实的 vLLM adapter

原因很简单：

- 没有可信仿真平台，论文不稳
- 没有 baseline，结果不成立
- 没有 runtime 创新，项目不够锋利

这个顺序最适合同时兼顾顶刊发表和求职价值。

---

# 25. 下一步建议

计划书更新完成后，最值得立刻做的不是写代码，而是先补 3 个短文档：

1. `problem-statement.md`
2. `evaluation-plan.md`
3. `simulator-interface.md`

这 3 个文件会决定后面整个项目是否能收敛成一篇强论文，而不是慢慢长成一个边界不清的工程实验。
