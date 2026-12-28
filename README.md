<div align="center">

# 情报台 · qingbao.cc

**面向极客、AI 与独立开发者的零登录实时科技情报聚合阅读台**

[在线访问 qingbao.cc](https://qingbao.cc/) · [为你推荐](https://qingbao.cc/feed) · [全部板块](https://qingbao.cc/sources) · [最新动态](https://qingbao.cc/latest) · [English README](./README_EN.md)

[![Live](https://img.shields.io/badge/Live-qingbao.cc-0D9488?style=flat-square)](https://qingbao.cc/)
[![Sources](https://img.shields.io/badge/Sources-14%20Platforms-2563EB?style=flat-square)](https://qingbao.cc/sources)
[![Architecture](https://img.shields.io/badge/Arch-Static%20SSG%20%2B%20PWA-171614?style=flat-square)](https://qingbao.cc/)
[![Zero Login](https://img.shields.io/badge/Auth-Zero%20Login-15803D?style=flat-square)](https://qingbao.cc/following)

</div>

---

## 简介

**情报台（[qingbao.cc](https://qingbao.cc/)）** 致力于从海量技术社区、科技媒体与海外官方博客中剔除噪音，帮助你用最少的时间追踪最有价值的 **AI、开源、VPS 主机、开发工程与互联网行业情报**。

> **English Summary**: **qingbao.cc** is a fast, zero-login, high-signal tech & AI news aggregator built with pure static SSG. It curates 14 Chinese & global tech sources (including Hacker News, TechCrunch, The Verge, OpenAI, Google AI, Cloudflare, V2EX, NodeSeek, LINUX DO, etc.) with automatic Chinese title translation, local-first custom following, and a native-feeling mobile web experience featuring an Apple Liquid Glass floating bottom bar and horizontal swipe navigation. See [README_EN.md](./README_EN.md).

---

## 界面预览

### 移动端（日间透明 Liquid Glass / 夜间深色 Liquid Glass）

<p align="center">
  <img src="./assets/mobile-light.png" width="320" alt="情报台移动端日间模式与透明 Liquid Glass 底部导航" />
  &nbsp;&nbsp;
  <img src="./assets/mobile-dark.png" width="320" alt="情报台移动端夜间模式与深色 Liquid Glass 底部导航" />
</p>

### 桌面端（多列高密度情报看板 + 推荐/关注切换）

<p align="center">
  <img src="./assets/desktop-home.png" width="860" alt="情报台桌面端总览" />
</p>

---

## 核心特性

- **高信噪比精选过滤**：自动屏蔽社区内的二手买卖、拼车合租、求职招聘、推广广告与跑分水贴，聚焦原创技术分享、开源项目与行业动态。
- **外文标题自动中文化**：针对 Hacker News、TechCrunch、The Verge 及 OpenAI、Google AI、Cloudflare 等海外源，自动提供流畅中文标题，桌面端悬停、移动端副行均可随时对照英文原文。
- **零登录自定义「关注」**：无需注册账号，全端支持一键 `+ 关注 / 已关注` 任意板块，偏好保存在本机 `localStorage`，随时在 [当前关注](https://qingbao.cc/following) 聚合阅读。
- **原生级移动端阅读体验（PWA）**：
  - **Apple Liquid Glass 悬浮底部导航**：自动适配日间通透浅白玻璃与夜间深色液态玻璃，支持「主页 / 板块 / 最新 / 我的」一键切换。
  - **左右手势滑动切换**：在「全部板块」↔「为你推荐」↔「当前关注」之间丝滑滑动切换，并带有方向轴锁定防误触。
  - **双击快速刷新 & 精准未读红点**：双击底部「主页」或「最新」立即回顶并强制拉取最新快照；「最新」红点仅在有未读新内容时点亮。
- **纯静态 SSG 极速架构**：无重型前端框架，全部栏目与 14 个板块专栏均预渲染为独立静态 HTML + Gzip，结合 Cloudflare CDN 实现海内外毫秒级首屏直出。

---

## 已收录情报源（14 个）

点击任意板块名称可直接访问对应独立静态归档专栏（支持按全部 / 按天 / 按周查阅）：

| 类别 | 板块 | 更新周期 | 特色说明 | 独立专栏 |
| :--- | :--- | :---: | :--- | :--- |
| **社区与快讯** | **NodeSeek** | `5m` | VPS 主机、网络线路与极客折腾 | [查看归档 →](https://qingbao.cc/platform/nodeseek) |
| **社区与快讯** | **LINUX DO** | `5m` | 理想型技术社区、开发调优与 AI 资源 | [查看归档 →](https://qingbao.cc/platform/linux_do) |
| **社区与快讯** | **V2EX** | `5m` | 程序员、分享创造与独立开发讨论 | [查看归档 →](https://qingbao.cc/platform/v2ex) |
| **社区与快讯** | **Hacker News** | `15m` | YC 全球技术与创业头条（自动中译） | [查看归档 →](https://qingbao.cc/platform/hacker_news) |
| **社区与快讯** | **在花科技圈** | `15m` | Telegram 科技快讯频道实时简报 | [查看归档 →](https://qingbao.cc/platform/tg_zaihuapd) |
| **社区与快讯** | **LOCN** | `15m` | 自有主机与建站折腾社区 | [查看归档 →](https://qingbao.cc/platform/locn) |
| **科技媒体** | **Solidot 奇客** | `15m` | 开源软件、Linux 与硬核科技简讯 | [查看归档 →](https://qingbao.cc/platform/solidot) |
| **科技媒体** | **少数派** | `30m` | 效率工具、应用推荐与数字生活评测 | [查看归档 →](https://qingbao.cc/platform/sspai) |
| **科技媒体** | **TechCrunch** | `15m` | 全球 AI 与科技创投头条（自动中译） | [查看归档 →](https://qingbao.cc/platform/techcrunch) |
| **科技媒体** | **The Verge** | `30m` | 消费电子、硬件数码与 AI 前沿（自动中译） | [查看归档 →](https://qingbao.cc/platform/the_verge) |
| **视频动态** | **YouTube 中文科技** | `30m` | 极客湾、影视飓风、不良林等头部科技博主 | [查看归档 →](https://qingbao.cc/platform/youtube_zh) |
| **官方博客** | **OpenAI News** | `2h` | 模型发布与研究进展官方公告（自动中译） | [查看归档 →](https://qingbao.cc/platform/openai_news) |
| **官方博客** | **Google AI** | `2h` | Gemini 生态与 Google AI 官方博客（自动中译） | [查看归档 →](https://qingbao.cc/platform/google_ai) |
| **官方博客** | **Cloudflare Blog** | `2h` | 边缘网络、安全攻防与工程博客（自动中译） | [查看归档 →](https://qingbao.cc/platform/cloudflare) |

---

## 推荐订阅源与反馈

本仓库用于记录 **情报台（qingbao.cc）** 的功能演进、路线图与社区反馈：

- 推荐优质公开 RSS 源：直接提交 [推荐订阅源 Issue](../../issues/new?template=recommend-source.yml)，或通过站内表单 [qingbao.cc/submit](https://qingbao.cc/submit) 提交。
- 问题反馈与功能建议：提交 [反馈与建议 Issue](../../issues/new?template=feedback.yml)。
- 版本迭代记录：查看 [CHANGELOG.md](./CHANGELOG.md)。

---

## 版权与致谢

本站坚持「**仅展示标题 + 直达原站链接**」，绝不抓取或转载正文，把每一次深度阅读都导流回原站。所有内容的版权均归原站点与原作者所有。
