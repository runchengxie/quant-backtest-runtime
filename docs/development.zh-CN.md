# 开发与检查

Go 实现使用 Go 1.27.3，并锁定 `go.mod` 和 `go.sum`。需要运行 gofmt、`go vet ./...` 和 `go test -race ./...`，再按 [Go 使用指南](go-runtime.zh-CN.md)构建源码之外的 CLI，执行真实引擎集成测试。原来的 Python 检查继续保留。

[English page](development.md)

## 本地检查

在独立任务 worktree 根目录执行。

```bash
uv sync --locked --extra legacy --group dev --python 3.13
uv run --locked --extra legacy ruff check src scripts tests
uv run --locked --extra legacy ruff format --check src scripts tests
uv run --locked --extra legacy ty check src scripts
uv run --locked --extra legacy coverage erase
uv run --locked --extra legacy coverage run -m pytest -q
uv run --locked --extra legacy coverage combine
uv run --locked --extra legacy coverage report
uv run --locked --extra legacy python scripts/smoke_backtest.py
uv run --locked --extra legacy pip-audit --local
uv run --locked --extra legacy --group docs mkdocs build --strict
uv run --locked --extra legacy --group docs python project_tools/check_locale_navigation.py
git diff --check
```

CI 在 Linux 的 Python 3.12 和 3.13 环境运行上述静态检查、测试和 CLI 示例。依赖安全审计在 Python 3.13 环境执行。

文档站点由 `.github/workflows/docs.yml` 构建并发布到 GitHub Pages。站点构建使用严格模式，发现失效的内部链接时会失败。

PR 也会构建文档，检查中英文侧栏、HTML 语言和主题切换文案。语言只影响展示，不改变请求字段或结果数据。页面 hook 保留主题方案与图标，对不带 `zh-CN` 后缀的文档路径使用英文。PR 检查不发布站点。

Ruff 检查常见错误、导入顺序、易错写法、过时语法和复杂度，单个函数的圈复杂度上限为 10。ty 检查运行时代码与维护脚本。JSON 动态字段仍有 `Any`，其内容约束由请求校验和测试共同保证。

## 覆盖率与测试边界

coverage 同时统计语句和分支，并启用 Python 子进程采集。独立 worker 测试的数据通过 `coverage combine` 合并。CLI 为子进程限制环境变量，部分间接启动的 worker 不会继承采集配置，因此还保留直接启动 worker 的集成测试。

当前总覆盖率门槛为 75%，按语句和分支合并计算。提高门槛应以补充行为测试为前提，不能用排除代码或删除断言来达标。操作系统强制杀死的进程可能无法写出覆盖率数据。

测试覆盖请求指纹和幂等性、状态更新竞争、取消、超时、启动失败、过期恢复、结果篡改，以及 v1 至 v4 的实际子进程回放，包括序列执行与成交记账结果校验。`scripts/smoke_backtest.py` 另外验证安装后的 CLI、独立 worker 和示例数据是否能完整协作。

v1 至 v4 的协议固定摘要测试使用 `tests/fixtures/legacy-golden` 中的不可变合成输入，来自基线版本 `ab0de9e`，使用 pandas 2.3.3 与 PyArrow 25.0.1 生成。产物文件名就是其 SHA-256 摘要，`provenance.json` 记录 Parquet 的字段类型与数据行。测试校验文件字节、结构和内容，并保留原有请求及计划摘要。序列化库升级时不要重新生成这些固定输入；其他回放测试继续使用当前依赖读写数据。

## 依赖审计边界

legacy 可选依赖保留已审阅的兼容基线 quant-platform `7a618bddd8fdeee5dbe37fe5b54a9698e0de5355`。该提供方完成自身依赖升级、审阅、合并，并通过旧协议联合验证后，再升级此固定版本；本次包升级不随意选择提供方的新提交。

`pip-audit --local` 审计已安装环境中的已知漏洞，发现漏洞会使 CI 失败。`quant-backtest-runtime`、`quant-platform` 和 `research-contracts` 通过本地源码或 Git 安装，目前没有可供 PyPI 漏洞数据库匹配的发行记录，工具会列出跳过原因。这些包需要结合固定提交、代码审查和各自测试维护，安全审计通过不代表它们已经完成漏洞扫描。

## 模块职责

| 模块 | 职责 |
| --- | --- |
| `contracts.py` | 请求字段、输入引用、研究时钟与指纹校验 |
| `jobs.py` | 任务服务、取消、租约恢复与输入解析 |
| `store.py` | SQLite 持久化和带前置状态条件的更新 |
| `worker.py` | 资源限制、后端调用和结果发布 |
| `results.py` | v1 至 v4 结果完整性校验 |
| `cli.py` | 命令解析和 worker 启动 |

`jobs.BacktestJobRequest` 保留导入兼容性，新代码可直接从 `contracts` 导入。提交 PR 时说明行为变化、验证命令和结果，跨仓修改附上关联 PR。

## 可选 Rust 引擎任务（v5）

新增 `nautilus.quote_market_orders` 后端，调用独立的
[quant-backtest-engine](https://github.com/runchengxie/quant-backtest-engine)。
旧 v1 至 v4 的规范化和请求指纹保持不变，新版本只提供 diagnostic 最终快照，
不能当作 v2 的完整每日执行账本。

由运维通过 `--engine-executable` 指定绝对路径。请求只能通过
`config.executable_sha256` 固定二进制内容，不能提交任意命令。
`inputs.engine_request_ref` 引用标准 SHA-256 目录中的不可变引擎 JSON 请求，
`execution` 为空对象。完整请求示例与命令见本页对应的
[英文说明](development.md#independent-rust-engine-jobs-v5)。

Python worker 继续独占 SQLite 状态和结果发布。Rust 子进程继承地址空间限制，
取消和超时会终止并回收它，父进程被硬杀时使用 Linux parent-death SIGKILL 清理。
这只面向当前单线程 Linux worker，不宣称能安全运行不可信程序。
二进制哈希固定的是构建字节，部署记录仍需保存源提交和工具链。

结果采用独立的 `quant.engine_job_result.v1` 清单，包含 engine_result.json、
大小、哈希和资金摘要。读取时重新核对完整性。任务成功不代表所有订单都成交。
A 股交易规则和日频账本尚未完成新引擎兼容验证，不能自动切换旧任务。

设置 `BACKTEST_ENGINE_TEST_EXECUTABLE` 可运行真实引擎集成测试。专门的 CI
会构建固定的已合并提供方提交并验证，其他测试覆盖超时、取消、父进程硬杀和非法输出。


## v5 静态预检

`plan` 和绑定计划摘要的 `submit` 在打开任务数据库前调用引擎的 `validate -`，
不运行回测，也不创建任务或临时输出。输入最多 1 MiB，读取后校验摘要，再把同一份字节
送入已经校验 SHA-256 的可执行文件。进程通过保持打开的文件描述符启动，环境变量受限，
先通过同一描述符调用 `capabilities`，确认 `validator_version=1`，再校验请求。
两次调用共用 10 秒期限，每次的标准输出和错误输出各限 8 KiB。超限或超时会终止并回收进程。

成功的 v5 计划把 `engine_request_semantics` 标为 `passed`，并把
`engine_validation.v1` 回执（`validator_version=1` 和输入摘要）纳入计划摘要。
语义错误返回 `ENGINE_REQUEST_INVALID`。不兼容的引擎、错误回执或进程故障返回
`ENGINE_VALIDATION_UNAVAILABLE`，不会退回未检查状态。v1 至 v4 的计划摘要和所有请求指纹
保持兼容。部署必须使用不可原地修改的引擎文件。描述符只能防止路径替换，不能防止
对已打开文件的原地写入。执行阶段仍会重新核验输入、引擎和请求语义。


## 逐日账本任务（v6）

v6 使用 nautilus.session_replay，输入是不可变的 engine_request.v2 JSON。
其余任务字段沿用 v5，需要固定二进制 SHA-256，并提供空 execution 对象和明确的资源预算。
旧 v1 至 v5 的规范化与指纹不变，能力发现和无副作用预检增加 v6。

worker 保留相同的子进程控制和唯一发布职责，结果采用 quant.engine_job_result.v2。
发布前校验币种、原始价、时区、T+1 标志、交易日覆盖、订单与成交数量、拒单原因，
并按上游的逐笔货币取整规则重建现金与股数来对账。
结果还与输入资金、币种、订单和时钟绑定，T+1 与前日持仓独立核对。
这些检查只验证结果，不重新决定交易或撮合订单。

合成示例首日现金 8999、净值 10099，同日卖单因 T+1 被拒绝，次日卖出后现金和
净值均为 10197.8。完整逐日 JSON 保存在清单库存中，摘要保留通用资金字段。

逐日结果不自动升级为研究执行证据。公司行为应收款、退市、日成交量参与率和历史
税率仍需专门后端，不能因部分市场约束可用就自动替换旧任务。
CI 固定已合并提供方 c65548a4ee1e938125cce1edbcc282c760c4c8f2，同时验证 v5 与 v6。

## 安装方式

基础包没有 Python 运行时依赖，支持 v5/v6 Rust 任务、SQLite 生命周期管理、
引擎结果校验，以及 agent 能力查询和预检。请单独安装经过审查的引擎可执行文件，
通过 `--engine-executable` 传入绝对路径。

```sh
pip install quant-backtest-runtime
# 仓库内安装锁定的开发工具，不安装旧 Python 后端：
uv sync --locked --group dev
```

v1-v4 执行、旧结果读取和 `quant_run_manifest_ref` 校验需要显式安装兼容扩展。

```sh
pip install 'quant-backtest-runtime[legacy]'
uv sync --locked --extra legacy --group dev
```

该扩展将 quant-platform 固定到经过审查的 Git 提交，需要 Git 访问权限。
`dev` 依赖组不会自动启用它。缺少依赖时返回 `LEGACY_DEPENDENCY_UNAVAILABLE`
和安装提示。CLI 的 plan 和 submit 会在创建状态之前拒绝请求。
依赖预检只检查包是否存在，不导入 pandas 或组合回测代码，也不证明后端兼容性或
请求语义正确。v1-v6 请求指纹、计划内容和持久化状态协议保持不变。
v6 计划仍将引擎语义标为 `not_checked`，v5 使用引擎提供的静态校验。

此次改动只拆分安装依赖，没有将 Python 算法迁入 Rust。在调用方和暂不支持的场景
完成迁移前，请保留 legacy 扩展。runtime 继续通过自身引擎协议负责进程监管、
SQLite 状态和结果发布校验，不使用提供方 SDK 监管子进程。

Go v8 [财务检查点会话](financial-sessions.zh-CN.md) 使用同一锁定提供者。以启用 race 检测的 Go 可执行文件运行 `tests/test_go_financial_sessions.py`，四个真实 SIGKILL 边界均须通过。本次提供者升级保留 v1–v4 不可变基准文件及全部 v1–v7 回归检查。

## Engine provider 验证（v9）

使用独立的 `uv sync --locked --extra engine --group dev` 环境，不能合并 engine 与
legacy extra；上述旧协议验证仍在原来的固定 legacy 环境运行。外部构建带 race 检测的
Go CLI，然后设置 `BACKTEST_GO_EXECUTABLE` 为新二进制，
`BACKTEST_LEGACY_GO_EXECUTABLE` 为保留的旧 v8 二进制，运行：

```sh
uv run --locked --extra engine pytest -q tests/test_engine_financial_sessions.py tests/test_go_engine_financial_sessions.py
```

Engine 环境中的进程验证缺少二进制时直接失败；固定 provider 与旧 worker 均为必需。
四个真实 SIGKILL 用例必须执行，不能将跳过算作通过。两个环境都须保留完整外部来源和
命令清单。参见 [Engine 会话](engine-financial-sessions.zh-CN.md) 和
[旧版本恢复](legacy-recovery.zh-CN.md)。

缺少 provider 的检查还需设置 `BACKTEST_ENGINE_MINIMAL_PYTHON`，指向仅安装基础 Runtime
的解释器。legacy 验证环境不能安装 Engine 包。

## 核对队列任务与直接运行结果

将 `BACKTEST_GO_EXECUTABLE` 和 `BACKTEST_ENGINE_TEST_EXECUTABLE` 分别设为 Go CLI 和 Rust 引擎的可执行文件绝对路径。引擎版本以原生 CI 任务为准。缺少任一路径时，测试会跳过。

```bash
uv run --locked --extra legacy pytest -q tests/test_native_smoke.py::test_native_v2_matches_direct_engine
```

两次运行都读取 `examples/engine-request-v2.json`。测试比较解析后的完整结果，另行核对账目。初始资金为 10,000，以 10 买入 100 股 AAA，扣除手续费 1 后剩余现金 8,999。按 11 估值，账户权益为 10,099，收益率为 0.99%。
