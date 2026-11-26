# Assessment Methodology · 计分口径与判定规则

This document states every formula used by the two psychometric-style modules, so that
trainers can defend the numbers and researchers can reproduce them.

本文列出两个测评模块的全部计算公式，方便培训讲师解释结论，也方便研究者复现。

---

## 1. DISC 24-item behavioural style / DISC 24 题行为风格

### 1.1 Instrument design 量表设计

- 24 items × 4 options = 96 statements. 24 题 × 4 选项 = 96 条描述。
- **Every item contains exactly one D, one I, one S and one C option.** The option order is
  rotated across items so the answer position carries no information.
  **每题严格等配 D / I / S / C 各一个选项**，选项顺序在题间轮换，作答位置不携带信息。
- The respondent must mark one option as **most like me (最像)** and a different one as
  **least like me (最不像)**. Selecting the same row for both clears the other, so the two
  selections can never collide.
  作答者必须选一栏「最像」和一栏「最不像」；同一行两栏互斥，不会自相矛盾。

DISC is an **ipsative** instrument: answering forces a trade-off, so absolute counts are not
directly interpretable. DISC 是 **迫选型（ipsative）** 量表，作答即取舍，原始计数不可直接解释。

### 1.2 Scoring 计分

For each dimension `k ∈ {D, I, S, C}` over `N = 24` items:

```
p_k = number of times k was chosen as "most"     (0 … 24)
n_k = number of times k was chosen as "least"    (0 … 24)
raw_k = p_k − n_k                                (−24 … +24)
index_k = round( (raw_k + N) / (2N) × 100 )      (0 … 100)
```

Properties 性质：

- `Σ p_k = 24` and `Σ n_k = 24` for a complete response, therefore `Σ raw_k = 0`.
- `Σ index_k = 200`, so **50 is the exact population mean** of the index.
- `index = 100` is attainable (always "most", never "least"); `index = 0` likewise.
- A respondent who answers only the "most" column (an incomplete form, rejected by the UI)
  would sit at 50 for every unselected dimension — which is why both columns are mandatory.

### 1.3 Banding 分档

| index | band |
|:---|:---|
| ≥ 65 | 显著高 markedly high |
| 55 – 64 | 偏高 high |
| 45 – 54 | 中等 at mean |
| 35 – 44 | 偏低 low |
| < 35 | 显著低 markedly low |

### 1.4 Composite style decision tree 复合风格判定树

```
sort dimensions by index descending → top, second, last
spread = index(top) − index(last)

if spread < 6          → FLAT   多面平衡型   (no reliable preference anywhere)
else if top − second < 8 → EQ     均衡切换型   (two-way tie, context switching)
else                   → "X-Y"  one of 12 ordered pair archetypes
```

The 12 ordered pairs (D-I, D-S, D-C, I-D, I-S, I-C, S-D, S-I, S-C, C-D, C-I, C-S) each carry a
named archetype, a one-line description and a caution. The two special branches exist because
forcing a winner out of a flat profile is the most common failure mode of naive DISC
implementations. 12 个有序配对各有命名原型、一句话描述与提醒；两个特殊分支用于避免「扁平画像硬选赢家」这一常见实现缺陷。

### 1.5 Report content 报告内容

Dominant style, composite style, per-dimension band and role label (主导 / 辅助 / 可用 / 短板),
three strengths, three blind spots, three recommended founder roles mapped to specific SYB
steps, three communication tips for people working with you, a three-item action list, and a
partner-complement recommendation built from the **lowest** dimension.

### 1.6 Limitations 局限

DISC describes preferred behavioural style, not ability, integrity or clinical condition.
This tool is a teaching aid for team-composition exercises (SYB step 4) and is **not** a
diagnostic instrument. DISC 描述偏好风格，不衡量能力、品行或临床状态；本工具用于第四步骤的团队搭配教学，**不构成**诊断。

---

## 2. Life-Career Rainbow / 生涯彩虹图

### 2.1 Data model 数据模型

```
profile { age, mode, roles[] }
role    { name, colour, actual[], ideal[] }
segment { from, to, level }     level ∈ 0…5, from < to, both clamped to 0…80
```

Segments are resolved to a per-year array `L[0..80]` by taking the **maximum** level over all
covering segments, so overlapping ranges never double-count.
每个年龄段被展开为逐年数组 `L[0..80]`，重叠区间取 **最大值** 而非累加，避免重复计量。

### 2.2 Lived-span normalisation 已走过区间归一化（关键设计）

Let `age` be the current age, `lived = age + 1` years and `future = 80 − age` years.

```
weight_actual   = Σ L_actual[0 … age]
weight_ideal_pd = Σ L_ideal [0 … age]      (ideal, past-to-present)
weight_ideal_fu = Σ L_ideal [age+1 … 80]   (ideal, future)

sA   = round(weight_actual   / (lived × 5) × 100)   actual intensity, 0…100
sIp  = round(weight_ideal_pd / (lived × 5) × 100)   ideal intensity over the same years
sI   = round(weight_ideal    / (81 × 5)    × 100)   ideal intensity over the whole life
gap  = sIp − sA                                     what you want but have not given
futPlan = round( Σ weight_ideal_fu
                 / (future × 5 × numberOfRoles) × 100 )
```

**Why this matters.** Naive implementations normalise actual investment over all 81 years. For a
28-year-old that reports 52 "empty years", a coverage of ~35 %, and a verdict of "structurally
thin" — an artefact of the algorithm, not a fact about the person. Here, gaps, concurrency peaks
and intensity are computed **only over years already lived**, and the unwritten future is scored
separately as `futPlan`.
**为什么重要。** 若把实际投入按 81 年归一，一个 28 岁的人会被判成「空窗 52 年、结构单薄」——
那是算法缺陷而非人生事实。本实现只在 **已走过的年份** 上计算断色、并发峰值与强度，未写下的未来
单独计入 `futPlan`（未来规划度）。

### 2.3 Balance index 生涯平衡指数 (0…100)

```
cover = round( activeRoles / totalRoles × 25 )                 coverage 覆盖
bal   = round( max(0, 1 − cv / 1.6) × 25 )   for ≥2 active    equilibrium 均衡
          cv = std(sA of active roles) / mean(sA of active roles)
cont  = round( max(0, 1 − gapYears / lived) × 20 )            continuity 连续
fit   = round( max(0, 1 − (Σ|gap_w| / Σ(w_actual + w_ideal_pd)) × 2.2) × 30 )   ideal fit 贴合

total = cover + bal + cont + fit
```

Degenerate-input rules 退化输入规则: `bal = 0` when fewer than two roles have any investment;
`fit = 0` when the total weight is zero. Without these guards an all-empty chart would score 55.
投入角色少于 2 个时 `bal = 0`；总权重为 0 时 `fit = 0`。缺少这两条保护，一张全空的图会得到 55 分。

| total | verdict |
|:---|:---|
| ≥ 80 | 结构很健康 healthy |
| 65 – 79 | 基本均衡，有短板 mostly balanced |
| 45 – 64 | 明显失衡，需要调整 unbalanced |
| < 45 | 角色过于单薄 too thin |

### 2.4 Derived findings 派生结论

- **Continuity gaps** — maximal runs of ≥ 3 consecutive lived years where no role has investment.
  断色区间：连续 ≥3 个已走过年份无任何角色投入。
- **Concurrency peak** — the maximum number of simultaneously active roles and the longest run at
  that maximum (the "sandwich period"). 并发峰值：同时活跃角色数的最大值及其最长连续区间（三明治期）。
- **Biggest shortfall** — the role with the largest positive `gap` (> 12 index points). 最大落差。
- **Stage table** — Super's five stages (growth 0–14, exploration 15–24, establishment 25–44,
  maintenance 45–64, exit 65–80), each classified as *walked / ongoing / not yet started*, with
  actual and ideal averages reported separately. 五阶段（成长/探索/建立/维持/退出）分别标注
  已走过 / 正在进行 / 尚未开始，并分列实际与理想均值。

Recommendations are generated from these rules with role-specific actions, capped at six items.
建议由上述规则生成并附带针对具体角色的动作，最多 6 条。

### 2.5 Geometry 几何

```
θ(age)  = π × (1 − age / 80)                    0 → π (left), 40 → π/2 (top), 80 → 0 (right)
point   = (cx + r·cos θ, cy − r·sin θ)
band k  = [ r0 + k·bh , r0 + (k+1)·bh − 3 ]     bh = (R − r0 − axisGap) / numberOfRoles
lane    = mid ± 0.24 × span   (actual inner, ideal outer, overlay mode only)
thickness = clamp( (laneSpan × level / 5), 2.5, laneSpan )
          laneSpan = span × 0.40 in overlay, × 0.78 in single mode
```

`bh` is recomputed from the live role count, so 2–10 roles all fit inside the age axis; the
minimum 2.5 px stroke keeps level-1 segments visible at any density.
`bh` 按当前角色数实时计算，2—10 个角色都不会越过年龄轴；最小 2.5 px 描边保证低投入度在任意密度下仍可见。

---

## 3. Entrepreneurship aptitude test / 创业适合度测评

The original 24-item yes/no inventory from the SYB courseware, scored 0–24 with the official
five-band verdict:

| score | band |
|:---|:---|
| 21 – 24 | 未来商业巨子 |
| 16 – 20 | 潜力创业者 |
| 11 – 15 | 适合创业但需补短板（并列出所有答「否」的题目） |
| 6 – 10 | 建议在指导下创业 |
| 0 – 5 | 暂不适合创业 |

The 11–15 band automatically enumerates the "no" items, because the textbook instruction for that
band is "analyse your own problems and correct them" — the list is the actionable form of that advice.
11–15 档会自动列出全部答「否」的题目：教材对该档的要求正是「分析出自己的问题并加以纠正」，清单就是这条建议的可执行形式。

---

## 4. Reproducing the verification 复现验证

The project was checked with three layers, none of which needs a browser:

1. **Static assertions (111)** — question-bank balance (each item exactly one D/I/S/C), scoring
   edge cases (all-most, rotational, two-way high), composite-branch routing, arc geometry bounds
   for 2–10 roles, polar-coordinate range checks, degenerate analysis inputs, PDF header / `xref`
   offset / trailer integrity, HTML tag balance and identifier-collision checks.
2. **Headless Chrome interaction (33)** — real click and `input` events, mutual exclusion of the
   two DISC columns, `localStorage` round-trip, role/segment add and delete, actual-vs-ideal
   independence, mode switching, current-age slider, reset, conclusion auto-recompute on edit, and
   all four download buttons with zero runtime errors.
3. **PDF re-parse** — both browser-generated PDFs were loaded with `pdf.js` and confirmed to be
   single-page A4 (595.28 × 841.89 pt) documents containing one painted image XObject.

---

*English above, Chinese mirrored inline. Contributions clarifying either language are welcome.*
