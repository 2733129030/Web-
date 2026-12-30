# 读书笔记 · 书单管理系统（Book Notes）

《Web 技术及应用开发》期末大作业 —— 一个基于现代前端框架 + Web 后端的全栈 Web 应用。

登录用户管理自己的书单（书名 / 作者 / 标签 / 阅读状态 / 评分 / 阅读笔记 / 是否公开），
也可以浏览所有公开书单。核心技术路线与课程一致：

| 层 | 技术 |
|---|---|
| 前端 | Angular 22（Standalone 组件、Signals、Router、HttpClient、Reactive Forms）+ Tailwind CSS v4 + TypeScript |
| 前端构建 | Angular CLI（`@angular/build`），开发时通过 `proxy.conf.json` 把 `/api` 转发到后端 |
| 后端 | Node.js 24 LTS + Fastify 5 + TypeScript + JSON Schema（Validation / Serialization）+ @fastify/jwt + @fastify/cors |
| 数据库 | SQLite（Node.js 内置 `node:sqlite`，Repository 接口隔离：内存实现用于测试 / SQLite 用于运行）|
| 测试 | `fastify.inject()` 契约测试（20 条用例，覆盖 200/201/204/400/401/403/404/409/500）|

---

## 1. 目录结构

```
book-notes/
├─ server/                          # 后端（Fastify + TypeScript）
│  ├─ src/
│  │  ├─ app.ts                     # buildApp()：注册插件 / Schema / 路由 / 错误处理（可 inject 测试）
│  │  ├─ server.ts                  # 监听端口（只负责启动）
│  │  ├─ standalone.ts              # 独立运行入口：API + 托管前端静态资源（exe 用）
│  │  └─ plugins/seed.ts            # 可选演示数据（SEED_DEMO=true）
│  │  ├─ schemas/schemas.ts         # JSON Schema 常量 + 类型（API Contract 的运行时表达）
│  │  ├─ routes/                    # HTTP 边界：Method + URL + Schema + Handler
│  │  ├─ services/                  # 业务规则（重复书籍、所有者校验、可见性、登录校验）
│  │  ├─ repositories/              # 数据访问（InMemory / SQLite 两种实现，接口一致）
│  │  ├─ errors/errors.ts           # 业务错误类型（Not Found / Forbidden / Conflict ...）
│  │  ├─ plugins/error-handler.ts   # 统一 Error Model 映射
│  │  └─ data/types.ts              # 内部记录类型
│  ├─ scripts/build-exe.mjs         # 一键构建 exe（Angular build + esbuild + SEA + postject）
│  ├─ test/api.test.ts              # 契约测试（inject，无需端口）
│  └─ data/                         # SQLite 数据库文件（运行时生成，已 gitignore）
├─ client/                          # 前端（Angular 22 + Tailwind）
│  ├─ proxy.conf.json               # 开发代理：/api → 127.0.0.1:3000
│  └─ src/app/
│     ├─ core/                      # models / auth.service / notes.service / interceptor / guard / toast
│     ├─ shared/                    # header / note-card / search-bar / empty-state / rating-stars
│     ├─ pages/                     # home / my-notes / note-detail / note-form / login / not-found
│     ├─ app.config.ts              # provideHttpClient(withInterceptors) / provideRouter
│     └─ app.routes.ts              # 路由表
├─ docs/                            # API Contract、代码讲解（code-explanation.md）与截图
├─ 读书笔记书单管理系统-课程报告.docx   # 课程报告（Word）
└─ README.md
```

---

## 2. 运行

环境要求：Node.js 24 LTS（课程基线）；pnpm（或 npm 均可，仓库以 pnpm 安装为主）。

### 2.1 启动后端（默认 3000 端口）

```bash
cd server
pnpm install
pnpm dev          # 开发模式：node --watch src/server.ts
# 或：pnpm build && pnpm start
```

- 可选环境变量：`PORT`（默认 3000）、`DB_PATH`（默认 `./data/booknotes.db`）、`JWT_SECRET`（生产环境必须设置）。
- 健康检查：`GET http://127.0.0.1:3000/health` → `{"status":"ok"}`

### 2.2 启动前端（默认 4200 端口）

```bash
cd client
pnpm install
pnpm start        # ng serve，已配置代理：/api → http://127.0.0.1:3000
```

打开 <http://localhost:4200> 即可使用。首次使用请先「注册」一个账号再「登录」。
> 也可启用演示数据：启动后端时设置 `SEED_DEMO=true`（演示账号 `demo` / `demopassword1`，含 4 条书单）。

### 2.3 运行测试

```bash
cd server
pnpm test                 # node --test test/api.test.ts，预期 tests 20 / pass 20

cd client
pnpm test -- --watch=false   # ng test（Vitest），预期 2 tests / 2 pass
```

> 后端：20 条 inject 契约测试，覆盖 200/201/204/400/401/403/404/409/500。
> 前端：根组件可创建 + Header 渲染（jsdom）。
> 更详细的代码讲解与设计思路见 [`docs/code-explanation.md`](docs/code-explanation.md)。

### 2.4 生产构建

```bash
cd server && pnpm build        # 输出 dist/
cd client && pnpm build        # 输出 dist/client/，静态托管即可
```

> 说明：前端只依赖 `/api` 同源路径；生产部署时可用反向代理（Nginx 等）把 `/api` 转发到后端，
> 或直接由后端托管前端静态资源。开发阶段用 `proxy.conf.json` 解决 4200 与 3000 的跨源问题。

### 2.5 一键运行（exe，推荐答辩演示用）

项目根目录有一份打包好的可执行文件 **`book-notes.exe`**（与 `website/` 目录一起）：

1. 双击 `book-notes.exe`（或命令行运行）。
2. 控制台会显示访问地址（默认 <http://localhost:3000>，若 3000 被占用会自动换到 3001、3002…）；浏览器会自动打开。
3. 网站资源已内嵌在 exe 中，**单独拷贝 exe 也能运行**；数据库文件保存在 exe 同目录的 `data/booknotes.db`。
4. 首次运行会自动创建演示数据：演示账号 **`demo` / `demopassword1`**（含 4 条书单）；也可自行注册新账号。
5. 关闭：在控制台按 `Ctrl+C`，或直接关闭控制台窗口。

可选参数 / 环境变量：`--port 3000`、`--no-open`（不自动打开浏览器）、`PORT`、`DB_PATH`、`SEED_DEMO=false`（关闭演示数据）。
若 Windows 提示“已保护你的电脑”（未签名程序），点击“更多信息 → 仍要运行”。

> **修改演示账号**：编辑 `server/src/plugins/seed.ts` 顶部的 `DEMO_USERNAME` / `DEMO_PASSWORD`（以及注册时的显示名与演示书单），
> 然后删除数据库文件 `data/booknotes.db` 并重启（种子只在账号不存在时创建）。dev 环境数据库在 `server/data/booknotes.db`，
> exe 环境在 exe 同目录的 `data/booknotes.db`。若使用的是 exe，还需在 `server/` 重新执行 `pnpm build:exe` 并替换 exe。

### 2.6 重新构建 exe

在 `server/` 目录执行（需要 Node.js 24.x）：

```bash
pnpm build:exe          # 构建前端 → 打包后端 → 生成 SEA blob → 注入 node.exe → release/book-notes.exe
pnpm build:exe:fast     # 跳过前端构建（前端产物未变时更快）
```

输出在 `<项目根>/release/`：`book-notes.exe` + `website/`。原理：Angular 生产构建 → esbuild 把后端打成单个 CJS
→ Node.js SEA（Single Executable Applications）生成 blob → postject 注入 Node 可执行文件；
前端静态资源通过 SEA `assets` 内嵌，服务端同时托管 API 与网站（同一端口，SPA 路由回退 `index.html`）。

---

## 3. 功能与权限

| 功能 | 游客 | 登录用户 | 所有者 |
|---|---|---|---|
| 浏览公开书单（列表 / 筛选 / 详情） | ✅ | ✅ | ✅ |
| 查看私有书单 | ❌（404） | 仅自己的 | ✅ |
| 注册 / 登录 | ✅ | - | - |
| 添加书单 | ❌（401） | ✅ | - |
| 编辑 / 删除书单 | ❌（401） | 他人书单 403 | ✅ |
| 删除不存在的书单 / 重复删除 | - | 404（DELETE 幂等） | - |

- 认证：JWT（`Authorization: Bearer <token>`），前端由 `authInterceptor` 统一附加；密码用 `scrypt` 加盐哈希存储。
- 校验：所有输入先经 JSON Schema 在 Handler 之前验证（非法 → 400 + 字段级 details），Service 再处理业务规则（重复 → 409）。
- 错误：统一 Error Model `{ code, message, details?, requestId }`，401/403/404/409/400/500 各司其职。
- 日志：Fastify logger 开启 redaction（Authorization / cookie / password 不写入日志）。

---

## 4. 数据模型

```
User  1 ─── N  BookNote
     (id, username, passwordHash, displayName, createdAt)
     (id, userId, title, author, tags[], status, rating, content, isPublic, createdAt, updatedAt)
     UNIQUE(userId, title, author)  → 同一用户不能重复添加同名同作者书籍（Service 预检 + 数据库约束）
```

- `status`: `reading`（在读）| `finished`（已读）| `planned`（想读）
- `rating`: 1-5（可空）；`tags`: 最多 5 个，每个 ≤20 字；`title` ≤100 字；`author` ≤60 字；`content` ≤2000 字。

完整 API Contract（含 Schema、状态码、错误模型）见 [`docs/api-contract.md`](docs/api-contract.md)。

---

## 5. 测试覆盖（服务端 20 条 inject 用例）

| 类别 | 用例 |
|---|---|
| 成功路径 | 注册 201、登录 200、创建 201 + Location、列表 200、详情 200、编辑 200、删除 204 |
| 400 | 注册字段非法、创建缺 title、Query page=0 |
| 401 | 无 token 访问 /api/me、无 token 创建、登录密码错误 |
| 403 | 编辑他人书单、删除他人书单 |
| 404 | 不存在书单、他人私有书单（不泄露存在性）、重复删除、未知路由 |
| 409 | 重复用户名、重复书籍（DUPLICATE_NOTE）|

---

## 6. 课程要求对照（五项评估）

| 评估项 | 对应内容 |
|---|---|
| 1. 需求规格说明 | 报告第 1 章：背景、角色、用例、功能列表、非功能需求 |
| 2. 系统架构设计 | 报告第 2 章：技术路线、前后端交互、认证方式、部署结构 |
| 3. API 设计及实现 | 报告第 3 章 + `docs/api-contract.md` + 后端代码（`server/src/routes`、`services`、`repositories`、`schemas`）|
| 4. 前端详细设计 | 报告第 4 章：项目结构、路由表、组件树、状态设计、Service 与表单 |
| 5. 项目实现 | 报告第 5 章：实现说明、测试证据、验证记录、AI 使用说明 |

---

## 7. AI 使用说明

本项目在以下环节使用了 AI 辅助：代码初稿生成、Schema 与错误模型草稿、报告文字润色、测试用例初稿。
所有 AI 输出都经过人工（本人）审查、运行验证与修改后才纳入提交；运行结果以本机实际输出为准。
详细记录见报告第 5 章。
