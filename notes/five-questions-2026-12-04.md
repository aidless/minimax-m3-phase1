# 五问：minimax-m3-phase1（2026-12-04） <!-- 来源: date -u +%F → 2026-12-04 -->

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。骨架：`gsm8k-self-evolve/notes/five-questions-2026-12-04.md`。机器层基线：`.agent-memory/five-questions/minimax-m3-phase1.md`（`auto` 级，本轮升级 `full`；来源: `.agent-memory/five-questions/minimax-m3-phase1.md:3-25`）。本轮**只审不改**：未改源码/数据/配置，未 commit/push（来源: `git -C minimax-m3-phase1 status --porcelain` 仍为 `34` 行，HEAD 仍为 `2ae153c81314e947f35603dcde8bba6e44c9bd75`）。

verifier（本轮实跑，数字均附命令或路径）：
- `python3 scripts/resource-guard.py --check` → `exit=1`（预期；来源: `timeout 120s nice -n 10 python3 scripts/resource-guard.py --check; echo "exit=$?"`）。重活均 `nice -n 10`、单命令 `timeout 120s`（来源: 本文件各 verifier 命令原文）。
- `git -C minimax-m3-phase1 status --porcelain` → `34` 行，含 `?? .gitattributes`；`git -C minimax-m3-phase1 rev-parse HEAD` → `2ae153c81314e947f35603dcde8bba6e44c9bd75`（来源: 命令输出）。
- `timeout 120s nice -n 10 python3 scripts/five_questions.py prompt --project minimax-m3-phase1` → 打印完整题面与产物路径（来源: 命令输出）。
- `pw minimax-m3-phase1/notes/five-questions-2026-12-04.md` → `ALLOW — no open precedent`（来源: 命令输出）。
- `cd minimax-m3-phase1 && timeout 120s nice -n 10 python3 _k_conflict_decision_tree.py` → `测试结果: 5 PASS, 0 FAIL`，`exit=0`（来源: 命令输出）。
- `cd minimax-m3-phase1 && timeout 120s nice -n 10 python3 _test_granularity_suite.py` → `共 15 个测试, 通过 15, 失败 0` + `✅ 全部测试通过! 软降级逻辑生效正确.`，`exit=0`（来源: 命令输出）。
- `cd minimax-m3-phase1 && timeout 120s nice -n 10 python3 eval/run_cases.py` → `20/20 cases passed`，`exit=0`（来源: 命令输出）。
- `cd minimax-m3-phase1 && timeout 120s nice -n 10 python3 eval/run_cases.py --selftest` → `19/20 cases passed`、`ktree/decision: 1 条 —— M3-01`、`selftest_exit=0`（来源: 命令输出；非全绿证明题库会红）。
- `cd minimax-m3-phase1 && timeout 120s nice -n 10 python3 -m py_compile _inbox/方法论/mm3_hallucination_detector.py` → `compile_exit=0`（来源: 命令输出）。
- `/usr/bin/time -f 'TIME run_cases wall=%e user=%U sys=%S maxrss=%M KB' timeout 120s nice -n 10 python3 eval/run_cases.py >/dev/null` → `wall=0.44 user=0.05 sys=0.01 maxrss=15860 KB`（来源: 命令 stderr）。
- `/usr/bin/time -f 'TIME granularity wall=%e user=%U sys=%S maxrss=%M KB' timeout 120s nice -n 10 python3 _test_granularity_suite.py >/dev/null` → `wall=0.04 user=0.02 sys=0.01 maxrss=13388 KB`（来源: 命令 stderr）。
- `/usr/bin/time -f 'TIME python_startup wall=%e ...' timeout 120s nice -n 10 python3 -c pass` → `wall=0.03 user=0.02 sys=0.00 maxrss=12200 KB`（来源: 命令 stderr）。
- `cd minimax-m3-phase1 && git ls-files '*.py' -z | xargs -0 wc -l | tail -1` → `11475 total`；`git ls-files '*.sh' -z | xargs -0 wc -l | tail -1` → `56 run_k_conflict_tests.sh`；`wc -l _inbox/方法论/mm3_hallucination_detector.py` → `869`（来源: 命令输出）。
- AST 扫全仓 `git ls-files '*.py'` → `FILES=40 DEFS=296 ZERO_NAME_USE=33`（来源: 本轮临时脚本，命令原文 `python3 - <<'PY' ... ast.walk ... PY`，未写入项目）。
- `grep -rn '^global \|^ *global ' --include='*.py' .loop _inbox eval _k_conflict_decision_tree.py _test_granularity_suite.py` 与 `grep -rn 'threading\|multiprocessing\|asyncio' ...` → 均无输出（来源: 命令输出）。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: .agent-memory/prompts/five-questions.md:29 -->

**裁决：不采纳（本轮只审不改；实测提升 0 倍，100 倍目标低于解释器启动成本）。** 证据：未改任何代码，`git -C minimax-m3-phase1 status --porcelain` 仍为 `34` 行且 HEAD 仍为 `2ae153c81314e947f35603dcde8bba6e44c9bd75`（来源: 命令输出）；Q1 基线 `eval/run_cases.py` 的 `wall=0.44 s`、`maxrss=15860 KB`，`_test_granularity_suite.py` 的 `wall=0.04 s`、`maxrss=13388 KB`（来源: 两个 `/usr/bin/time` 命令输出）。

- 量纲核对：`0.04 s / 100 = 0.0004 s`，而裸解释器 `python3 -c pass` 的 `wall=0.03 s`（来源: 两个 `/usr/bin/time` 命令输出）；即便把整套离线回归压到零逻辑，也达不到题面目标（题面目标见 `.agent-memory/prompts/five-questions.md:29`）。
- 真实可达倍数：`0` 倍（来源: `git status --porcelain` 无新增本轮变更 + 未跑任何优化实现）；不把目标数字当结果。
- 瓶颈依据（实测 + 复杂度）：`detect_internal_contradictions` 一次调用先跑 `_extract_context_tags`（`_inbox/方法论/mm3_hallucination_detector.py:504-505`），后者按 `25` 字符采样、每个采样点线性扫全部 anchors（`:259-314`），呈超线性倾向；复现 `reps=10 chars=180 elapsed=0.003591s`、`reps=100 chars=1890 elapsed=0.011474s`、`reps=500 chars=9890 elapsed=0.064380s`（来源: `python3 - <<'PY' ... detect_internal_contradictions ... PY` 输出）。profile 未跑（会把亚秒基线放大到不可比），不写未测量的倍数。
- 剩余瓶颈：上下文采样/anchor 扫描（`:259-314`）与每次重复 `re.finditer`（`:507-515`），均需改实现后重测；本轮只记录。

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: .agent-memory/prompts/five-questions.md:33 -->

**裁决：不采纳（可证安全删除量为 0 行；能删的都承担测试/公开 API/证据功能）。** 证据：前后行数均为 `11475 total`（来源: `git ls-files '*.py' -z | xargs -0 wc -l | tail -1` 输出 + `git status --porcelain` 仍 `34` 行）。

- 功能保全判据：`python3 _k_conflict_decision_tree.py` → `5 PASS, 0 FAIL`、`python3 _test_granularity_suite.py` → `15 个测试, 通过 15`、`python3 eval/run_cases.py` → `20/20 cases passed`、`python3 eval/run_cases.py --selftest` → `19/20`（非全绿，来源: 四条命令输出）。
- 规模：Python `11475 total`、shell `56 run_k_conflict_tests.sh`、detector 单文件 `869` 行（来源: `wc -l` / `git ls-files | xargs wc -l` 命令输出）。机器层基线写 `18 个源文件 / 3865 行 / 0 个测试文件 / runner=未识别`（来源: `.agent-memory/five-questions/minimax-m3-phase1.md:5-7`）；本轮实测 `FILES=40 DEFS=296 ZERO_NAME_USE=33`（来源: AST 扫描输出），并有 `5 + 15 + 20` 条可跑断言（来源: 三条测试命令输出），说明 auto 基线只反映静态探测口径，不能当 full 结论。
- 死符号扫描：`ZERO_NAME_USE=33`（来源: AST 扫描输出）；样例 `TestBackoff _test_git_push_retry.py:178`、`TestCheckDns _test_git_push_retry.py:43`、`list_model_ids _inbox/方法论/zotero_minimax_check.py:125`、`parse_agent_response .loop/review_agent.py:123`（来源: 同一次扫描输出）。`Test*` 类由 pytest 命名约定收集，其余为公开入口/插件接口；静态零引用不等于可删。
- 删除类别逐项判定：死代码 `0` 行、重复 `0` 行、过度抽象 `0` 行、冗余依赖 `0` 行（来源: `ZERO_NAME_USE=33` 扫描 + 三条测试全绿 + `git status` 无本轮删除；`0` 表示「本轮可证安全删除量」，不是仓库里不存在任何重复）。
- 不靠改口径达标：未删测试、未放宽断言、未 skip（来源: `git status --porcelain` 仍为原有 `34` 行，HEAD 未变）。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: .agent-memory/prompts/five-questions.md:37 -->

**裁决：采纳（六类已枚举，3 条可复现真漏洞；本轮不修，列待办）。** 「所有」不可证，故按输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限逐类扫，只报可复现项；真漏洞数 `3`（来源: 本文件 §3.1、§3.2、§3.3 三条复现命令输出）。

### 3.1 输入域：元数据剥离吞掉正文（真漏洞） <!-- 来源: _inbox/方法论/mm3_hallucination_detector.py:46-52 与本条复现命令 -->

`extract_body` 对全文中任意 `---` 做 `split('---', 2)` 并取 `parts[2]`（来源: `_inbox/方法论/mm3_hallucination_detector.py:48-51`）。复现（来源: `cd minimax-m3-phase1 && timeout 120s nice -n 10 python3 - <<'PY' ... PY` 输出）：输入 `"# Title\n---\nK = 3\nK = 5 in one paragraph\n---\nafter"` → `body= 'after'`、`direct_issues= 1`、`body_issues= 0`。后果：正文含 Markdown 水平线时，后续正文被整段丢弃，冲突检测器静默漏报（调用链来源: `:719-727`）。修法：只剥离文件开头 front-matter 的第一对 `---`，或用显式 meta 标记；验证：同一输入 `body_issues` 必须等于 `direct_issues`（来源: 本条复现命令）。不修理由：本轮只审不改，且修剥离逻辑会影响所有历史 PDF 摘要的解析面（来源: `README.md:111-123` 关于真实 PDF 未提交的边界声明）。

### 3.2 时序：`--year` 固定了年却没固定月（真漏洞） <!-- 来源: _inbox/方法论/mm3_hallucination_detector.py:57-70,83-103 与本条复现命令 -->

安全窗口从 `date.today().month` 计算，而调用方传入的 `current_year` 只参与年份比较（来源: `_inbox/方法论/mm3_hallucination_detector.py:65-70`、`:83-103`）。复现（来源: `cd minimax-m3-phase1 && timeout 120s nice -n 10 python3 - <<'PY' ... d.date = FixedDate ... PY` 输出）：同一输入 `arXiv:2606.16682`、同一 `current_year=2026`，真实日期 `2026-12-04` → `severity=HIGH`，把 `date.today()` 固定为 `2026-07-10` → `severity=MEDIUM`。后果：验收题 `M3-11` 的期望值随日历漂移（题面来源: `eval/cases.jsonl:11`），CI 在非七月会红/绿翻转；`--year` 的语义不完整。修法：安全窗口改由 `current_year` 对应的锚点日期或显式 `--as-of` 提供；验证：同一 `current_year` 下冻结两个日期，severity 必须一致。不修理由：本轮只审不改，且改动会重定义 M3-11 的期望口径（来源: `eval/cases.jsonl:11`）。

### 3.3 权限（CI 触发面）：path filter 指向不存在的文件（真漏洞） <!-- 来源: .github/workflows/test_k_conflict_decision_tree.yml:22-32 与本条复现命令 -->

CI 的 push/PR 路径过滤写 `mm3_hallucination_detector.py`（来源: `.github/workflows/test_k_conflict_decision_tree.yml:25`、`:32`），而实际被评测的 detector 在 `_inbox/方法论/mm3_hallucination_detector.py`（来源: `eval/cases.jsonl:6-15` 的 import 路径 + `wc -l` 输出）。复现（来源: `cd minimax-m3-phase1 && timeout 120s nice -n 10 python3 - <<'PY' ... fnmatch ... PY` 输出）：`_inbox/方法论/mm3_hallucination_detector.py [False, False, False, False, False]`，即改 detector 不会触发回归门。后果：核心检测逻辑的 PR 可以绕过唯一 CI 门（CI 步骤来源: `:52-68`）。修法：把过滤项换成真实路径并加 path-filter contract 测试；验证：复现命令中对应项变为 `True`，且改动 detector 的 dry-run PR 触发 workflow。不修理由：本轮只审不改，且 CI 配置属于需要人确认的治理面。

### 3.4 已查无命中的类（给判据）

- 并发：`grep -rn '^global \|^ *global ' ...` 与 `grep -rn 'threading\|multiprocessing\|asyncio' ...` 均无输出（来源: 两条命令输出）；detector 的 context/issue 状态均为函数局部（来源: `_inbox/方法论/mm3_hallucination_detector.py:214-315`、`:459-505`）。
- 失败注入：PDF 加载失败只打印警告并把 `pdf_text` 置空后继续（来源: `:810-817`），未发现裸异常穿透；`eval/run_cases.py` 的 `expr/raises` 异常被捕获并转成 case 失败（来源: `eval/run_cases.py:85-98`）。负例门有效：`--selftest` 得到 `19/20` 且 `selftest_exit=0`（来源: 命令输出）。
- 资源上限：超线性热点在 `_extract_context_tags` 的采样/anchor 扫描（来源: `:259-314`），实测 `reps=10/100/500 → elapsed=0.003591/0.011474/0.064380 s`（来源: 计时命令输出）；未发现无界循环外的额外资源门槛，长文本需单独压测（进待办）。
- 权限：未发现以 root/写系统路径为前提的运行路径；`grep -rn '^global ...'` 无共享全局（来源: 命令输出）。唯一的自动化触发缺口已计入 §3.3，不再重复计数。
- 做不到：「所有漏洞」的穷尽性证明不可给；上述六类为枚举方法，不承诺穷尽（题面来源: `.agent-memory/prompts/five-questions.md:38-39`）。

## 4. 假设你有无限时间，重新审视整个技术方案 <!-- 来源: .agent-memory/prompts/five-questions.md:41 -->

**裁决：采纳 1 条真该改的方向（把 CI 触发面/检测器路径与版本口径收敛成单一契约），不采纳整体重写。** 证据如下。

- 当前方案最贵的决定：核心 detector 作为 `_inbox/方法论/` 下的单文件脚本被多处按「仓库根文件名」引用（来源: `_inbox/方法论/mm3_hallucination_detector.py:715-732`、`eval/cases.jsonl:6-15`、`.github/workflows/test_k_conflict_decision_tree.yml:25,32`）。代价已表现为 §3.3 的 CI 盲区和 §3.2 的日期口径漂移；单文件 `869` 行（来源: `wc -l` 输出）同时承担 `6` 个子检测器（来源: `README.md:12,47`），没有包边界可供隔离测试。
- 如果今天重做：把 detector 提成 `detector/` 包，公开 `analyze_text()` 与 `analyze_file()`；CI path filter 从单一 manifest 生成；把 `current_year` 与 as-of 日期绑定为一个参数对象；`_k_conflict_decision_tree.py` 只保留为参考实现（来源: `_k_conflict_decision_tree.py:7-11` 的现有定位）。这不是推翻研究结论，只收紧边界。
- 迁移成本与回滚点：涉及现有 `11475 total` 行 Python 与 `40` 个文件（来源: `wc -l` + AST 扫描输出），并有 `34` 行未提交改动在工作树中（来源: `git status --porcelain` 输出），迁移前必须先与这些改动划清边界；回滚点为 HEAD `2ae153c81314e947f35603dcde8bba6e44c9bd75`（来源: `git rev-parse HEAD` 输出），用 `git revert` 可回退单提交，但工作树既存改动不在回滚范围内。人力/墙钟**未测量**，不写估算。
- 真该改 vs 更优雅：真该改 = §3.1/§3.2/§3.3 与单一路径契约；只更优雅 = 合并 offline suites 与大 CLI，会破坏 `README.md:19-30` 的复现入口，不采纳。
- 与 Q1/Q2 交叉：方案层改动不改变本轮性能/瘦身结论——实测提升仍 `0` 倍、安全删除仍 `0` 行（来源: `git status --porcelain` 仍 `34` 行 + 两个 `/usr/bin/time` 输出）。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍 <!-- 来源: .agent-memory/prompts/five-questions.md:45 -->

**裁决：采纳（列出 4 项有判据的差距；本轮只审不改，改动全部进待办）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `.github/workflows/test_k_conflict_decision_tree.yml:25,32` 过滤根文件名；复现 `_inbox/方法论/mm3_hallucination_detector.py [False, False, False, False, False]`（来源: `fnmatch` 命令输出） | 核心 detector 改动不触发 CI | 改为真实路径 + path-filter contract 测试 | 复现命令对应项为 `True`；dry-run PR 触发 workflow |
| 5.2 | `eval/cases.jsonl:11` 只固定 `current_year=2026`；复现同输入 `2026-12-04 → HIGH` / `2026-07-10 → MEDIUM`（来源: 冻结日期命令输出） | 验收期望随日历漂移 | 引入 as-of 日期参数与冻结时钟 fixture | 两个日期下 severity 一致；`--selftest` 仍非全绿 |
| 5.3 | `_inbox/方法论/mm3_hallucination_detector.py:48-51` 对任意 `---` 切分；复现 `direct_issues=1`、`body_issues=0`（来源: 复现命令输出） | 正文含水平线即静默漏报 | 只剥离开头 front-matter | 同一输入 `body_issues == direct_issues` |
| 5.4 | `.github/workflows/test_k_conflict_decision_tree.yml:48-50` 步骤名 `Set up Python 3.9` 但 `python-version: '3.11'`（来源: 文件行） | 文档/配置口径漂移，排障误判 | 同步步骤名与版本号 | workflow lint 无 drift 告警 |

不属于本轮的差距：`README.md:3` 声明 live-model claims 未测（来源: `README.md:3,181-183`），本轮无 `DEEPSEEK_API_KEY` 实测，不写「已验证」；`requirements.txt:3` 写 `pytest>=8.0`（来源: 文件行），本机 pytest 版本未测，进待办而非本轮判据。

---

## 待办 / 未做 <!-- 来源: .agent-memory/prompts/five-questions.md:23 -->

- **未做（本轮只审不改）**：修 §3.1 metadata 剥离；修 §3.2 as-of 日期口径；修 §3.3 CI path filter；§5.1–§5.4 的测试/文档/配置修补；Q4 的 `detector/` 包化与长文本压测。建议顺序：先补 §3.2 冻结时钟测试与 §3.1 正文保真测试（来源: 两条复现命令输出），再改实现；CI path filter 与步骤名同批改；包化最后做。
- **做不到**：`100 倍` 目标（`0.04 s` 基线除以 `100` 得 `0.0004 s`，低于裸解释器 `0.03 s`，来源: 两个 `/usr/bin/time` 输出）；「所有边界」的穷尽性证明（六类已枚举，来源: `.agent-memory/prompts/five-questions.md:38-39`）；live M3 调用与「0 HIGH 误报」复核（真实 PDF 未提交且无凭据，来源: `README.md:118-123,181-183`）。
- **没做**：不改源码/数据/配置、不 commit、不 push；`git status --porcelain` 仍 `34` 行且 HEAD 未变（来源: 命令输出）。
- **真漏洞数**：`3`（来源: §3.1–§3.3 三条复现命令输出）。
- **五条裁决**：Q1 不采纳（提升 `0` 倍，目标低于启动成本；来源: `/usr/bin/time` 输出）；Q2 不采纳（安全删除 `0` 行；来源: AST 扫描 + 三条测试全绿）；Q3 采纳（六类枚举、`3` 条真漏洞；来源: 三条复现命令）；Q4 采纳单一路径契约、不重写（来源: `eval/cases.jsonl:6-15` + workflow 行）；Q5 采纳 `4` 项有判据差距（来源: 本表四行证据）。
- **一句话总结**：先修 §3.3 的 CI path filter——它让核心 detector 的改动绕过唯一回归门，成本最低且判据最硬（来源: `.github/workflows/test_k_conflict_decision_tree.yml:25,32` + `fnmatch` 复现输出）。
