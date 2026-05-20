# Horizon_S

<div align="center">
  <img src="Logo.png" alt="Horizon_S Logo" width="720" />
</div>

Horizon_S（代码中也称 Kairos）是一个本地运行的、证据驱动的未来事件推演工作台。它把“信息源管理 → 网页抓取 → 文本清洗 → 证据抽取 → AI 推演 → 图谱/时间线展示 → 简报归档 → 反馈修正”串成一个可追溯的闭环，用于围绕一个主题生成长期未来事件链、关键风险、早期预警信号和证据来源。

项目当前重点是“可见的推演过程”，而不是只输出一个结论。用户可以看到系统使用了哪些来源、抓取了哪些文档、抽取了哪些 claim、如何生成 forecast item、图谱中的事件关系是什么，以及最终简报保存在哪里。

下载链接：
通过网盘分享的文件：Horizon_S
链接: https://pan.baidu.com/s/1uqqeOJXB6HuGW-5OAQ1-PA?pwd=srff 提取码: srff 
--来自百度网盘超级会员v5的分享

## 项目展示

<div align="center">
  <img src="宣传海报.png" alt="Horizon_S 宣传海报" width="720" />
</div>

<div align="center">
  <img src="项目详情.png" alt="Horizon_S 项目详情" width="720" />
</div>

## 核心能力

- **第一手信息源管理**：支持内置全球宏观、公司披露、贸易、能源、农业、医疗、金融、科技、采购、就业、消费、监管、法人登记等第一手来源。
- **来源审核与可信度控制**：来源有 pending、approved、rejected、disabled、quarantined 等状态，只有批准后的来源会进入推演流程。
- **安全网页抓取**：抓取前执行 URL 安全校验，避免本机、内网、元数据地址等高风险目标；支持 HTML、文本、JSON、RSS/XML、PDF 等内容类型。
- **Scrapling 增量抓取**：通过 Scrapling 进行页面抓取、候选链接扩展、站内链接筛选、正文清洗和页面质量评估。
- **清洗与去重**：保存 raw、cleaned、HTML/PDF 快照、canonical URL、质量分、告警和重复文档信息。
- **证据抽取**：从清洗后的文档中抽取 claim，记录 claim 类型、事件类型、时间窗口、地点、置信度和证据分。
- **DeepSeek 真实推演**：运行应用和一键推演需要配置真实 DeepSeek 凭据。
- **长期尺度推演**：当前前端聚焦 `human_extinction` 尺度，即“从现在直到人类灭绝”的长期事件链推演。
- **事件图谱与时间线**：生成事件节点、证据节点、因果/先后/强化/缓解/相关关系，并以拓扑图和时间线展示。
- **简报与归档**：自动输出 Markdown 简报、图谱 JSON、时间线 JSON 和完整归档文件。
- **推演记忆与反馈修正**：读取历史推演上下文，支持对结果添加 challenge、incorrect、weight_adjust、causal_adjust 等修订并触发重跑。
- **异步运行与取消**：一键推演以后台任务执行，前端轮询进度，并支持取消正在运行的推演。
- **定时任务**：后端包含调度服务，可创建、启停、删除和手动运行 scheduled job。

## 当前产品形态

前端是一个 React + TypeScript 单页工作台，当前主流程分为三个屏幕：

1. **启动页**：准备推演主题和来源，发起一键推演。
2. **流水线页**：展示推演阶段进度，包括读取记忆、锁定来源、增量抓取、清洗去重、证据过滤、AI 推演、装配结果、写入记忆。
3. **结果页**：展示事件拓扑图、时间线、事件详情、证据诊断、修订入口和结果摘要。

后端是 FastAPI 服务，同时提供 REST API、CLI 和静态前端挂载能力。前端开发时由 Vite 代理 `/api` 到后端；构建后后端可直接托管 `frontend/dist`。

## 推演流水线

真实一键推演的核心阶段如下：

```text
memory_read
  ↓
source_lock
  ↓
scrapling_incremental_crawl
  ↓
clean_deduplicate
  ↓
deepseek_filter
  ↓
deepseek_forecast
  ↓
result_assembly
  ↓
memory_write
  ↓
completed
```

每一轮推演会：

1. 读取同主题历史推演记忆；
2. 根据用户选择和跨行业策略锁定可信来源；
3. 对来源进行增量抓取，优先使用页面日期作为窗口边界；
4. 清洗网页/PDF/RSS/XML/文本内容并检测重复；
5. 抽取结构化 claim；
6. 基于 claim、历史记忆和时间范围生成 forecast item；
7. 生成事件关系图谱、时间线和简报；
8. 将结果写回本地数据库和存储目录，供下一轮推演使用。

## 技术栈

### 后端

- Python 3.12+
- FastAPI
- SQLAlchemy
- Pydantic Settings
- Typer CLI
- httpx
- BeautifulSoup
- Scrapling（项目中包含本地 `Scrapling-0.4.8`）
- NetworkX
- APScheduler
- SQLite 默认数据库，可通过 `DATABASE_URL` 切换到 MySQL 等 SQLAlchemy 支持的数据库

### 前端

- React 18
- TypeScript
- Vite
- D3
- Three.js
- Vitest
- Testing Library

## 目录结构

```text
.
├── app/
│   ├── ai/                 # AI provider 接口、OpenAI-compatible/DeepSeek provider
│   ├── api/                # FastAPI 应用、API schema、静态前端挂载
│   ├── archive/            # 推演归档
│   ├── briefing/           # Markdown 简报生成
│   ├── cli/                # Typer 命令行入口
│   ├── config/             # Settings 与环境变量配置
│   ├── crawler/            # URL 安全、抓取、清洗、去重、页面分析、Scrapling 客户端
│   ├── db/                 # SQLAlchemy engine、schema、models
│   ├── extraction/         # claim 抽取与证据评分
│   ├── forecasting/        # forecast run 与 forecast item 生成
│   ├── graphing/           # 拓扑图与时间线生成
│   ├── history/            # 历史 run 对比
│   ├── inference/          # 一键推演流水线、取消、记忆、修订、视图投影
│   ├── scheduler/          # 定时任务
│   ├── security/           # 审计日志、ID 生成等安全辅助
│   ├── sources/            # 来源管理、默认第一手来源、source.md 解析
│   ├── storage/            # 文件存储管理
│   └── workflow/           # 来源到简报的完整工作流
├── frontend/
│   ├── src/
│   │   ├── components/     # 拓扑图、时间线、来源列表等组件
│   │   ├── lib/api.ts      # 前端 API 类型与请求封装
│   │   ├── App.tsx         # 主工作台
│   │   └── styles.css      # UI 样式
│   ├── scripts/            # 前后端联动开发脚本
│   └── vite.config.ts      # Vite 代理配置
├── storage/
│   ├── raw/                # 原始抓取文本
│   ├── cleaned/            # 清洗文本
│   ├── briefings/          # Markdown 推演简报
│   ├── graphs/             # 拓扑图与时间线 JSON
│   └── exports/            # 导出文件
├── tests/                  # 单元测试、集成测试、安全测试
├── source.md               # 第一手信息渠道说明与可解析来源候选
├── design.md               # 产品与界面设计说明
└── pyproject.toml          # Python 项目配置
```

## 快速开始

### 1. 环境要求

- Python >= 3.12
- Node.js >= 18
- npm
- DeepSeek API Key，本地运行应用和真实推演必需

### 2. 安装 Python 依赖

在项目根目录执行：

```bash
py -3.12 -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

如果不在 Windows 上，可使用：

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

注意：当前 `pyproject.toml` 中的 Scrapling 依赖指向本仓库内的本地目录。若移动项目路径或在其他机器上安装，需要确认 `Scrapling-0.4.8` 目录存在，并在必要时调整依赖路径。

### 3. 安装前端依赖

```bash
cd frontend
npm install
cd ..
```

### 4. 配置环境变量

项目会读取 `.env`，默认前缀是 `KAIROS_`，同时也兼容部分 `HORIZON_S_` 和旧版 DeepSeek 变量。

最小本地运行配置需要真实 DeepSeek 凭据：

```bash
DATABASE_URL=sqlite:///storage/kairos.db
KAIROS_STORAGE_ROOT=storage
KAIROS_AI_PROVIDER=deepseek
KAIROS_DEEPSEEK_API_KEY=your_deepseek_api_key_here
```

详细 DeepSeek 推演配置：

```bash
DATABASE_URL=sqlite:///storage/kairos.db
KAIROS_STORAGE_ROOT=storage
KAIROS_AI_PROVIDER=deepseek
KAIROS_DEEPSEEK_API_KEY=your_deepseek_api_key_here
KAIROS_DEEPSEEK_BASE_URL=https://api.deepseek.com/v1
KAIROS_DEEPSEEK_MODEL_MAIN=deepseek-chat
KAIROS_DEEPSEEK_MODEL_FORECAST=deepseek-chat
KAIROS_DEEPSEEK_MODEL_EXTRACTION=deepseek-chat
```

也可使用旧别名：

```bash
DEEPSEEK_API_KEY=your_deepseek_api_key_here
DEEPSEEK_BASE_URL=https://api.deepseek.com/v1
DEEPSEEK_MODEL_MAIN=deepseek-chat
DEEPSEEK_MODEL_FORECAST=deepseek-chat
DEEPSEEK_MODEL_EXTRACTION=deepseek-chat
```

调度器配置：

```bash
SCHEDULER_ENABLED=false
SCHEDULER_POLL_SECONDS=60
```

### 5. 初始化数据库

```bash
kairos init-db
```

也可以通过 API 初始化：

```bash
python -m uvicorn app.api.app:app --reload
# 然后调用 POST /api/init-db
```

### 6. 启动开发环境

方式 A：前后端一起启动。

```bash
cd frontend
npm run dev
```

该脚本会先启动 FastAPI 后端，再启动 Vite 前端。

方式 B：分开启动。

```bash
python -m uvicorn app.api.app:app --reload
```

另一个终端：

```bash
cd frontend
npm run dev:frontend
```

默认开发入口：

- 前端：`http://127.0.0.1:5173`
- 后端 API：`http://127.0.0.1:8000`
- API 文档：`http://127.0.0.1:8000/docs`

## 生产构建与静态前端托管

构建前端：

```bash
cd frontend
npm run build
cd ..
```

构建完成后，`frontend/dist/index.html` 存在时，FastAPI 会自动挂载静态前端。启动后端即可访问同一个服务中的页面和 API：

```bash
python -m uvicorn app.api.app:app
```

## CLI 使用示例

初始化数据库：

```bash
kairos init-db
```

添加来源：

```bash
kairos source add "SEC EDGAR" "https://www.sec.gov/edgar/search/" --type web_page
```

查看来源：

```bash
kairos source list
```

批准来源：

```bash
kairos source approve <source_id>
```

让 AI 为主题建议来源：

```bash
kairos source suggest "全球能源供应链风险"
```

抓取来源：

```bash
kairos crawl "全球能源供应链风险" <source_id>
```

抽取 claim：

```bash
kairos extract <document_id>
```

创建推演：

```bash
kairos forecast create "全球能源供应链风险" "2026-05-20" "9999-12-31"
```

生成简报：

```bash
kairos briefing generate <forecast_run_id>
```

添加人工质疑：

```bash
kairos challenge add <forecast_item_id> "evidence_gap" "该结论缺少来自监管文件的直接证据"
```

记录回测：

```bash
kairos backtest record <forecast_item_id> "partial" "部分信号出现，但时间窗口偏早"
```

## 主要 API

| 模块     | 方法与路径                                               | 说明                  |
| -------- | -------------------------------------------------------- | --------------------- |
| 初始化   | `POST /api/init-db`                                      | 初始化数据库表        |
| 来源     | `GET /api/sources`                                       | 列出来源              |
| 来源     | `POST /api/sources`                                      | 新增来源              |
| 来源     | `POST /api/sources/defaults`                             | 启用内置第一手来源    |
| 来源     | `POST /api/sources/suggest`                              | 按主题建议来源        |
| 来源     | `POST /api/sources/{source_id}/approve`                  | 批准来源              |
| 来源     | `POST /api/sources/{source_id}/reject`                   | 拒绝来源              |
| 来源     | `POST /api/sources/{source_id}/disable`                  | 禁用来源              |
| 来源     | `POST /api/sources/{source_id}/quarantine`               | 隔离来源              |
| 抓取     | `POST /api/crawl`                                        | 抓取并清洗来源文档    |
| 抽取     | `POST /api/extract/{document_id}`                        | 从文档抽取 claim      |
| 推演     | `POST /api/forecast-runs`                                | 创建 forecast run     |
| 推演     | `POST /api/forecast-runs/full`                           | 执行完整同步 workflow |
| 一键推演 | `POST /api/inference-runs`                               | 创建异步一键推演任务  |
| 一键推演 | `GET /api/inference-runs/{inference_run_id}`             | 查看任务进度和结果    |
| 一键推演 | `POST /api/inference-runs/{inference_run_id}/cancel`     | 取消任务              |
| 修订     | `POST /api/forecast-runs/{run_id}/revisions`             | 添加修订并触发重跑    |
| 历史     | `GET /api/forecast-runs`                                 | 列出历史 run          |
| 历史     | `GET /api/forecast-runs/{run_id}`                        | 查看 run 详情         |
| 历史     | `GET /api/forecast-runs/{run_id}/history`                | 查看同主题历史差异    |
| 图谱     | `GET /api/forecast-runs/{run_id}/topology`               | 获取拓扑图            |
| 时间线   | `GET /api/forecast-runs/{run_id}/timeline`               | 获取时间线            |
| 简报     | `POST /api/briefings/{run_id}`                           | 生成简报              |
| 简报     | `GET /api/briefings/{briefing_id}`                       | 查看简报记录          |
| 简报     | `GET /api/briefings/{briefing_id}/download`              | 下载 Markdown 简报    |
| 质疑     | `POST /api/forecast-items/{forecast_item_id}/challenges` | 添加人工质疑          |
| 质疑     | `GET /api/forecast-items/{forecast_item_id}/challenges`  | 查看人工质疑          |
| 质疑     | `POST /api/challenges/{challenge_id}/status`             | 更新质疑状态          |
| 回测     | `POST /api/forecast-items/{forecast_item_id}/backtests`  | 记录回测              |
| 回测     | `GET /api/backtests`                                     | 查看回测记录          |
| 调度     | `POST /api/scheduled-jobs`                               | 创建定时任务          |
| 调度     | `GET /api/scheduled-jobs`                                | 查看定时任务          |
| 调度     | `POST /api/scheduled-jobs/{job_id}`                      | 启停任务              |
| 调度     | `DELETE /api/scheduled-jobs/{job_id}`                    | 删除任务              |
| 调度     | `POST /api/scheduled-jobs/{job_id}/run`                  | 手动运行任务          |

## 数据对象

核心数据库表包括：

- `sources`：信息源、来源状态和可信度。
- `raw_documents`：抓取到的原始文档、清洗路径、质量分、去重信息。
- `claims`：从文档中抽取出的证据 claim。
- `forecast_runs`：一次推演运行的主题、时间范围、模型配置和状态。
- `inference_runs`：异步一键推演任务状态、阶段、统计数据和错误信息。
- `forecast_items`：未来事件候选、概率、置信度、理由、假设和预警指标。
- `event_nodes`：图谱中的事件节点。
- `event_relations`：图谱中的事件关系。
- `forecast_views`：面向前端展示的图谱、时间线和摘要视图。
- `forecast_revisions`：用户修订与重跑记录。
- `human_challenges`：人工质疑。
- `forecast_backtests`：回测记录。
- `briefings`：简报和归档路径。

## 存储输出

默认存储根目录是 `storage`：

```text
storage/
├── kairos.db              # 默认 SQLite 数据库
├── raw/                   # 原始抓取内容
├── cleaned/               # 清洗后的文本
├── briefings/             # Markdown 简报
├── graphs/                # 拓扑图和时间线 JSON
└── exports/               # 其他导出文件
```

简报内容通常包含：

1. 基本信息；
2. 核心结论表；
3. 直接推演结果；
4. 人工反馈；
5. Mermaid 拓扑图；
6. Mermaid 时间线；
7. 后续监控项；
8. 输出文件路径。

## 测试

运行后端测试：

```bash
pytest
```

运行前端测试：

```bash
cd frontend
npm test
```

前端类型检查与构建：

```bash
cd frontend
npm run build
```

## 安全设计

Horizon_S 面向外部网页和模型输出，因此默认把外部输入视为不可信数据：

- URL 抓取前会执行安全校验，阻止内网、本机、metadata 等风险地址。
- HTTP 响应体有最大大小限制，避免超大响应导致资源耗尽。
- 只接受明确支持的内容类型。
- 抓取失败、跳过、隔离等操作会进入诊断和审计记录。
- 清洗后的网页文本只作为数据处理，不作为系统指令。
- 文件写入集中通过 `StorageManager`，限制目录类别、文件名和后缀，防止路径逃逸。
- 简报下载会验证文件路径必须位于存储根目录内。

## 常见问题

### 1. 一键推演提示需要 DeepSeek

`POST /api/inference-runs` 使用真实推演 provider，当前要求：

```bash
KAIROS_AI_PROVIDER=deepseek
KAIROS_DEEPSEEK_API_KEY=your_key
```

项目不再提供 mock AI provider。离线单元测试会在测试模块内部使用 test-local provider；运行应用或一键推演需要配置真实 DeepSeek 凭据。

### 2. 前端能打开但 API 请求失败

确认后端正在运行，并且 Vite 代理仍指向：

```text
http://127.0.0.1:8000
```

前后端一起启动时建议使用：

```bash
cd frontend
npm run dev
```

### 3. 抓取结果很少

可能原因：

- 当前来源未被批准；
- 来源页面禁止访问或返回 403/429；
- 页面内容过短、质量分过低或被判定为重复；
- 当前增量窗口内没有新内容；
- `documents_per_source` 或 `max_sources` 设置太低。

### 4. 图谱证据节点较少

前端会显示 evidence diagnostics。常见原因包括：

- 抓取数据稀疏；
- 模型输出的证据 ID 不足；
- 图谱渲染对每个事件展示的证据节点有上限；
- claim 与 forecast item 的引用关系不够完整。

## 后续优化方向

### 1. 爬取更多信息

下一阶段应把“更多信息”理解为更广、更深、更新、更可信，而不是简单增加 URL 数量。

建议优化：

- **扩展来源地图**：继续补充政府、监管、交易所、公司披露、招投标、专利、临床、法院、海关、港口、标准组织、开源生态、招聘等第一手来源。
- **行业化来源模板**：按宏观、能源、AI、金融、医药、军工、供应链、消费、农业、政策监管等行业维护默认来源组合。
- **更深的站内发现**：结合 sitemap、RSS、页面候选链接、分页、搜索页和公告列表页，抓取同一来源下更多相关文档。
- **结构化 API 接入**：对 World Bank、SEC、UN Comtrade、FAOSTAT、ClinicalTrials、专利数据库等提供专门 adapter，而不仅是抓网页正文。
- **抓取新鲜度控制**：维护每个来源的最近抓取时间、页面发布日期、内容 hash 和增量窗口，减少重复抓取。
- **来源质量评分**：根据历史可用性、证据命中率、重复率、回测表现动态调整 reliability_score。
- **多语言内容支持**：增强中文、英文及其他语言网页的识别、清洗、翻译和 claim 标准化。
- **失败恢复机制**：对 403、429、5xx、超时、内容过短、重定向异常等失败类型设置不同重试策略。

### 2. 可自行确定推演主题

目前用户通常需要提供 topic。后续可以让系统自主发现值得推演的主题，再交给用户确认或自动运行。

建议演进为“主题发现 → 主题评分 → 推演排队”的机制：

1. **持续监控来源**：定时扫描高可信来源中的新增文件、政策变化、公告、招标、专利、临床、招聘、贸易、价格和供应链信号。
2. **异常检测**：识别突然增加的关键词、跨来源共现、政策频率变化、公司披露密集、供应链断点、招聘方向变化等异常。
3. **候选主题生成**：把异常信号聚合成候选主题，例如“某能源关键矿物出口限制升级”“AI 算力供应链出现新瓶颈”。
4. **主题重要性评分**：从影响范围、证据强度、时间敏感度、跨行业传导能力、历史相似事件等维度评分。
5. **自动选择推演主题**：超过阈值的主题自动进入推演队列；低于阈值的主题进入人工待确认列表。
6. **主题去重与合并**：把相似主题合并为同一条推演线，避免对同一事件反复创建 run。
7. **用户偏好记忆**：记录用户更关注的行业、国家、风险类型、时间尺度，优先选择更相关的主题。
8. **主题解释卡片**：在运行前展示“为什么系统认为这个主题值得推演”，列出触发来源和关键证据。

### 3. 推演质量优化

- 引入更多 horizon scale，例如 3 个月、1 年、5 年、20 年、长期文明风险等。
- 将 forecast item 拆成“事件、条件、触发器、结果、反事实、预警指标”。
- 增强因果关系抽取，减少单纯相关性误判。
- 对每条 forecast item 引入可校验的观测指标。
- 使用回测结果动态调整来源权重和模型提示词。
- 对多轮推演做版本差异解释，而不是只展示新结果。

### 4. 前端体验优化

- 增加来源地图视图，按行业、地区、可信度、命中率展示来源覆盖。
- 增加抓取诊断面板，直观看到失败类型和跳过原因。
- 增加主题发现页，展示系统自动发现的候选主题。
- 增加证据链详情页，从 forecast item 反向展开到 claim、document、source。
- 增加对 Mermaid、JSON、Markdown 的一键下载和复制。
- 增加推演对比视图，展示本轮相对上一轮新增、消失、概率变化和因果链变化。

### 5. 工程化优化

- 将本地 Scrapling 依赖改为更可移植的包依赖或子模块管理。
- 增加数据库迁移工具，避免模型变化后手动处理 SQLite 表结构。
- 增加后台 worker 队列，替代 FastAPI BackgroundTasks 承载长任务。
- 增加更细粒度的日志、指标和运行成本统计。
- 增加 Docker Compose，统一启动数据库、后端和前端。
- 增加 CI，自动运行后端测试、前端测试和构建检查。

## 项目定位总结

Horizon_S 的目标不是做“神谕式预测”，而是做一个可审计、可追溯、可反驳、可回测的未来事件推演系统。它强调：

- 结论必须连接到证据；
- 证据必须连接到来源；
- 来源必须经过审核；
- 推演必须能被质疑和修订；
- 结果必须能以图谱、时间线和简报形式沉淀；
- 下一轮推演应当能继承上一轮经验。

后续最重要的方向是让系统主动获取更广泛的一手信号，并在足够证据支持时自行提出值得推演的主题。这样 Horizon_S 才能从“用户输入主题后的推演工具”逐步升级为“持续观察世界并主动发现未来风险的推演工作台”。

## 支持项目

如果这个项目对你有帮助，欢迎通过微信支付支持后续开发与维护。

<div align="center">
  <img src="打赏.png" alt="微信支付支持 Horizon_S" width="360" />
</div>
