# 系统架构

> 一句话：dexter-vite 是一个纯客户端的单页应用（SPA）脚手架：构建产物是一组静态文件，由 nginx 镜像发出，在浏览器里运行，通过 HTTP 调用独立部署的后端。

系统怎么搭的唯一一份说明。每个业务域的细节在 [features/](features/)，这里只留总览。

## 1. 总览

```mermaid
flowchart LR
  browser["浏览器里的 SPA"] --> proxy["反向代理"]
  proxy -->|"/api、/health"| backend["后端服务"]
  proxy -->|"其余路径"| nginx["nginx 镜像"]
  browser -.-> storage["localStorage 与 Cookie"]
```

实线是 HTTP 请求的去向，虚线是浏览器本地的存取。推荐的部署是同域：反向代理按路径分流，SPA 和后端对浏览器来说是同一个源。反向代理和后端都不在本仓库。

开发时没有反向代理和 nginx：Vite 开发服务器同时发出页面，并把 `/api`、`/health` 代理到后端，浏览器仍然只和一个源打交道。

## 2. 运行单元

| 单元            | 职责                                                                        | 入口                         | 怎么部署                                                 |
| --------------- | --------------------------------------------------------------------------- | ---------------------------- | -------------------------------------------------------- |
| SPA             | 渲染页面、调用后端；首屏前按保存的选择应用明暗主题                          | `src/main.tsx`、`index.html` | `pnpm build` 打包进 `dist/`，随 nginx 镜像发出           |
| Vite 开发服务器 | 开发时发出页面和热更新，把 `/api`、`/health` 代理到后端，监听局域网         | `vite.config.ts`             | 不部署，`pnpm dev`                                       |
| nginx 镜像      | 发出 `dist/`：带哈希的静态资源缓存一年；其余路径回落 `index.html`，且不缓存 | `Dockerfile`、`nginx.conf`   | `docker build`，放在反向代理后面；TLS 和限流由反向代理做 |

构建和部署的步骤见 [dev/03-构建与部署](dev/03-构建与部署.md)，本地怎么跑见 [dev/01-本地开发](dev/01-本地开发.md)。

## 3. 目录与模块边界

| 目录              | 管什么                                                                           |
| ----------------- | -------------------------------------------------------------------------------- |
| `src/app/`        | 应用壳：组装 providers 和路由、根布局、薄路由组件、全局样式和设计 token          |
| `src/features/`   | 业务域，一个域一个子目录：该域的视图、组合 hooks、纯逻辑，只通过 `index.ts` 对外 |
| `src/components/` | 与业务无关的组件：`ui/`（设计系统）、`layout/`、`common/`、`provider/`           |
| `src/core/`       | 应用级能力，目前只有国际化                                                       |
| `src/hooks/`      | 跨模块 hooks；`queries/` 是 React Query 数据层，query key 集中在这里             |
| `src/services/`   | 业务接口调用，一个后端资源一个文件                                               |
| `src/lib/`        | 与业务无关的工具；`api/` 是请求层和与后端共用的常量                              |
| `src/store/`      | 跨模块的 Zustand UI 状态                                                         |
| `src/types/`      | 跨模块类型，从契约生成的类型，以及手写类型与生成类型的编译期核对                 |
| `src/env.ts`      | 浏览器可见的环境变量，只在这里读取                                               |
| `scripts/`        | 比较契约副本的脚本                                                               |
| `docs/api/`       | 与各后端脚手架共用的接口契约 `docs/api/contract.yaml`                            |

代码放哪的规则（谁可以 import 谁、什么该上提到共享层、命名）写在根目录的 `AGENTS.md` 和 `src/features/README.md`，这里不重复。

## 4. 分层与依赖方向

```mermaid
flowchart TD
  app["app"] --> features["features"]
  app --> components["components"]
  features --> components
  features --> hooks["hooks"]
  features --> store["store"]
  hooks --> services["services"]
  services --> api["lib/api"]
  components --> core["core"]
  features --> core
```

箭头从引用方指向被引用方。`lib`、`types`、`env` 被各层引用，图里省略。

| 层           | 职责                                       | 可以引用                                                                  | 不能引用                  |
| ------------ | ------------------------------------------ | ------------------------------------------------------------------------- | ------------------------- |
| `app`        | 把 providers、路由、布局和各个域拼起来     | 所有层                                                                    | 无                        |
| `features`   | 一个业务域的界面和逻辑                     | `components`、`hooks`、`services`、`store`、`core`、`lib`、`types`、`env` | 另一个 feature 的内部文件 |
| `components` | 通用组件                                   | `core`、`lib`                                                             | 任何 feature              |
| `hooks`      | 服务端状态（React Query）和跨模块 hooks    | `services`                                                                | feature                   |
| `services`   | 一个后端资源的接口函数                     | `lib/api`、`types`                                                        | feature                   |
| `lib/api`    | 请求层：命名转换、续期、错误归一、共用常量 | `env`、`types`                                                            | feature                   |

`components` 引用 `core` 是为了取翻译文字。要把多个域拼在一起的布局（比如顶栏里放某个域的按钮）在 `app` 里组装，因为 `components` 不能引用 feature。

## 5. 数据与外部依赖

| 依赖                | 用来做什么                                                   | 谁在用                         | 挂了会怎样                                                         |
| ------------------- | ------------------------------------------------------------ | ------------------------------ | ------------------------------------------------------------------ |
| 后端服务            | 业务接口（`/api/v1/*`）、登录续期、健康检查（`/health`）     | 请求层；示例页的健康检查       | 请求失败归一成同一种错误；页面本身照常加载，示例页显示「无法连接」 |
| 反向代理（生产）    | 同域部署时把 `/api`、`/health` 转给后端，其余转给 nginx 镜像 | 部署                           | 不在本仓库                                                         |
| 浏览器 Cookie       | 登录态（HttpOnly，后端写入，请求自动带上）；语言选择         | 请求层；国际化                 | 不可用时登录态无法保持；语言回到默认的中文                         |
| 浏览器 localStorage | 明暗主题的选择；示例计数器                                   | 首屏脚本和 next-themes；示例域 | 不可用时主题跟随系统；计数器在这种情况下的表现未实测               |

字体（Inter）在构建时打包进静态资源，运行时不依赖外部 CDN。

## 6. 关键流程

### 一次数据请求

```mermaid
sequenceDiagram
  participant V as 视图
  participant Q as React Query
  participant S as services
  participant R as 请求层
  participant B as 后端
  V->>Q: 查询 hook
  Q->>S: 接口函数
  S->>R: get / post
  R->>B: snake_case，带 Cookie
  B-->>R: 响应
  R-->>Q: camelCase 数据，或归一后的错误
  Q-->>V: data / error / 加载状态
```

视图不直接调用 services，数据只从查询 hook 取。请求层遇到 401 会先续期一次再重放原请求，细节见 [features/接口调用/01-请求层](features/接口调用/01-请求层.md)。

### 打开页面

1. `index.html` 里的内联脚本在首屏绘制前按保存的选择加上明暗主题的 class，避免暗色模式先闪一下亮色。
2. 入口挂载 providers：React Query、主题、国际化，然后挂路由。
3. 首页随主包加载；其余页面在第一次进入时才下载。未知路径回到首页。

路由和布局见 [features/应用壳/01-路由与布局](features/应用壳/01-路由与布局.md)，主题见 [features/应用壳/02-明暗主题](features/应用壳/02-明暗主题.md)。

## 7. 架构决策

系统级的取舍。一个域之内的取舍（比如请求不带 CSRF token）写在对应 feature 文档的第 4 节。日期取自引入它的提交；2026-10-16 的几条来自初版提交，没有记下理由的写「未记录」。

| 日期       | 决定                                                                                               | 为什么，以及为什么不选另一种                                                                                                             |
| ---------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-10-16 | 纯客户端 SPA，不做服务端渲染；前后端在一个仓库时改用 `dexter-full`（它的 `web/` 是本脚手架的副本） | 未记录                                                                                                                                   |
| 2026-10-16 | 推荐同域部署：反向代理分流，`VITE_API_BASE_URL` 留空                                               | 登录态是 HttpOnly Cookie，同源时直接生效；跨域部署要在构建前设置 `VITE_API_BASE_URL`，并让后端允许携带凭证的 CORS                        |
| 2026-10-16 | 服务端数据只放 React Query，UI 状态放 Zustand，不互相复制                                          | 未记录                                                                                                                                   |
| 2026-10-16 | 开启 React Compiler，由编译器自动做 memo                                                           | 未记录                                                                                                                                   |
| 2026-10-16 | 首页随主包加载，其余页面按路由懒加载                                                               | 未记录                                                                                                                                   |
| 2026-11-23 | TypeScript 固定在 6.x                                                                              | `typescript-eslint` 还不支持更高的版本；什么时候解除见 [todo/01](todo/01-TypeScript固定在6.x.md)                                         |
| 2026-11-24 | 与后端的约定以共享契约为准：类型从契约生成，共用常量由测试逐项核对                                 | 契约在各脚手架仓库里逐字节相同，各端各自对照自己的副本测试，是否一致不靠人工比对；做法见 [api/后端/01-契约对齐](api/后端/01-契约对齐.md) |
