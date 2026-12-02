# SYSTEM-WIN-VER 官网

深色科技风单页站点，基于仓库原有 `index.html` 重构。无外部依赖，直接静态部署即可。

## 页面

- 首页：品牌 Hero、精选系统资源卡片、三步获取说明、底部 CTA
- 关注：抖音 / 哔哩哔哩 / 快手
- ISO：资源搜索过滤、三张系统版本卡、下载步骤、“更多文件”入口、关注入口
- 友链：朋友网站与老站
- 联系：原 QQ / 邮箱弹窗，支持一键复制

导航顺序保持原站：**首页 / 关注 / ISO / 友链 / 联系**。

## 保留的原始跳转

- ISO 下载：`https://1851622828.share.123865.com/123pan/JK1Bvd-OOlb`（6 个版本下载按钮 + ISO 页底部“更多文件”入口统一指向）
- 抖音：`https://www.douyin.com/user/MS4wLjABAAAAEuMTnpiJEQKnC_lyYL_qKHSHN4qcVG1QfPiBVdqzizKEp2JlkGILglNy7WEY221j?from_tab_name=main`（顶部平台胶囊已改为抖音入口）
- B 站：`https://space.bilibili.com/3546698745907620`
- 快手：`https://www.kuaishou.com/profile/3x2w4eiifrudfwk?source=SEARCH`
- 友链：`https://blog.0y.hk/`、`https://winver.qzz.io`
- 联系：QQ `2353724883`、邮箱 `cchyts@qq.com`、`systemwinver@gmail.com`

## 修改资源链接

三张资源卡的下载链接目前都指向同一个 123pan 入口。如果之后有分版本链接，直接改 HTML 里对应的 `.download-link`：

```html
<a class="download-link" href="你的链接" target="_blank" rel="noopener noreferrer">前往下载</a>
```

## 部署

1. 用新的 `index.html` 覆盖仓库根目录的 `index.html`；
2. `git add index.html && git commit -m "Redesign site" && git push`；
3. GitHub Pages / Cloudflare 会自动更新。

本地预览：

```bash
python -m http.server 8766
# http://127.0.0.1:8766/
```

## 说明

- 原仓库的 B 站按钮指向投稿后台 `/upload/video`，这里改成频道主页，方便访客关注；如果确实需要保留投稿入口，可以把链接改回。
- 页面展示版本以 123 云盘内实际文件为准；下载后建议自行校验文件完整性。
- “持续更新 / 精选整理”等为站点文案，发布前可按实际情况调整。
- 本站仅整理与分享系统资源，与 Microsoft Corporation 无隶属关系。
