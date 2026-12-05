# 部署到 Cloudflare Pages（纯静态）

本项目已从模板默认的 Vercel SSR 改为 Astro 静态输出：

- `astro.config.ts`：`output: 'static'`，已移除 Vercel adapter
- 构建产物：`dist/`
- 搜索索引（Pagefind）、RSS、sitemap 都会在构建时生成

## 本地命令

```bash
npm install
npm run dev       # 本地开发 http://localhost:4321
npm run build     # 生产构建，输出到 dist/
npm run preview   # 本地预览构建结果
```

## 上线前要改的配置

1. `astro.config.ts` 里的 `site` 改成最终域名：

   ```ts
   site: 'https://你的项目名.pages.dev',
   // 或自定义域名：site: 'https://example.com',
   ```

2. `src/site.config.ts` 里改成自己的站点信息（标题、作者、描述、头像、社交链接等）。

3. 博客文章放在 `src/content/blog/`，新建文章可运行：

   ```bash
   npm run new
   ```

## 推送到自己的 Git 仓库

仓库已经初始化为 `main` 分支并完成首次提交，添加远程仓库后直接推送：

```bash
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

也可以使用 GitLab、Gitee 等平台；Cloudflare Pages 的 Git 集成目前支持 GitHub / GitLab。

> GitCode 不能直接连接到 Cloudflare Pages。如果代码必须放 GitCode，可以：
> - 在 GitHub / GitLab 建一个镜像仓库，再连接 Cloudflare；或
> - 本地构建后用 Wrangler 直接上传（见下面“方式二”）。

## 方式一：Cloudflare Pages 连接 Git（推荐）

1. 登录 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**。
2. 选择仓库和分支（`main`）。
3. 构建设置：
   - Framework preset: **Astro**
   - Build command: **`npm run build`**
   - Build output directory: **`dist`**
   - 环境变量：`NODE_VERSION` = `22.12.0`（Astro 6 要求 Node >= 22.12.0）
4. 点击 **Save and Deploy**。之后每次 `git push` 都会自动部署。
5. 在 **Custom domains** 里绑定自己的域名，然后把 `astro.config.ts` 的 `site` 改成该域名并重新部署。

## 方式二：Wrangler 直接上传（不连接 Git）

适合 GitCode / 本地部署：

```bash
npm run build
npx wrangler pages deploy dist --project-name=<你的项目名>
```

首次运行会要求登录 Cloudflare 或设置 `CLOUDFLARE_API_TOKEN`。

## 备注

- 评论系统（Waline）默认已关闭，避免使用主题作者的演示服务器；需要时部署自己的 Waline 服务并在 `src/site.config.ts` 中开启、填写 `server`。
- 如果不需要文档模块，可按主题文档删除 `src/pages/docs`、`src/content/docs`、菜单项及 `src/content.config.ts` 中的 docs collection。
- 模板里的示例文章、头像、favicon、友链等记得替换成自己的内容。
