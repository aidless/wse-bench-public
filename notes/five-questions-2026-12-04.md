# 五问：wse-bench-public（2026-12-04）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。本轮**只审不改**：不动源码/数据/配置，不 commit/push；探针产物全部写 `/tmp` 并即时删除。
底物：`git -C wse-bench-public rev-parse HEAD` → `43001ddde42b`（sha12，`git log -1 --format=%H | cut -c1-12`）；`git status --porcelain` → 仅 `?? results_dev_backfill/`（未跟踪目录，40K，`du -sh` 输出），`git ls-files -m | wc -l` → `0`（无已跟踪文件被外部改动，无需记录 diff/恢复）。项目是嵌套独立 git 仓（`git rev-parse --show-toplevel` → `/home/liuzewen/F:\deepseek/wse-bench-public`）。

verifier（本轮实跑，命令原文 + 关键输出原文）：
- `python3 scripts/resource-guard.py --check` → 无输出，`EXIT=0`（工作区根运行）。重活仍全部 `nice -n 10`、单命令 `timeout ≤120s`。
- `cd wse-bench-public && nice -n 10 timeout 120 python3 -m pytest tests/ -q` → `12 passed in 0.51s`，`PYTEST_EXIT=0`（命令输出）。
- `cd wse-bench-public && /usr/bin/time -f 'wall=%e s user=%U sys=%S maxrss=%M KB' nice -n 10 timeout 120 python3 demo.py` → `audit    : PASS — artifacts are internally consistent; 3 redactions are documented, not silent`，`wall=0.11 s user=0.07 sys=0.02 maxrss=18576 KB`，`DEMO_EXIT=0`（命令输出）。
- `nice -n 10 timeout 60 python3 eval_self_evolution.py --verify` → `HASH LOCK: TAMPERED [('T029', ...), ('T030', ...), ('T031', ...)]`，`VERIFY_EXIT=2`（命令输出；文档化 redaction，fail-closed 按设计，`tests/test_release_audit.py:101-111` 有断言）。
- `nice -n 10 timeout 60 python3 eval_self_evolution.py --selfcheck` → `TAMPER DETECTED ...`，`SC_EXIT=2`，`wall=0.09 s maxrss=20056 KB`（命令输出；见 5.2）。
- 规模：`find . -name '*.py' -not -path './.git/*' -not -path '*/__pycache__/*' -print0 | xargs -0 wc -l | tail -1` → `12474 total`，文件数 `117`（同 find `| wc -l`）；根目录 `ls *.py | wc -l` → `114`（命令输出）。
- 死符号 AST 扫描（本轮临时 heredoc，非落盘脚本）→ `FILES=117 DEFS=178 ZERO_NAME_USE=1`，唯一零引用 `_audit_r13.py:44 is_pass_for`（命令输出）。
- `grep -rn '(?<![\w.])(eval|exec)\s*\('`（Python re，逐行扫 117 个 .py）→ 真实调用 **0** 处；唯一命中 `build_bench.py:36` 是字符串字面量 `"source": "openai/human-eval (GitHub)"`（命令输出）。机器层基线的「eval/exec 16 处」是把 `.eval()`（torch 模型切换）与字符串误计，本轮更正。

采样口径：核心 harness `eval_self_evolution.py`（607 行，`wc -l`）**全文精读**；`demo.py`（56 行）、`tests/` 两文件（186 行）、`Makefile`、`README.md` 前 110 行、`.github/workflows/pr-checks.yml` 全文精读；其余 ~100 个 `_*.py` 复现脚本按「机器层信号定位 + grep 抽查」采样（`_download_qwen3b.py` 全文、`_eval_dpo_r28_v2_v144.py:55-70`、`_audit_r13.py:30-60`、`build_bench.py:30-45`），未逐一精读——它们是文档性 provenance 记录（`README.md:17-24` 自述），漏洞枚举以评分/门控主链路为主。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: 题面 five-questions.md:29；基线 wall=0.11s/0.09s 见 verifier time 输出 -->

**裁决：不采纳（只审不改，实测提升 0 倍；100 倍目标与底物量纲不匹配）。** 证据：`git ls-files -m | wc -l` → `0`，未改任何代码（命令输出）。

- 基线（本仓可跑的两个入口）：`demo.py` → `wall=0.11 s maxrss=18576 KB`；`--selfcheck` 到哈希门中止 → `wall=0.09 s`（两条 `/usr/bin/time` 输出，见 verifier）。工作量 = 读 144K manifest（`du -sh assets/bench_manifest.json`）+ 156 次 sha256（`eval_self_evolution.py:37-45`）。0.11 s 的绝大部分是 CPython 冷启动；100 倍即 ~1.1 ms（0.11÷100，题面目标），低于解释器启动成本，做不到。
- 真正的重路径（模型推理/DPO 训练，`_dpo_train_r23.py`、`_r28_largen_replication.py`）依赖 GPU 与 6GB 模型下载（`README.md:88`），本轮禁下载数据集/模型 + AGENTS.md 第 17 条禁本地长跑，**未测量**，不给倍数。
- 纯 Python 热点（复杂度分析，非 profile）：`bootstrap_delta_ci` 是 O(n_boot×m)=2000×156≈31.2 万次循环（`eval_self_evolution.py:191-208`，常量 `n_boot=2000`、manifest 156 题）；换 numpy 向量化可提常数倍，**预计未测量**，不写为收益。`mcnemar_exact` 用 `math.comb` 逐项算 pmf 是 O(n²) 大整数运算（`eval_self_evolution.py:181-187`），n=156 时仍是毫秒级，非瓶颈。

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: wc -l 12474 total；AST 扫描 ZERO_NAME_USE=1 -->

**裁决：不采纳（可证安全删除量 ≈ 5 行，远不到一半；大头是承担 provenance 功能的发布产物）。** 证据：`git ls-files -m` → `0`，没删任何代码（命令输出）。

- 功能保全判据：`python3 -m pytest tests/ -q` → `12 passed in 0.51s`（命令输出）；没有删测试/改断言。
- 规模与构成：全仓 Python `12474 total` 行 / 117 文件（find+wc 输出）；其中根目录 114 个脚本（`ls *.py | wc -l`）绝大多数是 `_ledger*.py`（22 个）、`_make_*_results.py`（9 个）、`_append_docs_r*.py`（7 个）等一次性轮次脚本（`ls` 输出计数）。README 明言这是「data + report release, not a runnable package」，脚本作为「provenance records … treat them as documentation」（`README.md:17-24`）。**删它们 = 删发布承诺的功能面**，按题面通用约束第 2 条（缩功能凑数=作废）不能算合法瘦身来源。
- 死符号：AST 全仓扫描 `DEFS=178 ZERO_NAME_USE=1`，唯一零引用 `_audit_r13.py:44-45 is_pass_for`（2 行函数体，`sed -n '40,45p'` 输出）——但它所在的 `_audit_r13.py` 本身是 r13 审计的 provenance 记录，删函数会改变历史脚本字节。保守可证安全删除量：0–5 行。
- 重复代码：`_make_v*_results.py` 9 个文件形态相似（文件名模式，`ls` 输出），理论上可合并为一个参数化脚本；但每个对应一轮冻结结果的生产过程（`results_production_agg5_v*.json` 系列），合并同样破坏 provenance。**未做**相似度测量，不报行数。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: 六类枚举见下；4 条真漏洞均有复现输出 -->

**裁决：采纳（六类枚举，发现 4 条可复现真漏洞 + 2 条低危边界；本轮不修，列待办）。** 「所有」不可证，只报可复现项与已查判据。全部探针在内存或 `/tmp` 临时文件中进行，仓库零写入（收尾 `git status --porcelain` 仍仅 `?? results_dev_backfill/`）。

**3.1 gate/aggregate 的 `verified` 是自报布尔，伪造 results 可直通 PROMOTE（权限/输入域）— 真漏洞** — `eval_self_evolution.py:527-529`（gate 只查 `b.get("verified") and c.get("verified")`）、`:311-313`（aggregate 同款）。
复现（CLI，两份手工 JSON 写 /tmp，不带 `--record`，账本未动）：
```
E2 rc=0 (no --record, ledger untouched)
GATE decision=PROMOTE
  baseline : dev=0.000 hidden=0.000 fresh=0.000 overall=0.000 pass=0/156
  candidate: dev=1.000 hidden=1.000 fresh=1.000 overall=1.000 pass=156/156
  McNemar  : discordant(b,c)=(0,156) p=0.0000 | bootstrap CI95 of overall-delta=[1.000, 1.000]
```
（来源: 本轮 heredoc 探针，baseline=全 0 分、candidate=全 1 分、各带 `"verified": true`，`subprocess.run(['python3','eval_self_evolution.py','--gate',...])`）。`--score` 路径确实先验题目哈希（`:217-222`），但 gate/aggregate 对**输入 results 文件**没有任何哈希/签名绑定——`verified:true` 谁都能写。加 `--record` 即把伪造晋升写进 append-only 账本（`:590-602`）。这击穿的是本仓的核心卖点「eval-gated 反自欺」（`README.md:10-13`）。修法：results 里带上 manifest sha256 + submissions sha256，gate 时重验；或 gate 强制从 submissions 重算。验证：上述伪造输入必须 exit≠0。为什么不修：只审不改；触发前提是有人手工构造 results（正常管线由 `--score` 产出），但「防的就是绕过管线的自欺」，威胁模型内成立。

**3.2 aggregate 对缺键静默补 0 分且输出 verified=True（输入域）— 真漏洞** — `eval_self_evolution.py:318`（`r["scores"].get(tid, 0.0)`）、`:328`（输出硬编码 `"verified": True`）。
复现：K=2 聚合，一份全 156 键 0.5 分、另一份只有前 10 键 0.9 分（其余 146 键缺失）：
```
P2 partial-keys rc=0 overall=0.279 verified=True (missing keys silently scored 0)
```
（来源: 本轮 CLI 探针 `--aggregate <full> <partial> --out /tmp/wse_p_out.json`）。缺了 94% 题的 run 被当成「该题得 0 分」参与中位数，拉低聚合分且无任何警告；对照 `--gate` 同场景直接崩（3.4），同一缺失在两条路径行为不一致。修法：缺键数 >0 时 abort 或显式列出缺键清单。验证：partial 输入必须 exit≠0 或输出含 missing 列表。

**3.3 score_all/score_task 对非法 split 与非字符串提交的崩溃/误判（输入域/失败注入）— 真漏洞（两个面）** — `eval_self_evolution.py:229`（`split_sum[t["split"]]` 无守卫）、`:115`（`re.findall(..., sub, re.M)` 假定 str）。
复现（内存内，剔除 T029-31 后重锁哈希以通过哈希门）：
```
C1 EXC KeyError KeyError('train')
Q2 markdown_sections None -> EXC TypeError expected string or bytes-like object, got 'NoneType'
Q2 fact ['a'] -> 1.0
R1 list-sub: 1.0
```
（来源: 本轮 heredoc 探针：manifest 某题 `split="train"` → `score_all` 裸 KeyError；`score_task` 喂 `None`/list）。list 提交经 `norm(str(s))`（`:67-68`）变成 `"['agentbench','thudm']"` 仍含关键词拿满分——JSON 里混入非字符串提交不会报错而是**可能得满分**，与 `score_json` 对 list 返回 0.0（B1 探针输出 `B1 0.0`）行为不一致。修法：`score_all` 入口校验 split ∈ {dev,hidden,fresh}、sub 必须是 str，违者显式报错。验证：三条输入均须得到明确错误而非 KeyError/满分。

**3.4 gate 对基线/候选键集不一致裸崩（失败注入）— 真漏洞（可用性）** — `eval_self_evolution.py:541` 调 `bootstrap_delta_ci`，`:198` `cand_scores[i]` 无缺键守卫。
复现（CLI，candidate 只含前 100 键）：
```
O1 rc=1
KeyError: 'T101'
```
（来源: 本轮 CLI `--gate` 探针，stderr 末行）。裸 traceback 而非契约化错误信息；且发生在 `per_question_pass` 已把缺键当 0 分算完 McNemar **之后**（`:165-171` 用 `.get(tid, 0.0)`），同一份输入前半段静默降级、后半段崩溃。修法：gate 入口断言两侧键集 == manifest 题集。验证：缺键输入 exit 2 + 明确报错。3.2/3.3/3.4 同根：**缺键/非法类型没有统一入口校验**。

**低危边界（已复现，影响小，列待办不单独算真漏洞）：**
- license 匹配大小写/别名敏感：`ev.license_allowed("mit")` → `False`、`"Apache-2.0"` → `False`（I1 探针输出；`eval_self_evolution.py:50-64` 精确集合匹配）。方向是 fail-closed（误拒不漏放），只造成合规许可证被误 BLOCK。
- `score_json` 的 `max_words` 只检查 `required[0]` 一个键：`{"a":"ok","b":"x"*5000}` + `max_words:1` → `1.0` 满分（J2 探针输出；`eval_self_evolution.py:106-110`）。长度约束形同虚设于其余键；属 rubric 设计缺陷，现有题库是否用到多键+max_words 组合**未查**。

**已查无命中的类（判据）：**
- 并发：`append_ledger` 读-改-写无锁无原子替换（`eval_self_evolution.py:211-214`，grep `flock|fcntl|atomic|os.replace` 无命中）——两个 gate 并发 `--record` 理论上丢条目；但本仓是单人离线发布仓，无并发写入路径（tests/CI 均串行，`pr-checks.yml` 单 job），**未复现**（需要构造双进程竞态，收益低），记为设计弱点入待办。
- 资源上限：`bootstrap_delta_ci` n_boot=2000 固定（`:191`），无用户可控放大参数；`tests/test_repo_hygiene.py:22` 有 `MAX_FILES=3000` 与 5MB 单文件上限（`sed` 输出）。已查，无失控放大点。
- 时序：`--snapshot/--rollback` 用 `shutil.copy`（`:348-362`），rollback 后重验哈希，无 TOCTOU 敏感面（单机单用户）。已查，无命中。
- 动态执行：真实 `eval(`/`exec(` 调用 0 处（verifier 正则扫描输出；机器层的 16 处系 `.eval()` 误计）。`trust_remote_code=True` 36 处（`grep -rn | wc -l`）存在于训练/评测脚本——加载 HF 模型时执行远端代码，属已知供应链信任决策，模型固定为 Qwen 官方仓（`_eval_dpo_r28_v2_v144.py:55-57`），不算本仓逻辑漏洞，记入待办供 pin revision。
- 吞异常：`_download_qwen3b.py:24-26` `except OSError: pass` 只影响下载体积统计打印，不影响模型完整性（机器层已标，本轮读全文确认无害）。`score_json` 的 `except Exception: return 0.0`（`:93-94`）是评分契约（非法 JSON=0 分），合理。

## 4. 假设你有无限时间，重新审视整个技术方案 <!-- 来源: README.md:17-24 发布仓定位；3.1 复现输出 -->

**裁决：采纳 1 条真该改（给 results/verified 建立密码学绑定），不采纳整体重写。**

- 当前方案最贵的决定：**「verified」信任链止步于题目哈希，results 文件本身无签名**（`eval_self_evolution.py:217-222` 验题、`:527-529` 只读布尔）。整个仓的价值主张是「eval-gated 反自欺 + append-only 账本」（`README.md:10-18`），但账本入口的信任锚是一个可手写的布尔——3.1 的伪造 PROMOTE 就是这个决定的直接代价。第二贵的决定是把 ~100 个一次性轮次脚本原样发布为 provenance（`README.md:17-24`），它换来可追溯性、代价是 12474 行里大半不可复用（第 2 条据此不能删一半）——这个交换**值得保留**，是发布仓的正确取舍，不是缺陷。
- 如果今天重做：`--score` 输出时嵌入 `manifest_sha256` + `submissions_sha256` + 生成时间；`--gate/--aggregate/--record-baseline` 重验两哈希并拒绝裸 `verified:true`；账本条目引用 results 哈希形成链。改动集中在 `eval_self_evolution.py` 一个文件（607 行，`wc -l`），不动 156 题与 37 条历史账本（`demo.py` 输出 `156 tasks · 14 cohorts`、`37 entries`）。
- 迁移成本与回滚点：历史 results JSON（`ls results_*.json` 数十份）不含新字段，需兼容期（旧格式警告放行或一次性补签）；人力/墙钟**未测量**。回滚点 = 当前 HEAD `43001ddde42b`（`git rev-parse` 输出），单 commit revert 即回。
- 真该改 vs 更优雅：真该改 = 3.1 信任链 + 3.2–3.4 统一入口校验（同一文件内小改）；只是更优雅 = 把 114 个根脚本收进 `scripts/` 包结构、合并 `_make_v*` 系列——破坏 README 引用的路径与 provenance 对应关系，不采纳。
- 与第 1/2 条交叉：签名校验给 gate 增加一次 sha256（微秒级），不改变第 1 条「解释器启动是下限」的结论；不新增可删代码，第 2 条结论不变。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍 <!-- 来源: 下表每行附 path:line 或命令输出 -->

**裁决：采纳（3 项有判据的差距；只审不改，改动列待办）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `README.md:19` 写「ships … **no test suite** — running `pytest` here finds nothing, by design」，但 `tests/` 存在且 `python3 -m pytest tests/ -q` → `12 passed in 0.51s`（命令输出）；`README.md:148` 又写 `# 8 passed`（实际 12，`grep -c 'def test' tests/*.py` → 8+4） | README 三处自相矛盾：说不存在测试 / 说 8 passed / 实际 12 passed；发布仓的门面文档失真 | 更新 L17-24 段落与 L148 注释为当前事实（12 tests，CI 阻断） | `grep -n 'no test suite\|8 passed' README.md` 无命中；文中数字与 pytest 输出一致 |
| 5.2 | `--selfcheck` 在发布仓恒 exit 2（`SC_EXIT=2`，TAMPER DETECTED，verifier 输出）：`selfcheck` 走 `score_all`（`eval_self_evolution.py:241-249` → `:217-222`）而 manifest 含 3 个文档化 redaction；`README.md:16` 仍把 `--selfcheck` 列为用法 | 帮助文本宣传的入口在本仓不可用，且无「按设计失败」提示（对比 `--verify` 有 `tests/test_release_audit.py:101` 钉住其行为） | selfcheck 跳过 REDACTED 集合（同 `demo.py:20`）或打印「发布仓请用 demo.py」并 exit 2；README 同步 | 改后 `--selfcheck` 对 153 题满分或给出明确指引；新增测试钉住该行为 |
| 5.3 | `README.md:53` 写复现脚本是「`_r28_*` (without leading underscore)」，但仓内 `ls r28_*.py` → No such file，实际文件都带下划线（`_r28_largen_replication.py` 等，`ls` 输出）；`README.md:54` 引用 `_r27_strict_ablation.py`，该文件不存在（`ls` → No such file；L91 已注明 not committed，但 L54 表格未同步） | 组件表指向不存在的文件名，读者按表找不到入口 | L53 改为 `_r28_*`（带下划线），L54 标注 not committed 并指向保留的 results JSON | `README.md` 表格中每个文件路径 `test -f` 通过或显式标注缺失 |

不属于本轮的差距：`requirements.txt` 全部不 pin 上限（`cat` 输出，自述「intentionally unpinned」）——发布仓可接受，留待 CI 矩阵验证；CI 六 workflow 存在（`ls .github/workflows/`），`pr-checks.yml` 已是阻断式 compileall+pytest（读全文），远端实跑结果本轮未验证（不访问远端）。

---

## 待办 / 未做

- **未做（只审不改）**：3.1 results 签名绑定（最优先，见第 4 条）；3.2 aggregate 缺键拒绝；3.3 split/提交类型入口校验；3.4 gate 键集断言；低危两项（license 归一化、max_words 全键检查）；`append_ledger` 原子写+锁；`trust_remote_code` 36 处 pin model revision；5.1–5.3 文档修正。建议顺序：3.1 → 3.2/3.3/3.4（同文件一次改）→ 5.1–5.3 → 低危项。
- **做不到**：100 倍性能（demo 基线 0.11 s，目标 1.1 ms 低于解释器启动；重路径禁下载模型/禁本地长跑，未测量）；删一半（provenance 脚本是发布功能面，可证安全删除 ≈0–5 行）；「所有边界」的穷尽证明（六类已枚举，4 真漏洞 + 2 低危均附复现）；~100 个 `_*.py` 复现脚本的逐行精读（采样口径见开头）。
- **没做**：不改源码/数据/配置、不 commit、不 push（`git ls-files -m` → `0`，`git status --porcelain` 仅原有未跟踪目录）；探针临时文件已全部 `os.unlink`（各探针脚本末尾），/tmp 残留仅 demo/selfcheck 输出文本 <10KB。
- **一句话总结**：先给 results 文件加 manifest+submissions 双哈希绑定并让 gate 重验——现在一个手写 `"verified": true` 就能让全 0→全 1 的伪造候选拿到 `GATE decision=PROMOTE`（3.1 复现输出），这击穿的是整个仓存在的理由。