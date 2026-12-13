# P1-2 判定：`test_no_new_hardcoded_paths.py` 跨仓门禁「去分叉」结论

> 判定日期：2026-12-13　｜　判定人：AI 助手（经用户授权自主执行）　｜　性质：**判定结论，不改码**
> 触发：HANDOFF P1-2「Claw 275 行 vs SIC 240 行，需判定『是否真的需同步』」
> 结论：**声明不需同步**——两份门禁核心逻辑已同源，差异全是扫描域适配与用例适配性省略，不构成需统一的分叉。

---

## 一、结论（一句话）

**两份门禁不是「分叉」，是「同源移植 + 仓库结构适配」。强行统一会破坏各自的扫描域正确性，判定为不需同步。**

## 二、证据（全部机器取证，非凭记忆）

| # | 证据 | 结果 |
|---|---|---|
| 1 | SIC 版文件头（1-4 行） | 明写「**移植自 Claw 的同名门禁**（2026-10-12 跨项目治理）」，即同源关系由作者自述确认 |
| 2 | 核心函数 `_code_hits` 函数体 diff（去注释后） | **逐字一致**——含 docstring 状态机、FSTRING_MIDDLE 双 token 收集、解析失败退回原口径等全部判定逻辑 |
| 3 | 五条判据文档化（两版文件头） | 判据 ①~⑤ 完全一致（新文件/超基线/少基线/腐烂条目/code_only 无余量） |
| 4 | 扫描域（唯一结构性差异） | Claw：扫 `.workbuddy/scripts/`、键=文件名；SIC：扫全仓 `git ls-files` 代码文件（EXTS `.py/.sh/.ts/.tsx/.js/.vue` + SKIP `.venv/node_modules/dist/build`）、键=相对路径。**由仓库结构决定，不是漂移** |
| 5 | 用例清单差集 | Claw 6 用例 vs SIC 5 用例。Claw 多 `test_code_baseline_has_no_stale_zero_entries`（code_only 层过期条目守卫）；SIC 无此用例 |
| 6 | 当前状态 | Claw **6 passed**（venv 实测 4.19s）；SIC **5 passed**（`.venv` 实测 0.31s）。均绿 |

## 三、差异逐项归因（证明「差异=适配，非分叉」）

| 差异 | 归因 | 是否需同步 |
|---|---|---|
| 行数 275 vs 240 | Claw 版注释更长（f-string 坑、ruff format 坑、判据⑤动机等实测记录更长）| 否——注释不构成逻辑分叉 |
| 扫描域 `.workbuddy/scripts/` vs 全仓代码 | Claw 的硬编码风险面只在 `.workbuddy/scripts/`；SIC 是全仓后端+前端混仓，需 EXTS/SKIP 过滤 | 否——**统一反而会错**（Claw 若扫全仓会漏掉脚本目录外的治理目标；SIC 若只扫子目录会漏前端 .ts/.vue）|
| 键格式 文件名 vs 相对路径 | 同扫描域差异的必然结果 | 否 |
| SIC 缺 `test_code_baseline_has_no_stale_zero_entries`（code_only 层）| SIC 当前 code_only 基线与 files 层基线均为**空表**、实测 0——该守卫针对「基线里有已清零文件」场景，空表无适用对象 | **适配性省略，非缺陷**。若将来 SIC code_only 基线非空，应补上该守卫 |

## 四、判定边界（什么情况说明我错了）

1. 若 SIC 将来 code_only 基线非空，且新增了已清零条目——此时**应**补 `test_code_baseline_has_no_stale_zero_entries` 到 SIC（当前空表场景豁免失效）。
2. 若发现 Claw 或 SIC 的 PATTERN（`/Users/guan|/Volumes/ZHITAI`）或五条判据有实质逻辑改动而另一侧未跟随——重新打开本判定。

## 五、后续动作

- **不改码**（判定为不需同步）。
- 若想在机制上防未来漂移：把两份的「判据五条 + PATTERN 双根 + FSTRING_MIDDLE 处理」提取为共享断言库（如 `EAK/scripts/`），各仓引用。**但这是可选增强，非本判定要求**——按「不做成消费方 CI 门会把多仓发布节奏耦死」（EAK README:128）的既有决策，不主动推进。
