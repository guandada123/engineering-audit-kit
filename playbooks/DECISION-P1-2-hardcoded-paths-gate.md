# P1-2 判定：保留两仓硬编码路径门禁的独立实现

2026-12-14 正式更正 12-13 判定：StockInsight 的门禁源自 Claw，但“去注释后逐字一致”“StockInsight 扫全仓”“差异只是扫描域和用例数”不成立。**保留独立实现，不强行同步。** 这是维护决策，不是对两个门禁行为等价的认定。

## 可复核证据

对照 Claw `tests/test_no_new_hardcoded_paths.py` 和 StockInsight `backend/tests/test_no_new_hardcoded_paths.py`：

| 检查 | Claw | StockInsight |
|---|---|---|
| `_code_hits` | 两边都使用词元区分注释、文档串及字符串，并处理 `FSTRING_MIDDLE`。去掉 COMMENT 和非语义 NL 后，两边词元序列仍不同。 | 函数文档串不同：含文档串的完整 AST 不同；本次排除函数首条文档串后，其余语句 AST 相同。不能据此推出整个门禁等价。 |
| 扫描范围与基线键 | `.workbuddy/scripts/` 顶层 `*.py`，按跟踪清单过滤，键为文件名。 | `REPO` 指向 `backend/`；`git -C backend ls-files` 枚举该子树，再用 EXTS 和 SKIP 过滤。键相对 `backend/`；即使列表中有 `.ts` / `.vue` 也不代表扫描同级前端。 |
| git 不可用、超时或返回非零 | `_tracked_py()` 返回 `None`，两种扫描退回顶层 `*.py` glob，可能含未跟踪文件。 | `_tracked_code()` 返回 `None`，`scan()` / `scan_code_only()` 直接返回空映射，不回退到工作树。空扫描不证明无硬编码。 |
| 用例边界 | 另有 `test_code_baseline_has_no_stale_zero_entries`。 | 没有该用例。12-13 记录为两层基线均空，若基线开始积累，应重评。 |

复核方法：用 `ast.parse` 提取 `_code_hits`，比较忽略位置的 `ast.dump`；再仅去除函数首条文档串比较语句树。词元对比保留字符串常量，不将 docstring 当注释。12-13 的 6/5 项分别通过只说明当时各自用例绿，不是跨仓等价证明。

## 重新评估条件

匹配模式、词元分类、扫描根、git 失败处理或基线结构发生变化时，应分别核对两仓预期；要提取共享算法，先以同一组边界输入约定需要一致的行为。本次仅更正文档，不改任一消费仓门禁或 CI。
