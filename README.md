# dh — LWSNB 导航页

个人站点导航页，纯静态单文件（`index.html`），Tailwind CDN，无构建步骤。

## 内容

- **我的个人站点**：博客 `www.lwsnb.eu.cc`、邮箱、影视、图床
- **自建工具**：CFIP 优选、GitHub 加速、IP 查询、网络测速、Astro 博客

## 部署

托管在 Cloudflare Worker `dh`（assets 模式），绑定 `lwsnb.dpdns.org`。

```bash
npx wrangler deploy
```
