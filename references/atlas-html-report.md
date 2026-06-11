# Atlas HTML Report Style

Use this reference when generating `index.html` for the `competitive-research` skill.

The report is a research artifact, not a marketing page. It should feel like a practical pattern library that a product or design team can scan during decision-making.

## Language

- The report should be fully Chinese by default.
- Product names, source names (`Mobbin`, `Inspire`), original links, and source-native feature names may remain in their original language.
- Do not mix English section labels such as `Interface goal`, `Best for`, or `Reusable pattern` in the visible report. Translate them:
  - `研究目标`
  - `入口位置`
  - `触发方式`
  - `适用场景`
  - `风险点`
  - `可复用模式`
  - `关键组件`
  - `差异点`

## Information Architecture

Use this top-level order:

1. Header / hero
2. Evidence metrics
3. Core conclusions
4. Category tabs and active pattern explanation
5. Search and filters
6. Final screenshot evidence cards
7. Footer with local asset/source note

Do not add a separate "模式地图" section. The category tabs plus active pattern explanation replace it.

## Header / Hero

The hero should answer the research question quickly:

- Title in Chinese, based on the topic.
- One-sentence strategic conclusion.
- Source and scope metadata: platform, Mobbin status, Inspire status, final screenshot count.
- 3-5 concise conclusions from the synthesis.

Keep the hero compact enough that evidence starts soon on a desktop viewport.

## Evidence Metrics

Show a small metric row near the top:

- Final screenshots
- Pattern/category count
- Mobbin case count
- Inspire case count
- Dropped candidate count when available

Use restrained surfaces, borders, and spacing. Do not create decorative cards inside cards.

## Category Tabs

If there is more than one category, add tab controls before the evidence cards.

Required tabs:

- `全部`
- One tab per category

Every tab must show a pattern explanation area directly below the tabs:

- For `全部`, explain the overall taxonomy and how to read the report.
- For each category, explain:
  - What this pattern means.
  - Where it usually appears.
  - How users trigger it.
  - Which product/user context it fits.
  - The main design risk or tradeoff.

The active pattern explanation must update when the tab changes. Implement with minimal inline JS.

## Search

When the final report includes more than 8 cases, include a search input.

Search should match:

- Product name
- Category name
- Entry position
- Trigger model
- Best for
- Key components

Search and tab filters should work together.

## Evidence Cards

Cards should show final kept cases only.

Every card must include:

1. Screenshot
2. Product name linked to the original source
3. Source badges
4. Category
5. 研究目标
6. 入口位置
7. 触发方式
8. 适用场景
9. 风险点
10. 可复用模式
11. 关键组件

Keep text concise. Avoid long paragraphs under screenshots.

## Platform-Specific Layout

Choose the case-card layout based on the research platform and screenshot shape.

### iOS / Mobile Research

Mobile screenshots are tall and narrow, so a left-right card layout is appropriate on desktop/tablet report view:

- Screenshot column on the left.
- Analysis column on the right.
- Screenshot should remain large enough to inspect, usually max-width around `260px` to `340px`.
- Preserve full image height; do not crop.
- Cards can be one or two columns depending on available width, but never make the screenshot too small.

Recommended desktop CSS direction:

```css
.case-card {
  display: grid;
  grid-template-columns: minmax(220px, .8fr) minmax(0, 1fr);
}
.screen img {
  width: 100%;
  max-width: 300px;
  height: auto;
}
```

### Web / PC Research

Web screenshots are wide and information-dense. Do not use the narrow mobile left-right card layout.

Use a wide evidence layout:

- Screenshot appears first at full card width.
- Analysis appears below the screenshot, or in a side column only when the screenshot can remain at least `640px` wide.
- Prefer one wide card per row for dense dashboard or desktop UI screenshots.
- Avoid fixed-height screenshot containers and avoid cropping.

Recommended desktop CSS direction:

```css
.case-card {
  display: block;
}
.screen img {
  width: 100%;
  height: auto;
}
```

For very large screenshots, constrain card width with the page container, not with image cropping.

### Narrow Browser Viewports

On small browser widths, both mobile and web reports should stack:

```css
@media (max-width: 860px) {
  .case-card {
    display: block;
  }
}
```

## Visual Style

- Use a calm research/report palette: off-white or light neutral background, white content surfaces, subtle borders.
- Use one accent color per pattern/category. Keep accents restrained: small bars, pills, labels, or border highlights.
- Cards should use `8px` border radius or less.
- Do not use decorative gradient orbs, bokeh blobs, or large ornamental backgrounds.
- Do not place cards inside cards.
- Prefer spacing, alignment, typography, and light dividers over heavy shadows.
- Use readable product typography. Body text should be around `14px` to `16px`.
- Keep screenshots visually prominent; this is screenshot-backed research.

## Implementation Notes

- Inline CSS and minimal inline JS only.
- No build step.
- Use semantic HTML where practical.
- Use `loading="lazy"` on evidence card images, except for any screenshots intentionally shown in the first viewport.
- Preserve local relative paths such as `images/product-state.jpg`.
- Source links should open in a new tab with `target="_blank" rel="noreferrer"`.

## Validation

Before delivery, verify:

- `index.html` exists.
- Every final kept case renders as a card.
- Every card has a product link and at least one source badge.
- Every `img src` points to an existing local image.
- Tabs filter correctly.
- The active tab explanation updates.
- Search works when included.
- The visible report text is Chinese, except product names, source names, URLs, and source-native labels.
