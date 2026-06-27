# Godot Clash Pusher · Wiki

> ⏰ **快照日期 2026-06-27**。本 wiki 是仓库内文档(`README.md` / `PLAN_*.md` / `HISTORY.md` / `docs/*`)的一次性镜像,后续 repo 文档更新不自动同步。**如内容不一致,以仓库内文档为准。**

竖屏「皇室战争式」2D 对推手游 —— **Godot 4.6.3 / GDScript**(客户端)+ **Go**(服务端)。圣水 + 循环卡组,在 2D 场地上自由部署单位,绕桥过河、推塔决胜。

**当前定位(决策 48)= 实时在线 F2P 商业手游,服务器权威**:进游戏强制登录 + 持久连接、服务器唯一权威(账号/钱包/养成/进度/配置全在服务器 + PostgreSQL)、客户端为瘦表现层、断线即不可玩。PvE 在线闯关养成(100+ 关 + 货币经济 + 卡牌升级/升阶 + 挂机)为主轴,PvP lockstep 联网对战为支线。

## 现状一览

| | |
|---|---|
| **阶段** | 🚧 V5 进行中(实时在线 F2P 闯关养成) |
| **已完成** | V1 机制白膜 → V2 3-lane+换皮 → V3 2D 战斗 reboot+Roguelite+精灵 → V4 联网地基(账号/lockstep/匹配) |
| **V5 进度** | 本地原型 S0~S6 + 在线化 N1~N7 整线收官 + S7 UI 整合(a~e)完成;下一站 S8 内容铺量 |
| **客户端单测** | ✅ **290 / 290 通过** |

## 导航

### 📖 项目总览
- [[1-项目简介]] — 是什么 / 玩什么 / 技术栈 / 当前到哪
- [[2-玩法详解]] — 战斗机制 + V5 养成主轴
- [[3-技术架构]] — 服务器权威架构图 + 架构铁律
- [[4-开发路线]] — V1 → V6+ 全 roadmap

### 📊 进度与历史
- [[5-当前进度]] — V5 详细进度 + 下一步
- [[8-决策日志]] — 48 条关键决策完整记录
- [[9-V4联网线历史]] — V4-S0~S4 完整逐步

### 🔧 开发者
- [[6-开发纪律]] — 纪律 / DO-NOT / 配置工作流 / 分支约定(AGENTS+CLAUDE 合并)
- [[7-多Agent协作]] — 四个 AI agent 协作模式
- [[附录-环境配置]] — Godot / Go / Docker / MCP / 代理

### 📚 历史归档
- [[历史-V1]] · [[历史-V2]] · [[历史-V3]]

### 🎨 设计与美术
- [[附录-美术圣经]] — 题材 / 素材 / 帧网格 / 许可
- [[附录-S7-UI-设计稿]] — V5-S7 UI 整合设计

---

## 仓库内文档(权威真相源)

本 wiki 是镜像,以下仓库内文档才是 AI agent 每次开对话必读的真相源:

| 文档 | 用途 |
|---|---|
| [`README.md`](https://github.com/jchensh/godot-clash-pusher/blob/develop/README.md) | 项目门面 |
| [`PLAN_GRAND.md`](https://github.com/jchensh/godot-clash-pusher/blob/develop/PLAN_GRAND.md) | 全项目 roadmap |
| [`PLAN_V5.md`](https://github.com/jchensh/godot-clash-pusher/blob/develop/PLAN_V5.md) | 当前阶段权威规划 |
| [`HISTORY.md`](https://github.com/jchensh/godot-clash-pusher/blob/develop/HISTORY.md) | 进度 + 决策 + 踩坑 |
| [`AGENTS.md`](https://github.com/jchensh/godot-clash-pusher/blob/develop/AGENTS.md) / [`CLAUDE.md`](https://github.com/jchensh/godot-clash-pusher/blob/develop/CLAUDE.md) | Agent 操作手册 |
| [`docs/`](https://github.com/jchensh/godot-clash-pusher/tree/develop/docs) | 归档文档 |

未进 wiki 的过程性文档(在 repo docs/ 里):`V4_S3_g_real_machine_test.md`(真机验收清单)、`NOTE_image_gen_mcp_pipeline.md`、`ACCEPTANCE_V5_S7.md`。
