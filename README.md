# MyTokenStore

AI 时代 token 认知入口的静态官网。

## 本地预览

这个项目不依赖构建工具，直接打开 `index.html` 即可预览。也可以用任意静态服务器预览：

```bash
python3 -m http.server 4173
```

然后访问：

```text
http://localhost:4173
```

## Cloudflare Pages 部署

这是纯静态项目，Cloudflare Pages 配置如下：

```text
Build command: 留空
Build output directory: /
```

域名接入完成后，在 Pages 项目里绑定：

```text
mytokenstore.com
www.mytokenstore.com
```
