<div align="center">

### Hi, I'm SweetTea 👋

**城市低空 · 无人机风险评估与路径规划 · 全栈工程**

<sub>把风险场算准，把航迹飞稳，把系统跑通。</sub>

<br>

<a href="mailto:honeyjiaqi@outlook.com"><img src="https://img.shields.io/badge/honeyjiaqi@outlook.com-2F5D50?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>

</div>

---

### 🔭 在研究什么

城市里楼高、人多、风乱，无人机却要穿城而过。我做的事可以概括成一句话：**先算清哪里危险，再决定谁去哪、怎么飞。**

- **把城市算成一张"危险性地图"** —— 高楼既挡视线也挡风，人口密度决定坠落后的后果，风雨让同一条航线在不同时段判若两人。把建筑高度、人口栅格、气象数据对齐到同一套三维网格，为每个格子算出碰撞概率、坠落伤人风险与噪声成本，得到一张随时间变化的城市低空风险场。

- **决定谁去哪、从哪个机巢起飞** —— 按滚动时域一段段地分配，不等"信息全齐了"再规划；用分布估计算法（DMDE）解这个组合优化，再用修复链和局部优化，把解修成真正满足续航与容量约束的可行解。

- **决定具体怎么飞** —— 先粗后细：EDA 在风险场里大范围探索该往哪走，把优秀种群聚成一条空中走廊，把搜索空间从整座城市压成一条管道；再在走廊内用带时间推进的 A\* 逐格精修。单条航段交给 RRT 多初值 + CasADi/IPOPT，直接优化到最短飞行时间。

- **让算法真的能用** —— 打包成可独立安装、可单独上线的库，业务系统只按数据契约调用：同一套 ENU 米制坐标、同一个 `frame_hash`、同一份 `world.json`。换场景只换数据，不动代码。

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
| **[06project-for-uav](https://github.com/909347194/06project-for-uav)** | 多无人机双算法库：同巢任务分配 + RRT/CasADi 航段规划，以数据契约对接 | `Python` `CasADi` `RRT` |
| **[Risk-Path](https://github.com/909347194/Risk-Path)** | 两阶段路径规划与空中走廊设计：EDA 全局寻路 + 成本感知 A\*，出版级三维可视化 | `EDA` `A*` `Voxel` |
| **[TutorAgent](https://github.com/909347194/TutorAgent)** | AI 教育匹配平台：工具不返回文本，返回结构化 UI Action 驱动前端渲染 | `Agent` `Vue3` `DeepSeek` |
| **[Risk-based_Air_Path_Planning](https://github.com/909347194/Risk-based_Air_Path_Planning)** | 空中走廊设计的早期原型：航线优化、安全性评估与可视化 | `Python` `Jupyter` |
| **[ROS2forRobotics](https://github.com/909347194/ROS2forRobotics)** | ROS 2 机器人开发课程资料：16 份课件 / 24 讲源码精读 / 实战项目 | `ROS 2` `C++` `Docs` |

---

<div align="center">
<sub>保持好奇，保持严谨 —— 让每一条航迹都有据可依。</sub>
</div>
