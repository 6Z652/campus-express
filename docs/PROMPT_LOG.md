# 提示词日志（模板）

> **重要：本文件是模板，不是已完成记录。请组员按本人实际与 AI 工具的交互逐条补录，禁止编造提示词或产出。**
>
> 用途：还原 AI 辅助开发过程，说明「为什么这样问、AI 给了什么、人如何取舍」，供课程检查与复盘。提交前请把示例占位行替换为真实记录。

## 填写说明

- 「提示词」尽量记录原始提问（可节选关键句），不要事后美化成理想版本。
- 「用途」对应需求拆解 / 代码生成 / 测试编写 / 调试排错 / 文档撰写 / 重构等。
- 「AI 产出摘要」写主要结论或代码片段所在文件，不必全文粘贴。
- 「采纳情况」填 `全量采纳 / 修改后采纳 / 部分采纳 / 弃用`，弃用请写原因。
- 「后续验证」写具体测试或操作，例如 `pytest -q`、`scripts/smoke.py`、页面点击某按钮。

## 提示词记录

| 编号 | 日期时间 | 成员 | AI 工具 | 用途 | 提示词（原文或关键节选） | AI 产出摘要 | 采纳情况 | 后续验证 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 |
| 2 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 |
| 3 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 | 【待填写】 |
| 4 | 2026-11-19 12:52 | 李艳慧 | WorkBuddy（DeepSeek-V4-Flash） | 测试编写 | “给 UC-03 扫码入库补两个异常/边界测试，重点验证幂等不覆盖首次信息和连续入库货架位递增” | 建议 2 个用例：重复提交保留首次记录、连续入库得 A-1-06-006 / A-1-07-007，并插入 `tests/test_api.py` 的 UC-03 段而非文件末尾 | 修改后采纳 | `python -m pytest tests/test_api.py -q` → 26 passed；`python -m pytest -q` → 39 passed |

| 5 | 2026-11-19 16:05 | 赵佳悦 | WorkBuddy（DeepSeek-V4-Flash） | 测试编写 | “给 UC-01 取件码查询补两个边界测试：首尾空格、小写区号；再补一个入库后立刻能查到的集成用例，验证生成和解析用的是同一套规则” | 给出 3 个用例：空格裁剪后正常返回、小写区号判 400、入库→查询闭环；第三条建议断言「解析货架号 == `packages` 表 `shelf_label`」而不是写死 `A-1-06-006` | 修改后采纳（把硬编码货架位改成与入库返回值比对，seed 增减时不会误挂） | `python -m pytest tests/test_api.py -q` → 29 passed；`python -m pytest -q` → 42 passed |
| 6 | 2026-11-19 20:39 | 张春亚 | WorkBuddy（AI 编程助手） | 需求核对 | 「我是任务4 张春亚」+ 附《软件项目实践指导书 V6.0》与《四人提交包_合订.zip》，要求按成员 D 的交付清单逐项完成 | 确认任务 4 = 成员 D / UC-04 出库核验与代取授权；列出须交付的 `uc04_checkout.py`、`UC-04.md`、`screenshots/README.md`，以及 7.2 节须本人手写的约束 | 全量采纳 | 对照 `00_开工说明.md` 与 `00_四人分工总览.md` |
| 7 | 2026-11-19 20:52 | 张春亚 | WorkBuddy | 环境复原 / 依赖安装 | 「工程在这个 zip 里，解出来用真实工程跑测试」；pip 报 `No matching distribution found`，要求排查 | 定位到 pip 索引不可用但直连 PyPI 正常，改为按版本精确拉取 wheel 后 `pip install --no-index --find-links wheels`，装齐 fastapi 0.115.6 / starlette 0.41.3 / pydantic 2.14.3 / pytest 9.2.0 | 修改后采纳 | `python -m pytest -q` 基线 37 passed |
| 8 | 2026-11-19 21:01 | 张春亚 | WorkBuddy | 缺陷挖掘 | 「我先实测几个怀疑的边界分支，确认哪些是真缺口」——要求先写探针脚本枚举未覆盖分支，再决定补哪些测试 | 探针实测 6 个分支：发现①已出库包裹仍可登记异常件并把状态回退为 `exception`；②同一包裹可重复登记多条异常记录（异常清单出现 3 条）。另确认「授权码属于别的取件码」「异常件登记查无此码」两条分支逻辑正确但无测试覆盖 | 修改后采纳 | `probe_uc04.py` 真实响应（未入库，验证后删除） |
| 9 | 2026-11-19 21:08 | 张春亚 | WorkBuddy | 代码修复 | 「修复异常件登记的状态机缺陷：只有仍在库的包裹才允许登记，重复登记返回 409」 | `uc04_checkout.py` 异常件分支前置 `status` 校验，新增两条 409 文案（已出库 / 已登记过），并同步模块 docstring 的异常分支清单（+18 行） | 修改后采纳 | 回退代码跑新测试 → 2 failed；恢复后 → 2 passed |
| 10 | 2026-11-19 21:12 | 张春亚 | WorkBuddy | 测试编写 | 「为这两条缺陷补回归测试，并补齐授权码归属不匹配、ttl 边界」 | `tests/test_api.py` 新增 5 个用例（授权码归属不匹配且无副作用、异常件查无此码、已出库登记异常件、重复登记异常件、`ttl_minutes=1` 有效性下界），新增 `OTHER` 常量 | 修改后采纳 | `python -m pytest -q` → 本人分支 **42 passed**（原 37）；合并其他成员分支后 **47 passed** |
| 11 | 2026-11-19 21:20 | 张春亚 | WorkBuddy | 文档同步 | 「把 UC-04.md 的异常流表按实际代码补齐，别让文档和代码对不上」 | `UC-04.md` 异常流新增 E9/E10 两行、B3 基本流补前置校验步骤、验收要点补「状态机回退」与「授权码双重判断」说明 | 全量采纳 | 逐条比对 `uc04_checkout.py` 的 `detail` 文案 |
| 12 | 2026-11-19 22:09 | 朱蒙蒙 | WorkBuddy（DeepSeek-V4-Flash） | 需求梳理 / 差距审计 | “我是成员 B 朱蒙蒙，根据四人提交包，完成我这部分的内容。”随消息附《软件项目实践指导书 V6.0》与 `四人提交包_合订/` | 通读 `00_开工说明.md`、`UC-02.md`、`forecast.py`、`test_forecast.py` 后列出四处缺口：报告 5.2.2 称已补 E8/E9、实测只有 13 例；报告称 NULL 分支已修、代码仍会 `float(None)` 抛 `TypeError`；`PROMPT_LOG`/`AI_CONTRIBUTION` 仍是模板；`docs/screenshots/` 无图 | 修改后采纳（按缺口排序，先复现后修） | 手工复现 `average_service_minutes({11: None, 12: 3.0}, 11)` → `TypeError: float() argument must be ... not 'NoneType'`，确认缺陷真实存在 |
| 13 | 2026-11-19 22:12 | 朱蒙蒙 | WorkBuddy（DeepSeek-V4-Flash） | 代码修复 | “先修 `average_service_minutes` 的 NULL 分支：当前时段值为 NULL 时按「无该时段数据」回退到全局均值，不要抛异常；函数文档也要同步” | `if current_hour in history: return float(...)` 改为 `value = history.get(current_hour)` + `if value is not None`，NULL 与缺键走同一条回退分支；模块 docstring 第 1 条补「或值为 NULL（采集缺失）」 | 全量采纳（未改动其他函数，`forecast.py` 119 → 123 行） | `python -m pytest tests/test_forecast.py -q` → 15 passed |
| 14 | 2026-11-19 22:15 | 朱蒙蒙 | WorkBuddy（DeepSeek-V4-Flash） | 测试编写 | “按报告 6.4 已写的口径补 E8、E9 两例：E8 是历史表当前时段值为 NULL，E9 是只要有人排队就不该显示 0 分钟。断言要能真正卡住缺陷，不要写成恒真” | `test_history_hour_value_none_falls_back_to_global_mean`（`{10:1.0, 11:None, 12:3.0}` → avg 2.0、wait 6、推荐 10 点）与 `test_nonzero_queue_never_reports_zero_wait`（`predict_wait_minutes(1, 0.2) == 1`、`(1, 0.5, servers=3) == 1`） | 修改后采纳：E9 断言从 `>= 1` 收紧为精确 `== 1`，否则 `ceil` 被换成 `round` 或 `int()` 截断时抓不住 | `python -m pytest tests/test_forecast.py -q` → 15 passed；`python -m pytest -q` → 44 passed（main 42 例 + 本人 2 例） |
| 15 | 2026-11-19 22:22 | 朱蒙蒙 | WorkBuddy（DeepSeek-V4-Flash） | 文档同步 | “E8/E9 要同步进 `UC-02.md` 的异常流表和验收要点，文档不能和代码对不上” | `docs/usecases/UC-02.md` 基本流公式补 NULL 回退、异常流表新增 E8/E9 两行（指向真实用例名）、验收要点补「15 个用例」「NULL 先剔除」「有人排队 ≥ 1 分钟」 | 全量采纳 | 比对表格用例名与 `pytest --collect-only -q` 输出，E1～E9 九条与用例一一对应 |
| 16 | 2026-11-19 22:35 | 朱蒙蒙 | WorkBuddy（DeepSeek-V4-Flash） | 运行验证 / 截图 | “启动前后端，把「刷新预测」的真实结果截下来放进 `docs/screenshots/`，数字要和这次跑出来的一致，不要用示例值” | `uvicorn` 起后端 + `http.server` 起前端，页面加载即拉 `GET /api/queue/forecast`，截取当前时段／待取件数／平均单人时长／预计等待／拥挤等级／推荐错峰时段／提示／算法八行 | 全量采纳（整页截图保留「后端地址 127.0.0.1」与「连接正常」，可看出本机真实运行） | 截图中的 `pending_count=5`、`avg_service_minutes=1.55`、`predicted_wait_minutes=4` 与同一次 `curl /api/queue/forecast` 响应逐字一致 |

> 第 12~16 条为成员 B（朱蒙蒙）2026-11-19 晚的 UC-02 补充迭代记录。

> 第 6~11 条为成员 D（张春亚）2026-11-19 晚的 UC-04 补充迭代记录。第 8~11 条发生在一轮连续对话中，由 AI 按本人「直接完成」的授权代为执行，「提示词」列记录本人当时提出的实际诉求（原文或转述），非事后补写版本。

（行数按实际交互次数增减。）

## 建议补录的场景（供组员参考，非既成事实）

以下仅为**建议记录的方向**，请按真实发生情况填写，未发生就不要写：

1. 让 AI 把用例文档拆成 API 分组与目录结构。
2. 让 AI 生成某个 UC 的 FastAPI 路由与异常分支。
3. 让 AI 为预测算法补充边界条件（0 人排队、高峰、无历史数据）的测试。
4. 让 AI 排查测试失败原因（如 Pydantic 422、TestClient 用法、SQLite 隔离）。
5. 让 AI 生成前端 Tab 切换与 Fetch 调用代码。
6. 让 AI 审阅 `.devcontainer/devcontainer.json` 与 CI 配置。

## 声明

- 本日志只记录真实发生的交互；骨架代码由本次会话中的 AI 助手生成，这部分需组员在复核后按实际补录，不得虚构为本人操作。
- 日志中如引用测试结果，必须与 `docs/smoke_test_output.txt` / `docs/REAL_METRICS.json` 的真实数字一致。
