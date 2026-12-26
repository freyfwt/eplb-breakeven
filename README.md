# EPLB 生效拐点互动指南 (`eplb-breakeven`)

面向 MoE Wide-EP（大专家并行）推理系统的 **EPLB（Expert Parallelism Load Balancing）生效拐点理论建模与互动计算器**。

- **在线访问**：[https://freyfwt.github.io/eplb-breakeven/](https://freyfwt.github.io/eplb-breakeven/)
- **返回主站**：[https://freyfwt.github.io/](https://freyfwt.github.io/)

## 核心内容

1. **00 · 核心结论与符号速查**：给出单卡单步有效 Token 临界公式 $B_{\text{loc,crit}} = \dfrac{(E/\text{EP} + r) \cdot M_{\text{ridge}}}{\rho_0 \cdot k}$，明确区分 P 节点（未命中 Prefix Cache 序列长度）与 D 节点（并发 × 投机验证长度）口径。
2. **01 · 30 秒物理直觉动画**：交互式 4 卡同步屏障竞速演示，直观呈现低负载访存底板负收益 → 拐点打平 → 高负载削峰反超三阶段。
3. **02 · Roofline 拐点相图**：动态绘制 `No EPLB` vs `EPLB` 最慢卡耗时折线与交叉点，支持切换超节点高带宽（算力墙主导）与跨机 RoCE 低带宽（通信 Incast 提前触发）。
4. **03 · 交互式拐点计算器**：芯片（`Ascend 950DT / 950PR / 910C / NVIDIA H200`）、量化（`W4A8INT / W8A8INT / W4A4MXFP / W4A8MXFP / W8A8MXFP / BF16`）、2026 前沿开源 MoE 预设（`GLM-5.4 / Tencent Hy4 / DeepSeek-V4.1-Flash / DeepSeek-V4-Pro / Qwen3.8-2.4T / Mistral 5 Flash / Kimi-K3.1-Pro`）与 `ep_size` 全解耦，全子项可手改，支持一键复制 Python 速算函数与 Markdown 判定摘要。
5. **04 · 三步闭式推导与口径防坑**：含 `专家级峰均比 ρ_exp` vs `卡级峰均比 ρ₀` 互动可视化。
6. **05 · 实机经验反验与避坑清单**：对齐社区常见经验红线，并归纳有效算存比、HBM 显存上限、动态迁移回本周期与 Amdahl 稀释四项工程边界。

## 本地离线使用

本仓库 `index.html` 为零外部依赖单文件，下载后可直接双击通过 `file://` 离线打开。
