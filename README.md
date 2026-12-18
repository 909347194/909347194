<div align="center">

### Hi, I'm SweetTea 👋

**城市低空 · 多无人机调度分配 · 路径与航迹规划**

<sub>让多架无人机在城市里飞得安全，也飞得划算。</sub>

<br>

<a href="mailto:honeyjiaqi@outlook.com"><img src="https://img.shields.io/badge/honeyjiaqi@outlook.com-2F5D50?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>

</div>

---

### 🛠 工程技术

做路径规划：地图搜索、轨迹生成、多机调度。以 PythonRobotics 的 Path Planning 为主线系统学过一遍，主流算法都跑通、也改过。

**熟悉路径搜索**——栅格搜索（Dijkstra、A\*、D\* Lite）、采样式规划（RRT、RRT\*、Informed-RRT\*、Hybrid A\*）、路图（PRM、Visibility、Voronoi）、状态栅格（State Lattice）；知道每种方法在什么场景下更划算、什么场景下会失效。

**熟悉局部避障与覆盖**——DWA、APF、Bug 系列做局部兜底；覆盖规划做过牛耕（Boustrophedon）与区域分解，按覆盖率选型。

**会做轨迹**——把路径压成飞控或底盘跟得住的轨迹：用 CasADi + IPOPT 在最短时间、曲率与净空约束之间求数值解；清楚转弯半径、曲率和速度规划会怎样决定一条轨迹能不能真跑出来。

**会做调度**——多机多任务、带时间窗与续航约束下的任务分配与航次排序，以及多机之间的冲突与死锁规避。

**工程**——Python / C++ / JavaScript，Linux、Git、CMake、ROS 2；能把算法封成服务、容器化部署；处理过 OSM / DEM 与三维栅格、PostGIS 这类空间数据。

**在学**——SLAM 建图、实机飞控；LQR / MPC 控制与强化学习决策目前只是了解。

### 🔭 在研究什么

城市低空正在被打开：物流、巡检、应急都想用无人机，可楼群密、人口稠、风又乱，飞错一步代价很大。我研究的是**在这种环境里，怎样让多架无人机安全、高效地完成一组任务**。

拆开来看，是三层问题：

**调度分配 — 谁去、领哪些任务、按什么顺序。**  
一批任务、若干机巢、有限的续航和时间窗，要把任务分出去并排好次序。这不是就近派单：飞机要回得了家，任务要交得齐，还得尽量少绕路。

**路径 — 走哪条通道。**  
城市空间不是空的，楼、风、人口密度都在改变"安全"的含义。要在这张不断变化的危险性地图上，找到一条既安全又经济的通道，并且允许在"更安全"和"更快"之间调尺度——应急救援可以激进，日常配送应当保守。

**航迹 — 怎么把这条通道飞出来。**  
一条通道不等于一条能飞的曲线。真正的航迹要处理转弯、加减速和离地高度，让飞控照着就能飞，而不是把一条折线直接丢过去。

这三层共用同一套风险与成本口径，所以往下走不会打架：调度给出任务与次序，路径给出通道，航迹给出可执行的飞行曲线。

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
