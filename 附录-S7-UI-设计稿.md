# 附录:V5-S7 UI 设计稿

> 🗄 **历史存档**：本页是 V5-S7 设计稿，界面配色与组件已改为「天空牧场」设计系统（仓库 `docs/design/UI_DESIGN_SYSTEM.md`）。

> [⬆ Home](Home) · 源:[repo/docs/DESIGN_V5_S7_UI.md](https://github.com/jchensh/godot-clash-pusher/blob/master/docs/DESIGN_V5_S7_UI.md)
>
> KAN-58 闯关养成 UI 整合设计稿。**S7 已施工完成**(a~e,KAN-58 Done)。本页是设计稿概览,完整像素布局 / view→logic 绑定速查 / i18n 串表见 repo 原文。

## 已决策

| 项 | 决定 |
|---|---|
| 基地(Home Hub)入口 | **替换主菜单 "START 选关"**:`menu_start` → 进基地,基地再分发到 闯关/养成/卡组 |
| 闯关地图形态 | **竖向关卡列表**(cleared/当前/locked 三态 + 星级),不做蜿蜒路径图 |
| 数据源 | N7 后由服务器状态缓存(`EconomyStateCache`)提供,read/write 形状不变 → 接线为薄层 |
| 战后结算 | 用**「领奖开箱」动画**(非纯数字滚动) |
| deck builder 战力 | 给**「达标/未达标」颜色提示**(对比本关推荐战力) |
| 养成卡格排序 | 做**多维可选排序**(稀有度/费/等级·星级/可养成优先)→ 独立 Story **KAN-67** |
| 阶 pip 上限 | 按 `_max_rank` **动态**(`level_cap_per_rank` 最大 key),不写死 |

## 设计语言(沿用 V3 PixelUI 标杆)

- **画布**:720 × 1280 竖屏。
- **背景**:`assets/ui/menu_bg.png` 夜色战场。
- **色板**(`view/ui/pixel_ui.gd` 权威常量,**禁止硬编码新色**):
  - `COL_PARCHMENT #e7decb` 主文字 / `COL_MUTED #a79fc0` 次文字
  - `COL_GOLD #ecb94e` 标题/强调/CTA / `COL_GOLD_INK #2c1f06` 金按钮深字
  - `COL_HINT #6f6888` 脚注 / `COL_OUTLINE #3a2a08` 描边
- **按钮**:`PixelUI.style_button(btn, kind, font_size)`,kind = `gold`(主 CTA)/ `stone`(常规)/ `dark`(弱化/返回)。
- **面板/卡片**:中性用 `PixelUI.panel_box("stone"|"inset")`;**带语义色**(稀有度/星级/阶/难度)用 `PixelUI.sbpixel(bg, border_w, border_col)` → **无圆角像素方块**(本游戏「像素感」来源,所有自绘块 0 圆角)。
- **手感 juice**:按钮 `button_down`→`scale 0.96`、`button_up`→`1.0`,tween 0.07s;点击 `AudioManager.play_sfx("ui_button_press")`。
- **文本走 i18n**:所有可见串走 `tr(key)`,新串补进 `config/i18n.json`。

## 导航图

```
main_menu
  └─[menu_start 改为「基地」]→ base_camp(新)
        ├─ 闯关 (gold CTA) ────→ stage_map(新, 竖向列表)
        │                            └─[挑选某关]→ deck_builder → battle → 战后回 stage_map(刷新星级/钱包)
        ├─ 养成 ───────────────→ card_collection(新, 卡格网格)
        │                            └─[选卡]→ card_detail(新, 升级/升阶/解锁)
        ├─ 卡组 ───────────────→ deck_builder(现有, 改为只列已解锁卡)
        ├─ 挂机领取 (基地内嵌, 不跳场景)
        └─ 返回 ───────────────→ main_menu
```

`天梯对战` / `roguelite` / `新手战役` / `设置` 维持现状,不在 S7 范围。

## 共享组件(`view/ui/hud_widgets.gd`,三屏复用)

| 组件 | 形态 | 数据 | 备注 |
|---|---|---|---|
| **钱包条 `wallet_bar`** | 顶部横条:金币图标+数 / 宝石图标+数 / 右侧齿轮 | `gold` / `gems` | 基地/养成/详情三屏常驻 |
| **星级 `stars(n, max)`** | `★` 实 / 空 | `stages[id].stars` | 关卡行 + 战后结算复用 |
| **成本药丸 `cost_pill`** | 图标+数字小块,足额=亮、不足=红 | 比 `gold`/`shards` | 金币=coin,碎片=puzzle 图标 |
| **阶 pip `rank_pips(rank,max)`** | 5 个 11px 方块,实=`COL_GOLD` 空=暗紫 | `card.rank` / `_max_rank` | 详情页 |
| **数值条 `stat_bar`** | 标签 + 右值 + 进度槽 | `card_power` / hp·atk | 归一化到满阶满级 100% |
| **锁罩 `locked_overlay`** | 暗化 + 居中 `ti-lock` + 解锁条件串 | `StageProgress.is_unlocked` / `card.unlocked` | 关卡行 + 卡格 |

## 五屏

### 屏 A — 基地 Base Camp(新中枢)
单机闯关养成主循环的「家」。一眼看到 钱包 / 战力 / 挂机待领 / 下一步去哪。
- 顶部:`wallet_bar`。
- 中部:队伍战力(本地算,按 `recommended_power` 着色:达标绿/未达标红)+「下一关:第 X 章 第 Y 关」CTA。
- 底部:挂机领取(内嵌,显示累计 + Cap)+ 闯关/养成/卡组 三个按钮。
- 数据:启动 `EconomyStateCache.refresh` 拉服务器状态;执行(领奖/升级)调 API;展示算用本地 ConfigLoader。

### 屏 B — 闯关地图 `stage_map`(竖向列表)
- 竖向滚动列表,每行一关:关卡名 + 三态(cleared 绿✓/当前 高亮/locked 灰锁)+ 星级。
- 点击当前关 → 进 `deck_builder`(带 stage_id)。
- 章节标题分隔,章末 boss 关手工特化。

### 屏 C — 战后结算「领奖开箱」`reward_chest`
- 非纯数字滚动,而是**开箱动画**:箱子落下 → 撬开 → 金币/碎片/宝石粒子飞出 → 数字累加。
- 战斗结束时 `battle_scene` 算 outcome(won/king_hp_pct/duration_sec)→ `judge_stars` → `report_stage_clear` 上报服务器 → 服务器返回新 `EconomyState` → 开箱展示首通/重复奖励 + shard_drop。

### 屏 D — 养成 `card_collection` + `card_detail`
- **collection**:全 16 卡网格,锁卡显示碎片进度(当前/解锁门槛),可养成卡(碎片够或可升级)红点。
- **detail**:卡面 + 阶 pip + 数值条(hp/atk/power)+ 升级按钮(金币成本)+ 升阶按钮(碎片+金币成本,显示解锁的技能积木)+ 解锁按钮(碎片门槛)。
- 走 `EconomyStateCache` 门面:升级/升阶/解锁调 API → 返回新状态 → 刷新展示。

### 屏 E — `deck_builder` 接已解锁卡
- 改为**只列已解锁卡**(`unlocked=true`)。
- 实时战力达标着色:当前队伍 power vs stage recommended_power,达标绿/未达标红。

## S7 施工拆分(已完成 a~e)

- **S7a** 共享 HUD 组件 `view/ui/hud_widgets.gd`(工厂 + 纯助手 format_int/power_tier/affordable/star_fill)+ `hud_widget.gd`(纯 `_draw` 节点:**0 贴图资源**,复刻 gen_ui_assets.slab 立体描边搬到运行时)。
- **S7b** 基地 Base Camp + app shell(登录→`EconomyStateCache.refresh`→展示)+ `GameState.config()/economy()` 静态持有 + `EconomyStateCache.collect_idle` 动作门面。
- **S7c** 闯关地图 `stage_map` + 领奖开箱 `reward_chest` + `battle_scene` 接闯关模式(`setup_stage`→战后判星→`report_stage_clear`)。
- **S7d** 养成 `card_collection` + `card_detail`(走 `EconomyStateCache` 门面)。
- **S7e** `deck_builder` 已解锁池 + 实时战力达标着色 + mode-aware 路由。

## ★修复的必现流程 bug(stale-run)

`deck_builder` 开战前清 `GameState.run/campaign` + `level_select` 清 `stage_id`。原因:玩过肉鸽后残留的静态 `GameState.run/campaign` 致闯关战误判肉鸽模式(战后弹肉鸽结算、不发奖不推进)。

## 客户端日志

全流程 `[V5]` 打点(场景 / 经济 / 战斗模式 / 动作)+ 服务端 api 请求中间件(`METHOD path→status`)+ economy handler 业务日志。
