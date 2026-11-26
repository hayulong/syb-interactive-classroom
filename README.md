<div align="center">

<img src="assets/banner.png" alt="SYB Interactive Entrepreneurship Training Classroom" width="100%" />

# SYB Interactive Classroom · 智慧创业培训互动课堂

**One offline HTML file. Ten-step curriculum, 35-question quiz, DISC 24-item assessment, and a Super Life-Career Rainbow generator — with one-click PDF & image export. No build step, no CDN, no `node_modules`.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)](#why-it-is-worth-a-star)
[![Single file](https://img.shields.io/badge/single%20file-163%20KB-blue)](index.html)
[![Offline](https://img.shields.io/badge/works%20offline-✓-important)](#quick-start)
[![Export](https://img.shields.io/badge/PDF%20%2B%20PNG%20export-no%20jsPDF-informational)](index.html)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

[**Live Demo**](https://gwu48fs4.qwenwork.host/) · [**中文说明**](#-中文说明) · [**Methodology**](docs/METHODOLOGY.md) · [**Deploy**](#deploy-in-60-seconds)

</div>

---

## What is this

**SYB** (*Start Your Business*) is the entrepreneurship-training module of the ILO's **SIYB** programme, used across China's human-resources-and-social-security system to teach prospective founders how to build a real enterprise in **ten sequential steps**.

This repository turns that curriculum into a **self-contained interactive classroom** — the kind of thing that normally requires a learning-management system, a backend, and a procurement budget. It is a single `.html` file. Double-click it and it runs; project it on a classroom screen or hand it to a student on a phone, same file either way.

Everything on the page is derived from the official ten-step structure, including the classic case studies (Li Ming's poultry farm, Bai Xue & Xiao Lan, Lao Gan Ma, the three-companies management parable) and the original 24-question "are you suited to start a business" inventory.

## Live demo

👉 **https://gwu48fs4.qwenwork.host/** — no account, no network required after first load.

Also served from this repo via GitHub Pages: [https://hayulong.github.io/syb-interactive-classroom/](https://hayulong.github.io/syb-interactive-classroom/)

## Preview

| Module | Screenshot |
| :--- | :--- |
| Course map & training objectives | ![home](assets/screenshot-home.png) |
| Ten-step lessons with reveal-on-click cases | ![course](assets/screenshot-course.png) |
| DISC 24-item assessment form | ![disc](assets/screenshot-disc.png) |
| DISC report (bars, style, action list) | ![discres](assets/screenshot-discres.png) |
| Life-Career Rainbow generator | ![rainbow](assets/screenshot-rainbow.png) |
| Rainbow conclusions & balance index | ![rainbowres](assets/screenshot-rainbowres.png) |

## What is inside

| # | Module | What it does |
|:--|:---|:---|
| 1 | **Home** | Course map, training objectives, support services; every step is a direct jump |
| 2 | **Ten-step curriculum** | All 10 SYB steps as knowledge cards + real case studies with reveal-the-answer interaction + per-step recap |
| 3 | **Quick quiz** | 35 questions, selectable per step or all-ten; instant grading, explanations, score ring, per-question review |
| 4 | **Entrepreneurship aptitude test** | The original 24-item yes/no inventory with the official five-band verdict (0–24) and an auto-generated list of the items you answered "no" |
| 5 | **SWOT analyser** | Four quadrants → auto-derived SO / WO / ST / WT strategy combinations and an overall recommendation |
| 6 | **Founder's toolkit** | Start-up capital calculator, straight-line depreciation calculator (verified against the textbook worked example), break-even calculator |
| 7 | **DISC assessment (24 items)** | Ipsative "most / least like me" scoring → 0–100 index per dimension, dominant + composite style across 14 archetypes, strengths, blind spots, best founder role per step, communication guide, action list, partner-complement advice |
| 8 | **Life-Career Rainbow** | Super's semicircle rainbow as a live generator: add/remove roles, per-role age segments, 0–5 investment, colours, actual-vs-ideal lanes, current-age marker, localStorage persistence, and a balance index with findings and next actions |

Modules 7 and 8 both end in a conclusion screen with two download buttons — **PDF** and **PNG** — so a learner can print the report or paste it into a training file.

## Why it is worth a star

A few decisions that make this unusual for a "training page":

- **Zero dependencies, zero build.** No framework, no CDN, no fonts to download, no `npm install`. The whole application is one HTML file with an inline `<style>` and a single `<script>`. Air-gapped classrooms and rural training centres are the actual users.
- **A hand-written PDF writer.** Both export buttons produce a real, valid, downloadable `.pdf` without jsPDF, pdfmake, or a server. The page rasterises the report onto an A4-ratio `<canvas>`, encodes it as JPEG, and emits a six-object PDF by hand — catalog, page tree, page, `/DCTDecode` image XObject, content stream, and an `/Info` dictionary whose `Title` is UTF-16BE so Chinese filenames survive. Byte-exact `xref` offsets are computed as the stream is assembled. See `pdfFromJpeg()` — it is about 40 lines.
- **Real polar geometry, not a pie chart.** The rainbow is a genuine *semicircle of concentric arcs*: the outer ring is the 0–80 age axis, each ring is one life role, and **arc thickness encodes investment level**, not share. Age maps to angle as `θ = π(1 − age/80)`, and each segment becomes an SVG arc path (`sweep-flag = 1`) or a `ctx.arc()` call for the canvas export. Ring bands are recomputed from the live role count, so 2–10 roles all stay inside the axis.
- **Correct ipsative scoring.** DISC is an ipsative instrument — you are forced to trade off between options — so raw counts are meaningless on their own. Every question carries exactly one D, I, S and C option; the score per dimension is `most − least`, normalised as `(raw + 24) / 48 × 100`, which makes 50 the true population mean and 0/100 the reachable extremes. The composite-style classifier has explicit branches for balanced (Δ < 8) and flat (spread < 6) profiles instead of silently picking a winner.
- **Honest life-span arithmetic.** The rainbow analysis only counts years you have actually lived. Investment intensity, role gaps and concurrency peaks are computed over `0 … currentAge`; everything after that is scored separately as a **future-planning index**. Without this, a 28-year-old's chart would be reported as "52 empty years, structurally thin" — which is a bug in the reasoning, not a fact about their life.
- **Graceful storage.** `localStorage` is wrapped in `try/catch` with an in-memory fallback, so the page keeps working in sandboxed WebViews and private-mode windows.
- **Verified, not vibes.** 111 automated assertions cover question-bank balance, scoring edge cases, arc geometry bounds at 2–10 roles, degenerate inputs (all-empty, all-max), and PDF byte-offset integrity. 33 further checks run in a real headless Chrome covering clicks, input events, persistence, mode switching, and all four download buttons. Both generated PDFs were re-parsed with pdf.js to confirm page size and image content.

## Quick start

```bash
git clone https://github.com/hayulong/syb-interactive-classroom.git
cd syb-interactive-classroom
```

Then **open `index.html` in any browser**. That is the whole installation.

Prefer a local server (needed only if you want to share it on your network):

```bash
python -m http.server 8080      # or: npx serve .
```

## Deploy in 60 seconds

Because it is one static file, any of these works:

```bash
# GitHub Pages (this repo already uses it)
#   Settings → Pages → Source: Deploy from a branch → main /(root)

# Netlify / Vercel — drag the folder onto the dashboard
# Cloudflare Pages — build command: (none), output directory: ./
nginx  —  cp index.html /var/www/html/
```

No environment variables, no API keys, no database.

## Assessment methodology

Full formulas, thresholds and the reasoning behind each score are documented in **[docs/METHODOLOGY.md](docs/METHODOLOGY.md)**:

- DISC ipsative scoring and normalisation, banding thresholds, composite-style decision tree
- Life-Career Rainbow balance index (coverage 25 + equilibrium 25 + continuity 20 + ideal-fit 30), lived-span normalisation, future-planning index
- The five-band entrepreneurship aptitude verdict

## Privacy

Nothing is ever uploaded. All answers, all rainbow data, and both reports are computed and stored **entirely inside the browser**. `localStorage` keys are `syb_disc_v1` and `syb_rainbow_v1`; the "恢复示例 / Reset" button clears them. There are no analytics scripts, no trackers, and no outbound requests — you can verify this by opening DevTools → Network and reloading: the request list contains only `index.html`.

## Customise it

The content is deliberately kept as plain data at the top of the `<script>` block, so a trainer can adapt the course without touching logic:

| Constant | What to edit |
|:---|:---|
| `STEPS` | The ten steps — titles, guiding questions, knowledge blocks, cases, recaps (HTML) |
| `QUIZ` | Question bank — `{q, o, a, e, s}` where `a` is the answer index and `s` the step number |
| `SUIT_Q` / `SUIT_BANDS` | The 24-item aptitude inventory and its five verdict bands |
| `DISC_Q` | The 24 DISC items — each `o[]` entry carries its `D`/`I`/`S`/`C` key |
| `DISC_INFO` / `DISC_COMBO` | Style copy and the 14 composite-style descriptions |
| `RB_STAGES` / `rbDefault()` | Super's life stages and the demo rainbow profile |

To rebrand: change the CSS custom properties in `:root` (`--navy`, `--blue`, `--cyan`, …) and the `<title>` / logo text.

## Project structure

```
syb-interactive-classroom/
├── index.html              # the entire application (~163 KB)
├── README.md
├── LICENSE                 # MIT
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docs/
│   └── METHODOLOGY.md      # scoring formulas and thresholds
└── assets/
    ├── banner.png
    └── screenshot-*.png
```

## Browser support

Chrome / Edge / Firefox / Safari (current and previous major), plus Android WebView and WeChat's in-app browser. Responsive from 360 px phones to 4K projection. The PDF export needs `Blob`, `TextEncoder` and `canvas.toDataURL`; the chart needs SVG arcs and `canvas.arc` — all baseline since 2020.

## Contributing

Contributions are welcome — new question banks, translations, additional assessment instruments, accessibility improvements. See [CONTRIBUTING.md](CONTRIBUTING.md). Please keep the zero-dependency and single-file properties intact; that is the point of the project.

## License

Released under the [MIT License](LICENSE). The SYB / SIYB curriculum is published by the International Labour Organisation; this repository contains a teaching aid *derived from* that structure and is not an ILO publication.

## Acknowledgements

- International Labour Organization — the SIYB / SYB framework
- Donald E. Super — life-span, life-space career development theory (the rainbow)
- William Moulton Marston — DISC behaviour model
- The Chinese entrepreneurship-training practitioner community, for the case studies

---

# 🇨🇳 中文说明

## 这是什么

**SYB（Start Your Business，创办你的企业）** 是国际劳工组织 SIYB 创业培训体系中的核心模块，也是国内人社系统创业培训的标准课程，用 **十个步骤** 教一个人把企业从想法办成实体。

本仓库把这套课程做成了一个 **可交互的在线课堂** —— 通常需要一套学习管理系统 + 后端 + 预算才能做到的事，这里是一个 `.html` 文件。双击就能跑；课堂投屏和学员手机自学用的是同一个文件。

页面内容全部来自官方十步结构，包含经典案例（李明的鸡场、白雪和小兰、老干妈、三家公司管理启示）以及原版的 24 题「你是否适合创业」测评。

## 在线体验

👉 **https://gwu48fs4.qwenwork.host/** ｜ GitHub Pages 镜像：**https://hayulong.github.io/syb-interactive-classroom/**

## 包含哪些模块

| # | 模块 | 说明 |
|:--|:---|:---|
| 1 | 首页 | 课程地图、培训目标、支持服务，点任意一步直达 |
| 2 | 十步课程 | 十大模块，每步含知识点卡片、案例（点击揭晓答案）、阶段小结 |
| 3 | 快速自测 · 知识 | 35 题，可按单步或全部十步出题，即时判分、解析、成绩环、逐题回顾 |
| 4 | 创业适合度测评 | 课件原版 24 题，五档评分结论（0–24 分），自动列出答「否」的题目 |
| 5 | SWOT 分析 | 四象限填写，自动生成 SO / WO / ST / WT 战略组合与综合建议 |
| 6 | 创业工具箱 | 启动资金计算器、折旧计算器（含课件例题验证）、盈亏平衡计算器 |
| 7 | **DISC 测评（24 题）** | 「最像 / 最不像」双栏点选 → 四维 0–100 强度指数、主导风格 + 14 种复合风格、优势、盲点、创业站位、沟通要诀、行动清单、合伙人搭配建议 |
| 8 | **生涯彩虹图** | 舒伯半圆同心弧带的在线生成器：增删角色、按年龄段配置投入度 0–5、改颜色、实际版与理想版双车道对比、当前年龄线、localStorage 保存，并输出生涯平衡指数与结论 |

模块 7、8 的结论页都带两个下载按钮 —— **PDF** 与 **图片**，方便打印归档或发给导师。

## 为什么值得一个 Star

- **零依赖、零构建。** 没有框架、没有 CDN、不需要 `npm install`。目标用户本来就包括内网教室和县域培训中心。
- **手写的 PDF 生成器。** 两个导出按钮产出的都是真实可下载的 `.pdf`，不用 jsPDF、不用 pdfmake、不用服务端：把报告画到 A4 比例的 canvas，转成 JPEG，再手工拼出六个 PDF 对象（catalog / pages / page / `/DCTDecode` 图像 / 内容流 / 含 UTF-16BE `Title` 的 `/Info`，所以中文标题不会乱码），`xref` 偏移在拼装时逐字节算准。核心函数 `pdfFromJpeg()` 只有 40 行左右。
- **真正的极坐标几何。** 彩虹图是 **半圆同心弧带**：外圈是 0—80 岁年龄轴，每一圈是一个人生角色，**弧带粗细表示投入度而不是占比**。年龄到角度的映射为 `θ = π(1 − age/80)`，圈层按当前角色数量实时重排，2—10 个角色都不会顶破年龄轴。
- **正确的 ipsative 计分。** DISC 是迫选型量表，原始计数本身没有意义。每题严格等配 D/I/S/C 各一个选项，单维得分 = 最像次数 − 最不像次数，再按 `(raw + 24) / 48 × 100` 归一化，于是 50 是真正的均值、0 与 100 是可达的极值；复合风格判定对「均衡」（差 < 8）与「扁平」（极差 < 6）有显式分支，不会硬选一个赢家。
- **诚实的生涯算术。** 彩虹图分析 **只统计你已经走过的年份**，投入强度、断色区间、多角色并发峰值都在 `0 … 当前年龄` 上计算，之后另列为「未来规划度」。否则一个 28 岁的人会被判成「空窗 52 年、结构单薄」——那是算法的错，不是他人生的事实。
- **存储有兜底。** `localStorage` 全部包在 `try/catch` 里并回退到内存，隐私模式和受限 WebView 中照样能用。
- **验证过，不是感觉。** 111 项自动断言覆盖题库等配性、计分边界、2—10 圈弧带几何、退化输入（全空 / 全满）与 PDF 字节偏移；另有 33 项在无头 Chrome 里跑真实交互（点选互斥、输入事件、存档、模式切换、四个下载按钮）；两份生成的 PDF 再用 pdf.js 回读确认页面尺寸与图像内容。

## 快速开始

```bash
git clone https://github.com/hayulong/syb-interactive-classroom.git
cd syb-interactive-classroom
```

**用浏览器打开 `index.html` 即可**，没有安装步骤。需要局域网共享时：`python -m http.server 8080` 或 `npx serve .`。

## 部署

单文件静态页，怎么都行：GitHub Pages（本仓库已开启）／ Netlify、Vercel 拖拽上传 ／ Cloudflare Pages（无构建命令，输出目录 `./`）／ 直接 `cp index.html /var/www/html/`。不需要环境变量、密钥或数据库。

## 计分口径

公式、阈值与判定树全部写在 **[docs/METHODOLOGY.md](docs/METHODOLOGY.md)**（中英对照）。

## 隐私

数据不出浏览器。答题记录、彩虹图数据与两份报告都只在本地计算与存储，键名为 `syb_disc_v1` 与 `syb_rainbow_v1`，「恢复示例」即清空。没有统计脚本、没有跟踪器、没有任何对外请求 —— 打开 DevTools → Network 刷新即可自证：请求列表里只有 `index.html`。

## 二次开发：改内容不用碰逻辑

| 常量 | 改什么 |
|:---|:---|
| `STEPS` | 十步的标题、引导问题、知识块、案例、小结（HTML） |
| `QUIZ` | 题库 `{q, o, a, e, s}`，`a` 是答案下标，`s` 是所属步骤 |
| `SUIT_Q` / `SUIT_BANDS` | 24 题适合度测评与其五档结论 |
| `DISC_Q` | 24 道 DISC 题，每个选项带 `D`/`I`/`S`/`C` 键 |
| `DISC_INFO` / `DISC_COMBO` | 风格文案与 14 种复合风格描述 |
| `RB_STAGES` / `rbDefault()` | 舒伯五阶段与示例彩虹图数据 |

换配色：改 `:root` 里的 `--navy`、`--blue`、`--cyan` 等变量，再改 `<title>` 与 logo 文案。

## 许可与声明

[MIT License](LICENSE)。SYB / SIYB 课程框架由国际劳工组织发布，本仓库是基于该结构制作的 **教学辅助实现**，并非 ILO 官方出版物。

欢迎 Star、Fork 与 PR 🌟
