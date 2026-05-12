# Blaze Hawks · 想出海？先烧毁。

> AI 视觉合规风险智能扫描 — 上传产品图片,识别欧美法规合规风险,生成整改清单。

雄鹰扫过铭牌、警示标签与包装,把不合规之处「烧毁」给你看:CE 标识缺失、警示语不全、包装回收提示不足…… 在出海上架之前,先一眼看清哪里还要补齐。

---

## ✨ 核心功能

- **多图上传**:支持电子产品、家电、3C、玩具、家居等品类
- **多市场覆盖**:EU / US / UK 法规体系
- **视觉识别**:可切换 Claude / OpenAI GPT-4V / Google Gemini 三家视觉模型
- **风险标注**:每个风险点附带图片 bbox 坐标、置信度、严重级别(critical / warning / info)与"火焰等级"(1-3)
- **法规引用**:每个风险关联具体法规条款(regId、code、market、原文链接)
- **合规评分**:0-100 分 + A/B/C/D 等级
- **整改清单**:推荐实验室、预估成本、预估时间、所需材料
- **异步管线**:上传后立即返回 `sessionId`,前端通过轮询接口获取实时进度

---

## 🧱 技术栈

| 类别 | 选型 |
|------|------|
| 框架 | Next.js 16 (App Router) + React 19 |
| 语言 | TypeScript 5 |
| 样式 | Tailwind CSS 4 + shadcn/ui + Base UI |
| 动效 | Framer Motion |
| 校验 | Zod |
| AI SDK | `@anthropic-ai/sdk` / `openai` / `@google/generative-ai` |
| 图像 | Sharp |
| 指纹 | FingerprintJS(用于免费扫描配额) |
| ID | ULID |
| 运行时 | Node.js (API Route `runtime = "nodejs"`) |

---

## 📂 目录结构

```
attrax/
├── app/                          # Next.js App Router
│   ├── page.tsx                  # 首页(开始扫描 / 查看 Demo)
│   ├── layout.tsx                # 根布局
│   ├── globals.css               # 全局样式 + Tailwind
│   ├── upload/                   # 图片上传页
│   ├── burning/[sessionId]/      # 扫描进度页(轮询)
│   ├── result/[sessionId]/       # 扫描结果页
│   └── api/scan/                 # 扫描启动 + 状态查询接口
│       ├── route.ts              # POST  /api/scan
│       └── [sessionId]/route.ts  # GET   /api/scan/:sessionId
│
├── components/
│   ├── ui/                       # shadcn 基础组件(button、card、tabs、dialog…)
│   ├── upload/  burning/  flame/  result/   # 业务组件(待实现)
│
├── lib/
│   ├── types.ts                  # 核心数据模型(RiskPoint / ScanResult 等)
│   ├── schemas.ts                # Zod 校验 schemas
│   ├── utils.ts                  # cn 工具函数
│   ├── hooks/useScanPolling.ts   # 客户端轮询 hook
│   ├── pipeline/
│   │   ├── scan.ts               # 真实扫描管线(待接入)
│   │   └── session-store.ts      # 内存会话存储
│   ├── mock/scan-result.ts       # Demo 假数据
│   ├── vision/                   # 视觉模型适配层(预留)
│   └── rag/                      # 法规检索 RAG(预留)
│
├── data/
│   └── mock-fixtures/            # 测试用图片/数据(预留)
│
├── public/
│   ├── brand/  icons/            # 品牌资源(预留)
│   ├── mock-fixtures/            # Demo 展示用静态图
│   └── uploads/                  # 运行时上传(gitignored)
│
├── scripts/                      # 数据导入/工具脚本(预留)
│
├── .env.local.example            # 环境变量模板
├── package.json
├── tsconfig.json
└── next.config.ts
```

---

## 🚀 快速开始

### 前置要求

- Node.js ≥ 20
- npm / pnpm / yarn / bun 任选

### 1. 安装依赖

```bash
npm install
```

### 2. 配置环境变量

```bash
cp .env.local.example .env.local
```

然后编辑 `.env.local`,详见下方 [环境变量](#-环境变量) 章节。

**首次跑起来最快的方式:把 `DEMO_MODE` 设为 `true`,其他变量可以全部留空。**

### 3. 启动开发服务器

```bash
npm run dev
```

浏览器打开 [http://localhost:3000](http://localhost:3000)。

- 点 **「查看 Demo」** → 直接看 `/result/demo`(纯前端假数据)
- 点 **「开始扫描」** → `/upload` 上传图片 → `/burning/:sessionId` 进度页 → 自动跳到 `/result/:sessionId`

---

## 🔑 环境变量

所有变量在 `.env.local` 中配置(已 gitignore,不会被提交)。模板见 `.env.local.example`。

### 视觉模型(三选一)

| 变量 | 取值 | 说明 |
|------|------|------|
| `VISION_PROVIDER` | `claude` / `openai` / `gemini` / `mock` | 视觉模型 provider,决定调用哪家 API。设为 `mock` 时不调用真实模型,返回假数据。 |
| `ANTHROPIC_API_KEY` | `sk-ant-...` | Claude API Key,`VISION_PROVIDER=claude` 时必填。从 [console.anthropic.com](https://console.anthropic.com/) 获取。 |
| `OPENAI_API_KEY` | `sk-...` | OpenAI API Key,`VISION_PROVIDER=openai` 时必填。从 [platform.openai.com](https://platform.openai.com/api-keys) 获取。 |
| `GOOGLE_AI_API_KEY` | `AIza...` | Google AI Studio Key,`VISION_PROVIDER=gemini` 时必填。从 [aistudio.google.com](https://aistudio.google.com/app/apikey) 获取。 |

### 文本嵌入(用于法规 RAG 检索)

| 变量 | 取值 | 说明 |
|------|------|------|
| `EMBEDDING_PROVIDER` | `openai` | 嵌入服务 provider(目前仅支持 openai) |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | 嵌入模型名称。默认 `text-embedding-3-small`,也可换 `text-embedding-3-large`。 |

### 业务配置

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `DAILY_FREE_SCAN_LIMIT` | `3` | 单设备每日免费扫描次数(通过 FingerprintJS 识别) |
| `DEMO_MODE` | `false` | 设为 `true` 时,所有扫描请求都走 Mock 假数据流程(4.5 秒内完成),不调用任何真实 AI 模型。**开发与演示推荐打开**。 |

### `.env.local` 示例(开发推荐配置)

```env
# 开发演示:全部走假数据,不烧 API 配额
DEMO_MODE=true
VISION_PROVIDER=mock

# 即使不用,先把 key 留好,切换到真实扫描时直接用
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
GOOGLE_AI_API_KEY=

EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small

DAILY_FREE_SCAN_LIMIT=3
```

### `.env.local` 示例(真实调用 Claude)

```env
DEMO_MODE=false
VISION_PROVIDER=claude
ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxxxxxxxxxxx

EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxx

DAILY_FREE_SCAN_LIMIT=3
```

> ⚠️ **当前阶段提示**:真实视觉管线 [`lib/pipeline/scan.ts`](lib/pipeline/scan.ts) 仍为占位实现,设为 `DEMO_MODE=false` 会直接返回失败。请保持 `DEMO_MODE=true` 体验完整流程。

---

## 📜 可用脚本

```bash
npm run dev      # 开发模式,默认 http://localhost:3000
npm run build    # 生产构建
npm start        # 启动生产构建结果
npm run lint     # 运行 ESLint
```

---

## 🔌 API 接口

### `POST /api/scan` — 启动扫描

**Request**:`multipart/form-data`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `images` | `File[]` | ✅ | 至少 1 张图片,最多 8 张 |
| `category` | `string` | ❌ | `electronics` / `appliance` / `3c` / `toy` / `home` / `other`,默认 `electronics` |
| `markets` | `string` | ❌ | 逗号分隔,如 `EU,US`,默认 `EU,US` |

**Response** `202`:

```json
{
  "sessionId": "scan_01HK...",
  "status": "processing",
  "pollUrl": "/api/scan/scan_01HK..."
}
```

### `GET /api/scan/:sessionId` — 查询状态

返回 `ScanStatus`:

```json
{
  "sessionId": "scan_01HK...",
  "status": "processing | ready | failed",
  "progress": 0,
  "stageText": "🔍 识别铭牌与认证标识…",
  "result": { /* ScanResult,仅在 status=ready 时存在 */ },
  "error": "失败原因(仅 failed)"
}
```

`sessionId = "demo"` 时永远返回 mock 数据,适合前端 UI 调试。

数据结构详见 [`lib/types.ts`](lib/types.ts) 与 [`lib/schemas.ts`](lib/schemas.ts)。

---

## 🗺️ 当前进度 / Roadmap

### ✅ P0-P1 已完成

- 页面骨架(首页 / 上传 / 进度 / 结果)
- 扫描启动 + 状态轮询接口
- 内存会话存储(`globalThis.__scanStore`)
- Demo Mode 完整流程(模拟 4.5 秒扫描)
- 类型系统(TypeScript + Zod 双重校验)
- shadcn UI 组件库接入

### 🚧 进行中 / 待实现

- [ ] **真实视觉管线**:`lib/vision/` 适配 Claude / OpenAI / Gemini 三家视觉 API
- [ ] **法规库 RAG**:`lib/rag/` 向量化 EU/US/UK 法规条款,扫描时检索匹配
- [ ] **结果页 UI**:目前是 JSON 裸展示,需做卡片化/标注图层
- [ ] **业务组件**:`components/upload, burning, flame, result/` 全部空目录待填
- [ ] **配额限制**:基于 FingerprintJS 的每日免费次数限流
- [ ] **持久化存储**:当前会话只存内存,1 小时后清理,需要接入数据库

---

## 🤝 贡献

- 本仓库私有,目前由 @chenzihan0426-oss 维护
- 提 issue / PR 前请先在 README 里确认对应 Roadmap 项

## 📝 License

私有项目,未授权前不可分发。

---

**Powered by Blaze Hawks 🔥**
