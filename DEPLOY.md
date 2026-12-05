# 部署到 GitHub Pages

本项目是 Astro 纯静态站点，构建产物在 `dist/`，通过 GitHub Actions 自动部署到 GitHub Pages。

- 仓库：<https://github.com/AccelerateZ/blog>
- 线上域名：<https://blog.acceleratez.fun>
- 工作流：`.github/workflows/deploy.yml`

## 本地命令

```bash
npm install
npm run dev       # 本地开发 http://localhost:4321
npm run build     # 生产构建，输出到 dist/
npm run preview   # 预览构建结果
```

## 一次性配置

### 1. 开启 GitHub Pages

GitHub 仓库 → **Settings** → **Pages** → **Build and deployment**：

- **Source** 选择 **GitHub Actions**

### 2. 配置自定义域名

`public/CNAME` 已经写入：

```text
blog.acceleratez.fun
```

在 DNS 服务商（Cloudflare）添加记录：

| 类型 | 名称 | 内容 | 代理状态 |
| --- | --- | --- | --- |
| CNAME | `blog` | `acceleratez.github.io` | **DNS only（灰云）** |

然后在 **Settings → Pages → Custom domain** 填入 `blog.acceleratez.fun`，保存并等待 DNS 检查通过；证书签发后勾选 **Enforce HTTPS**。

> Cloudflare 一开始要关掉橙色云朵（Proxied），否则 GitHub 可能无法签发证书，或者出现重定向循环。

### 3. 推送代码

```bash
git push -u origin main
```

之后每次推送到 `main`，GitHub Actions 都会自动构建并发布：

```text
push → Actions → npm ci → npm run build → 上传 dist → GitHub Pages
```

在仓库 **Actions** 页可以看到 `Deploy to GitHub Pages` 工作流，构建完成后访问 <https://blog.acceleratez.fun>。

## 上线前要改的配置

1. `astro.config.ts` 的 `site` 已经是 `https://blog.acceleratez.fun`；换域名时同步修改这里和 `public/CNAME`。
2. `src/site.config.ts` 里改成自己的站点信息（标题、作者、描述、头像、社交链接等）。
3. 博客文章放在 `src/content/blog/`。

## 常见问题

- **部署 job 报 `Get Pages site failed`**：确认 Settings → Pages 的 Source 已选择 **GitHub Actions**。
- **404 或样式丢失**：确认自定义域名已生效，且 `astro.config.ts` 的 `site` 和 `public/CNAME` 一致；使用自定义域名时不要设置 `base`。
- **DNS 一直验证失败**：CNAME 必须指向 `acceleratez.github.io`，Cloudflare 先设为 DNS only。
- **Node 版本**：工作流固定 Node 22，满足 Astro 6 的 `>=22.12.0` 要求。
