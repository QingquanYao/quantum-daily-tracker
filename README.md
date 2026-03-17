# ⚛️ quantum-daily-tracker

<p align="center">
  <img src="./assets/quantum-mascot-banner.svg" alt="quantum daily tracker banner" width="100%" />
</p>

<p align="center">
  <b>每天自动追踪量子论文，筛选重点成果，生成中文笔记、每日速览和 Dashboard。</b>
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/OpenClaw-Skill-7C3AED?style=flat-square">
  <img alt="Focus" src="https://img.shields.io/badge/Focus-Quantum%20Papers-0EA5E9?style=flat-square">
  <img alt="Output" src="https://img.shields.io/badge/Output-Daily%20Digest%20%26%20Notes-10B981?style=flat-square">
  <img alt="Language" src="https://img.shields.io/badge/Language-ZH--CN-F59E0B?style=flat-square">
</p>

---

## ✨ 它能做什么

`quantum-daily-tracker` 是一个面向 **量子科技研究追踪** 的 Agent Skill。

它会自动：

- 订阅 arXiv / Nature / Science / APS 等来源
- 聚焦量子计算、量子网络、量子纠错、量子光学等方向
- 从海量论文里筛出更值得看的内容
- 生成中文论文笔记
- 生成「今日速览」
- 更新一个持续滚动的 Dashboard
- 支持定时任务和补跑漏掉日期

如果你不想每天自己刷 RSS、看标题、再手动整理笔记，这个 skill 就是替你干这个活的。

---

## 🎯 适合谁

- 想持续追踪量子科技论文的人
- 做离子阱 / 超导 / 中性原子 / 量子网络 / 量子纠错研究的人
- 想把“论文收集 → 筛选 → 摘要 → 笔记 → Dashboard”串成自动流程的人
- 想让 OpenClaw 每天定时输出一份可读中文速览的人

---

## 🧠 触发场景

这个 skill 适合在这些情况下调用：

1. **每天定时跑一次量子论文追踪**
2. **用户手动要求更新今天/最近几天论文**
3. **补抓漏掉的日期**
4. **把论文追踪结果整理成结构化中文笔记**
5. **更新 Dashboard 供持续浏览**

---

## 🗂️ 输出长什么样

运行后通常会生成这些内容：

```text
quantum-tracker/
├─ Dashboard.md                # 7天滚动总览
├─ last-run.txt                # 上次执行时间
├─ papers/
│  └─ YYYY-MM-DD.md            # 每日速览
└─ Papers/
   ├─ arXiv/
   ├─ Nature/
   ├─ PRL/
   └─ ...
```

你最终得到的不是一堆链接，而是：

- **能快速浏览的日报**
- **能长期沉淀的论文笔记**
- **能回看趋势的 Dashboard**

---

## 🔬 重点追踪方向

- 量子计算硬件（离子阱 / 超导 / 中性原子 / 光子 / 硅基）
- 量子算法与架构
- 量子误差纠正
- 量子网络与量子通信
- 量子光学与基础理论
- 量子传感与精密测量
- 支撑量子系统的交叉工程技术

---

## ⚙️ 工作流程

```mermaid
flowchart LR
    A[抓取 RSS / 期刊更新] --> B[筛选量子相关论文]
    B --> C[挑选高价值论文]
    C --> D[生成中文笔记]
    D --> E[生成每日速览]
    E --> F[更新 Dashboard]
    F --> G[记录 last-run]
```

---

## 🪄 一个典型使用方式

### 定时任务

每天早上自动执行：

- 检查上次运行时间
- 补跑遗漏日期
- 获取最新论文
- 生成笔记与日报
- 更新 Dashboard

### 手动触发

你也可以直接让 Agent：

- 「运行一次 quantum-daily」
- 「补一下昨天漏掉的量子论文」
- 「把今天量子纠错方向的重点论文整理出来」

---

## 📌 这个 skill 的特色

### 1. 不只是抓标题
它会把结果整理成 **中文可读内容**，而不是只丢一串 RSS。

### 2. 不只是单篇摘要
它会同时维护 **每日速览 + 单篇笔记 + Dashboard**。

### 3. 对研究者更友好
关注的是：
- 解决了什么问题
- 用了什么方法
- 指标怎么样
- 对后续工作有什么启发

### 4. 支持补跑
不是今天错过就没了，可以根据 `last-run.txt` 自动补齐。

---

## 🖼️ 推荐展示图

如果你想让 README 更“有记忆点”，建议放 2 类卡通图：

1. **头图 Banner**
   - 一个抱着论文的量子小机器人
   - 背景带原子轨道、波函数、RSS、Dashboard 小元素

2. **流程小插图**
   - `Paper In` → `AI Reads` → `Chinese Notes Out`
   - 三格漫画风，特别适合 README 中段

我已经给你配了一张可直接用的 SVG 头图草稿：

- `assets/quantum-mascot-banner.svg`

---

## 🚀 快速开始

把 skill 放进 OpenClaw 后，你可以通过定时任务或手动触发使用它。

例如：

- 每天 07:00 自动跑
- 手动补抓过去 3 天论文
- 生成今天的量子日报并更新 Dashboard

---

## 📚 数据来源

- arXiv
- Nature 系列
- Science / Science Advances
- APS（PRX Quantum / PRL / PRA / PRB / PRResearch）

---

## 💬 一句话总结

> 一个会帮你 **每天看量子论文、挑重点、写中文笔记、顺手更新 Dashboard** 的小家伙。

---

## 📎 仓库建议

如果你想让这个仓库更像“作品”而不只是“文件夹”，我建议再补三样：

- `assets/` 目录：放头图和流程图
- 示例截图：放一张 `Dashboard.md` 截图
- `examples/` 或 README 中的示例输出片段

这样别人点进来 5 秒内就知道：

**这玩意是干嘛的、跑完会产出什么、为什么值得用。**
