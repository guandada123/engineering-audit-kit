# Claw 经验去向核对（2026-12-11）

在 Claw 工作树 `bfd32cc7` 核对 `.learnings/20*.md` 的 288 篇正文（含五份当时可见的工作树更新）。按文件名排序，将 UTF-8 文件名、零字节、原始内容、零字节逐篇串联的 SHA-256 为 `41449e71135bdc30f5e2b36f961b3644efab182abed5c09b418602a43e4f6f9a`。下表文件名相对该目录，数字为当时的原文行号。

- 68 篇正文含 `★`。其中 28 篇同时含字面串 `升级候选`，逐篇审查候选所在子项及其后续批注，27 篇已有升级或评估处置，1 篇自我撤销。处置以正文记载为证据，未作用户规则层全量审计。
- 其余 40 篇含星正文一并核对，含异写候选、案例重点、引用他文和明确待固化项。为首册出处与工作树状态变化另查无星正文，范围见后表。此处没有把文档入册记成周度铁律升级。
- 在同一工作树对**所有** `.learnings/*.md` 做“含星”和“含星且含升级候选”的整文件计数，恰为 71、31。两组各包含 `INDEX.md`、`LEARNINGS.md`、`SOP-experience-promotion.md` 三份非日期文档。这个复算能解释数字差，不证明旧审计对每篇使用过相同算法。

## 首册直接引用

| 首册条目 | 直接出处 |
|---|---|
| P-SF-01 | Claw `2026-08-31-framework-success-signal-is-not-actual-output.md`，事故发生在 QTS |
| P-SF-02 | Claw `2026-08-31-drift-count-stable-masks-composition-change.md` |
| P-SF-03 | QTS `.learnings/2026-09-02-config-written-three-places-read-nowhere.md` 及 Claw `2026-10-11-rulesless-config-disables-all-detection.md`（无星，正文第 1 行已登记升级） |
| P-SF-04 | StockInsight `pyproject.toml` 的异步测试依赖与注释 |
| P-SF-05 | QTS `strategy-service/scripts/live_pipeline.py` 两个输入读取函数 |
| P-SF-06 | Claw `2026-11-06-autopilot-self-reported-done-without-artifacts.md` |
| P-SF-07 | Claw `2026-11-22-failure-rate-polluted-by-never-executed.md` |
| P-SF-08 | Claw `2026-11-14-string-match-is-not-path-check.md` |

首册 8 个模式直接引用 6 份不同的 Claw 日期正文，其中 5 份含星、3 份属于上述 28 篇。首册还引用 QTS 经验、QTS 代码和 StockInsight 项目配置。

## 含星且含字面串“升级候选”的 28 篇

“升级”“同族”“机制”分别表示来源记载已写入规则、由已有规则覆盖、已有专门检查或处置。混合状态保留到同文件的具体子项。新增的审计用例见[配置、时间、计数与验证](PATTERN-input-and-verification.md)。

| 正文文件 | 证据行 | 子项终态与去向 |
|---|---:|---|
| `2026-08-31-undiagnosable-error-messages-three-latent-defects.md` | 5、59 | 原项及追加的“错误给出下一步动作”均记升级，保留原规则 |
| `2026-10-09-snapshot-mtime-is-checkpoint-not-write-time.md` | 1 | 撤销，作者已推翻原归因，排除 |
| `2026-10-11-reused-predicate-reuses-blindspot.md` | 1、122 | 原项升级，外部标识变化的追加项同族覆盖 |
| `2026-11-06-autopilot-self-reported-done-without-artifacts.md` | 1、61、81 | 机制与两个追加项分别有处置；首册 06 |
| `2026-11-12-ai-triage-group-messages.md` | 43、98 | 原项及同义占位符均已评估同族；沿用可证伪检查 |
| `2026-11-12-canonical-key-rollout-selfaudit.md` | 47、66、93 | 分子分母同族；配置读取、语法边界各自升级；首册 03、07 作参照 |
| `2026-11-12-interrupt-cause-overclaim.md` | 74 | 同族，保留多源归因规则 |
| `2026-11-12-report-freshness-and-guard-miscalibration.md` | 25 | 同族，保留原降级原因分类 |
| `2026-11-13-ai-review-schedule-delay-not-config-error.md` | 11 | 同族，新册时间用例对应首次派发窗口 |
| `2026-11-13-ghci-dedupe-key-slash-rc1.md` | 7 | 原批注同族；路径清洗仍查本案，退出码查已登记判据 |
| `2026-11-13-hub-first-line-summary-contradiction.md` | 28 | 升级，保留呈现与真实状态一致判据 |
| `2026-11-14-boundary-claimed-without-checkpoint.md` | 36 | 升级，保留可定位拦截点判据 |
| `2026-11-14-launchd-env-cache-and-dead-pilot.md` | 3 | 升级，沿用首册 03 的进程生效验证 |
| `2026-11-14-q01-q06-closure-stale-premises.md` | 3 | 同族，保留量程和样本分布判据 |
| `2026-11-14-q08-stale-premise-and-upstream-boundary.md` | 3 | 同族，保留重新核对仓库身份与产物判据 |
| `2026-11-14-string-match-is-not-path-check.md` | 37 | 同族，首册 08 |
| `2026-11-14-unrecorded-is-not-unsupported.md` | 26 | 同族，保留落盘产物清点判据 |
| `2026-11-15-brief-shows-closed-questions.md` | 3 | 同族，保留按状态渲染规则 |
| `2026-11-16-while-read-missed-last-line-dual-false-green.md` | 21 | 升级批注针对自校验资产；新册验证用例保留清单末项反例 |
| `2026-11-17-platform-queue-90min-wall.md` | 21、48、132 | 派发、长任务超时两项升级，单变量归因同族；派发口径见首册 07 |
| `2026-11-17-repeated-cleanup-without-checking-git-state.md` | 39 | 升级，保留续办重新取证判据 |
| `2026-11-19-ci-red-steps-zero-is-infra.md` | 22 | 升级，保留未执行与代码失败的区分 |
| `2026-11-22-failure-rate-polluted-by-never-executed.md` | 1、35 | 升级，首册 07 |
| `2026-11-23-hub-db-single-copy-and-copy2-uchg.md` | 3、117 | 升级，保留唯一副本及备份归属规则 |
| `2026-11-23-unique-copy-audit.md` | 3、152 | 升级，与上一项同族 |
| `2026-12-01-memory-direct-write-broke-audit-lock.md` | 1、31 | 标题保留候选，末段同族覆盖，沿用受审计写入入口 |
| `2026-12-03-ci-queue-unblocked-access-level-misdiagnosis.md` | 14 | 同族，保留能够改变结论的对照判据 |
| `2026-12-04-failure-cluster-source-serialization-and-scheduler-restarts.md` | 5 | 升级，沿用按错误码和日期聚类再归因的规则 |

## 其余 40 篇含星正文

| 正文文件 | 证据行 | 处置及范围 |
|---|---:|---|
| `2026-08-12-unified-ops-center-outage.md` | 1、29 | 已升级，星标为复发 |
| `2026-08-31-drift-count-stable-masks-composition-change.md` | 5、42 | 已升级，首册 02 |
| `2026-08-31-framework-success-signal-is-not-actual-output.md` | 4、36 | 已升级，首册 01 |
| `2026-08-31-last-run-at-not-written-back-for-accepted-runs.md` | 5、77 | 已升级，保留原运行时间回写判据 |
| `2026-08-31-restart-before-final-write-and-silent-degradation.md` | 3、10 | 已升级，保留原写入顺序判据 |
| `2026-08-31-sim-portfolio-close-price-stale.md` | 3、34 | 已升级，新册时间用例沿用内容日期判据 |
| `2026-09-01-cwd-inherited-pytest-pollutes-monitored-api.md` | 73、75 | 已升级，保留子进程目录与隔离要求 |
| `2026-09-01-dead-channel-four-axis-verification.md` | 27、34 | 已升级，保留通道消费方核对 |
| `2026-09-01-dedup-key-times-rolling-window-blinds-sentinel.md` | 58、63 | 原事故已修，规则侧记待固化；归入新册时间用例 |
| `2026-09-01-derived-field-persist-vs-compute-paths.md` | 3、63 | 已升级，保留派生字段产消规则 |
| `2026-09-01-health-green-masks-401-api-blindspot.md` | 6、50、70 | 事故已闭环，规则侧记新侧面待固化；沿用首册 01 实际产出检查，因果时间对照仍见原文 |
| `2026-09-01-missing-table-vs-missing-writer.md` | 30、32 | 已升级，保留建表前查写入者判据 |
| `2026-09-01-naive-utc-breaks-date-queries.md` | 33、35 | 已升级，归入新册时间用例 |
| `2026-09-01-stale-price-no-producer-and-deleted-at-vs-status.md` | 39、40 | 已升级，保留生产者及状态判据 |
| `2026-10-08-accumulated-net-diff-read-as-live-count.md` | 5、47 | 已有回归，归入新册计数用例 |
| `2026-10-09-empty-output-is-not-evidence-of-absence.md` | 1、35 | 标题记升级，星号指归档章节；沿用原存在性探针 |
| `2026-10-09-product-repo-git-init-must-exclude-credentials.md` | 1、90 | 已升级，保留仓库治理专题 |
| `2026-10-09-upstream-fix-is-not-link-fix.md` | 61–68 | 异写规则候选，归入新册端到端验证用例 |
| `2026-10-11-ci-red-attribution-before-fixing.md` | 5、6 | 教训强调，保留 CI 用例归属方法 |
| `2026-10-11-hardcoded-date-assertion-green-local-red-ci.md` | 24、58、69 | 教训及复发，归入新册跨午夜用例 |
| `2026-10-11-no-experiment-commits-in-shared-checkout.md` | 1、26 | 共享仓操作纪律，保留原专题 |
| `2026-10-11-self-audit-hit-documented-soft-delete-trap.md` | 40、54 | 引用既有审计判据，沿用原软删除筛选 |
| `2026-10-11-weekly-self-audit-must-check-created-at-before-verdict.md` | 28、50 | 归入新册首个应到槽位用例 |
| `2026-10-12-content-secret-survives-name-level-fix.md` | 62、104 | 已升级，星号强调处置顺序；保留仓库治理专题 |
| `2026-10-12-credential-rotation-must-enumerate-all-holders.md` | 21–26 | 配置多读者案例，沿用首册 03 对各活跃消费者验证 |
| `2026-10-12-scan-prose-not-command-line.md` | 6、38 | 沿用首册 08，将扫描目标限制为实际执行行 |
| `2026-10-12-unit-mismatch-fake-alarm.md` | 24、38 | 归入新册字符数和字节数对照 |
| `2026-10-22-day-cache-keyed-by-fetch-date-not-last-bar.md` | 7、23 | 规则侧待固化，归入新册内容新鲜度用例 |
| `2026-10-22-synced-flag-only-in-memory-causes-write-loop.md` | 7、50 | 规则侧待固化，专项检查 R7 已记载，复用原处 |
| `2026-10-23-index-registered-but-never-committed-learning.md` | 6、16、32 | 星号引用他文；本篇待固化，保留原索引与版本库对照命令 |
| `2026-10-31-upgrade-mark-without-rule-is-false-upgrade.md` | 8、34 | 已升级，保留原文片段核验规则 |
| `2026-11-03-wechatmp-channel-idle-and-401.md` | 20 | 星号为教训强调，沿用首册 01 的接收端产物判据 |
| `2026-11-08-script-direct-bypasses-soft-prompt.md` | 3、10 | 异写升级建议，已有专门检查；新册补模板与完整报告对照 |
| `2026-11-13-executor-shebang-39-annotation-typeerror.md` | 28、31 | 异写规则候选，入新册生产入口测试；SOP 仍记 Seen 1 |
| `2026-11-18-platform-quota-vs-deadlock-sameshape.md` | 3、5、10、14、18 | 异写候选，逐子项已有升级或同族处置；分时观察沿用新册时间用例 |
| `2026-11-20-superagent-factpacket-envelope.md` | 101 | 已评估，本机专用实现留原处 |
| `2026-11-23-agentic-os-learned-search-layer.md` | 340、482–483 | 第三项已升级，其余同族，保留检索层专题 |
| `2026-11-27-deploy-overwrote-live-hotfix.md` | 60 | 评估记暂不固化、待归并，保留部署侧的版本比对案例 |
| `2026-12-03-crontab清空事故-sed兜底链不可靠.md` | 15、25 | 操作方法已固化，归入新册配置差异验收 |
| `2026-12-03-沪市ETF前缀映射5开头误判.md` | 17、25 | 业务代码映射有专门反例，保留原专项 |

## 无星补查与排除项

- `2026-08-12-wb-history-conversation-404.md` 第 33 行含“升级候选理由”，标题和第 32 行记载已升级。这是 288 篇正文中第 29 篇含字面串的文件。
- `2026-12-01-missed-catchup-thought-level-refusal.md` 第 52 行、`2026-12-02-colima-reboot-stale-single-point.md` 第 38 行在当时工作树均已将候选改为升级回执；起始提交中的两个原件均有星。
- `2026-10-09-signal-quota-starved-by-venv-and-three-counting-traps.md` 第 85–91 行是无星的规则候选，补入新册有界扫描用例。无星的其余正文不在本次星标逐篇去向表内，不能据此断言所有工程经验已蒸馏。

## 无星正文去向补查（2026-12-11 追加，覆盖 220 篇）

在 `bfd32cc7` 之后、`5c9f719` 之前的同一工作树（`.learnings/` 两树差异仅 SOP，见 P1-4），对全部 220 篇无星日期正文（288 − 68 含星）做全量机器核验，交叉参考用户级规则层与 Claw `.workbuddy/scripts/`。本表补充并收敛上文边界声明。

### 全量处置标记分布（机器 grep，220 篇）

| 处置类别 | 篇数 | 说明 |
|---|---:|---|
| 含「已升级」 | 102 | 标题或正文记载已升级（含部分经 `verify_upgrade_claims.py` 复核） |
| 含「已评估」 | 59 | 已评而不入（容量/时机/低样本/待用户授权） |
| 含「待固化」 | 36 | 其中 6 篇已进周度 auto-promote 复核链；30 篇未进链但 **29/30 已带已评估标记、15 篇已登记 R 编号、3 篇后续已升级** —— 「待固化」非悬空，是记载了去向的待办形态 |
| 含「已落地/已修」 | 90 | 代码/配置/提示词级处置已做 |
| 含「同族」（覆盖/归并） | 99 | 教训由既有铁律或同族条目覆盖 |
| 含「撤销/排除/结案/已闭环」 | 44 | 自我推翻、排除项或已结案 |
| 含 auto-promote 复核链 | 35 | 已入周度「评估→升级候选」自动化 |
| 标题行即含处置标记 | 71 | 无需读正文即可确认去向 |
| 自我推翻（更正/撤销） | 23 | 原结论作废、以撤销为终态 |
| 无任何权威处置标记 | **4** | 逐篇细查，见下表 |

### 4 篇无处置标记篇目细查（无星补查核心）

这 4 篇无「已升级/已评估/同族/待固化」等权威标记，但有实质处置动作。逐篇核验教训是否已蒸馏：

| 正文文件 | 处置记载 | 规则层覆盖（grep MEMORY.md） | 代码/机制落地 | 判定 |
|---|---|---|---|---|
| `2026-10-22-declare-audit-fix-truth-not-label.md` | 备份→压缩→回写→验证完整闭环（7830B→7226B，余量 +531B） | ✅ 命中「声明/已升级须可grep核验」「同一语义值单一真源」 | 处置工具 `check_memory_visibility.py --fix` 在用 | **非悬空**，教训已蒸馏 |
| `2026-10-24-container-health-not-rebuildable.md` | 回退 6 项漂移 + 锁 2 项传递依赖 + CI 加 `pip install --dry-run` 步 | ✅ 命中「健康≠可重部署(含build)」「容器」 | QTS CI lint 已加 dry-run；镜像 tag `pre-pillow13` 回滚点 | **非悬空**，教训已蒸馏 |
| `2026-10-26-check-cmd-can-be-always-green-and-always-red.md` | 5 条 applied 换实跑判据 + 排环守卫 | ✅ 命中「检测须可证伪(绿灯被正样本击破)」「只判不修的判据=永红告警」「判据期望值须唯一」 | `.workbuddy/scripts/weekly_radar_sort.py:74 assign_ring`、`apply_doc_candidates.py:269/327` 均在 | **非悬空**，教训已蒸馏 |
| `2026-12-03-中台产物bandit三连红-nosec带理由.md` | 加 `# nosec B608` 带理由 + 生成侧预防要求 | ✅ 已登记可 grep 判据（见结论 3） | 仓内 `# nosec` 共 104 处全部带理由、裸 nosec（同行无理由）= 0；CI 同口径 `bandit -r .workbuddy/scripts/ .workbuddy/lib/ scripts/ src/claw/ -ll --skip B101,B324,B310,B108,B306` rc=0（2026-12-11 实测，含事故原文 `ins_8ef64c9d461a_dispatch_audit_check.py:116`） | **非悬空，已收敛**：判据可机器核验且当前零命中；仅「生成侧显式化」留待中台 SYSTEM 提示词独立变更，见结论 3 |

### 补查结论

1. **零真悬空**：220 篇无星正文全部有处置痕迹或明确「不处置/已撤销/同族覆盖」终态；无头条目不存在「有教训但完全无去向」的静默流失。
2. **「待固化」非待办欠账**：36 篇标记中 30 篇未进 auto-promote 链，但 29/30 已评估、15 篇已登记 R 编号——它们是**已定去向、等待规则层容量或用户授权的有记载待项**，不是无主教训。未进链篇目的去向标注实例（标题带 R 编号）：`2026-10-12-decommission-hard-actions.md`（R35·新facet·待固化）、`2026-10-12-make-tests-really-run.md`（R44·新facet·待固化）、`2026-10-13-alpha-cache-no-ttl-froze-two-months.md`（R68·新facet·待固化）；进链篇目如 `2026-11-26-reproduce-on-failed-commit.md` 标注「暂不固化(规则层字符余21)·下次归并→『本地全绿≠CI会绿』」，去向同样明确。**2026-12-11 已归并处置**：R35（launchd bootout+disable 双动作）与 R44（测试红先分类、skip 必带因不得替代真校验）已入规则层（证据 112/113，规则 70 条，校验全过）；R68 评估不归并（同族铁律「静态快照源须刷新+过期告警」「基准须库外+交易日历差集」「上游失败→下游静默旧结论」已覆盖，归并属重复建设）。
3. **唯一提示项已收敛**：bandit-nosec 的「nosec 必须带理由」已可机器核验——2026-12-11 实测 Claw 工作树 `# nosec` 共 104 处全部带理由、裸 nosec（同行无理由）= 0，CI 同口径 bandit 全扫 rc=0（含事故原文 `ins_8ef64c9d461a_dispatch_audit_check.py:116` 带理由注释）。判据：`grep -rn "# nosec[[:space:]]*$" scripts/ .workbuddy/scripts/ .workbuddy/lib/ src/` 应为 0；若 CI bandit 口径变更，同一 grep 仍兜底。12-03 事故的直接处置（`9a1c8105`）在库。留给中台的「生成器侧生成即带带理由 nosec」属中台 SYSTEM 提示词变更，不阻塞本台账。
4. **边界声明收敛**：上文「不能据此断言所有工程经验已蒸馏」在 220 篇层面已用机器核验收敛——在「处置痕迹存在 + 关键篇目细查」两层证据下可断言：**无星正文无未被记载去向的静默悬空**；剩余差异仅是「已蒸馏到规则层」vs「已评估留档/同族覆盖」的形态差异，不是流失。

## 第三册成册（2026-12-11 追加，P0-1 剩余 30 份蒸馏收口）

28 篇含「升级候选」篇目的剩余去向已归并成册：[缺陷模式库 · 第三册：诊断与归因](PATTERN-diagnosis-and-attribution.md)。逐篇去向对照表（28 行）内嵌于第三册末尾，此处只记汇总结论，不重复落表（重复即漂移源）：

- **20 篇入第三册**（其中 3 篇兼指首册/二册）；**3 篇已在首册**（P-SF-06/07/08 直接引用）；**1 篇入二册**（`2026-11-16-while-read-missed-last-line-dual-false-green.md`）；**3 篇已升级规则层**（`2026-11-23-hub-db-single-copy-and-copy2-uchg.md`、`2026-11-23-unique-copy-audit.md`、`2026-12-01-memory-direct-write-broke-audit-lock.md`，唯一副本/审计写入族；与无星补查结论 2 的 R35/R44/R68 归并是**两组不同的「3 篇」**，勿混）；**1 篇自我撤销**（`2026-10-09-snapshot-mtime-is-checkpoint-not-write-time.md`）。
- 第三册共 13 条模式（P-DA-01~13），每条含症状 → 检测判据 → 修复范式 → 本机真实案例，判据可直接写成检查脚本；覆盖 P0-1 剩余 30 份蒸馏中**归因类的全部篇目**。
- 定位：区别于首册（产出侧：说成功但没成功）与二册（输入侧：输入与对照方法），本册处理**推理侧**——从症状到根因的推理纪律，核心簇为「日志关键词冒充根因、时间关联冒充因果、历史结论冒充现状、字段缺失冒充事件未发生、呈现层冒充真源」。
