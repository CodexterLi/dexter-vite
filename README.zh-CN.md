# dexter-vite

[English](README.md) | 简体中文

用 Vite、React 和 TypeScript 搭建单页应用。你可以直接运行示例页，体验中英文切换、明暗主题和本地持久化计数器。接入后端后，示例页还会显示服务的健康状态。

## 技术栈

- **构建**：Vite 8 + React 19 + TypeScript（strict），React Compiler（Babel）
- **样式**：Tailwind CSS 4，shadcn 风格组件（Radix + cva），next-themes 明暗主题，Inter 字体
- **数据**：axios（`createRequest` 封装：命名转换、401 续期、错误归一）+ TanStack Query
- **状态与路由**：Zustand，React Router（按路由懒加载）
- **质量**：ESLint（含 React Hooks / React Compiler 规则）、Prettier、Vitest
- **包管理**：pnpm（版本由 `package.json` 的 `packageManager` 固定）

工程约定见 [`AGENTS.md`](AGENTS.md)，业务域的拆分规则见 [`src/features/README.md`](src/features/README.md)。
项目文档（架构、各模块现在的行为、怎么按契约调用后端、开发和部署流程、待办）见 [`docs/README.md`](docs/README.md)。

## 快速开始

推荐使用 Node.js 24 或 26，配合 pnpm 10.33.0。

```bash
git clone https://github.com/CodexterLi/dexter-vite.git
cd dexter-vite
pnpm install --frozen-lockfile
pnpm dev
```

打开 [首页](http://localhost:5173/) 或 [示例页](http://localhost:5173/example)。没有后端也能运行，健康检查会显示「无法连接」。

开发服务器默认把 `/api` 和 `/health` 转发到 `http://localhost:8080`。如需更改，复制 `.env.example` 为 `.env.local` 并设置 `DEV_API_PROXY_TARGET`。所有以 `VITE_` 开头的变量都可能进入浏览器，请勿在其中存放密钥。

## 常用命令

| 命令                                | 用途                                           |
| ----------------------------------- | ---------------------------------------------- |
| `pnpm dev`                          | 开发服务器                                     |
| `pnpm build`                        | 类型检查 + 生产构建 → `dist/`                  |
| `pnpm preview`                      | 本地预览 `dist/`                               |
| `pnpm lint`                         | ESLint                                         |
| `pnpm typecheck`                    | TypeScript（`tsc -b`，覆盖应用代码与配置文件） |
| `pnpm test`                         | Vitest 单元测试（`src/**/*.test.ts`）          |
| `pnpm format` / `pnpm format:check` | Prettier 格式化 / 检查                         |
| `pnpm gen:api`                      | 从 `docs/api/contract.yaml` 生成接口类型       |
| `pnpm gen:api:check`                | 检查生成的类型没有过期                         |
| `pnpm contract:check`               | 契约副本与同级目录下各后端仓库的副本逐字节比较 |

`Makefile` 提供同名快捷命令（`make gen-api`、`make contract-check`），`make check` 依次跑 lint、typecheck、test、文档检查（`make docs-check`）、生成类型检查和格式检查。未安装 `dx-docs` 时会跳过文档检查。
`make upgrade` 把依赖升到最新版；TypeScript 固定在 6.x（`typescript-eslint` 还不支持 7），原因和解除方式见 `AGENTS.md`。

## 项目结构

```
dexter-vite/
├── docs/                   # 项目文档，入口 docs/README.md
│   └── api/contract.yaml   # 各后端脚手架共用的接口契约（逐字节相同的副本）
├── public/                 # 静态资源（favicon）
├── scripts/                # contract-check：比较契约副本
└── src/
    ├── app/                # 应用壳：providers + router、根布局、薄路由组件、globals.css
    ├── components/         # 业务中立：ui（设计系统）/ layout / common / provider
    ├── core/               # 应用级能力：i18n（中 / 英）
    ├── features/           # 业务域：home（首页）/ example（模板域，示例页）
    ├── hooks/              # 跨模块 hooks；queries/ 为 React Query 数据层
    ├── lib/                # 通用工具：api（axios 封装、与后端共用的常量）、time、clipboard、cn
    ├── services/           # 业务 API：health
    ├── store/              # Zustand：示例计数器（持久化）
    ├── types/              # 跨模块类型：API 错误与请求选项、health；contract.gen.ts（生成）+ contract.ts（契约校验）
    └── env.ts              # 浏览器可见的环境变量
```

## 接口契约

`docs/api/contract.yaml` 是各后端脚手架（`dexter-full`、`dexter-go`、`dexter-python`）共用的接口约定，本仓库里的是逐字节相同的副本，不要手改或格式化。
前端用三种方式和它对齐：

- **类型**：`pnpm gen:api` 从契约生成 `src/types/contract.gen.ts`；`src/types/contract.ts` 在编译期校验手写类型（错误体、健康检查）与生成类型一致，不一致时 `pnpm typecheck` 失败。
- **常量**：接口前缀和与后端共用的路径集中在 `src/lib/api/contract.ts`；`src/lib/api/contract.test.ts` 读取契约逐项核对，随 `pnpm test` 运行。
- **副本**：`pnpm contract:check` 把契约和同级目录下 `../dexter-full`、`../dexter-go`、`../dexter-python` 的副本逐字节比较，没有的仓库跳过。

契约更新后：把新的 `contract.yaml` 原样拷过来 → `pnpm gen:api` → `make check`，按报错改手写类型和常量 → `pnpm contract:check`。细则见 `AGENTS.md` 的 API Contract。

契约中的 JWT 和钱包签名是用于跨语言验证的测试样例。部署时请使用自己的密钥和签发方。

## 页面

| 路由       | 内容                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------ |
| `/`        | 首页：技术栈介绍与示例页入口（随主包加载）                                                             |
| `/example` | 示例页（懒加载）：后端健康检查（`GET /health`）、Zustand 持久化计数器、复制 API 基址（toast + 剪贴板） |

## 从脚手架开始一个新项目

1. [下载源码压缩包](https://github.com/CodexterLi/dexter-vite/archive/refs/heads/main.zip)，解压到新目录，保留许可证和第三方声明。修改 `package.json` 的 `name`、`index.html` 的标题与描述、`src/core/i18n/locales/*` 里的 `common.appName` 和 `home.title`、`public/favicon.svg` 与 `BrandLogo`。
2. 改 `src/store/use-example-counter.ts` 等持久化 key 的前缀（`dexter-vite.`）。
3. 复制 `src/features/example/` 开始第一个业务域，然后按[示例域说明](src/features/example/README.md)删掉示例。
4. 在新目录中运行 `git init`，开始记录自己的提交。

## 部署

`Dockerfile` 两阶段构建：Node 阶段在构建机原生平台上 `pnpm build`（产物与平台无关，构建 ARM64 镜像时不经 QEMU），
再由 nginx 托管 `dist/`（见 `nginx.conf`：`/assets/` 长缓存，其余路径回落 `index.html` 且不缓存）。

```bash
docker build -t dexter-vite:local .   # 或 make docker
```

推荐同源部署。让反向代理（如 Traefik）把 `/api`、`/health` 转给后端，其余请求转给前端容器。`VITE_API_BASE_URL` 保持为空，登录 Cookie 即可同源生效。

仓库自带的 Dockerfile 只支持同源部署。跨域部署时，在运行 `pnpm build` 的环境中设置 `VITE_API_BASE_URL`，然后部署生成的 `dist/` 目录。后端需要允许来自前端源的跨域请求携带凭证。如果使用 Docker 构建，需要修改 Dockerfile，把该变量传入构建阶段。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。部分国际化代码和 UI 组件的第三方版权声明见 [NOTICE](NOTICE)。
