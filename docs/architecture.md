# 技术架构

## 1. 架构目标

先构建一条可运行、可观察、可验收的研究流水线。避免第一版就引入过多微服务、复杂 Agent 或分布式基础设施。

技术原则：
- 模块化单体优先，先跑通再拆分。
- 搜索、抓取、模型服务均通过 Provider / Adapter 接口接入。
- 原始来源、清洗文本、证据和 AI 分析分层保存。
- 每个处理步骤记录状态、时间、输入输出和错误。
- 关键结论必须能追溯到来源和证据片段。
- 先支持本地开发和单机部署，后续再迁移到 PostgreSQL 和队列服务。

## 2. 建议技术栈

| 层 | MVP 方案 | 说明 |
|---|---|---|
| Web 应用 | Next.js + React + TypeScript | 页面、API 和服务端逻辑 |
| UI | Tailwind CSS | 先做清晰的工作台，不追求复杂大屏 |
| 数据库 | SQLite | 本地 MVP 简化部署；数据访问层隔离数据库实现 |
| ORM / 查询层 | 轻量数据访问层（实现时选定 Drizzle 或等价方案） | 避免业务代码直接散落 SQL |
| 搜索 | Search Provider Adapter | 首版只接一个可用服务，预留多提供方 |
| 网页抓取 | HTTP fetch + Playwright | 静态页面优先 HTTP；动态页面按需使用浏览器 |
| 正文解析 | Readability / Cheerio 等 | 清除导航、广告和模板噪声 |
| AI | LLM Provider Adapter | 规划、分类、证据提取、报告生成 |
| 导出 | xlsx / docx 生成库 | Excel 明细与 Word 报告 |
| 测试 | Vitest + Playwright（按需） | 单元测试和端到端验收 |

具体依赖版本在工程初始化时核验，不在产品文档中锁定过时版本。

## 3. 逻辑模块

1. **Research Workspace**：研究任务、输入约束、进度和结果页面。
2. **Research Planner**：把目标拆成问题、关键词、来源类别和研究步骤。
3. **Search Providers**：调用外部搜索服务，返回统一格式的候选来源。
4. **Source Registry**：记录来源站点、类别、域名、可访问性和来源说明。
5. **Fetcher**：按规则抓取 URL，管理超时、重试、限速和失败状态。
6. **Content Parser**：抽取标题、正文、日期、作者、规范 URL 等元数据。
7. **Deduplication**：规范化 URL、内容哈希和相似度去重。
8. **Evidence Extractor**：围绕研究问题抽取事实、观点、数据和原文片段。
9. **Research Synthesizer**：整理支持证据、反向证据、冲突与证据缺口。
10. **Exporter**：生成 Excel 和 Word。
11. **Audit / Run Log**：记录每个步骤的状态、时间、模型和错误信息。

## 4. 核心数据流

```
用户研究目标
    ↓
Research Brief
    ↓
研究问题拆解 / 搜索计划
    ↓
Search Provider
    ↓
候选来源列表
    ↓
URL 校验与来源登记
    ↓
Fetcher → Parser
    ↓
原始页面 / 清洗文本 / 元数据
    ↓
规范化与去重
    ↓
Evidence Extractor
    ↓
证据卡片（可回溯）
    ↓
综合分析：支持 / 反证 / 冲突 / 缺口
    ↓
研究报告 + Excel / Word
```

每个阶段都应有独立状态和错误记录。某个来源失败不应导致整个研究任务丢失。

## 5. MVP 数据实体

建议首版至少包含：

### research_projects
一次研究任务。字段建议：
- id
- title
- original_request
- objective
- region
- date_from / date_to
- status
- created_at / updated_at

### research_questions
研究任务拆解出的核心问题和子问题：
- id
- project_id
- parent_id
- question
- priority
- status

### search_queries
每个研究问题对应的搜索查询：
- id
- project_id
- question_id
- query
- provider
- status
- created_at

### sources
候选来源或站点记录：
- id
- domain
- source_name
- source_type
- source_notes
- trust_level（仅作为内部初步标签，不等于事实真实性）
- created_at

### documents
抓取到的页面：
- id
- project_id
- source_id
- original_url
- canonical_url
- title
- author
- published_at
- updated_at
- fetched_at
- content_text
- content_hash
- language
- fetch_status
- error_message

### evidence_items
从文档中提取的证据：
- id
- project_id
- document_id
- question_id
- evidence_type
- claim_text
- quote_text
- location_hint
- confidence
- verification_status
- created_at

### research_runs
研究任务每次执行记录：
- id
- project_id
- stage
- status
- started_at
- finished_at
- input_json
- output_json
- error_message

### exports
导出记录：
- id
- project_id
- format
- file_path
- status
- created_at

首版可以根据实现需要合并或简化字段，但不能丢失来源 URL、采集时间、原始文本与证据之间的关联。

## 6. 统一接口约定

### SearchProvider

输入：
- query
- region / language
- date range
- limit

输出统一字段：
- title
- url
- snippet
- published_at（可空）
- provider
- rank
- raw_metadata

### Fetcher

输入：
- url
- fetch options

输出：
- requested_url
- final_url
- status_code
- fetched_at
- content_type
- html（如允许保存）
- error

### Parser

输出：
- canonical_url
- title
- author
- published_at
- updated_at
- text
- language
- metadata

### LLM Provider

将模型调用封装为明确任务，不让业务模块依赖某一家模型的私有格式。每次重要调用记录 provider、model、prompt_version 和结果状态。

## 7. API 草案

- `POST /api/research-projects`：创建研究任务。
- `GET /api/research-projects/:id`：读取研究任务。
- `POST /api/research-projects/:id/plan`：生成或更新研究计划。
- `POST /api/research-projects/:id/run`：启动研究流程。
- `GET /api/research-projects/:id/progress`：查看执行进度。
- `GET /api/research-projects/:id/sources`：查看来源。
- `GET /api/research-projects/:id/evidence`：查看证据。
- `GET /api/research-projects/:id/report`：读取报告。
- `POST /api/research-projects/:id/export`：生成导出文件。

API 名称可以在编码阶段调整，但要保持任务、来源、证据和报告的清晰边界。

## 8. 可靠性与质量控制

- 每个抓取任务设置超时、最大响应大小、重试次数和域名级限速。
- 记录 HTTP 状态、最终 URL、重定向和解析失败原因。
- 对相同规范 URL 和相同内容哈希去重。
- 日期无法确认时存为 null，不允许模型猜日期。
- 证据引用应保存原文片段；摘要不能代替原文。
- 报告生成时仅允许引用已存储的证据卡片。
- 将“来源可信度”和“某条证据是否真实”作为两个不同概念。
- 搜索结果数量不等于研究覆盖率，必须保留研究问题与来源之间的映射。

## 9. 安全与合规

- 仅访问公开可访问且允许自动访问的内容。
- 遵守网站服务条款、robots 规则、版权要求和合理访问频率。
- 不绕过登录、验证码、付费墙或访问控制。
- 不采集与研究无关的敏感个人信息。
- 对上传文件和研究数据实施访问隔离。
- API 密钥仅通过环境变量注入，不写入仓库。
- 日志不得输出密钥、Cookie 或不必要的个人数据。

## 10. MVP 部署策略

第一阶段本地运行即可：
- SQLite 数据文件放在项目数据目录之外或通过配置指定。
- 开发环境使用 mock provider，避免没有密钥时无法启动页面。
- 配置真实搜索和模型服务后再执行真实采集。
- 先实现任务级进度和错误可见性，不急于引入 Redis / 分布式队列。
- 当任务量和并发需求证明有必要时，再引入 PostgreSQL、Redis 和独立 worker。
