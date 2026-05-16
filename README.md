## 项目分析：`react-custom-ssr`

这是一个**从零手写的 React SSR（服务端渲染）框架**，没有使用 Next.js，而是自己组合了一套完整的 SSR 方案。

---

### 技术栈

| 层面 | 技术 |
|---|---|
| 服务端 | Koa 2 + `@koa/router` |
| Serverless | `serverless-http` + `@vendia/serverless-express` (AWS Lambda) |
| 渲染引擎 | React 19 `renderToPipeableStream`（流式渲染） |
| 客户端水合 | `hydrateRoot` / `createRoot` |
| 路由 | React Router DOM v7 |
| 数据预取 | TanStack React Query v5（`prefetchQuery` + `HydrationBoundary`） |
| 代码分割 | `@loadable/component` + `@loadable/server` |
| 打包 | Webpack 5（双 entry：client + server） |
| 样式 | Tailwind CSS 3 + Less + PostCSS |
| 国际化 | react-intl |
| SEO | react-helmet-async |
| 进程管理 | PM2 |

---

### 架构核心设计

#### 1. 双 Webpack 构建

[config/webpack.config.js](config/webpack.config.js) 导出两份配置：
- **client** — 针对 `browserslist`，输出到 `build/client/`，包含 MiniCssExtract、LoadablePlugin、HMR 支持
- **server** — 针对 `node`，根据部署目标（`local` vs `online/beta`）选择打包 `server.ts`（Koa standalone）或 `serverless.ts`（Lambda handler）

#### 2. 流式 SSR 渲染流程

```
请求进入 Koa router
  ↓
写入 `<!DOCTYPE html><html ` (start 占位)
  ↓
prefetch()  — matchRoutes → 并行 prefetchQuery
  ↓
renderApp() — 组装 JSX（StaticRouter + Helmet + QueryProvider + HydrationBoundary）
  ↓
renderToPipeableStream
  ├─ onShellReady → 写 <head>...</head><body><div id="root">
  ├─ onAllReady  → pipe(res) 将 React 流写入 + 写 </div> + 注入 __REACT_QUERY_STATE__ + script tags
  └─ onShellError → 500
```

关键文件：[app/server/index.tsx](app/server/index.tsx) → [app/server/app.tsx](app/server/app.tsx) → [app/server/stream/response.ts](app/server/stream/response.ts)

#### 3. 客户端水合

[app/client/index.tsx](app/client/index.tsx) 读取 `#__APP_FLAG__`（`isSSR: true`）决定：
- SSR 路径：`loadableReady(() => hydrateRoot(...))` — 等代码分割 chunk 加载完再水合
- CSR 路径：`createRoot().render(...)` — 降级纯客户端渲染

#### 4. 路由级数据预取

[app/utils/routesTypes.ts](app/utils/routesTypes.ts) 扩展了 React Router 的路由对象，增加了 `queryKey` 和 `loadData` 字段。服务端 `prefetch()` 函数通过 `matchRoutes` 匹配到当前路由后，自动调用对应的 `loadData` 预取数据并脱水（dehydrate）注入 HTML。

#### 5. KoaContext 透传

[app/utils/KoaContext.tsx](app/utils/KoaContext.tsx) 将 Koa `ctx` 通过 React Context 注入，让组件在 SSR 时可以访问请求信息（cookies、headers 等）。

#### 6. 多环境部署

- **本地开发**：`scripts/dev.js` 用 express + `webpack-dev-middleware` + `webpack-hot-middleware` 提供 HMR，同时 nodemon 监听 server bundle 重启
- **独立部署**：`app/server/server.ts` → Koa `listen`，PM2 管理（`ecosystem.config.js`）
- **Serverless**：`app/server/serverless.ts` → 导出 `handler`，适配 AWS Lambda

---

### 几个值得关注的细节

1. **流式分段写入**：先 `res.write(start)` 写入 `<!DOCTYPE html><html `，等 Helmet 解析完才补 `lang` 等 html 属性 —— 这是流式 SSR 的典型分段技巧

2. **LoadablePlugin 写磁盘**：`writeToDisk: true` 生成 `loadable-stats.json`，服务端用 `ChunkExtractor` 收集当前路由需要的 chunk，自动注入对应的 `<link rel="preload">` 和 `<script>` 标签

3. **部署目标条件编译**：webpack server 配置根据 `env.goal` 动态 `omit` entry 和 output 字段，`local` 用 `server.ts`，`online/beta` 用 `serverless.ts`

4. **mock 服务**：`json-server` + `mocks/data.json` 作为本地 API mock

---

### 整体评价

这是一个**工程级的自定义 SSR 脚手架**，覆盖了：流式渲染、代码分割、数据预取水合、Serverless 适配、HMR 开发体验等完整链路。适合作为深入理解 React SSR 原理的参考项目，也可以作为实际项目的基础框架。