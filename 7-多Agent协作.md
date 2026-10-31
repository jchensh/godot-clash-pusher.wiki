# 多 AI Agent 协作

> [⬆ Home](Home) · 源:repo/README.md + AGENTS.md PM 工作流

## 协作模式

本项目由开发者主导,使用**多个 AI coding agent 协作**完成代码与文档:

| Agent | 模型 | 角色 |
|---|---|---|
| **Claude Code** | Claude（Opus） | 主力 agent（逻辑层 / 3D 表现 / 服务端 / 规划文档） |
| **Codex** | GPT | 客户端 / 配置 / 测试 |
| **Antigravity** | Gemini | `release` 分支发布与安卓打包 |

> ⚠️ 这**不是**多 agent 自动协作系统——各 agent 之间没有自动调度或互联,所有工作分配、任务拆分、推进节奏都由**开发者人工主导**;agent 只是执行者,按「一步一确认」纪律逐步交付。每个 agent 读同一套 `AGENTS.md` / `CLAUDE.md` 操作手册保持口径一致(分别给不同 agent 看的对等副本,内容除标题外完全相同)。

---

## PM 工作流 / Jira 看板(Atlas MCP)

项目用 **Jira project `KAN`**(站点 `jchensh.atlassian.net`)作为 PM 真相源,与 `HISTORY.md` 并列:

- **HISTORY.md** 记**叙事/决策/踩坑**
- **Jira KAN** 记**结构化进度看板**(Story / Task 的状态)

各 agent 通过 **Atlas(Atlassian)MCP 连接器**自动更新需求/任务状态(`Idea` → `To Do` → `In Progress` → `Done` 的生命周期维护)。

> **但 `Done` 与 `git commit` 一样需开发者拍板**,agent 不擅自标完成。

### 层级映射(团队管理项目,Epic 下只有一层,故不用 Feature)

- **Epic = 版本线**:V1=`KAN-5` / V2=`KAN-6` / V3=`KAN-7` / V4=`KAN-8` / **V5=`KAN-50`**
- **Story = 玩法/玩家价值步**
- **Task = 工程/基建步**
- **Bug = 回归修复**

小步(a/b/c)按中粒度折进 issue 描述,不单独建 Subtask(除非用户要求)。

### 状态语义(按状态名理解,不看 Jira 内部 category)

| 状态 | 含义 |
|---|---|
| `Idea` | 构思中可能不做(建单默认) |
| `To Do` | 已明确排进计划、确定要做 |
| `In Progress` | 正在开发中 |
| `Done` | 做完且测过、**经用户同意** |

### 生命周期(主动维护,与「一步一确认」一致)

```
① 规划建单(Idea / To Do)
     ↓
② 开工改 In Progress
     ↓
③ 完成 + 测过 + 用户同意 → 改 Done
```

改 `Done` 与 `git commit` 同属需用户拍板的收尾动作。

### 前提:Atlas MCP 连接器

**Claude Code 与 Codex 都必须装 Atlas(Atlassian)MCP 连接器**;没连上就停下提示用户装,**不要静默跳过 Jira 维护**。安装/注册/连通性检查见 [[附录-环境配置]]。

---

## 3D 资产管线

- 3D 模型由 agent 通过 **Blender 后台脚本程序化生成**（`tools/blender/`，可重跑），导出 GLB 进 `assets/models/`；画风统一为卡通描边 + 色阶光。
- 需要看画面的（风格、动作、特效、构图）由 agent 写好可执行的验收用例，**真人在编辑器里验收**。详见 [[10-全3D表现迁移]]。

---

## 开发纪律要点(详见 [[6-开发纪律]])

- 按 `PLAN_V5.md` 的步骤顺序推进,**一步一确认**
- 每步完成更新 `HISTORY.md`(V3 及更早的详细段写到 `docs/` 归档)
- 逻辑层改动必须补充或更新单元测试
- 提交前至少跑一次全部测试
- **V4 起新增 DO-NOT**:客户端禁止权威化战斗状态
- **决策 48 起新增 DO-NOT**:客户端禁止权威化任何经济/养成/进度/配置

---

下一页:[[8-决策日志]] · 上一页:[[6-开发纪律]]
