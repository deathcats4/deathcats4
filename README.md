<p align="right">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

### 你好，我是阿杜（阿杜与猫）

面向科研人、研究生与论文写作者，持续整理并开源**可复现、可核对的 AI 科研工作流 Skill**，覆盖文献获取、Zotero 桥接、精读核验、论文审改、科研图件重建与学术 PPT。

- 📺 B站主频道（完整实测与科研工作流分享）：[阿杜与猫（UID 13878648）](https://space.bilibili.com/13878648)
- 🧩 兼容生态：以下 9 个仓库均提供标准 `SKILL.md`，适用于 **Claude Code、Codex、Cursor、Antigravity** 等支持 Skills 的 Agent

<p align="center">
  <a href="https://space.bilibili.com/13878648"><img src="./assets/readme/bilibili-card.svg" width="440" alt="前往 B站「阿杜与猫」查看 AI 科研工作流实测（space.bilibili.com/13878648）"></a>
</p>

## 科研全流程 Skill 体系

按实际科研顺序分为 5 个阶段，可单独安装任意一个，也可按上下游串联使用：

> `01 文献获取` → `02 Zotero 桥接` → `03 反幻觉精读` → `04 论文写作与修图` → `05 学术汇报`

| 阶段 | Skill | 解决什么问题 | Stars |
| --- | --- | --- | --- |
| `01·获取` | [**instsci-workflow**](https://github.com/deathcats4/instsci-workflow) | 面向**成批 DOI**：候选检索、OA 优先获取、可见浏览器核验、可审计 `manifest` 与 Zotero 入库 | [![Stars](https://img.shields.io/github/stars/deathcats4/instsci-workflow?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/instsci-workflow/stargazers) |
| `01·获取` | [**ego-literature-download**](https://github.com/deathcats4/ego-literature-download) | 面向**已有 DOI / URL**：借 Ego Lite 复用机构或出版社登录态下载 PDF 并核验论文身份 | [![Stars](https://img.shields.io/github/stars/deathcats4/ego-literature-download?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/ego-literature-download/stargazers) |
| `02·桥接` | [**zotero-figure-kb-kit**](https://github.com/deathcats4/zotero-figure-kb-kit) | 将 Zotero Figure 结果整理为可审核图表证据层（`review.md` / `review.csv` / PNG） | [![Stars](https://img.shields.io/github/stars/deathcats4/zotero-figure-kb-kit?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/zotero-figure-kb-kit/stargazers) |
| `02·桥接` | [**zotero-reference-extraction**](https://github.com/deathcats4/zotero-reference-extraction) | 通过 Actions & Tags 与 Ethereal Reference 队列提取参考文献并比对本地 Zotero 库 | [![Stars](https://img.shields.io/github/stars/deathcats4/zotero-reference-extraction?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/zotero-reference-extraction/stargazers) |
| `02·桥接` | [**zotero-better-notes-auto-sync**](https://github.com/deathcats4/zotero-better-notes-auto-sync) | 将 Agent 写入的 Zotero 阅读笔记接入 Better Notes，自动注册 Obsidian Markdown 双向同步 | [![Stars](https://img.shields.io/github/stars/deathcats4/zotero-better-notes-auto-sync?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/zotero-better-notes-auto-sync/stargazers) |
| `03·精读` | [**notebooklm-research-workflow**](https://github.com/deathcats4/notebooklm-research-workflow) | 跨学科精读与审稿门禁：入库体检、一手/综述隔离、输出机审溯源与 Mode 0 领域冷启动 | [![Stars](https://img.shields.io/github/stars/deathcats4/notebooklm-research-workflow?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/notebooklm-research-workflow/stargazers) |
| `04·写作` | [**scientific-manuscript-editor**](https://github.com/deathcats4/scientific-manuscript-editor) | 作者主导的中英文科研论文起草、论证审查、翻译润色与全稿一致性检查（含可核验「推理摘要」） | [![Stars](https://img.shields.io/github/stars/deathcats4/scientific-manuscript-editor?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/scientific-manuscript-editor/stargazers) |
| `04·修图` | [**reconstruct-editable-figure**](https://github.com/deathcats4/reconstruct-editable-figure) | 将论文机制图、流程图与技术示意图忠实重建为可继续编辑的 SVG，保留原图结构与文字 | [![Stars](https://img.shields.io/github/stars/deathcats4/reconstruct-editable-figure?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/reconstruct-editable-figure/stargazers) |
| `05·汇报` | [**scholar-ppt-cn**](https://github.com/deathcats4/scholar-ppt-cn) | 把论文 PDF、提纲、旧模板或页面截图转为结构规范、文字可编辑的中文学术 PPTX，原样保留科研图 | [![Stars](https://img.shields.io/github/stars/deathcats4/scholar-ppt-cn?style=flat-square&color=292e2b&label=Stars)](https://github.com/deathcats4/scholar-ppt-cn/stargazers) |

## 按常见科研场景组合

- **文献调研与综述起步**：`instsci-workflow`（或 `ego-literature-download`）获取核验 PDF → `zotero-reference-extraction` 补全引文 → `notebooklm-research-workflow` 分专题精读并机审对比表。
- **Zotero + Obsidian 长期知识库**：`zotero-figure-kb-kit` 沉淀图表证据 → `zotero-better-notes-auto-sync` 自动同步阅读卡到 Obsidian。
- **论文撰稿与返修冲刺**：`scientific-manuscript-editor` 核对论证逻辑与中英文改稿 → `reconstruct-editable-figure` 将旧图件忠实重建为可编辑 SVG。
- **组会汇报与开题/毕业答辩**：直接使用 `scholar-ppt-cn` 从论文 PDF 或课题组模板生成可编辑中文学术 PPTX。

[浏览全部公开仓库 →](https://github.com/deathcats4?tab=repositories)
