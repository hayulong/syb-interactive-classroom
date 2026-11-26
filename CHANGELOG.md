# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-11-27

### Added
- **Quick Self-Test page restructured into three sub-tabs** — Knowledge Quiz · DISC Assessment ·
  Life-Career Rainbow. The original 35-question quiz is unchanged and remains the default tab.
- **DISC behavioural style assessment (24 items).** Ipsative "most like me / least like me"
  two-column response format with same-row mutual exclusion, per-question completion state, a
  sticky progress bar, and validation that refuses to score an incomplete form.
  - Scoring: `index = (most − least + 24) / 48 × 100`, so 50 is the exact population mean.
  - Output: dominant style, composite style across 14 archetypes (12 ordered pairs plus explicit
    *balanced* and *flat* branches), five-band intensity labels, four dimension cards, three
    strengths, three blind spots, recommended founder roles mapped to specific SYB steps,
    communication guide, three-item action list, partner-complement advice.
  - Answers persist to `localStorage` (`syb_disc_v1`) with a `try/catch` in-memory fallback.
- **Life-Career Rainbow generator** (Donald Super's life-span, life-space model), drawn as a true
  semicircle of concentric arcs — outer ring is the 0–80 age axis, each ring is one life role, and
  **arc thickness encodes investment level 0–5**, not share.
  - Default six roles: Child, Student, Leisure, Citizen, Worker, Homemaker / 子女·学生·休闲者·公民·工作者·持家者.
  - Add and remove roles (2–10, ring bands recomputed live), rename and recolour them, and add
  any number of `from–to–level` age segments per role.
  - Separate **actual** and **ideal** versions per role, rendered as two lanes with solid and
    dashed strokes; view modes: overlay, actual-only, ideal-only.
  - Current-age slider with a highlighted radial marker and an age readout in the hub.
  - Autosave to `localStorage` (`syb_rainbow_v1`), explicit Save, and Reset-to-example.
  - Conclusion engine: career balance index (coverage 25 + equilibrium 25 + continuity 20 +
    ideal-fit 30), derived findings, targeted next actions, actual-vs-ideal shortfall ranking,
    and Super's five life stages marked *walked / ongoing / not yet started*.
- **One-click report export for both new modules** — a **PDF** button and a **PNG** button on each
  conclusion screen.
  - Implemented with a hand-written PDF writer: the report is rasterised to an A4-ratio canvas,
    encoded as JPEG, and embedded as a `/DCTDecode` image XObject into a six-object PDF with
    byte-exact `xref` offsets and a UTF-16BE `Title` so Chinese report names survive.
    No jsPDF, no pdfmake, no server.

### Changed
- **Rainbow analysis now normalises over lived years only.** Investment intensity, continuity
  gaps and concurrency peaks are computed across `0 … currentAge`; the unwritten future is scored
  separately as a *future-planning index*. Previously a 28-year-old profile was reported as
  "52 empty years, structurally thin", which was an artefact of dividing by 81 years.
- Added guards for degenerate rainbow inputs: equilibrium scores 0 when fewer than two roles are
  active, and ideal-fit scores 0 when total weight is zero (an all-empty chart now correctly
  scores 0 instead of 55).
- Default demo profile extended so the Child role remains active at the demo age, and the
  aptitude-test question-count label was corrected from 30 to 35.

### Fixed
- Bar-fill elements in the result cards were inline `<i>` nodes and rendered no width; given
  `display:block` so the intensity bars paint correctly.
- Composite-style lookup built its key without the separator (`DI` instead of `D-I`) and silently
  fell back to the balanced archetype for every profile.

### Verification
- 111 static assertions: question-bank balance, scoring edge cases, composite-branch routing,
  arc geometry bounds for 2–10 roles, polar-coordinate range checks, degenerate inputs, PDF
  header / `xref` / trailer integrity, HTML tag balance, identifier-collision check.
- 33 real-browser interaction assertions in headless Chrome, zero runtime errors.
- Both generated PDFs re-parsed with `pdf.js`: single-page A4, one painted image XObject.

## [1.0.0] - 2026-09-15

### Added
- Initial interactive SYB classroom as a single HTML file.
- Ten-step curriculum with knowledge cards, classic case studies with reveal-the-answer
  interaction, and per-step recaps.
- 35-question knowledge quiz, selectable per step or across all ten steps, with instant grading,
  explanations, score ring and per-question review.
- Entrepreneurship aptitude test: the original 24-item yes/no inventory with the official
  five-band verdict and an auto-generated list of items answered "no".
- SWOT analyser producing SO / WO / ST / WT strategy combinations and an overall recommendation.
- Founder's toolkit: start-up capital calculator, straight-line depreciation calculator verified
  against the textbook worked example, break-even calculator.
- Course map home page, responsive layout for projection and mobile, dark-blue/teal education
  theme built on CSS custom properties.
