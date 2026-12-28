<div align="center">

# Qingbao · qingbao.cc

**A fast, zero-login, high-signal tech & AI news aggregator with a native-feeling mobile web UI**

[Live Site](https://qingbao.cc/) · [For You Feed](https://qingbao.cc/feed) · [All Sources](https://qingbao.cc/sources) · [Latest](https://qingbao.cc/latest) · [简体中文](./README.md)

[![Live](https://img.shields.io/badge/Live-qingbao.cc-0D9488?style=flat-square)](https://qingbao.cc/)
[![Sources](https://img.shields.io/badge/Sources-14%20Platforms-2563EB?style=flat-square)](https://qingbao.cc/sources)
[![Architecture](https://img.shields.io/badge/Arch-Static%20SSG%20%2B%20PWA-171614?style=flat-square)](https://qingbao.cc/)

</div>

---

## Overview

**Qingbao ([qingbao.cc](https://qingbao.cc/))** aggregates 14 curated Chinese and global tech communities, media outlets, and official AI/cloud blogs into one distraction-free reading dashboard.

- **Zero Login, Local-First Personalization**: Follow/unfollow any platform, toggle light/dark themes, and track read items directly in `localStorage` — no accounts, no tracking cookies.
- **High Signal-to-Noise Filtering**: Automatically filters out marketplace spam, job ads, and low-effort chatter from community feeds.
- **Bilingual Reading**: Global sources (Hacker News, TechCrunch, The Verge, OpenAI, Google AI, Cloudflare) are automatically translated into fluent Chinese while keeping the original English headline visible.
- **Native-Feeling Mobile Web UI**:
  - **Apple Liquid Glass floating bottom bar** with adaptive translucent light mode and dark obsidian glass mode.
  - **Horizontal swipe navigation** between **All Sources (`/`)**, **For You (`/feed`)**, and **Following (`/following`)**.
  - **Double-tap Home / Latest** to jump to top and force-refresh the feed.
- **Static SSG Speed**: Zero heavy frontend frameworks. Every view and source archive (`/platform/<id>`) is pre-rendered to static HTML + pre-compressed Gzip for instant first paint.

---

## Previews

<p align="center">
  <img src="./assets/mobile-light.png" width="320" alt="Mobile Light Mode with Liquid Glass Navigation" />
  &nbsp;&nbsp;
  <img src="./assets/mobile-dark.png" width="320" alt="Mobile Dark Mode with Liquid Glass Navigation" />
</p>

<p align="center">
  <img src="./assets/desktop-home.png" width="860" alt="Desktop Overview" />
</p>

---

## Curated Sources (14)

- **Developer & Geek Communities**: [NodeSeek](https://qingbao.cc/platform/nodeseek), [LINUX DO](https://qingbao.cc/platform/linux_do), [V2EX](https://qingbao.cc/platform/v2ex), [Hacker News](https://qingbao.cc/platform/hacker_news), [Zaihua Tech](https://qingbao.cc/platform/tg_zaihuapd), [LOCN](https://qingbao.cc/platform/locn)
- **Tech Media**: [Solidot](https://qingbao.cc/platform/solidot), [sspai](https://qingbao.cc/platform/sspai), [TechCrunch](https://qingbao.cc/platform/techcrunch), [The Verge](https://qingbao.cc/platform/the_verge)
- **YouTube Tech**: [Chinese Tech Creators](https://qingbao.cc/platform/youtube_zh)
- **Official Blogs**: [OpenAI News](https://qingbao.cc/platform/openai_news), [Google AI](https://qingbao.cc/platform/google_ai), [Cloudflare Blog](https://qingbao.cc/platform/cloudflare)

---

## Suggest a Source or Feedback

- Suggest a public RSS feed via [GitHub Issues](../../issues/new?template=recommend-source.yml) or [qingbao.cc/submit](https://qingbao.cc/submit).
- Report a bug or suggest a feature via [Feedback Issue](../../issues/new?template=feedback.yml).
- See [CHANGELOG.md](./CHANGELOG.md) for recent updates.
