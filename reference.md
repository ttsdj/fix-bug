# Fix Bug 参考手册

> 本手册是 `fix-bug` skill 的详细参考，仅在流程中遇到具体细节时按需读取。
> 以下内容针对 **Love Lobster / CoSense 项目**（`love-lobster\`），若用于其它项目需替换为对应项目的命令与规范。

## 一、后端实时日志速查

### 日志来源
- 后端 uvicorn 进程**运行中的实时 stdout / stderr**（端口 4000），**不是静态文件**。
- 日志体系：Python 标准库 `logging`。开发环境 `ColoredFormatter`、生产 `JsonFormatter`。级别由 `LOG_LEVEL` 控制（默认 `DEBUG`）。
- 所有日志输出到 stdout/stderr，由启动进程负责流式展示。

### 启动方式（决定能否实时重载）
| 命令 | `--reload` | 适用场景 |
|------|-----------|----------|
| `scripts\dev-backend.ps1` | ✅ 默认 `--reload --reload-dir app` | **边改边修**：改码即重载、实时看日志 |
| `start-backend.bat` | ❌ 无 reload（单进程） | 稳定复现 / 排查启动问题（端口收敛更可靠） |
| `scripts\dev-backend.sh` | ✅ 同 ps1 | macOS / Linux |

### 实时跟随技巧
- 用 `scripts\dev-backend.ps1` 启动后，日志**直接实时流式输出**到终端，无需额外操作。
- 若要跟随已落盘 / 后台进程的日志流：`Get-Content -Wait <log>`（等价 `tail -f`）。
- 过滤 SQL 噪音并聚焦业务行（PowerShell）：
  `Get-Content .backend.log -Wait | Select-String -Pattern "POST|GET|ERROR|WARN" -NotMatch "sqlalchemy"`
- 想额外记录一份时可用 `Tee-Object` 或重定向。

### 链路追踪
- 每个请求有 `X-Request-ID`，贯穿整条链路；请求日志格式：`[req_id] method path -> status (elapsed_ms)`。
- 业务代码可用 `get_request_id()` 获取当前请求 ID 关联日志。

### 结构化字段（生产 JSON 模式）
`ts` / `level` / `logger` / `msg` / `file`(DEBUG或ERROR+附带 `filename:lineno`) / `exception` / 任意 `extra={...}` 键。

## 二、项目验证命令速查

| 命令 | 说明 |
|------|------|
| `bash scripts/ci-check.sh` | push 前全量检查（TS → ESLint → MyPy → Ruff → 测试 → 安全门禁） |
| `bash scripts/ci-test.sh` | 后端测试（默认跳过已知损坏；`--quick` 仅单测；`--all` 含已知损坏） |
| `bash scripts/ci-integration.sh` | 集成测试（需 Docker） |
| `cd web && pnpm test` | 前端测试 |
| `cd web && pnpm lint` | 前端 ESLint（**0 警告 hard gate**） |
| `cd app && uv run ruff check app/` | 后端 Ruff（**0 错误 hard gate**） |
| `cd app && uv run alembic upgrade head` | DB 迁移升级 |
| `cd app && uv run alembic revision --autogenerate -m "描述"` | 生成迁移 |

## 三、硬性规范红线速查（违反 = 打回）

- 结构化输出**必须用 Pydantic**，不手写 JSON + regex 修复
- Provider 路由**必须用 registry**，新 provider 只改注册 + 配置
- **所有 LLM 调用走 gateway**，禁止直接 `import httpx` 调外部 API
- **严禁循环 import**（抽公共层重构，不用 `TYPE_CHECKING` 绕过）
- **禁止跨模块 import 私有符号**（`_xxx` 是内部实现，公共逻辑提取到独立模块，如 `match/report_core.py`）
- **报告 / LLM 编排禁止绕过服务层**：router 不得直接调 ai_client / gateway 自实现 pipeline（必须走 MingliService / report_core）
- **禁止版本号文件模式**：不用 ConversationV2/V3 这类命名
- **注释一律用中文**；改旧文件顺手把英文注释转中文
- 写码红线：不绕过正殿（gate / report_core / service 层）；不复活已删资产（`personas` / `match_recommendations` 表、`FaceUploadPanel` 等）；capabilities 新域禁止建空壳

## 四、文档同步矩阵（改契约必同步）

| 代码变更 | 必须更新 |
|----------|----------|
| 新增 / 修改 API 路由或参数 | `docs/architecture/API.md` |
| 新增 / 修改 DB 模型或字段 | `docs/architecture/数据库ER图描述.md` |
| 新增 / 修改 Prompt | `docs/architecture/AI-PROMPT-ARCHITECTURE.md` |
| 架构变动（模块 / 依赖 / 分层） | `docs/architecture/ARCHITECTURE.md` |
| 状态机逻辑变更 | `docs/architecture/状态机设计文档.md` |
| 新增 / 重命名模块 | `CLAUDE.md` §四 模块速查表 |
| 环境变量变更 | `docs/operations/环境变量清单.md` |
| Redis Key 变更 | `docs/operations/Redis-Key索引.md` |
| 备份 / 恢复 / 发布 / 回滚流程变更 | `docs/operations/备份恢复SOP.md` / `发布回滚SOP.md` |
| 生产服务器 / 域名 / 凭据存放变更 | `docs/operations/生产环境资产清单.md` |
| 排障步骤变化 | `docs/operations/TROUBLESHOOTING.md` |

## 五、四态规范详解

| 状态 | 含义 | 判定 |
|------|------|------|
| **通过** | 用例实际执行，结果符合预期 | 有执行记录 + 证据 |
| **不通过** | 用例实际执行，结果不符合预期 | 有执行记录 + 失败证据 |
| **未验证** | 用例**未执行** | 不得写成"通过"；需补充执行或说明原因 |
| **不适用** | 用例与本次变更无关 | 需说明不适用理由 |

**纪律**：没执行过的用例，不能写"通过"。关闭 Bug 前，逐项标注四态，且满足三项关闭门槛（七项全通过 + 关键回归全通过 + 无高风险遗留）。
