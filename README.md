# dexter-vite

English | [简体中文](README.zh-CN.md)

A Vite, React and TypeScript starter for single-page applications. Run the example without a backend to try English and Simplified Chinese, switch between light and dark themes, and see a counter persist across reloads. Connect a backend to see its health status.

## Tech stack

- **Build** — Vite 8, React 19, TypeScript in strict mode and React Compiler via Babel
- **UI** — Tailwind CSS 4, shadcn-style components built with Radix and cva, next-themes and the Inter font
- **Data** — TanStack Query and an Axios client (`createRequest`) that converts field names, refreshes sessions on HTTP 401 and normalizes errors
- **State and routing** — Zustand and React Router with lazy-loaded routes
- **Code quality** — ESLint with React Hooks and React Compiler rules, Prettier and Vitest
- **Package manager** — pnpm, pinned in the `packageManager` field of `package.json`

See [AGENTS.md](AGENTS.md) for coding conventions and the [features guide](src/features/README.md) for module boundaries.
The [project documentation](docs/README.md) is in Chinese and covers architecture, features, API integration, development, deployment and planned work.

## Getting started

We recommend Node.js 24 or 26 with pnpm 10.33.0.

```bash
git clone https://github.com/CodexterLi/dexter-vite.git
cd dexter-vite
pnpm install --frozen-lockfile
pnpm dev
```

Open the [home page](http://localhost:5173/) or the [example page](http://localhost:5173/example). If no backend is running, the health check shows “Unreachable” in English. The rest of the example still works.

By default, Vite forwards `/api` and `/health` to `http://localhost:8080` during development. To change the target, copy `.env.example` to `.env.local` and set `DEV_API_PROXY_TARGET`. Keep secrets out of `VITE_` variables because their values can appear in the browser bundle.

## Common commands

| Command                             | Purpose                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------ |
| `pnpm dev`                          | Start the development server                                             |
| `pnpm build`                        | Check types and build the production app in `dist/`                      |
| `pnpm preview`                      | Preview the production build locally                                     |
| `pnpm lint`                         | Run ESLint                                                               |
| `pnpm typecheck`                    | Check application and configuration files with `tsc -b`                  |
| `pnpm test`                         | Run Vitest unit tests in `src/**/*.test.ts`                              |
| `pnpm format` / `pnpm format:check` | Format files with Prettier or check their formatting                     |
| `pnpm gen:api`                      | Generate API types from `docs/api/contract.yaml`                         |
| `pnpm gen:api:check`                | Verify that the generated types are up to date                           |
| `pnpm contract:check`               | Compare the API contract byte for byte with sibling backend repositories |

The Makefile includes shortcuts such as `make gen-api` and `make contract-check`. Run `make check` for linting, type checking, unit tests, documentation checks (`make docs-check`), generated type checks and formatting checks. The documentation check is skipped if the `dx-docs` skill is unavailable.

`make upgrade` updates dependencies while keeping TypeScript on 6.x. See `AGENTS.md` for the typescript-eslint compatibility constraint and when to remove the pin.

## Project structure

```text
dexter-vite/
├── docs/                   # Project documentation, starting at docs/README.md
│   └── api/contract.yaml   # Shared API contract
├── public/                 # Static assets, including the favicon
├── scripts/                # Contract comparison script
└── src/
    ├── app/                # Providers, router, root layout, route components and global CSS
    ├── components/         # Shared UI, layouts, common components and providers
    ├── core/               # App-wide services, including English and Chinese translations
    ├── features/           # Home page and example feature
    ├── hooks/              # Shared hooks and TanStack Query hooks in queries/
    ├── lib/                # API client, shared constants, time, clipboard and class utilities
    ├── services/           # API calls, including the health check
    ├── store/              # Zustand stores, including the persisted example counter
    ├── types/              # Shared types, generated API types and contract checks
    └── env.ts              # Environment variables available to the browser
```

## API contract

The backend scaffolds (`dexter-full`, `dexter-go` and `dexter-python`) share `docs/api/contract.yaml`. Keep this copy byte-for-byte identical to the original. Avoid editing or reformatting it by hand.

- **Types** — `pnpm gen:api` generates `src/types/contract.gen.ts`. During `pnpm typecheck`, `src/types/contract.ts` checks that the handwritten error and health response types match the generated types.
- **Constants** — `src/lib/api/contract.ts` defines the API prefix and shared paths. The tests in `src/lib/api/contract.test.ts` check them against the contract when you run `pnpm test`.
- **Copies** — `pnpm contract:check` compares the file with copies in `../dexter-full`, `../dexter-go` and `../dexter-python`. It skips missing repositories.

When the contract changes, copy the new `contract.yaml` into place unchanged. Run `pnpm gen:api`, then `make check`. Update handwritten types and constants as needed, then run `pnpm contract:check`. See the API Contract section of `AGENTS.md` for details.

The JWTs and wallet signatures in the contract are test fixtures for checking interoperability across languages. Use your own signing keys and issuer for deployments.

## Pages

| Route      | Contents                                                                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/`        | The home page loads with the main bundle and introduces the stack with a link to the example.                                                                |
| `/example` | The lazy-loaded example checks backend health (`GET /health`), persists a counter with Zustand and lets you copy the API base URL with a toast confirmation. |

## Starting a new project

1. [Download the source archive](https://github.com/CodexterLi/dexter-vite/archive/refs/heads/main.zip) and extract it into a new directory. Keep the license and third-party notices. Update `name` in `package.json`, the title and description in `index.html`, `common.appName` and `home.title` in `src/core/i18n/locales/*`, `public/favicon.svg` and the `BrandLogo` component.
2. Replace the `dexter-vite.` prefix in storage keys such as the one in `src/store/use-example-counter.ts`.
3. Copy `src/features/example/` to start your first feature. Follow the [example feature guide](src/features/example/README.md) to remove the demo.
4. Run `git init` in the new directory to start your own commit history.

## Deployment

The multi-stage Dockerfile runs `pnpm build` on the build host’s native architecture, so building an ARM64 image requires no QEMU for the Node.js build step. nginx serves the resulting `dist/` directory. The rules in `nginx.conf` cache hashed assets under `/assets/` for a year and serve `index.html` with `Cache-Control: no-cache` for client-side routes.

```bash
docker build -t dexter-vite:local .   # or make docker
```

For same-origin deployment, leave `VITE_API_BASE_URL` empty and configure a reverse proxy such as Traefik to route `/api` and `/health` to the backend and everything else to the frontend container. This keeps session cookies on the same origin.

The included Dockerfile assumes a same-origin API. To use a separate API origin, set `VITE_API_BASE_URL` in the environment where you run `pnpm build` and deploy the resulting `dist/` directory. Configure the backend to allow credentialed CORS requests from the frontend origin. If you build with Docker, update the Dockerfile to pass the variable into the build stage.

## License

[MIT](LICENSE). See [NOTICE](NOTICE) for third-party copyright notices covering parts of the i18n code and UI components.
