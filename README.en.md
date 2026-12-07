<p align="right">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

### Hi, I'm Adu (阿杜与猫)

I build and share open-source **AI Agent Skills for end-to-end scientific research workflows**—covering literature acquisition, Zotero bridges, anti-hallucination reading, manuscript editing, SVG figure reconstruction, and academic slides.

- 📺 Bilibili channel (walkthroughs & hands-on workflow tests): [阿杜与猫 (UID 13878648)](https://space.bilibili.com/13878648)
- 🧩 Compatibility: All 9 repositories provide standard `SKILL.md` packages for **Claude Code, Codex, Cursor, Antigravity**, and other skill-enabled agents.

<p align="center">
  <a href="https://space.bilibili.com/13878648"><img src="./assets/readme/bilibili-card.svg" width="440" alt="Visit 阿杜与猫 on Bilibili (space.bilibili.com/13878648)"></a>
</p>

## Scientific Research Skill Suite

Organized across 5 research stages—install any single repository independently or chain them end to end:

> `01 Acquisition` → `02 Zotero Bridges` → `03 Anti-Hallucination Reading` → `04 Manuscript & Figures` → `05 Academic Slides`

| Stage | Skill | What it does | Stars |
| --- | --- | --- | --- |
| `01 Acquire` | [**instsci-workflow**](https://github.com/deathcats4/instsci-workflow) | For **DOI batches**: candidate search, OA-first retrieval, visible browser checks, auditable manifests, and Zotero sync | [![Stars](https://img.shields.io/github/stars/deathcats4/instsci-workflow?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/instsci-workflow/stargazers) |
| `01 Acquire` | [**ego-literature-download**](https://github.com/deathcats4/ego-literature-download) | For **targeted DOIs / URLs**: verified PDF download via Ego Lite reusing existing institutional access | [![Stars](https://img.shields.io/github/stars/deathcats4/ego-literature-download?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/ego-literature-download/stargazers) |
| `02 Zotero` | [**zotero-figure-kb-kit**](https://github.com/deathcats4/zotero-figure-kb-kit) | Turns Zotero Figure outputs into a reviewable figure/table evidence layer (`review.md` / `review.csv` / PNGs) | [![Stars](https://img.shields.io/github/stars/deathcats4/zotero-figure-kb-kit?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/zotero-figure-kb-kit/stargazers) |
| `02 Zotero` | [**zotero-reference-extraction**](https://github.com/deathcats4/zotero-reference-extraction) | Queue-based reference extraction via Actions & Tags + Ethereal Reference, matched against your local Zotero library | [![Stars](https://img.shields.io/github/stars/deathcats4/zotero-reference-extraction?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/zotero-reference-extraction/stargazers) |
| `02 Zotero` | [**zotero-better-notes-auto-sync**](https://github.com/deathcats4/zotero-better-notes-auto-sync) | Bridges AI-drafted Zotero child notes into Better Notes for bidirectional Obsidian Markdown sync | [![Stars](https://img.shields.io/github/stars/deathcats4/zotero-better-notes-auto-sync?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/zotero-better-notes-auto-sync/stargazers) |
| `03 Reading` | [**notebooklm-research-workflow**](https://github.com/deathcats4/notebooklm-research-workflow) | Dual-engine deep reading & 3 QA gates (ingestion check, primary/review isolation, output audit) + Mode 0 cold-start | [![Stars](https://img.shields.io/github/stars/deathcats4/notebooklm-research-workflow?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/notebooklm-research-workflow/stargazers) |
| `04 Writing` | [**scientific-manuscript-editor**](https://github.com/deathcats4/scientific-manuscript-editor) | Author-centered Chinese/English manuscript drafting, evidence-to-claim review, editing, and auditable reasoning briefs | [![Stars](https://img.shields.io/github/stars/deathcats4/scientific-manuscript-editor?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/scientific-manuscript-editor/stargazers) |
| `04 Figures` | [**reconstruct-editable-figure**](https://github.com/deathcats4/reconstruct-editable-figure) | Instance-faithful reconstruction of scientific figures and technical diagrams into editable SVGs | [![Stars](https://img.shields.io/github/stars/deathcats4/reconstruct-editable-figure?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/reconstruct-editable-figure/stargazers) |
| `05 Slides` | [**scholar-ppt-cn**](https://github.com/deathcats4/scholar-ppt-cn) | Converts papers, outlines, templates, or slide screenshots into editable Chinese academic PPTX decks with intact figures | [![Stars](https://img.shields.io/github/stars/deathcats4/scholar-ppt-cn?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/scholar-ppt-cn/stargazers) |

## Common Combinations

- **Literature Review Sprint**: `instsci-workflow` (or `ego-literature-download`) → `zotero-reference-extraction` → `notebooklm-research-workflow`.
- **Zotero + Obsidian Knowledge Base**: `zotero-figure-kb-kit` → `zotero-better-notes-auto-sync`.
- **Manuscript Drafting & Revision**: `scientific-manuscript-editor` + `reconstruct-editable-figure`.
- **Group Meetings & Thesis Defense**: `scholar-ppt-cn`.

[Explore all public repositories →](https://github.com/deathcats4?tab=repositories)
