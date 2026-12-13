# LMHF AI 家庭财务规划网站

这是一个可独立部署的 Cloudflare Workers 静态网站项目。项目没有使用 React 或 Vite；页面的 HTML、样式和交互脚本保存在 `public/index.html`，图片资源保存在 `public/assets/`。

## 项目文件

- `public/index.html`：完整网页，包含页面结构、CSS 样式和 JavaScript 交互。
- `public/assets/logo.png`：使用 GitHub 仓库中上传的原始 Logo 图片（PNG 格式，保留透明背景与原始比例）。
- `wrangler.jsonc`：Cloudflare Workers 静态资源部署配置。Worker 名称为 `lmhf-family-finance-export-20261213`，与现有 `app1` Worker 分开。
- `package.json`：本地开发和部署命令，以及 Wrangler 开发依赖。

## 本地预览

需要安装 Node.js 及 npm。在项目根目录运行：

```sh
npm install
npm run dev
```

Wrangler 会启动本地预览服务，并在终端显示访问地址。

## 部署到自己的 Cloudflare 账户

1. 在项目根目录运行 `npm install`。
2. 运行 `npx wrangler login`，在浏览器中登录你自己的 Cloudflare 账户并授权 Wrangler。
3. 检查 `wrangler.jsonc` 中的 `name`。如需修改 Worker 名称，请确保名称在你的账户中尚未使用。
4. 运行 `npm run deploy`。Wrangler 会把 `public/` 内的网页和图片发布为一个新的 Worker，并显示 `workers.dev` 地址。

配置使用新的 Worker 名称，不会覆盖线上 `app1`。不要把本项目的 Worker 名称改成 `app1`，也不要在 Cloudflare 控制台把它连接到现有 `app1` 服务。

## 推送到 GitHub

1. 在 GitHub 新建一个空仓库。
2. 在本项目根目录打开终端，依次运行：

```sh
git init
git add .
git commit -m "Export LMHF website"
git branch -M main
git remote add origin https://github.com/YOUR-ACCOUNT/YOUR-REPOSITORY.git
git push -u origin main
```

把最后一行地址替换成你自己的 GitHub 仓库地址。推送到 GitHub 不会自动更改 Cloudflare 网站。

### GitHub 推送时自动部署（可选）

在 Cloudflare Dashboard 的 **Workers & Pages** 中创建新的 Worker，选择连接 GitHub 仓库并导入本项目。构建命令留空，部署命令使用 `npx wrangler deploy`，Worker 名称需与 `wrangler.jsonc` 中的 `name` 一致。保存并部署后，Cloudflare 可在后续推送时自动发布更新。

## 资源与功能说明

- 页面自己的 HTML、CSS、JavaScript 和 logo 图片都包含在项目内。
- 页面仍从网络加载 Tailwind CDN、Font Awesome CDN 和 Google Fonts；部署后浏览器需要能访问这些 CDN。它们不是本项目内的本地副本。
- 收益更新、风险测算和问答目前是前端演示逻辑，没有连接真实行情数据、账户、AI 服务或交易系统。实际行情/AI 功能需要另行接入对应服务与后端接口。
- 家庭资料保存在用户当前浏览器的本地存储中，不会由本项目上传至服务器。
- 项目包含你提供的前端源码和图片，不包含 Cloudflare 账户设置、密钥、数据库或其他未提供的后端源码。
