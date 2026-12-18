<div align="center">

### Hi, I'm SweetTea 👋

**城市低空 · 无人机风险评估与路径规划 · 全栈工程**

<sub>把风险场算准，把航迹飞稳，把系统跑通。</sub>

<br>

<a href="mailto:honeyjiaqi@outlook.com"><img src="https://img.shields.io/badge/honeyjiaqi@outlook.com-2F5D50?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>

</div>

---

### 🔭 在研究什么

城市低空里楼高、人多、风乱，无人机却要穿城而过。我把这件事拆成三层，逐层往下做：**谁去哪 → 走哪条路 → 以什么姿态飞过去。**

#### ① 多无人机调度｜谁去哪、什么顺序

多机巢、多任务、带时间窗，而且**同巢起降**：每架机从自己的机巢起飞，做完任务必须回到同一个巢——终点不是可以自由优化的决策变量，是硬约束。

- **主搜索**：DMDE 进化搜索（动态 CR、混合差分、代价空间反映射 φ′）在位编码上搜索
- **修复链**：航次合并 / 航程修复 / 改派 / 覆盖补全 / 时间窗重排，把不可行解拉回可行域
- **局部优化**：跨机 relocate / swap + 组内 2-opt，四道门都通过才接受
- **口径**：完成是约束、成本是目标 —— 适应度 = 硬违约罚 + 超程 + 漏任务 + 迟到 + λ·航程；同一个 seed 逐位可复现

#### ② 路径规划｜走哪条路

在三维城市里找一条不撞楼、风险低、能耗可接受的通道：

- **走廊建模**：把城市划成空中走廊网络，在三维栅格上用 A\* / 贪心搜索
- **代价**：能量成本与风险成本（伤亡期望、财产损失、噪声、交通密度）按权重 ω 权衡；扫不同 ω 得到风险–效率的权衡曲线与帕累托前沿
- **走廊窗口**：走廊半宽既是搜索的计算域，也是对交付轨迹的硬约束

#### ③ 航迹规划｜怎么飞过去

路径只是一条折线，折角处没法按原速跟随，所以还要一条带时间维的轨迹：

- **几何层**：建筑 + DEM + 静态禁飞区 → occupancy / SDF 场 → RRT 多初值（5 条各自捷径化）→ 真几何净空终检
- **优化层**：CasADi / IPOPT 解 NLP，目标直接是最短飞行时间，输出 60 节点 `x/v/a`、切线 C¹ 连续的轨迹
- **量级**：真高 10–120 m、净空 5 m、栅格 4/4/2 m；全域场 1409×1396×117 ≈ 2.3 亿格，建一次反复复用，2.8 km 航段约 7–8 s

> 三层共用一个成本场：几何上是 occupancy / SDF，风险上是能耗–伤亡–噪声的加权。能耗最优目标尚未实现——得先有风场。

### 🧰 技术栈

<div align="center">

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/Vue_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3">
<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS">
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">

<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostGIS">
<img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector">
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
<img src="https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2">
<img src="https://img.shields.io/badge/CasADi-1F6FEB?style=flat-square&logo=mathworks&logoColor=white" alt="CasADi">

<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white" alt="pnpm">
<img src="https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=astral&logoColor=white" alt="uv">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">

</div>

---

### 📌 精选项目

| 项目 | 说明 | 关键词 |
| :-- | :-- | :-- |
| **[ST-Risk-For-UAV](https://github.com/909347194/ST-Risk-For-UAV)** | 无人机时空风险评估与任务分配系统 · Monorepo：Agent 编排 + 算法服务 + 可视化前端 | `Vue3` `NestJS` `FastAPI` `PostGIS` |
| **[06project-for-uav](https://github.com/909347194/06project-for-uav)** | 两个纯计算算法库：同巢起降的任务分配（DMDE + 修复链）与航段航迹规划（RRT + CasADi），靠数据契约对接 | `Python` `DMDE` `CasADi` `RRT` |
| **[Risk-Path](https://github.com/909347194/Risk-Path)** | 空中走廊寻路：三维栅格 A\* / 贪心搜索，能量–风险加权与权重敏感性分析 | `Python` `A*` `Risk` |
| **[TutorAgent](https://github.com/909347194/TutorAgent)** | AI 教育匹配平台：工具不返回文本，返回结构化 UI Action 驱动前端渲染 | `Agent` `Vue3` `DeepSeek` |
| **[Risk-based_Air_Path_Planning](https://github.com/909347194/Risk-based_Air_Path_Planning)** | 空中走廊设计的早期原型：航线优化、安全性评估与可视化 | `Python` `Jupyter` |
| **[ROS2forRobotics](https://github.com/909347194/ROS2forRobotics)** | ROS 2 机器人开发课程资料：16 份课件 / 24 讲源码精读 / 实战项目 | `ROS 2` `C++` `Docs` |

---

<div align="center">
<sub>保持好奇，保持严谨 —— 让每一条航迹都有据可依。</sub>
</div>
