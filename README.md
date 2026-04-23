# AI 热点监控工具 (Hot Monitor)

一个基于 **AI + 多源聚合** 的全栈热点监控系统。用户配置关键词后，系统定时从 8+ 个国内外数据源抓取内容，通过 LLM 进行查询扩展、真实性识别、相关性打分与智能摘要，并通过 WebSocket 与邮件实时推送结果。同时项目将监控能力封装为 **Agent Skill**，可直接在 Cursor、Claude Code、VSCode Copilot 等 AI 编程工具中调用。

## 一、项目亮点

- **全栈 TypeScript**：前后端统一类型，端到端类型安全。
- **AI 智能分析流水线**：基于 OpenRouter 的 LLM，实现关键词查询扩展（Query Expansion）、预匹配加速、相关性打分、关键词提及识别、重要性分级与摘要生成，显著提升召回率与筛选准确度。
- **8+ 数据源聚合**：Bing / DuckDuckGo / HackerNews / 搜狗 / Bilibili / 微博 / Twitter（twitterapi.io），统一数据模型与热度指标。
- **实时推送**：基于 Socket.IO 的 WebSocket 房间（按关键词订阅）+ 邮件通知（Nodemailer）双通道。
- **调度系统**：`node-cron` 每 30 分钟自动执行采集 → 去重 → AI 分析 → 入库 → 推送的完整流水线。
- **Agent Skill 封装**：`skills/hot-monitor` 是符合 Agent Skill 标准的技能包，独立于服务端，AI 工具可直接调用 Python 脚本完成搜索与分析，无需依赖后端。
- **测试覆盖**：用 Vitest 编写了 AI 相关性判断的基准评估用例，可量化评估 Prompt 改动对准确率的影响。

## 二、技术栈

| 层级 | 技术 |
|------|------|
| 前端 | React 19、TypeScript 5、Vite 7、Tailwind CSS 4、Framer Motion、Socket.IO Client、Lucide Icons |
| 后端 | Node.js 20、Express 5、TypeScript、Socket.IO、node-cron、Nodemailer、Axios、Cheerio |
| 数据 | Prisma 6 + SQLite（可切换至 PostgreSQL / MySQL） |
| AI | OpenRouter（支持 Claude / GPT / Gemini 等多模型切换） |
| 技能包 | Python 3、requests、beautifulsoup4（符合 Agent Skill 规范） |
| 测试 | Vitest |

## 三、系统架构

```
┌────────────┐  WebSocket  ┌──────────────────────────────┐
│  React UI  │◀───────────▶│   Express + Socket.IO 服务端   │
└─────┬──────┘             │                                │
      │  REST /api/*       │  ┌──────────────────────────┐  │
      └───────────────────▶│  │  HotspotChecker (cron)   │  │
                           │  │   └─▶ 多源采集 Service    │  │
                           │  │   └─▶ AI 分析 Service     │  │
                           │  │   └─▶ Prisma 去重入库     │  │
                           │  │   └─▶ Socket.IO 推送      │  │
                           │  │   └─▶ Email 通知          │  │
                           │  └──────────────────────────┘  │
                           └──────────────┬───────────────┘
                                          │
                                    ┌─────▼─────┐
                                    │  SQLite   │
                                    └───────────┘

 ┌────────────────────────────────────────────────────────┐
 │ Agent Skill (skills/hot-monitor)                       │
 │   Python 脚本独立运行，供 Cursor / Claude Code 调用     │
 └────────────────────────────────────────────────────────┘
```

## 四、核心功能

1. **关键词管理**：增删改查 + 激活 / 暂停监控状态。
2. **多源聚合采集**：统一抓取不同平台的内容、热度、作者信息，使用 Cheerio 解析 HTML，处理各平台反爬策略。
3. **AI 智能筛选**：
   - **查询扩展**：将复合关键词拆分为子词与中英变体，提高召回。
   - **预匹配加速**：本地字符串匹配过滤掉明显无关内容，减少 AI 调用。
   - **相关性打分（0-100）**：结合关键词是否被直接提及输出分数。
   - **真实性判断**：过滤 clickbait、谣言类内容。
   - **重要性分级**：low / medium / high / urgent。
   - **中文摘要**：单句核心信息摘要。
4. **多维筛选与排序**：按来源、重要性、时间范围筛选；按热度综合指标、相关性、发布时间排序。
5. **实时通知**：Socket.IO 按关键词房间精准推送；邮件通知可配置。
6. **Agent Skill 技能包**：独立的 Python 技能包，在支持 Agent Skills 规范的工具中可直接调用，零服务器依赖。

## 五、项目结构

```
.
├── client/               # React 19 + Vite 前端
│   └── src/
│       ├── components/   # UI 组件（含仪表盘、筛选排序栏等）
│       ├── services/     # REST API 与 Socket.IO 客户端
│       ├── utils/        # 排序、时间格式化等纯函数
│       └── App.tsx       # 主应用
├── server/               # Express 5 + Socket.IO 后端
│   ├── prisma/           # 数据模型与迁移
│   └── src/
│       ├── routes/       # REST API: keywords / hotspots / notifications / settings
│       ├── services/     # 数据源采集 + AI 分析 + 邮件发送
│       ├── jobs/         # 定时任务：热点巡检流水线
│       ├── utils/        # 排序等共享工具
│       └── __tests__/    # AI 相关性基准测试（Vitest）
└── skills/hot-monitor/   # Agent Skill 技能包
    ├── SKILL.md          # 技能元数据 + 使用说明
    ├── scripts/          # 独立可运行的 Python 采集脚本
    └── references/       # 数据源说明与分析框架
```

## 六、快速开始

### 前置条件

- Node.js ≥ 18（推荐 20 LTS）
- 一个 [OpenRouter API Key](https://openrouter.ai/settings/keys)（必需，用于 AI 分析）
- （可选）twitterapi.io API Key，用于 Twitter 数据源

### 1. 克隆并安装依赖

```bash
git clone <your-repo-url>
cd yupi-hot-monitor

# 后端
cd server
npm install
npx prisma generate
npx prisma db push

# 前端
cd ../client
npm install
```

### 2. 配置环境变量

```bash
cp server/.env.example server/.env
```

编辑 `server/.env`，至少填入 OpenRouter API Key：

```bash
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxx
# 可选：启用 Twitter 源
TWITTER_API_KEY=your_key
```

### 3. 启动服务（两个终端）

```bash
# 终端 1：后端（端口 3001）
cd server && npm run dev

# 终端 2：前端（端口 5173）
cd client && npm run dev
```

| 服务 | 地址 |
|------|------|
| 前端页面 | http://localhost:5173 |
| 后端 API | http://localhost:3001 |
| 数据库管理 | `cd server && npx prisma studio` |

### 4. 运行测试

```bash
cd server
npm test                # 运行所有 Vitest 用例
npx tsx src/test-sources.ts   # 逐一检查每个数据源的连通性
```

## 七、关键实现要点

- **查询扩展 + 预匹配**：在调用 AI 之前用本地匹配过滤掉大部分无关内容，平均可减少 60%+ AI 调用量（详见 `server/src/services/ai.ts`）。
- **去重策略**：基于 `(url, source)` 复合唯一索引，支持同一 URL 在不同源重复收录但不重复入库（见 `server/prisma/schema.prisma`）。
- **WebSocket 房间**：每个客户端根据订阅的关键词加入对应房间，避免广播浪费带宽（`server/src/index.ts` + `client/src/services/socket.ts`）。
- **热度综合指标**：对点赞 / 转发 / 评论 / 引用 / 浏览按权重聚合并 log 压缩到 0-100（`client/src/App.tsx#calcHeatScore`）。
- **AI Prompt 可量化评估**：`server/src/__tests__/aiRelevance.test.ts` 定义了一组带预期分数区间的测试用例，可在改 Prompt 后直接跑回归，量化准确率变化。

## 八、License

[MIT](./LICENSE)
