# 01 · TypeScript固定在6.x

> 状态：⏸ 搁置（2026-11-23 决定）

## 什么问题

`make upgrade` 升级依赖时跳过 TypeScript，让它停在 6.x：`package.json` 里 `pnpm.updateConfig.ignoreDependencies` 列了 `typescript`。原因是 `typescript-eslint` 还不支持更高的版本，TypeScript 升上去 `pnpm lint` 会直接报错（根目录 `AGENTS.md` 的 Verification 一节）。

2026-11-27 实测：装着的 TypeScript 是 6.0.3；`typescript-eslint` 8.73.0 声明支持的范围是 `typescript >=4.8.4 <6.1.0`。

风险：TypeScript 的新特性和修复用不上；时间越久，一次升上去要改的越多。

## 什么时候必须回来处理

出现下面任何一种情况：

- `typescript-eslint` 发布了支持更高 TypeScript 版本的版本。
- 某个要升级的依赖要求更高版本的 TypeScript。
- TypeScript 6.x 停止维护。

## 为什么现在可以不管

TypeScript 6.x 能编译现有代码：2026-11-27 `pnpm typecheck` 和 `pnpm build` 都通过。`make upgrade` 照常升级其它依赖。

## 真要做有哪些选项

- 等 `typescript-eslint` 支持后，从 `package.json` 删掉 `ignoreDependencies` 这段配置，跑 `make upgrade`、`make check`、`pnpm build`（[dev/04-升级依赖](../dev/04-升级依赖.md)）。代价最小，要等上游。
- 没有记录别的做法。ESLint 解析 TypeScript 代码靠 `typescript-eslint`，它不支持的 TypeScript 版本上 lint 直接报错，所以不能只升 TypeScript。
