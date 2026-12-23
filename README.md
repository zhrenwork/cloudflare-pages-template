# Cloudflare Pages 自动部署模板

适用于 HTML / CSS / JavaScript 静态网站、小红书网页测试和小工具。GitHub 私有仓库保存源码，GitHub Actions 自动发布到 Cloudflare Pages。

## 一、创建项目（首次配置）

1. 在本仓库点击 **Use this template → Create a new repository**，选择 Private，填写新项目名称。
2. 在 [Cloudflare Dashboard](https://dash.cloudflare.com/) 进入 Workers & Pages，创建独立的 Pages **Direct Upload** 项目，生产分支使用 `main`，记录准确项目名称与免费 `pages.dev` 网址。不要选择正在售卖的已有项目作为新站部署目标。
3. 在新 GitHub 仓库进入 Settings → Secrets and variables → Actions。填写以下两个 Repository secrets：

| 名称 | 内容 |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | Cloudflare API Token（当前账户 Pages Write/Edit 权限，可在 Cloudflare 账户设置的 API tokens 中创建） |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare Account ID |

4. 在同一页面点击 **Variables → New repository variable**，创建 `CLOUDFLARE_PAGES_PROJECT`，值为第 2 步创建的 Cloudflare 项目名（不含 `.pages.dev`）。
5. 替换 `public/` 内的示例文件，保留 `public/index.html` 作为入口。提交到 `main` 后自动部署；或在 Actions → Deploy to Cloudflare Pages → Run workflow 手动触发首次部署。
6. 在 Actions 查看结果为 Success 后，打开 Cloudflare 分配的正式网址验证。可在项目的 Custom domains 绑定自己的域名（可选）。

## 二、日常更新

编辑 `public/` 内的 HTML、CSS、JS、图片等网站资源 → 提交到 `main` → 自动发布。只改 README 不会触发部署。示例模板不配置部署目标，因此不会自动发布任何网站；新仓库缺少相应变量时部署任务会跳过。

模板不会复制 Secrets、Variables、Cloudflare 项目、域名或数据库。每个新项目只需首次配置，之后无需重复填写。请勿将 Token 写在源码、公开资源或 README 中。

## 三、项目结构

```text
public/
  index.html       # 示例首页；用你的网页替换
  (其他 HTML/CSS/JS、图片等静态资源)
.github/workflows/
  deploy.yml       # 通用部署工作流
README.md
```

## 四、使用框架或后端

- Vite / React / Vue 等需在工作流增加安装依赖与 build 步骤，把实际输出目录（如 `dist/`）传给 Wrangler，并把触发路径改为对应源码和依赖清单。不要将整个仓库上传为静态资源。
- 若使用 Cloudflare Pages Functions 或高级 Worker 模式，可根据项目结构添加 Functions / `public/_worker.js`，并在 Cloudflare 配置 D1 等对应绑定。数据库与用户数据需单独管理；模板不包含支付或限次授权。
- 只有准备公开提供给浏览器的文件才放在 `public/`；网站前端资产即使来自私有 GitHub 仓库也可以被浏览器查看。

## 参考文档

- [Cloudflare Pages Direct Upload 与 CI](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/)
- [GitHub 模板仓库](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository)
