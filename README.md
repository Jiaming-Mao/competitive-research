# Competitive Research Skill

Codex skill for screenshot-backed UI, product, interaction, competitor, pattern, and design research.

The workflow combines Mobbin and Inspire Search, reviews downloaded screenshots, writes per-candidate evidence, classifies reusable patterns, and produces local Markdown plus HTML research reports.

## Contents

- `SKILL.md` - main skill instructions.
- `agents/openai.yaml` - skill interface metadata.
- `references/atlas-html-report.md` - HTML report style guidance.

## Usage

Install this repository as a Codex skill, then invoke it with:

```text
Use $competitive-research to research web UI patterns for AI agent clarification cards.
```

By default, the skill:

- researches web UI patterns unless mobile or iOS is explicitly requested;
- verifies Mobbin and Inspire Search availability before collecting evidence;
- writes output under `outputs/<slug>-research/`;
- creates Feishu/Lark cloud documents only when explicitly requested.
