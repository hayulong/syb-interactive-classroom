# Contributing

Thanks for taking an interest. Contributions are welcome in both languages.

## What we want 我们想要什么

- **New question banks / 新题库** — quiz items for any of the ten steps, or additional
  assessment instruments (MBTI-style, Holland RIASEC, entrepreneurial-intention scales).
- **Translations / 翻译** — English, 简体中文, 繁體中文, and any regional variety of the SYB
  curriculum. All UI strings live in the HTML and in the data constants; none are hard-coded in
  logic.
- **Accessibility / 无障碍** — keyboard navigation, focus outlines, `aria-live` for score
  announcements, contrast tuning, screen-reader labels on the arc chart.
- **Export formats / 导出格式** — SVG export, multi-page PDF, a print stylesheet.
- **Visualisation / 可视化** — alternative career-orientation charts, better small-screen
  layouts for the rainbow.

## What we do not want 我们不接受什么

Please keep the two defining properties of the project intact:

1. **It stays one file.** `index.html` must remain directly openable with no build step, no
   bundler, no transpiler and no network fetch. Do not add a framework, a CDN link, a web font,
   or an `import` statement.
2. **It stays dependency-free.** No `package.json` runtime dependencies. If a feature genuinely
   needs a library, implement the needed subset inline — the PDF writer in `pdfFromJpeg()` is
   the precedent: 40 lines instead of a 300 KB package.

Also: do not introduce analytics, telemetry, remote fonts, or any outbound request. The
"nothing leaves the browser" property is a feature, not an oversight.

## Getting set up 开始贡献

```bash
git clone https://github.com/hayulong/syb-interactive-classroom.git
cd syb-interactive-classroom
```

Open `index.html` in a browser and edit. There is nothing to install. For a live-reload loop:

```bash
python -m http.server 8080     # then edit and refresh
```

## Where to change things 改哪里

| Goal | Location |
|:---|:---|
| Add a quiz question | `QUIZ` array — `{q, o, a, e, s}` |
| Add a DISC item | `DISC_Q` array — keep exactly one option per `D`/`I`/`S`/`C` |
| Rewrite style copy | `DISC_INFO`, `DISC_COMBO` |
| Change rainbow defaults | `rbDefault()` |
| Change life-stage boundaries | `RB_STAGES` |
| Change scoring thresholds | `discCalc()`, `rbAnalyze()` — update `docs/METHODOLOGY.md` too |
| Rebrand colours | `:root` CSS custom properties |
| Add a whole new tool | a `qz-pane` inside `#view-quiz`, plus a button in `#qzTabs` |

## Verifying your change 自检

The project ships no test runner (that would break the zero-dependency rule), but the checks used
during development are straightforward to reproduce:

```bash
# 1. syntax — extract the inline script and parse it
node -e "const fs=require('fs');const h=fs.readFileSync('index.html','utf8');
fs.writeFileSync('/tmp/app.js',h.match(/<script>([\s\S]*?)<\/script>/)[1]);" && node --check /tmp/app.js

# 2. no network dependencies — must print nothing
grep -oE '(src|href)="(https?:)?//[^"]*"' index.html

# 3. tag balance — open counts should equal close counts
grep -o '<div' index.html | wc -l; grep -o '</div>' index.html | wc -l
```

Then open the page and click through: answer a full DISC form, export both formats; add and delete
a rainbow role, drag the current-age slider, export both formats.

## Process 流程

1. Fork, then create a branch off `main` (`feat/`, `fix/`, `i18n/`, `docs/`).
2. One logical change per pull request.
3. Update `docs/METHODOLOGY.md` if you change any score, threshold or verdict band — numbers in
   the UI and numbers in the docs must agree.
4. Keep the README bilingual: if you add a feature, add both the English and the 中文 line.
5. Say in the PR description how you verified it.

## Credit 署名

Content is derived from the ILO SIYB / SYB curriculum; contributions are accepted under the MIT
license above. Attribution of your own material (question banks you wrote, case studies you
authored) is welcome — list it in the Acknowledgements section of the README.
