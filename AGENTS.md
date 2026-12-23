# Project Agent Guide — dexter-vite

Vite + React + TypeScript 的纯客户端 SPA 脚手架，作为新前端项目的起点。
前后端放在一个仓库时直接用 `dexter-full`：它的 `web/` 是本脚手架的副本，这里修了通用问题要同步过去。
单独使用时后端是独立服务（`dexter-go`，或 `dexter-full` 的 Go 后端），前端按下面的约定对接：

- 接口在 `/api/v1/*`，JSON 字段用 snake_case，实体 ID 是 UUID 字符串。
- 登录态放在 HttpOnly Cookie（`access_token` / `refresh_token`），续期接口是 `POST /api/v1/auth/refresh`。
- 错误体是 `{"error": {"code", "message", "status", "details"}}`，按 Google 的 API 错误模型：`code` 是 HTTP 状态码，`status` 是规范状态名，`details[].reason` 是具体原因的稳定名字。按 `reason` 做分支和翻译，不要按 `message`。
- 健康检查是 `GET /health`，返回 `{"status": "ok" | "degraded", "checks": {...}}`，有依赖不可用时为 503。
- CSRF 由后端按请求来源拦截，前端不带 token（见 API Conventions）。

这些约定的机器可读版本是 `docs/api/contract.yaml`，前端的类型和常量由检查保证与它一致（见 API Contract）。

## Structure

- 源码放在 `src/`，`public/` 留在项目根目录。
- `src/app/` 是应用壳：`app.tsx`（providers + router）、`router.tsx`、`layouts/`、`routes/`（薄路由组件，只解析参数并组合 feature）、`globals.css`。
- 源码之间用 `@/*` 引入，别名指向 `src/*`（`tsconfig.app.json`、`vite.config.ts`、`vitest.config.ts` 三处保持一致）。
- 浏览器可见的环境变量只在 `src/env.ts` 读取，类型声明在 `src/vite-env.d.ts`，并同步到 `.env.example`。

## Module Boundaries

- `src/lib/api/` 只放 API 基础设施：请求客户端、拦截器、错误归一化、命名转换。
- 业务接口调用放 `src/services/`（每个后端资源一个文件，导出 `xxxService` 对象）。
- 跨模块共享的类型放 `src/types/`；只属于某个域的类型放在该域旁边。
- `src/core/` 放应用级能力，目前是 i18n；以后的钱包、配置、通知等也放这里。
- `src/lib/` 放可复用、与业务无关的工具（`cn`、时间格式化、剪贴板）。
- `src/hooks/` 放跨模块 hooks；React Query 的请求状态封装放 `src/hooks/queries/`，query key 集中在 `keys.ts`。
- 跨模块 hooks 通过 barrel（`@/hooks`）引入；`src/hooks/` 内部文件之间用相对路径，不走 barrel。
- `src/store/` 放跨模块的 Zustand UI 状态；服务端数据放 React Query，不要复制进 store。
- `src/features/` 放按业务域组织的模块，见 `src/features/README.md`。
- `src/components/` 与业务无关：`ui/`（设计系统）、`layout/`、`common/`、`provider/`。components 永远不 import features；要拼多个域时在 `src/app/` 里组装。

## Features

- 某个域专属的组件和 hooks 放在 `src/features/<domain>/`。
- 每个域的形状相同：`components/`、`hooks/`、可选的 `utils.ts`（配 `utils.test.ts`）、`index.ts` barrel、`README.md`。
- 通过 barrel 引入域（`@/features/<domain>`）；feature 不能 import 另一个 feature，components 永远不 import features（由 ESLint 强制）。
- feature 可以 import `@/components/*`、`@/lib`、`@/core`、`@/hooks`、`@/store`、`@/types`、`@/env`；服务端数据走 `@/hooks` 的查询 hook，一般不在组件里直接调 `@/services`。
- 跨域需要的东西上提到共享层。
- `src/features/example/` 是模板域：复制、改名，做完业务后按它的 README 删除。

## Naming

- 文件名用 kebab-case（由 `src/lib/structure.test.ts` 校验），例如 `theme-toggle.tsx`、`use-health-status.ts`。
- React 组件用 PascalCase 导出，例如 `ThemeToggle`。
- TypeScript 变量和函数用 camelCase。
- 只有在对接后端 payload、URL 参数、Cookie 或持久化的外部约定时才用 snake_case。

## API Conventions

- 后端 payload 的转换只在 API 层做：`request` 自动做 camelCase ↔ snake_case（请求体、query 参数、响应体）。
- `request` 默认带 Cookie，不发送 CSRF token：后端按请求来源（`Sec-Fetch-Site` / `Origin`）拦截跨源写请求。同源部署（默认）不需要任何配置；SPA 与 API 不同源时，SPA 的 origin 必须列在后端的 `cors.allowed_origins` 里，否则写请求返回 403。
- 401 时自动调用一次 `/api/v1/auth/refresh` 续期再重放原请求，并发的 401 共用一次续期；登录、续期等接口传 `skipAuthRefresh: true`。
- 所有失败都归一成 `ApiErrorClass`（`detail` / `status` / `reason`），`reason` 是后端给出的原因（如 `USER_NOT_FOUND`，用 `isApiErrorReason` 判断）；网络层失败 `status` 为 0，没有 `reason`。
- 第三方接口用 `createRequest(baseURL, { withCredentials: false, transformCase: false, refreshOnUnauthorized: false })` 另建实例。
- 后端实体 ID 是 UUID 字符串，类型用 `ApiId`，当作不透明值处理：不转成数字，也不靠它排序。
- 价格金额用 `DecimalString`（字符串），不要转成浮点数计算。
- React Query hooks 不放在 `src/lib/api/`，放在 `src/hooks/queries/`。

## API Contract

- `docs/api/contract.yaml` 是各后端脚手架（`dexter-full`、`dexter-go`、`dexter-python`）共用的接口契约，这里是逐字节相同的副本：不要手改，也不要格式化（已列入 `.prettierignore`）。`pnpm contract:check`（`make contract-check`）把它和同级目录下各后端仓库的副本逐字节比较，没有的仓库跳过。
- `src/types/contract.gen.ts` 由 `pnpm gen:api` 从契约生成（禁止手改，不参与 ESLint / Prettier）；`pnpm gen:api:check` 检查它没有过期。
- 对应契约 schema 的手写类型（目前是 `ErrorResponse`、`HealthResponse`）必须在 `src/types/contract.ts` 里登记，编译期校验它和生成类型完全相等：成功响应先把 key 转成 camelCase 再比，错误体按原样比（请求层不转换失败响应的 key）。
- 与后端共用的常量（接口前缀、健康检查路径、续期等认证路径）集中在 `src/lib/api/contract.ts`，请求层和 services 从这里引用，不要再写字面量。`src/lib/api/contract.test.ts` 读取契约逐项核对：前缀与 `x-contract.api-prefix` 一致，调用的路径和方法都在契约的 `paths` 里，契约里的字段名和分页参数名经过命名转换后不变。
- 用到契约里其它约定时一起登记：分页外壳的类型（`PageResponse`）登记到 `src/types/contract.ts`；默认每页条数这类常量放进 `src/lib/api/contract.ts`，并在 `contract.test.ts` 里与 `x-contract` 的对应项比较。各后端共用的错误 reason 已经登记在 `ERROR_REASONS`（与 `x-contract.errors.reasons` 逐项核对）；某个后端自己的 reason 在用到它的功能里定义。
- 契约变了：把新文件原样拷过来 → `pnpm gen:api` → 按 `pnpm typecheck`、`pnpm test` 的报错改手写类型和常量 → `pnpm contract:check`。要改契约本身时改一份、原样拷到所有仓库，不要只改这里的副本。

## i18n

- 翻译放在 `src/core/i18n/locales/`（默认 zh-CN，另有 en-US），`types.ts` 定义 `Translations` 结构，两种语言必须字段一致。
- 所有展示给用户的文字都经过 `useI18n().t`；带参数的文案写成函数（例如 `updatedAt: (time) => ...`）。
- 用户选择的语言存在 `locale` Cookie。

## Style

- Tailwind CSS 4 + shadcn 风格组件（Radix + cva），颜色、圆角等设计 token 在 `src/app/globals.css` 里定义（亮色 `:root`、暗色 `.dark`）。
- 主题用 `next-themes`（`class` 策略，默认跟随系统）；新组件只用 token（`bg-card`、`text-muted-foreground`…），不写死颜色。
- 移动端优先：布局在手机宽度下可用，需要贴边的地方用 `pt-safe` / `pb-safe` 处理安全区。

## Routing

- 首页随主包加载，其余页面在 `router.tsx` 里用 `lazy` 按路由拆包；未知路径回到首页。
- 被懒加载页面用到的 feature 不要被首页 import，否则它会被打进主包（`home` 域只通过链接进入 `/example`）。

## Comments & Docs

- 代码注释用英文（JSDoc / TSDoc）；`.md` 文档用中文。

## 文档

文档在 `docs/`，分类和写法见 `docs/README.md`。改了代码，同一次改动里更新文档，不留到以后：

- 行为变了：改 `docs/features/` 下对应的那一篇。加了新的业务域：新建一篇。
- 前端调用的接口增、改、删，或换了契约：更新 `docs/api/`（`docs/api/contract.yaml` 本身只按 API Contract 一节原样替换）。
- 有下游看得见的变化：在 `docs/changelog/` 这个月的文件里加一行。
- 收尾前跑 `make docs-check`，它不过就不算做完。`docs/` 下的 Markdown 也受 `pnpm format:check` 检查，改完跑一遍 `pnpm format`。

## Verification

- 改动后运行 `pnpm lint`、`pnpm typecheck`、`pnpm test`；改了路由、别名或配置后再跑 `pnpm build`。
- 提交前运行 `pnpm format`（或 `pnpm format:check`）。
- `make check` 一次跑完 lint、typecheck、test、文档检查（`make docs-check`）、`pnpm gen:api:check` 和格式检查；契约的类型校验在 typecheck 里，常量校验在 test 里。换了 `docs/api/contract.yaml` 之后再跑 `pnpm contract:check`。
- `make upgrade` 会把所有依赖升到最新版，但 TypeScript 通过 `package.json` 里的 `pnpm.updateConfig.ignoreDependencies` 固定在 6.x：`typescript-eslint` 还不支持 TypeScript 7，升上去 `pnpm lint` 会直接报错。等它支持后删掉这段配置。升级后跑一遍 `make check` 和 `pnpm build`。
