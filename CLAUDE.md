# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

This is a **GitHub profile repository** — its only purpose is to host `README.md` as a custom profile page for the user **Winter** (seventhocean). There is no source code, no build system, no tests, and no dependencies.

## Making Changes

The only meaningful file is `README.md`. It is intentionally minimal: a centered name + primary links, a monochrome shields.io badge row for the tech stack, a sites table, and a muted contact line. Featured projects and personal taglines were deliberately removed. When editing:

- Keep the minimalist style: no animated banners (`capsule-render`), typing SVGs, stat/trophy cards, or contribution heatmaps. An earlier, much flashier version was deliberately removed.
- Badge image URLs follow the pattern: `https://img.shields.io/badge/<label>-1f2328?style=flat-square&logo=<name>&logoColor=white` (monochrome `1f2328` keeps it subtle in both light and dark themes).
- Keep the whole badge row on **one physical line** inside a single `<p align="center">`; splitting one `<img>` per line makes GitHub render one badge per row.
- Prefer plain Markdown links and lists over HTML tables or emoji decoration. The one exception is the sites table, where a table keeps the index scannable; descriptions in cells are wrapped in `<sub>` so names stay dominant.
- The sites table is **raw HTML with `width="100%"`** so it spans the same width as the banner (Markdown tables shrink to their content and end up looking cramped). GitHub keeps the `width` attribute, including `width="32%"` on the name column; columns are just 站点 / 简介, without a redundant address column since site names already link out.
- Verify the rendered output with `POST https://api.github.com/markdown` (`{"text": "<README>", "mode": "gfm"}`) when the layout matters — it shows exactly how GitHub will structure the HTML.
- Every `<img src>` is a third-party service — verify it returns HTTP 200 with an `image/*` content type before pushing.
- If stat cards are ever added back: the official `github-readme-stats.vercel.app` is frequently paused (HTTP 503 `DEPLOYMENT_PAUSED`); the mirror `github-readme-stats-one.vercel.app` works, while `github-profile-trophy.vercel.app` and `github-readme-activity-graph.vercel.app` return HTTP 402 (payment required).

## User Context

- Name: Winter (冬天)
- Location: Guangzhou, China
- Positioning: AI 订阅服务与效率工具分享 · 自媒体创作者 · 记录 AI 实践、技术与生活
- Tagline: “一个喜欢把复杂的东西讲清楚的人。” / AI 订阅 · 工作流 · 实战教程
- Personal homepage: https://waitwinter.homes
- Blog: https://winterwait.com (API: https://api.winterwait.com/api/v1/articles)
- AI shop: https://winterai.cc
- Email: waitwinter0521@163.com
- Zhihu: https://www.zhihu.com/people/an-he-32-97
- Xiaohongshu: https://www.xiaohongshu.com/user/profile/630ca5050000000012003523
- Interests: AI 应用、提示词工程、AI 工作流、Linux、云计算
- Tech: Python, TypeScript, Go, JavaScript, Shell, Kotlin, Vue, Flask, Docker, Kubernetes, Nginx, Redis, MySQL

### Sites / Products

| Site | URL |
|------|-----|
| 冬天 AI 小店 | https://winterai.cc |
| 冬天 · Blog | https://winterwait.com |
| Winter · Mail | https://mail.wintermiss.com |
| Flower 生图模板 | https://waitsummer.online |
| Winter · VPS | https://winters.eu.cc |
| Winter · Api | https://waitsummer.eu.cc |

### Featured Projects

- `seventhocean/Keeper` — 类 Claude Code 的对话式运维 Agent (Python)
- `seventhocean/FriendPS_Tools` — Flower：模板仓库 + AI 生图平台 (TypeScript)
- `seventhocean/auto_packing` — DeepFlow 补丁包构建与分发工具 (Python)

### Theme

The profile uses a “冬日夜晚，走进那一盏温暖的窗” (winter-night, warm-window) visual concept as **visual guidance only** — do NOT write this phrase into the visible README text. Accent color is `#58A6FF`.
