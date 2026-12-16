# 三环节审查规则（= v3.0.5 原版行为，以此为准）

来源：原始 3.0.5 发布副本（12-14 21:36）及其 CHANGELOG。
**不允许再改这些行为**；改之前先对这份文档。

## 环节

- 初筛 screen → 审核 review → 最终确认 final；顶部按钮切换，CUR_STAGE 存 localStorage('wb_stage')。
- 每个环节选身份（STAFF，密码验证）；审核需至少 2 个账号；终审两人各验一次密码。
- 「审核只能审别人初筛的」：`canWriteHere` 拒绝 `review && scr_by===CUR_WHO`。

## renderList 过滤（3.0.5 原版）

- final：`!isDiff(d)` → 不列。
- review（有 CUR_WHO 时）：`scr_by === CUR_WHO` 不列；`!scr_cat` 不列。
- screen（v3.1.3 起，按用户要求）：有 CUR_WHO 时隐藏「别人初筛的」（`d.scr_cat` 有值且 `d.scr_by !== CUR_WHO`）；
  自己初筛的照列、未初筛的照列（可接力初筛）。未登录 / RO_MODE 不过滤。

## 围栏（警戒带）

- `touchedAt(d, stage)`：`scr_by / rev_by / fin_by` 有值 或 `d.seen[stage]` 有记录 → 算碰过，不挂带；
  初筛写「未初筛」，审核写「未审核」。任务级判定，不按身份区分。
- `seen[stage] = {who, t}`（单人记录，/api/seen 覆盖写）。

## 按键

- 方向键：`if(e.repeat && !viewedAt(cur)) return;` —— 只有系统自动重复（按住）且当前条没碰过时被挡；点按永远过去。
- 档位热键：按一下预览、同键再按写入并下一条；按的是当前档位直接下一条。

## 定稿

- 逐条最终确认 = final_cat / final_by。
- 任务定稿 = config.finalized（两个终审人在场点定稿）；定稿后只读，要改走双人解锁 unfinalize。
