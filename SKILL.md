---
name: competitive-research
description: Use when the user asks for UI, product, interaction, competitor, pattern, or design research that should collect screenshots from Mobbin and Inspire Search, visually review every candidate, write per-competitor Markdown evidence, classify patterns, and generate Markdown plus HTML reports. Create a Feishu/Lark cloud document only when the user explicitly asks for one. Defaults to web research unless the user explicitly asks for mobile or iOS.
metadata:
  short-description: Research UI patterns with Mobbin and Inspire
---

# Competitive Research

Use this skill to turn a user research request into local screenshot-backed competitor evidence, a Markdown research report, and an HTML report.

The expected output is a directory containing:

- `index.html`
- `images/`
- `metadata.json`
- `report.md`
- `competitors/`

Only create a Feishu/Lark cloud document when the user explicitly asks for a cloud document, Feishu document, Lark document, or shareable document output.

Default output path: `outputs/<slug>-research/` under the current workspace.

## Operating Rules

- Default platform is web. Use iOS/mobile only when the user explicitly asks for it.
- Search both Mobbin and Inspire Search when available.
- Before searching, verify both sources are connected. If either source is unavailable, stop and onboard the user instead of doing partial search immediately.
- Use the user's language for analysis by default.
- Let the evidence decide the classification. One category is valid if all examples share one clear pattern.
- Use at most 40 final screenshots unless the user requests more. Fewer is better when the pattern is already clear.
- Merge duplicate cases across sources, but preserve and display all source links.
- Download every candidate image that will be reviewed into `images/`.
- Visually review every downloaded candidate screenshot before final selection. Do not rely only on source text, filenames, app names, or search scores.
- Write one Markdown review file for every reviewed candidate screenshot under `competitors/`, including screenshots that are later dropped.
- Filter out low-relevance screenshots before generating the final `report.md`, `metadata.json`, and `index.html`.
- Do not create a Feishu/Lark cloud document by default. Create it only when the user explicitly asks for document output.
- When a Feishu/Lark cloud document is requested, it must include several core conclusions plus a single competitor table. Every final included competitor must be represented as one row in that table.
- The competitor table columns must be exactly: `产品名称`, `描述`, `截图`, `模式`, `链接`.
- Return the Feishu/Lark cloud document link before local file links when a cloud document was requested.
- If requested Lark document creation is blocked by missing auth, missing CLI, or network/permission errors, report the exact command and short error. Do not claim the document deliverable is complete until either the cloud document is created or the user explicitly accepts a local-only fallback.
- Do not fabricate product names, links, source names, or observations. Mark unknown fields as unknown.

## Source Setup Checks

Run these checks before any search.

### Mobbin

Confirm Mobbin tools are callable. In Codex, search for Mobbin tools if they are not already available:

- `mcp__mobbin.search_screens`
- `mcp__mobbin.search_flows`

If Mobbin is unavailable, do not assume it is uninstalled. Mobbin is an OAuth-backed MCP server, and Codex may fail to expose it when OAuth is expired, the MCP handshake times out, or the current thread was created before the server became available. A successful login does not hot-load tools into an already-running thread; the tool list is effectively a thread/turn startup snapshot.

Use portable Codex CLI resolution before diagnosing or logging in. Do not hard-code a user-specific path:

```bash
CODEX_BIN="${CODEX_CLI_PATH:-$(command -v codex || true)}"
if [ -z "$CODEX_BIN" ] && [ -x "/Applications/Codex.app/Contents/Resources/codex" ]; then
  CODEX_BIN="/Applications/Codex.app/Contents/Resources/codex"
fi
if [ -z "$CODEX_BIN" ]; then
  echo "Codex CLI not found"
  exit 1
fi

"$CODEX_BIN" mcp list
"$CODEX_BIN" mcp get mobbin
```

Expected configured server:

```text
mobbin
  enabled: true
  transport: streamable_http
  url: https://api.mobbin.com/mcp
```

If `mobbin` is missing from `mcp list`, tell the user Mobbin MCP is not configured on this machine and ask for their Mobbin setup material or plugin/install instructions.

If `mobbin` is configured but tools are still missing, ask the user to authorize or re-authorize Mobbin:

```bash
"$CODEX_BIN" mcp login mobbin
```

After a successful login, verify in a new Codex thread with `tool_search("mobbin")`. If the new thread still cannot see `mcp__mobbin`, restart Codex Desktop and test again in another new thread. Do not keep retrying inside the same thread expecting the tools to appear.

If Mobbin remains unavailable after these checks, tell the user:

- Mobbin MCP is not connected in this session.
- The search cannot start until Mobbin MCP is enabled and visible to a new Codex thread.
- The likely causes are OAuth expiry, MCP handshake timeout, or a stale thread tool snapshot.
- Ask whether they want to re-authorize Mobbin and continue in a new thread.

If you do not know the local connection steps, ask the user for the Mobbin setup material.

### Inspire Search

Check the CLI and login status:

```bash
command -v inspire-search
inspire-search whoami --output json
```

If the CLI is missing, tell the user the usual install path:

```bash
npm install -g @byted-inspire/search-cli --registry=https://bnpm.byted.org/
inspire-search install-skills
```

If `loggedIn` is false, tell the user to log in:

```bash
inspire-search login --env office
```

If they already have an AK:

```bash
inspire-search login --env office --ak <AK>
```

After setup, verify again with:

```bash
inspire-search whoami --output json
```

If setup is blocked or the expected command behavior changes, ask the user for updated setup material.

## Search Workflow

1. Start with keyword expansion. Ask a lightweight Agent/sub-agent to infer related search terms before searching: synonyms, adjacent product category terms, interaction-pattern terms, platform-specific terms, Chinese/English variants, and likely competitor/product names. If sub-agent tools are unavailable, do this expansion yourself. Do not search only the exact user-provided keyword.
2. Restate the research intent as 2-4 search themes that combine the user's original wording with the expanded terms.
3. Choose platform:
   - web: Mobbin `platform=web`, Inspire `--entity-type design --source external`.
   - iOS/mobile: Mobbin `platform=ios`; add mobile/iOS terms to Inspire queries.
4. Search Mobbin:
   - Use `search_screens` for individual UI states.
   - Use `search_flows` when the request is about multi-step behavior.
   - Prefer `mode=deep` for nuanced pattern research.
5. Search Inspire:

```bash
inspire-search search "<query>" \
  --entity-type design \
  --source external \
  --topk-design 40 \
  --output json
```

Use flow search when the user asks for journeys or multi-step experiences:

```bash
inspire-search search "<query>" \
  --entity-type flow \
  --source external \
  --topk-flow 20 \
  --output json
```

6. Normalize results into a shared candidate model.
7. Deduplicate by product name + visual purpose + canonical URL when possible.
8. Download candidate images before analysis.
9. Visually review every candidate screenshot and create `competitors/<stable-id>.md`.
10. Score relevance from 1-5 and decide whether each candidate is kept or dropped.
11. Pick the strongest kept cases. Keep source diversity, product diversity, and pattern diversity.
12. Generate the local `report.md`, `metadata.json`, `index.html`, and image assets.
13. If and only if the user requested a Feishu/Lark cloud document, create it and verify it before final delivery.

## Feishu/Lark Cloud Document Workflow

Use this workflow only when the user explicitly requests a Feishu/Lark cloud document. Use `lark-cli` first for cloud document creation. If the binary is not on `PATH`, use:

```bash
npx --yes @larksuite/cli docs --help
```

Before running document commands, follow the current CLI embedded guidance:

```bash
npx --yes @larksuite/cli skills read lark-doc
npx --yes @larksuite/cli skills read lark-doc references/lark-doc-xml.md
npx --yes @larksuite/cli skills read lark-doc references/style/lark-doc-style.md
npx --yes @larksuite/cli skills read lark-doc references/style/lark-doc-create-workflow.md
npx --yes @larksuite/cli skills read lark-doc references/lark-doc-create.md
npx --yes @larksuite/cli skills read lark-doc references/lark-doc-update.md
npx --yes @larksuite/cli docs +media-upload --help
```

Required document structure:

- Title: `<topic> - 截图证据云文档`
- Opening callout: 3-5 core conclusions.
- Single competitor table containing every final included competitor.
- The competitor table columns must be exactly: `产品名称`, `描述`, `截图`, `模式`, `链接`.
- `描述` should be a concise 1-3 sentence summary of the screen and why it matters.
- `截图` must contain the actual screenshot image, not only a filename or text link.
- `模式` should contain the category/pattern label and the reusable pattern.
- `链接` should preserve source links as hyperlinks.

Implementation pattern:

1. Upload each final included local screenshot with `docs +media-upload --as user --doc-id <doc_id> --parent-node <block_id> --parent-type docx_image --file <relative-image-path>` to obtain a `file_token`.
2. Build the competitor table XML with `<img src="<file_token>" width="180" .../>` inside the `截图` table cell for each row.
3. Create or update the document with `docs +create --api-version v2 --as user` or `docs +update --api-version v2 --as user --command overwrite` only when rebuilding the requested document is intended.
4. Verify with `docs +fetch --api-version v2 --as user` and confirm: exactly one competitor table, the required five headers exist, final included competitor row count is present, and `<img>` count equals the final included screenshot count.

If `lark-cli` reports missing auth or scopes, use the split-flow auth pattern from the CLI's `lark-shared` guidance. Do not silently fall back to browser automation or local-only output.

## Candidate Review Workflow

Every candidate screenshot must be visually inspected before it can enter the final report.

Use the original image or a high-resolution local copy for review. A contact sheet can be used for clustering, deduplication, and triage, but it does not replace per-screenshot review.

When sub-agent tools are available, use them for screenshot review:

- Spawn one sub-agent per screenshot when the candidate set is small.
- For larger sets, assign small batches of screenshots to sub-agents.
- Give each sub-agent the local image path, product/source metadata, original link, user query, and the Markdown template below.
- Require each sub-agent to return only grounded observations from the visible screenshot and provided source metadata.
- The main agent must still reconcile scores, deduplicate, classify patterns, and decide final inclusion.

Relevance scoring:

- `5`: strongly relevant; the entry pattern is clear and should be included.
- `4`: relevant and useful; include unless it is duplicative.
- `3`: partially relevant; include only if it adds pattern diversity.
- `2`: weak relevance; usually drop.
- `1`: off-topic, unreadable, or duplicate; drop.

## Competitor Markdown Requirements

Create one Markdown file per reviewed screenshot at `competitors/<stable-id>.md`.

Use this exact structure:

```md
# Competitor: Product Name

## Basic Info
- Product:
- Source:
- Original link:
- Local image:
- Platform:

## Screen Summary
- Describe the screen:
- How is it relevant to the request:

## Relevance Assessment
- Relevance score: 1-5
- Keep in final report: yes/no
- Reason:

## Observations
- What works:
- What feels risky:
- What is reusable:
- What is distinct:
```

Guidance:

- `Describe the screen` should state what is visibly happening on the screen.
- `How is it relevant to the request` should connect the visual evidence to the user's research topic.
- If relevance is low, explain why clearly and mark `Keep in final report: no`.
- If a screenshot is a duplicate of a stronger candidate, mark it low or dropped and name the duplicate when known.

## Markdown Report Requirements

Generate a synthesized Markdown report at `report.md`.

Use this exact structure:

```md
# Research Report: Topic

## Executive Summary
- 3-5 most important conclusions, focusing on common traits, differences, and patterns.

## Research Scope
- Topic:
- Platform:
- Search queries:

## Sample Overview
- Total candidates:
- Included:
- Dropped:
- Products covered:
- Categories:

## 模式分类
### 模式 1
- Definition:
- Representative products:
- Common traits:
- Best for:
- Risks:
- Example screenshots:

## Comparative Matrix
| Product | 模式 | Entry position | Trigger | Context | Strength | Risk |
|---|---|---|---|---|---|---|

## Key Findings
- Finding 1:
- Finding 2:
- Finding 3:

## Recommendations
- What to copy:
- What to avoid:
- MVP suggestion:
- Future exploration:

## Appendix
- Included screenshots:
- Dropped screenshots:
- Source links:
- Raw files:
```

The Markdown report is the analytical source of truth. The HTML report should present the same final included cases and conclusions in a visual format.

## Case Model

Store every selected case in `metadata.json` using this shape:

```json
{
  "query": "original user request",
  "generated_at": "ISO-8601 timestamp",
  "language": "zh-CN",
  "platform": "web",
  "sources_checked": {
    "mobbin": "ok",
    "inspire": "ok"
  },
  "categories": [
    {
      "id": "category-slug",
      "name": "Category name",
      "summary": "What this pattern means",
      "common_traits": ["Trait"],
      "differences": ["Difference"]
    }
  ],
  "cases": [
    {
      "id": "stable-slug",
      "product_name": "Product",
      "category_id": "category-slug",
      "source_names": ["Mobbin", "Inspire"],
      "source_links": [
        {
          "source": "Mobbin",
          "url": "https://..."
        }
      ],
      "image_path": "images/product-state.jpg",
      "interface_goal": "What the screen helps users do",
      "layout_structure": "Main layout structure",
      "key_components": ["Component"],
      "interaction_model": "How users act on the screen",
      "reusable_pattern": "Reusable design pattern",
      "difference": "What makes this case distinct",
      "entry_position": "Where the entry appears in the interface",
      "trigger_model": "How the user invokes or starts the pattern",
      "best_for": "The product context or user intent this pattern fits",
      "risk_note": "Main design risk, tradeoff, or guardrail",
      "relevance_score": 5,
      "competitor_markdown_path": "competitors/product-state.md"
    }
  ]
}
```

If useful, also include a `dropped_cases` array in `metadata.json` with product name, source links, local image path, relevance score, competitor Markdown path, and drop reason.

## Analysis Method

Analyze each candidate screenshot visually before final selection. For every candidate, capture:

- Product name
- Source
- Whether it should be kept in the final report
- Relevance score and reason

For every kept case, also capture:

- Category
- Interface goal
- Layout structure
- Key components
- Interaction model
- Reusable pattern
- Difference from the rest
- Entry position: where the pattern appears in the UI.
- Trigger model: how users invoke, start, or discover the pattern.
- Best for: the product context, user intent, or workflow where this pattern is strongest.
- Risk note: the key design tradeoff, misuse risk, or guardrail.

Then synthesize the kept cases:

- Common traits across all selected cases
- Category-specific traits
- Key differences and tradeoffs
- Practical pattern recommendations for the user's research topic

Classify only after reviewing the per-screenshot Markdown evidence. Good category axes include:

- Interaction intent
- Information density
- User decision model
- Component structure
- Flow stage
- Risk or confidence level
- Creation, review, configuration, execution, or recovery state

## HTML Report Requirements

Generate a static HTML file at `index.html` with inline CSS and minimal inline JS. Do not require a build step.

The HTML report must use the Atlas report style described in `references/atlas-html-report.md`.

Core requirements:

- The report should be fully Chinese by default. Product names, source names, original URLs, and source-native labels may remain in their original language.
- Use an Atlas layout: clear research conclusion at the top, category tabs with pattern explanations, and screenshot-backed case cards.
- Do not include a separate "模式地图" section.
- Every category tab must include a concise Chinese explanation of what that pattern means, when it is useful, and what risk/tradeoff it carries.
- Include an `全部` tab. The `全部` tab should explain the overall taxonomy instead of leaving the pattern explanation area blank.
- Tabs must filter the final case cards.
- Add a lightweight search field when there are more than 8 final cases.
- Preserve every screenshot's original aspect ratio. Avoid cropping screenshots.
- Show product name as a link to the primary original source.
- Show source badges for Mobbin and Inspire.
- Show the following fields for every case: category, interface goal, entry position, trigger model, best for, risk note, reusable pattern, and key components.

Platform-specific layout:

- If the research platform is iOS/mobile, the evidence cards should use a left-right layout on desktop/tablet report view: screenshot on the left and analysis on the right. This suits tall mobile screenshots and keeps the visible screenshot large enough for visual inspection.
- If the research platform is web/PC, do not reuse the narrow left-right mobile-card layout. Web screenshots should use a wide layout: screenshot first at full card width, analysis below it or beside it only when the screenshot can remain at least 640px wide. Prefer one wide card per row for dense desktop screenshots.
- For narrow browser viewports, both mobile and web reports should stack screenshot above analysis.
- Use responsive CSS media queries instead of generating separate files for mobile and desktop report viewing.

The HTML should include only final kept cases. Dropped screenshots should remain in `competitors/` and be summarized in `report.md`, but should not be displayed as final evidence unless the user explicitly asks to inspect dropped candidates.

## Validation

Before final response:

- Confirm `index.html` exists.
- Confirm `report.md` exists.
- Confirm `metadata.json` exists and parses as JSON.
- Confirm every reviewed candidate has a Markdown file in `competitors/`.
- Confirm every selected case has a downloaded image path and competitor Markdown path.
- Confirm every card has a product name and at least one original link.
- Confirm low-relevance or duplicate candidates are dropped from final report output.
- Count final screenshots and report the count.
- If possible, open the HTML locally or inspect it with a browser/screenshot tool.

Final response should include:

- Absolute path to `index.html`
- Absolute path to `report.md`
- Screenshot count
- Categories
- Dropped candidate count, if any
- Any source that failed setup or search
