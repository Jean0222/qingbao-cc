# 更新日志 (Changelog)

## 2026-12-28

### 新增情报源（10 → 14 个）
- 新增 **Solidot 奇客**、**少数派 (sspai)**、**TechCrunch**（自动中译）、**The Verge**（自动中译），并生成独立静态归档专栏页。

### 移动端大改版与 Apple Liquid Glass 导航
- 推出全新的移动端单行吸顶搜索栏 + **「全部板块 / 为你推荐 / 当前关注」** 三栏视图，支持方向轴锁定的左右手势滑动切换。
- 新增 **Apple Liquid Glass** 悬浮底部导航栏（主页 / 板块 / 最新 / 我的），自动适配日间通透浅白玻璃与夜间深色液态玻璃。
- 支持双击底部「主页」或「最新」平滑回顶并强制刷新最新情报；优化「最新」红点逻辑，仅在存在未读新批次时点亮。
- 修复 iOS Safari 输入框自动缩放与底部导航双击缩放问题。

### PC & 移动端「关注」自定义体系 + 全站路由静态化
- 全端上线板块 `+ 关注 / 已关注` 定制功能与 PC 端「自定义关注板块」弹窗。
- 全站所有核心视图（`/`、`/feed`、`/following`、`/sources`、`/latest`、`/me` 及 14 个 `/platform/<id>`）全面静态化预渲染，并同步更新 `sitemap.xml`（21 个 SEO 页面）。

---

## 2026-12-25

- 接入 Cloudflare CDN 与 Full (strict) TLS 1.3，实现边缘 5s + SWR 缓存加速。
- 提交 `sitemap.xml` 至 Google Search Console 与 Bing Webmaster Tools。
- 新增 YouTube 中文科技博主聚合源、独立板块按天/按周历史归档与推荐订阅源表单。
